# Testes

Os testes são automatizados com [Vitest](https://vitest.dev) e Testing Library. Nenhum teste fala com o banco ou com a internet: o Supabase e os serviços externos são trocados por versões de mentira.

## Como rodar

```powershell
npm test                 # roda todos os testes uma vez
npm run test:observar    # roda de novo a cada arquivo salvo
npm run test:cobertura   # roda e mede a cobertura
```

O relatório de cobertura fica em `cobertura/index.html`. O comando `test:cobertura` mostra os números do backend e do frontend separados e falha se algum ficar abaixo da meta.

## Cobertura

| Lado | Meta | Linhas cobertas |
| --- | --- | --- |
| Backend (Edge Function `otimizar-rota`) | 75% | 94% |
| Frontend (`src/`) | 25% | 45% |

São 251 testes em 23 arquivos.

## O que é testado

### Backend

| Arquivo | O que confere |
| --- | --- |
| `supabase/functions/otimizar-rota/rota.test.ts` | Quem pode chamar (login), validação do pedido, otimização, ordem manual do motorista e chave reserva quando a cota acaba |

### Regras de negócio

| Arquivo | O que confere |
| --- | --- |
| `lib/servicos.test.ts` | Dia no horário de Brasília, duração, distância e a regra de atraso |
| `lib/busca.test.ts` | Busca de empresa sem acento, por pedaço de palavra e por CNPJ |
| `lib/login.test.ts` | Validação da placa e login do motorista |
| `lib/kmeans.test.ts` | Agrupamento, inércia, silhueta e resultado repetível |
| `lib/ors.test.ts` | Leitura da rota devolvida pela Edge Function e do traçado |
| `lib/enderecos.test.ts` | Endereço pelo CEP e coordenadas pelo endereço, com os casos de falha |
| `lib/mapa.test.ts` | Corte da rota a partir da posição do motorista e medição do desvio |
| `lib/paginacao.test.ts` | Busca de mais de 1.000 linhas, página a página |
| `escritorio/coletas/sugestao.test.ts` | Os três critérios da sugestão de motorista |
| `escritorio/regioes/agrupamento.test.ts` | Sugestão do número de regiões e nome de cada região |
| `motorista/rota-motorista.test.ts` | Ordem manual do dia, encaixe de parada na rota e gravação da rota |
| `motorista/alerta.test.ts` | Alerta sonoro: repete a cada 1,5 s e para em 30 s |

### Telas

| Arquivo | O que confere |
| --- | --- |
| `escritorio/kanban/kanban-page.test.tsx` | Colunas, arrastar e soltar, o que pode ir para cada coluna e a lixeira |
| `escritorio/kanban/historico-realizados.test.tsx` | Lista por dia, períodos e filtro |
| `escritorio/dashboard/dashboard-page.test.tsx` | Contagens, atrasados e resumo por motorista |
| `escritorio/dashboard/por-regiao.test.tsx` | Indicadores por região e a regra de gargalo |
| `escritorio/relatorios/relatorios-page.test.tsx` | Taxa de atraso, tempos médios, produtividade e períodos |
| `escritorio/servicos/use-servicos-do-dia.test.ts` | Dados do dia, filtro e atualização em tempo real |
| `motorista/cartao-parada.test.tsx` | Cartão da parada: Ligar, Navegar e Concluir |
| `auth/login-page.test.tsx` | Validação e os dois tipos de login |
| `auth/auth-provider.test.tsx` | Sessão e funcionário logado |
| `app/rotas-protegidas.test.tsx` | Bloqueio de cada área por perfil |

Os caminhos das duas últimas tabelas partem de `src/` e de `src/features/`.

## Como os testes são organizados

- O teste fica ao lado do arquivo testado, com o final `.test.ts` ou `.test.tsx`.
- `src/teste/supabase-falso.ts` é o Supabase de mentira: cada teste combina o que cada tabela devolve.
- `src/teste/dados.ts` cria serviços e empresas de exemplo.
- A lógica da Edge Function fica em `rota.ts`, separada do ponto de entrada (`index.ts`), e recebe o `fetch` e os segredos por parâmetro. Por isso pode ser testada sem o Deno.

## O que ainda não tem teste

- As regras que ficam no banco: políticas de acesso, gatilhos e funções SQL.
- A tela do motorista inteira, o mapa dos veículos, a tela de lançar coleta, o cadastro de empresas e a tela de regiões.
