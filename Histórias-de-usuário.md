# Histórias de usuário

As histórias estão agrupadas pelos quatro fluxos de negócio do sistema. Cada uma traz os critérios de aceite, que descrevem o que a versão atual faz.

## Fluxo 1: coleta, do pedido à conclusão

### H1. Lançar coleta

**Como** operador do escritório, **quero** lançar uma coleta para um motorista, **para** que ela apareça na hora no celular dele.

- A empresa é escolhida por uma busca que ignora acento e maiúsculas e procura no nome, no CNPJ, na cidade, no bairro e no endereço.
- Ao escolher a empresa, o sistema já sugere um motorista e mostra o motivo; o operador pode trocar.
- Depois de lançada, a coleta aparece na lista "Coletas de hoje" e no Kanban, em "Aguardando motorista".

### H2. Sugestão de motorista

**Como** operador do escritório, **quero** que o sistema sugira o motorista, **para** juntar coletas da mesma região e evitar viagens à toa.

- 1º critério: quem já tem paradas abertas na mesma região da empresa.
- 2º critério: quem está mais perto, pelo GPS dos últimos 30 minutos.
- 3º critério: quem tem menos serviços abertos.

### H3. Receber e aceitar a coleta

**Como** motorista, **quero** ser avisado quando chega uma coleta, **para** decidir se encaixo na rota de hoje.

- O celular toca e vibra por até 30 segundos, ou até o motorista responder.
- Ao adicionar, a coleta entra na rota e a rota é recalculada.
- O motorista não recusa nem cancela: o que ele não adicionar hoje fica pendente e entra na rota de amanhã sem perguntar.

### H4. Concluir a parada

**Como** motorista, **quero** marcar a parada como concluída, **para** o escritório saber na hora.

- Tocar na parada, no mapa ou na lista, mostra o cartão com endereço e telefone, e os botões Ligar, Navegar e Concluir.
- Ao concluir, o serviço vai para "Realizada" no Kanban e o horário fica gravado.
- O motorista pode tirar uma parada da rota; ela volta a ficar pendente.

## Fluxo 2: rota do dia do motorista

### H5. Entrar pela placa

**Como** motorista, **quero** entrar com a placa e o meu nome, **para** não precisar decorar e-mail e senha.

- A placa aceita o padrão antigo e o Mercosul, com ou sem traço.
- Ao entrar, o motorista assume o veículo daquela placa, e o histórico de uso fica gravado.
- Placa que não existe ou nome que não está cadastrado mostram um aviso claro.

### H6. Iniciar a rota

**Como** motorista, **quero** começar o dia com a rota pronta, **para** não ter que montar a ordem das paradas.

- Ao iniciar, os serviços que ficaram de dias anteriores entram na rota sozinhos.
- O motorista busca as empresas das entregas do dia e adiciona à rota.
- A rota sai da sede, passa por todas as paradas na melhor ordem e volta para a sede.
- A tela mostra a distância e o tempo total, e a previsão de chegada em cada parada.

### H7. Escolher a ordem

**Como** motorista, **quero** poder mudar a ordem das paradas, **para** seguir o caminho que eu conheço.

- As setas ao lado de cada parada sobem ou descem a parada na lista; o sistema só refaz o traçado, sem reotimizar.
- A ordem escolhida vale para o dia.

### H8. Navegar e ser acompanhado

**Como** motorista, **quero** navegar com voz e ser acompanhado pelo escritório, **para** não ter que avisar onde estou.

- O botão Navegar abre o Waze na empresa.
- O app envia a posição a cada 15 segundos, ou a cada 50 metros.
- Se o motorista sair mais de 300 metros do caminho, a rota é refeita a partir de onde ele está.
- A tela do celular fica ligada enquanto o app está aberto.

## Fluxo 3: acompanhamento da operação

### H9. Ver o dia no Dashboard

**Como** operador do escritório, **quero** ver os números do dia em uma tela, **para** saber o que está em rota, realizado e atrasado.

- Cartões separados para coletas e entregas: em rota, realizadas hoje e pendentes do dia anterior.
- Lista dos serviços atrasados, do mais antigo para o mais novo.
- Resumo por motorista e por região.
- Filtro por cidade e por placa, lembrado entre as telas.

### H10. Mover serviços no Kanban

**Como** operador do escritório, **quero** arrastar os serviços entre as etapas, **para** corrigir a situação quando preciso.

- Quatro colunas: Aguardando motorista, Pendente (dia anterior), Em rota e Realizada.
- Serviço de hoje não pode ir para "Pendente (dia anterior)", e serviço de dia anterior não volta para "Aguardando".
- Soltar na lixeira pede confirmação e exclui o serviço.
- O botão "Histórico de realizados" lista o que foi concluído hoje, em 7 ou em 30 dias.

### H11. Acompanhar os veículos no mapa

**Como** operador do escritório, **quero** ver onde está cada veículo e a rota dele, **para** responder aos clientes sem ligar para o motorista.

- O mapa mostra a posição ao vivo e a rota que o motorista está seguindo.
- O operador pode recalcular a rota de um motorista ou arrastar a ordem das paradas; o celular do motorista passa a seguir essa rota.

### H12. Ser avisado de atrasos e gargalos

**Como** operador do escritório, **quero** ser avisado quando uma região acumula atrasos, **para** agir antes de virar problema.

- Serviço aberto de dia anterior aparece como atrasado.
- O Dashboard aponta um possível gargalo quando uma região concentra 40% ou mais dos atrasos (mínimo 2) ou dos serviços abertos (mínimo 4).

### H13. Consultar os relatórios

**Como** gestor, **quero** ver os indicadores do período, **para** avaliar a operação.

- Períodos de 7, 30 ou 90 dias.
- Taxa de atraso, tempo total médio e tempo médio por etapa (aceite e em rota).
- Produtividade por motorista e resumo por dia.

## Fluxo 4: cadastro e regiões

### H14. Cadastrar empresa

**Como** operador do escritório, **quero** cadastrar uma empresa só com o endereço, **para** ela já aparecer no mapa e nas rotas.

- O CEP preenche rua, bairro, cidade e estado.
- Ao salvar, o sistema acha as coordenadas do endereço; só empresas localizadas entram nas rotas.

### H15. Agrupar as empresas por região

**Como** operador do escritório, **quero** que o sistema agrupe as empresas por região, **para** organizar as coletas por área.

- O sistema testa de 2 a 8 regiões e sugere a melhor quantidade.
- O mapa mostra cada região com uma cor e um nome, que é a cidade com mais empresas no grupo.
- Ao salvar, cada empresa passa a mostrar a sua região no Kanban e na tela de lançar coleta.

## Onde está no código

| Fluxo | Telas e regras |
| --- | --- |
| 1 | `features/escritorio/coletas`, `features/motorista`, `supabase/functions/otimizar-rota` |
| 2 | `features/auth`, `features/motorista`, `lib/ors.ts`, `lib/mapa.ts` |
| 3 | `features/escritorio/dashboard`, `kanban`, `mapa` e `relatorios` |
| 4 | `features/escritorio/empresas` e `regioes`, `lib/kmeans.ts`, `lib/enderecos.ts` |
