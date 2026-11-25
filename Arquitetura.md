# Arquitetura

O sistema segue uma **arquitetura em três camadas**, sem servidor próprio: a apresentação é uma aplicação React no navegador, as regras de negócio ficam no Supabase (políticas de acesso, gatilhos, funções SQL e uma Edge Function) e os dados ficam no PostgreSQL.

Os diagramas abaixo seguem o modelo **C4**: contexto, contêineres e componentes.

## Nível 1: contexto

Quem usa o sistema e com que serviços externos ele conversa.

```mermaid
C4Context
    title Contexto do Kanban Logístico

    Person(motorista, "Motorista", "Faz coletas e entregas. Usa o sistema no celular")
    Person(escritorio, "Operador do escritório", "Lança coletas e acompanha a operação no computador")

    System(sistema, "Kanban Logístico", "Rota do dia, Kanban, mapa ao vivo, relatórios e regiões")

    System_Ext(ors, "OpenRouteService", "Otimiza a ordem das paradas e traça a rota")
    System_Ext(mapas, "OpenFreeMap", "Mapa de fundo")
    System_Ext(enderecos, "ViaCEP e Nominatim", "Endereço pelo CEP e coordenadas pelo endereço")
    System_Ext(waze, "Waze", "Navegação com voz no celular")

    Rel(motorista, sistema, "Vê a rota, aceita e conclui paradas")
    Rel(escritorio, sistema, "Lança coletas e acompanha")
    Rel(sistema, ors, "Pede a rota", "HTTPS")
    Rel(sistema, mapas, "Carrega o mapa", "HTTPS")
    Rel(sistema, enderecos, "Consulta endereços", "HTTPS")
    Rel(motorista, waze, "Abre a navegação por um link")

    UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="1")
```

## Nível 2: contêineres

As partes que rodam separadas e como elas se falam.

```mermaid
C4Container
    title Contêineres do Kanban Logístico

    Person(motorista, "Motorista", "Celular")
    Person(escritorio, "Operador do escritório", "Computador")

    System_Boundary(sistema, "Kanban Logístico") {
        Container(web, "Aplicação web", "React, TypeScript, Vite", "Telas do motorista e do escritório. Também roda o k-means")
        Container(auth, "Autenticação", "Supabase Auth", "Login e sessão dos dois perfis")
        Container(api, "API de dados e tempo real", "Supabase: PostgREST e Realtime", "Lê e grava com as regras de acesso do banco e avisa as telas das mudanças")
        Container(funcao, "Edge Function otimizar-rota", "Deno, TypeScript", "Confere o login, valida o pedido e chama o OpenRouteService com a chave guardada no servidor")
        ContainerDb(banco, "Banco de dados", "PostgreSQL", "Tabelas, visões, gatilhos, funções e políticas de acesso (RLS)")
    }

    System_Ext(ors, "OpenRouteService", "VROOM e Directions")
    System_Ext(externos, "OpenFreeMap, ViaCEP, Nominatim", "Mapa e endereços")

    Rel(motorista, web, "Usa", "HTTPS")
    Rel(escritorio, web, "Usa", "HTTPS")
    Rel(web, auth, "Entra e renova a sessão", "HTTPS")
    Rel(web, api, "Consulta, grava e ouve mudanças", "HTTPS e WebSocket")
    Rel(web, funcao, "Pede a rota", "HTTPS")
    Rel(web, externos, "Mapa e endereços", "HTTPS")
    Rel(api, banco, "SQL com o usuário logado")
    Rel(funcao, auth, "Confere o token")
    Rel(funcao, ors, "Otimização e traçado", "HTTPS")

    UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="1")
```

| Contêiner | Onde roda | Código |
| --- | --- | --- |
| Aplicação web | Vercel (arquivos estáticos) e navegador do usuário | `src/` |
| Autenticação, API e tempo real | Supabase | configuração em `supabase/config.toml` |
| Edge Function `otimizar-rota` | Supabase (Deno) | `supabase/functions/otimizar-rota/` |
| Banco de dados | Supabase (PostgreSQL) | `supabase/migrations/` |

## Nível 3: componentes da aplicação web

A aplicação é organizada por perfil de usuário. Cada pasta de `src/features` é uma parte do sistema, e `src/lib` guarda o que é comum.

```mermaid
graph TD
    subgraph app[src/app]
        R[Rotas e proteção por perfil]
        U[Atualização automática do app]
    end
    subgraph auth[src/features/auth]
        L[Login e sessão]
    end
    subgraph mot[src/features/motorista]
        M1[Tela do motorista: mapa e rota]
        M2[GPS e envio da posição]
        M3[Alerta de nova coleta]
    end
    subgraph esc[src/features/escritorio]
        E1[Dashboard]
        E2[Kanban e histórico]
        E3[Mapa dos veículos]
        E4[Lançar coleta e sugestão de motorista]
        E5[Regiões: k-means]
        E6[Relatórios]
        E7[Empresas]
    end
    subgraph lib[src/lib]
        S[supabase: cliente do banco]
        O[ors: pede a rota à Edge Function]
        K[kmeans: agrupamento]
        MP[mapa: MapLibre]
        EN[enderecos: ViaCEP e Nominatim]
        SV[servicos: datas, atraso e distância]
    end
    R --> L
    R --> mot
    R --> esc
    mot --> lib
    esc --> lib
    auth --> S
```

| Parte | O que faz |
| --- | --- |
| `app` | Define as rotas, bloqueia cada área para quem não tem o perfil e recarrega o app quando sai versão nova |
| `features/auth` | Tela de login (e-mail e senha para o escritório, placa e nome para o motorista) e a sessão |
| `features/motorista` | Mapa com a rota do dia, lista de paradas, envio do GPS, alerta sonoro e cartão da parada |
| `features/escritorio` | Uma pasta por tela: dashboard, kanban, mapa, coletas, regiões, relatórios e empresas |
| `lib` | Cliente do Supabase, pedido de rota, k-means, mapa, endereços e regras de datas e atraso |

## O caminho de uma coleta

Do clique do escritório até o mapa atualizar, passando pelo banco, pelo tempo real e pela Edge Function:

```mermaid
sequenceDiagram
    actor E as Escritório
    participant WE as App web (escritório)
    participant B as Banco (PostgreSQL + RLS)
    participant RT as Realtime
    participant WM as App web (motorista)
    participant F as Edge Function
    participant O as OpenRouteService

    E->>WE: Lança a coleta
    WE->>B: insere em servicos
    Note over B: A política de acesso confere o perfil.<br/>O gatilho grava o histórico
    B-->>RT: mudança em servicos
    RT-->>WM: nova coleta
    Note over WM: Toca o alerta e vibra
    WM->>B: aceita (status = em_rota)
    WM->>F: pede a rota com as paradas e a sede
    F->>B: confere a sessão no Auth
    F->>O: otimização (VROOM)
    O-->>F: ordem, traçado e tempos
    F-->>WM: rota
    WM->>B: grava a rota do dia em rotas
    B-->>RT: mudança em rotas e servicos
    RT-->>WE: Kanban e mapa atualizam sozinhos
```

## Camadas

| Camada | Tecnologia | Responsabilidade |
| --- | --- | --- |
| Apresentação | React 19, TypeScript, Vite, Tailwind CSS, shadcn/ui, MapLibre | Telas, mapas, formulários e o k-means das regiões |
| Regras de negócio | Supabase: Auth, RLS, gatilhos, funções SQL e Edge Function | Quem pode ver e mudar o quê, ciclo de vida do serviço, cálculo de rota |
| Dados | PostgreSQL | Empresas, serviços, histórico, posições, rotas e regiões |

As regras que protegem os dados ficam no banco, não na tela: mesmo que alguém chame a API direto, um motorista só enxerga os próprios serviços e só consegue avançar o status deles. Os detalhes estão em [[Banco de dados]].

## Integrações externas

| Serviço | Uso | Chave |
| --- | --- | --- |
| OpenRouteService | Ordem das paradas (VROOM) e traçado na ordem escolhida (Directions) | Sim, guardada só na Edge Function |
| OpenFreeMap | Mapa de fundo no MapLibre | Não |
| Nominatim (OpenStreetMap) | Endereço para coordenadas, uma vez, ao salvar a empresa | Não |
| ViaCEP | Endereço pelo CEP no cadastro | Não |
| Waze | Navegação com voz, aberta por link | Não |

Os motivos de cada escolha estão em [[Decisões técnicas]].
