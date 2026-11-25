
# Banco de dados

Esta página descreve o banco de dados do sistema: as regras de negócio que orientaram a modelagem, o diagrama entidade-relacionamento, o dicionário de dados, as regras automáticas (gatilhos e funções) e o controle de acesso. O script de criação está no repositório, em `supabase/migrations/20261020132618_schema_inicial.sql`.

## SGBD e plataforma

O SGBD é o **PostgreSQL**, hospedado no **Supabase** (plano gratuito). A escolha atende ao RNF02 (ver [[Requisitos]]) e traz recursos que o sistema precisaria construir do zero:

| Recurso do Supabase | Uso no sistema |
|---------------------|----------------|
| **Auth** | Login separado por perfil (motorista e escritório) |
| **Realtime** | Coleta lançada aparece na hora no app do motorista; posição do motorista atualiza ao vivo no rastreador |
| **Row Level Security (RLS)** | Cada perfil só vê e altera o que lhe cabe, com a regra aplicada no próprio banco |
| **Edge Functions** | Cálculo e recálculo de rotas (`otimizar-rota`) |

A escala é pequena (até cerca de 5 funcionários e 50 empresas), então o critério de escolha não foi volume, e sim tempo real e autenticação.

## Regras de negócio que orientaram a modelagem

Definidas com a Transmas no levantamento de requisitos:

1. Existem dois perfis: **motorista**, que usa o app web no celular, e **escritório**, que usa o computador.
2. A relação **motorista–veículo é fixa (1:1)**.
3. Um **serviço** é uma coleta ou uma entrega, sempre para uma **empresa cadastrada**.
4. Toda rota **começa e termina na sede da Transmas**.
5. **Atraso** é o que ficou pendente do dia anterior. Não há janelas de horário.
6. O motorista **não recusa nem cancela** coleta: só decide se adiciona à rota. O que não for adicionado vira pendente no fim do dia e entra na rota do dia seguinte automaticamente.
7. Não há ordem obrigatória de paradas nem restrição de capacidade.
8. Os status de falha e cancelamento ficam para uma etapa posterior.

## Diagrama entidade-relacionamento

```mermaid
erDiagram
    AUTH_USERS ||--o| FUNCIONARIOS : "é"
    FUNCIONARIOS |o--o| VEICULOS : "dirige"
    FUNCIONARIOS ||--o{ SERVICOS : "executa"
    FUNCIONARIOS |o--o{ SERVICOS : "lança"
    EMPRESAS ||--o{ SERVICOS : "atendida em"
    SERVICOS ||--|{ SERVICO_EVENTOS : "histórico"
    FUNCIONARIOS |o--o{ SERVICO_EVENTOS : "altera"
    FUNCIONARIOS ||--o{ LOCALIZACOES : "envia"
    FUNCIONARIOS ||--o{ ROTAS : "planeja"
    VEICULOS ||--o{ USO_VEICULOS : "histórico"
    FUNCIONARIOS ||--o{ USO_VEICULOS : "usou"
    REGIOES |o--o{ EMPRESAS : "agrupa"

    USO_VEICULOS {
        bigint id PK
        bigint veiculo_id FK
        uuid motorista_id FK
        timestamptz inicio
        timestamptz fim
    }
    REGIOES {
        bigint id PK
        text nome
        text cor
        double latitude
        double longitude
        timestamptz criado_em
    }

    AUTH_USERS {
        uuid id PK
        text email
    }
    FUNCIONARIOS {
        uuid id PK, FK
        text nome
        perfil_funcionario perfil
        boolean ativo
        timestamptz criado_em
    }
    VEICULOS {
        bigint id PK
        text placa UK
        text modelo
        uuid motorista_id FK, UK
        timestamptz criado_em
    }
    EMPRESAS {
        bigint id PK
        text nome
        text endereco
        text bairro
        text cidade
        char uf
        text cep
        text cnpj UK
        text telefone
        double latitude
        double longitude
        bigint regiao_id FK
        boolean eh_sede
        boolean ativo
        timestamptz criado_em
    }
    SERVICOS {
        bigint id PK
        tipo_servico tipo
        bigint empresa_id FK
        uuid motorista_id FK
        status_servico status
        date data_servico
        text observacao
        uuid criado_por FK
        timestamptz criado_em
        timestamptz aceito_em
        timestamptz concluido_em
    }
    SERVICO_EVENTOS {
        bigint id PK
        bigint servico_id FK
        status_servico status_anterior
        status_servico status_novo
        uuid alterado_por FK
        timestamptz alterado_em
    }
    LOCALIZACOES {
        bigint id PK
        uuid motorista_id FK
        double latitude
        double longitude
        real precisao_m
        real velocidade_ms
        timestamptz registrado_em
    }
```

> **Por que não existe tabela de motoristas.**
> Motorista e funcionário de escritório são a mesma entidade (`funcionarios`), diferenciados pelo campo `perfil`. Isso evita duplicar dados de login e simplifica o controle de acesso.

> **A sede é uma empresa.**
> A sede da Transmas fica em `empresas`, marcada com `eh_sede = true`. Assim, o ponto de partida e de chegada da rota usa a mesma estrutura de endereço e coordenadas das outras paradas. Um índice único parcial garante que só exista uma sede.

## Tipos enumerados

| Tipo | Valores | Observação |
|------|---------|------------|
| `perfil_funcionario` | `motorista`, `escritorio` | Define o que cada usuário pode acessar |
| `tipo_servico` | `coleta`, `entrega` | |
| `status_servico` | `pendente`, `em_rota`, `realizada` | A ordem importa: o motorista só avança o status |

## Dicionário de dados

### funcionarios
Usuários do sistema, um registro por usuário do Supabase Auth.

| Coluna | Tipo | Restrições | Descrição |
|--------|------|------------|-----------|
| `id` | uuid | PK, FK → `auth.users`, cascata ao excluir | Mesmo identificador do login |
| `nome` | text | obrigatório, não vazio | Nome do funcionário |
| `perfil` | perfil_funcionario | obrigatório | Motorista ou escritório |
| `ativo` | boolean | padrão `true` | Funcionário inativo perde o acesso |
| `criado_em` | timestamptz | padrão `now()` | |

### veiculos
| Coluna | Tipo | Restrições | Descrição |
|--------|------|------------|-----------|
| `id` | bigint | PK, identidade | |
| `placa` | text | obrigatório, único, formato validado | Aceita o padrão antigo (`ABC1234`) e o Mercosul (`ABC1D23`) |
| `modelo` | text | opcional | |
| `motorista_id` | uuid | FK → `funcionarios`, **único** | O `unique` implementa a relação fixa 1:1 |
| `criado_em` | timestamptz | padrão `now()` | |

### empresas
Clientes atendidos e a sede da Transmas.

| Coluna | Tipo | Restrições | Descrição |
|--------|------|------------|-----------|
| `id` | bigint | PK, identidade | |
| `nome` | text | obrigatório, não vazio | |
| `endereco` | text | obrigatório | Logradouro, número e complemento |
| `bairro` | text | opcional | |
| `cidade` | text | obrigatório | |
| `uf` | char(2) | obrigatório, duas letras maiúsculas | |
| `cep` | text | opcional, 8 dígitos | |
| `latitude` | double precision | entre -90 e 90 | Geocodificada **uma única vez** e armazenada, para não chamar a API de mapas a cada rota |
| `longitude` | double precision | entre -180 e 180 | Latitude e longitude são preenchidas juntas ou ficam as duas vazias |
| `cnpj` | text | opcional, 14 dígitos, **único** | Evita duplicar na reimportação da planilha de clientes. CPF de pessoa física não é gravado (LGPD) |
| `telefone` | text | opcional | |
| `regiao_id` | bigint | FK → `regioes`, vira nulo se a região for apagada | Região definida pelo k-means |
| `eh_sede` | boolean | padrão `false`, no máximo uma linha `true` | Início e fim de todas as rotas |
| `ativo` | boolean | padrão `true` | |
| `criado_em` | timestamptz | padrão `now()` | |

### servicos
Coletas e entregas. É a tabela central do sistema e a fonte dos cartões do Kanban.

| Coluna | Tipo | Restrições | Descrição |
|--------|------|------------|-----------|
| `id` | bigint | PK, identidade | |
| `tipo` | tipo_servico | obrigatório | Coleta ou entrega |
| `empresa_id` | bigint | FK → `empresas` | Onde o serviço é feito |
| `motorista_id` | uuid | FK → `funcionarios` | Quem executa |
| `status` | status_servico | padrão `pendente` | |
| `data_servico` | date | padrão: dia atual no horário de Brasília | Base do cálculo de atraso |
| `observacao` | text | opcional | |
| `criado_por` | uuid | FK → `funcionarios`, padrão: usuário logado | Quem lançou |
| `criado_em` | timestamptz | padrão `now()` | |
| `aceito_em` | timestamptz | obrigatório quando o status não é `pendente` | Quando entrou na rota |
| `concluido_em` | timestamptz | preenchido se, e somente se, o status for `realizada` | |

### servico_eventos
Histórico de mudanças de status. Alimenta o Kanban e o indicador de **tempo médio por etapa**. É preenchida apenas pelo gatilho; nenhum usuário escreve nela diretamente.

| Coluna | Tipo | Restrições | Descrição |
|--------|------|------------|-----------|
| `id` | bigint | PK, identidade | |
| `servico_id` | bigint | FK → `servicos`, cascata ao excluir | |
| `status_anterior` | status_servico | vazio na criação | |
| `status_novo` | status_servico | obrigatório | |
| `alterado_por` | uuid | FK → `funcionarios` | |
| `alterado_em` | timestamptz | padrão `now()` | |

### localizacoes
Posições do motorista ao longo do tempo, enviadas pelo app web. Usadas pelo rastreador e, no futuro, para comparar a rota planejada com a realizada.

| Coluna | Tipo | Restrições | Descrição |
|--------|------|------------|-----------|
| `id` | bigint | PK, identidade | |
| `motorista_id` | uuid | FK → `funcionarios`, padrão: usuário logado | |
| `latitude` | double precision | obrigatório, entre -90 e 90 | |
| `longitude` | double precision | obrigatório, entre -180 e 180 | |
| `precisao_m` | real | ≥ 0 | Precisão do GPS, em metros |
| `velocidade_ms` | real | ≥ 0 | Velocidade, em m/s |
| `registrado_em` | timestamptz | padrão `now()` | |

O app envia uma posição a cada 15 segundos, ou antes disso se o motorista andar mais de 50 metros. A visão `ultimas_localizacoes` (com `security_invoker`) devolve a posição mais recente de cada motorista para o mapa do escritório.

### rotas
Criada na migração `20261103150000_rotas_e_ultimas_localizacoes.sql`. Guarda a rota otimizada que o app do motorista calculou (OpenRouteService/VROOM). Existe **uma linha por motorista por dia**, que é sobrescrita a cada recálculo. Com isso, o escritório vê no mapa **a mesma rota** que o motorista vê, e fica registrado o **planejado** do dia, para comparar com o **realizado** (`localizacoes`).

| Coluna | Tipo | Restrições | Descrição |
|--------|------|------------|-----------|
| `motorista_id` | uuid | PK (com `data`), FK → `funcionarios`, padrão: usuário logado | |
| `data` | date | PK (com `motorista_id`), padrão: hoje (Brasília) | |
| `ordem` | bigint[] | padrão vazio | ids de `servicos` na ordem de visita |
| `linha` | jsonb | precisa ser uma lista | Traçado da rota: lista de pares `[longitude, latitude]`, como no GeoJSON |
| `distancia_m` | real | ≥ 0 | Distância total, em metros |
| `duracao_s` | real | ≥ 0 | Duração prevista, em segundos |
| `calculada_em` | timestamptz | padrão `now()` | Último recálculo |
| `origem` | text | `motorista` ou `escritorio`, padrão `motorista` | Quem gravou a última versão. Quando é o escritório, o app do motorista passa a seguir essa rota |
| `manual` | boolean | padrão `false` | `true` = ordem escolhida à mão (o app só traça); `false` = ordem otimizada |

As colunas `origem` e `manual` vieram na migração `20261104150000_escritorio_define_rota.sql`, junto com a permissão para o escritório gravar a rota pelo mapa dos veículos.

### uso_veiculos
Criada na migração `20261103190000_uso_veiculos.sql`. O motorista entra com **placa + nome**, e pode trocar de veículo (é raro). `veiculos.motorista_id` continua sendo o **vínculo atual**, e esta tabela guarda o **histórico** de quem esteve com qual veículo e quando.

| Coluna | Tipo | Restrições | Descrição |
|--------|------|------------|-----------|
| `id` | bigint | PK, identidade | |
| `veiculo_id` | bigint | FK → `veiculos` | |
| `motorista_id` | uuid | FK → `funcionarios` | |
| `inicio` | timestamptz | padrão `now()` | |
| `fim` | timestamptz | vazio = em uso agora; `fim ≥ inicio` | No máximo um uso em aberto por veículo e por motorista (índices únicos parciais) |

### regioes
Criada na migração `20261103210000_regioes.sql`. São as regiões geradas pelo **k-means** (ver [[Inteligência operacional]]).

| Coluna | Tipo | Restrições | Descrição |
|--------|------|------------|-----------|
| `id` | bigint | PK, identidade | |
| `nome` | text | obrigatório | Cidade predominante do grupo, com a direção quando o nome se repete |
| `cor` | text | `#RRGGBB` | Cor da paleta categórica validada para daltonismo |
| `latitude`, `longitude` | double precision | obrigatórios | Centro do grupo (centróide) |
| `criado_em` | timestamptz | padrão `now()` | Quando as regiões foram salvas |

## Ciclo de vida de um serviço

```mermaid
stateDiagram-v2
    [*] --> pendente: escritório lança a coleta
    [*] --> em_rota: motorista seleciona as entregas antes de sair
    pendente --> em_rota: motorista adiciona à rota
    pendente --> em_rota: dia seguinte, ao iniciar a rota (automático)
    em_rota --> pendente: motorista tira da rota
    em_rota --> realizada: motorista conclui
    realizada --> [*]
```

- O motorista só move o status **para frente**, com uma exceção: ele pode **tirar uma parada da rota** (`em_rota` → `pendente`), sem informar motivo. Ela aparece como pendente no mesmo dia e entra sozinha na rota de amanhã. Ele não recusa nem cancela.
- Uma coleta não adicionada continua `pendente`. Quando a `data_servico` passa a ser anterior a hoje, ela vira "pendente do dia anterior", ou seja, um atraso.
- A função `iniciar_rota()` coloca automaticamente em rota todos os pendentes de dias anteriores do motorista, sem opção de seleção.

## Visão `servicos_situacao`

Visão usada pelo dashboard e pelo Kanban. Acrescenta a cada serviço uma **situação** calculada e o indicador de **atraso**.

| Situação | Quando |
|----------|--------|
| `aguardando` | Pendente lançado hoje; o motorista ainda não adicionou à rota |
| `pendente` | Ficou do dia anterior e ainda não entrou na rota, ou o motorista tirou da rota (status `pendente` com `aceito_em` preenchido) |
| `em_rota` | Na rota do motorista |
| `realizada` | Concluído |

O campo `atrasado` é verdadeiro quando o serviço foi concluído depois do dia previsto ou quando ainda está aberto vindo de um dia anterior. A visão usa `security_invoker`, então respeita as permissões de quem consulta.

Mapeamento para os cards do dashboard:

| Card | Filtro |
|------|--------|
| Coletas / entregas em rota | `tipo` + `situacao = 'em_rota'` |
| Coletas / entregas realizadas | `tipo` + `situacao = 'realizada'` |
| Coletas / entregas pendentes | `tipo` + `situacao = 'pendente'` |

## Regras automáticas

| Objeto | Tipo | O que faz |
|--------|------|-----------|
| `private.perfil_atual()` | Função | Retorna o perfil do usuário logado (só se estiver ativo). Base de todas as políticas de acesso |
| `servicos_antes_gravar` | Gatilho (antes de inserir/alterar) | Preenche `aceito_em` e `concluido_em`. Para o motorista, bloqueia mudanças em qualquer campo além do status e impede que o status volte, exceto tirar da rota (`em_rota` → `pendente`) |
| `servicos_registrar_evento` | Gatilho (depois de inserir/alterar status) | Grava a mudança em `servico_eventos` |
| `public.iniciar_rota()` | Função chamada pelo app | Coloca em rota os pendentes de dias anteriores do motorista logado |
| `public.assumir_veiculo(placa)` | Função chamada no login do motorista | Vincula o motorista ao veículo da placa e encerra os usos anteriores do veículo e do motorista. É `SECURITY DEFINER`, porque mexe no vínculo de outro motorista, e só aceita perfil motorista e placa cadastrada |
| `public.aplicar_regioes(json)` | Função chamada pela tela Regiões | Troca todas as regiões e o vínculo das empresas numa transação. Só o escritório pode chamar |
| `ultimas_localizacoes` | Visão (`security_invoker`) | Última posição de cada motorista, para o mapa e a sugestão de motorista |

As funções auxiliares ficam no schema `private`, que não é exposto pela API. Assim o app não consegue chamá-las diretamente.

## Controle de acesso (RLS)

Todas as tabelas têm **Row Level Security** ativado e nada é acessível sem login.

| Tabela | Motorista | Escritório |
|--------|-----------|------------|
| `funcionarios` | Vê só a si mesmo | Vê, cadastra, altera e remove |
| `veiculos` | Vê só o seu | Vê, cadastra, altera e remove |
| `empresas` | Consulta (para montar entregas e rota) | Vê, cadastra, altera e remove |
| `servicos` | Vê os seus; registra as próprias **entregas**; atualiza só o status dos seus | Vê, lança, altera e remove todos |
| `servico_eventos` | Vê o histórico dos seus serviços | Vê todos (somente leitura) |
| `localizacoes` | Envia e vê a própria posição | Vê todas |
| `rotas` | Grava, regrava e vê a própria | Vê todas; grava e regrava pelo mapa dos veículos (recalcular ou arrastar a ordem) |
| `uso_veiculos` | Vê o próprio histórico (grava só pela função `assumir_veiculo`) | Vê todo o histórico |
| `regioes` | Consulta | Vê, cadastra, altera e remove |

> **Cadastro público desligado.**
> Em `supabase/config.toml`, `enable_signup = false`. Ninguém cria conta pela API; os usuários são criados pelo escritório, direto no painel do Supabase. O login do motorista está explicado em [[Decisões técnicas]].

## Tempo real e índices

**Realtime:** as tabelas `servicos`, `localizacoes` e `rotas` publicam mudanças em tempo real.
- `servicos` avisa o motorista quando uma coleta é lançada. No teste, a coleta chegou ao celular em 0,8 s.
- `localizacoes` move o veículo no mapa do escritório.
- `rotas` redesenha a rota no escritório a cada recálculo e leva ao celular do motorista a rota que o escritório definiu.

As mensagens respeitam o RLS de quem está inscrito.

**Índices** criados para as consultas mais frequentes:

| Índice | Uso |
|--------|-----|
| `servicos (motorista_id, status)` | Rota e lista de serviços do motorista |
| `servicos (data_servico) where status <> 'realizada'` | Dashboard e pendentes (índice parcial, só serviços abertos) |
| `localizacoes (motorista_id, registrado_em desc)` | Última posição de cada motorista e trajeto do dia |
| `servico_eventos (servico_id, alterado_em)` | Histórico de um serviço e tempo por etapa |
| `empresas (eh_sede) where eh_sede` | Garante uma única sede |

As chaves estrangeiras restantes (`empresa_id`, `criado_por`, `alterado_por`) também têm índice.

## Migrações e dados de teste

- O schema é versionado em `supabase/migrations/`. Cada mudança no banco vira um novo arquivo de migração.
- `supabase/seed.sql` cadastra a **sede da Transmas**, com as coordenadas medidas no local, e três empresas fictícias sem coordenadas, para testar a geocodificação.
- O seed também cria usuários de teste (um do escritório e dois motoristas), só no banco local.
- As empresas reais **não estão no seed nem no repositório**: são carregadas por arquivos SQL fora do git, no banco local e na nuvem.
- Para recriar o banco local: `npm run db:reset`. O passo a passo completo está em `docs/setup.md` no repositório.

## Evolução prevista

O que ficou para as próximas versões do schema:

- Status `falha` e `cancelada` em `status_servico`.
- Tabela de alertas gerados por eventos.
- Mensagens entre usuários (RF06).
- Tipo de veículo (carro, caminhão, carreta) e exigência de tipo na coleta.
