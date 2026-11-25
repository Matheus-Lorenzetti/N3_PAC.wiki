# Requisitos

Os requisitos vieram dos objetivos do projeto, definidos com a Transmas. A coluna **Situação** mostra o que a versão atual entrega.

## Requisitos funcionais

### Gestão operacional

| ID | Requisito | Situação |
| --- | --- | --- |
| RF01 | Cadastrar, consultar, mover e cancelar coletas | **Feito.** Tela Lançar coleta, Kanban e lixeira do Kanban |
| RF02 | Cadastrar e gerenciar veículos | **Parcial.** Os veículos são cadastrados direto no banco; o motorista assume o veículo pela placa no login, e o histórico de uso fica gravado |
| RF03 | Cadastrar e gerenciar motoristas | **Parcial.** Os usuários são criados direto no banco; não há tela de cadastro |
| RF04 | Exibir um quadro Kanban com os serviços por etapa | **Feito.** Aguardando, Pendente, Em rota e Realizada |
| RF05 | Mover serviços entre as etapas, registrando data e hora | **Feito.** Arrastar e soltar; o banco grava os horários e o histórico de cada mudança |
| RF06 | Comunicação entre usuários | **Parcial.** O escritório avisa o motorista em tempo real (nova coleta, rota definida); não há troca de mensagens |

### Otimização logística

| ID | Requisito | Situação |
| --- | --- | --- |
| RF07 | Calcular rotas eficientes para as paradas de um veículo | **Feito.** Otimização pelo OpenRouteService (VROOM), saindo e voltando para a sede |
| RF08 | Agrupar as coletas por região | **Feito.** k-means sobre a localização das empresas |
| RF09 | Prever possíveis atrasos | **Não feito.** O sistema detecta o atraso, mas não prevê. A previsão depende de meses de histórico, que já está sendo gravado |
| RF10 | Detectar gargalos no fluxo | **Feito.** Alerta por região no Dashboard |

### Relatórios e indicadores

| ID | Requisito | Situação |
| --- | --- | --- |
| RF11 | Calcular o tempo médio por etapa | **Feito.** Tela Relatórios |
| RF12 | Calcular a taxa de atrasos | **Feito.** Tela Relatórios |
| RF13 | Calcular a produtividade por veículo | **Feito.** Tela Relatórios, por motorista e placa |
| RF14 | Gerar relatórios gerenciais | **Feito.** Tela Relatórios, nos últimos 7, 30 ou 90 dias |

### Inteligência operacional

| ID | Requisito | Situação |
| --- | --- | --- |
| RF15 | Sugerir a priorização dos serviços | **Parcial.** O que ficou do dia anterior entra na rota do dia seguinte sem perguntar; a ordem das paradas é a da melhor rota |
| RF16 | Recomendar o veículo ideal para uma coleta | **Feito.** Sugestão de motorista ao lançar a coleta, com o motivo |
| RF17 | Identificar serviços que passaram do tempo esperado | **Feito.** Serviço aberto de dia anterior é marcado como atrasado |
| RF18 | Emitir alertas automáticos | **Feito.** Som e vibração no celular do motorista; alertas de atraso e de gargalo no Dashboard |
| RF19 | Monitorar as operações em tempo real | **Feito.** Mapa dos veículos, Dashboard e Kanban atualizam sozinhos |

## Requisitos não funcionais

| ID | Requisito | Como é atendido |
| --- | --- | --- |
| RNF01 | Funcionar na web e no celular | Aplicação web responsiva; a tela do motorista foi feita para o celular |
| RNF02 | Guardar os dados em banco relacional PostgreSQL | PostgreSQL no Supabase |
| RNF03 | Controlar o acesso por login | Supabase Auth e políticas de acesso no banco (RLS) por perfil |
| RNF04 | Não versionar credenciais nem chaves de API | Chaves em arquivos fora do git e em segredos do Supabase; a chave do OpenRouteService nunca vai para o navegador |
| RNF05 | Seguir uma arquitetura em três camadas | Apresentação (React), regras de negócio (Supabase) e dados (PostgreSQL) |
| RNF06 | Atualizar as telas sem recarregar a página | Supabase Realtime |
| RNF07 | Não ter custo de operação | Todos os serviços usados têm plano gratuito suficiente para a escala da empresa |

## Atores

| Ator | Perfil no sistema | O que faz |
| --- | --- | --- |
| Operador do escritório | `escritorio` | Cadastra empresas, lança coletas, acompanha o Dashboard, o Kanban, o mapa e os relatórios, e pode definir a ordem da rota de um motorista |
| Motorista | `motorista` | Entra com a placa e o nome, monta as entregas, aceita coletas, segue a rota e conclui as paradas |

Não há perfil de administrador: os usuários são criados direto no banco, e esse papel fica com o escritório.

## Regras de negócio

1. Um **serviço** é uma coleta ou uma entrega, sempre para uma empresa cadastrada.
2. Toda rota **começa e termina na sede** da Transmas.
3. **Atraso** é o que ficou aberto de um dia anterior. Não há janela de horário.
4. O motorista **não recusa nem cancela** coleta: só decide se adiciona à rota. O que não for adicionado entra na rota do dia seguinte automaticamente.
5. O motorista só avança o serviço (em rota, realizada). A única volta permitida é tirar uma parada da rota.
6. Não há ordem obrigatória de paradas nem limite de capacidade do veículo.
