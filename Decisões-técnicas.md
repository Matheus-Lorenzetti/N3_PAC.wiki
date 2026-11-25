# Decisões técnicas

As principais escolhas do projeto, com o motivo e o que cada uma custa. A restrição que mais pesou foi a de que **nada pode ter custo de operação**.

## Tecnologias

| Camada | Escolha |
| --- | --- |
| Frontend | React 19, TypeScript, Vite, Tailwind CSS 4, shadcn/ui, react-hook-form + zod, React Router |
| Backend | Supabase: Auth, Realtime, Row Level Security e Edge Functions |
| Banco de dados | PostgreSQL |
| Mapas | MapLibre GL JS + OpenFreeMap |
| Rotas | OpenRouteService: otimização (VROOM) e traçado (Directions) |
| Endereços | ViaCEP e Nominatim (OpenStreetMap) |
| Testes | Vitest e Testing Library |
| Hospedagem | Vercel (site) e Supabase (banco e função) |

## D1. Aplicação web em React, em vez de aplicativo nativo

**Decisão:** o motorista usa o sistema pelo navegador do celular.

**Motivo:** os celulares da empresa são Android e ficam no carregador do veículo. Uma aplicação web não precisa de loja nem de instalação, e a mesma base de código serve o escritório e o motorista.

**Custo:** o navegador não envia a posição com a tela apagada. Por isso o app mantém a tela ligada enquanto está aberto.

## D2. Supabase, em vez de um servidor próprio

**Decisão:** não há servidor Node.js ou Python. As regras ficam no banco e em uma Edge Function.

**Motivo:** o sistema precisa de login por perfil, de atualização em tempo real e de controle de acesso. O Supabase entrega os três sobre o PostgreSQL, e as regras de acesso ficam no próprio banco, valendo para qualquer forma de acesso.

**Custo:** parte da lógica fica em SQL (gatilhos, funções e políticas), que é mais difícil de testar do que código de aplicação.

## D3. OpenRouteService, em vez do Google Maps

**Decisão:** as rotas são calculadas pelo OpenRouteService.

**Motivo:** é gratuito dentro de cotas diárias que atendem à escala da empresa e inclui o otimizador VROOM, que resolve o problema de roteamento com várias paradas. Para rotas, um otimizador é mais adequado do que aprendizado de máquina. O Google Maps é pago depois da cota gratuita.

**Custo:** a conta gratuita permite cerca de 50 otimizações e 200 traçados por dia.

## D4. A chave do OpenRouteService fica só no servidor

**Decisão:** o navegador nunca fala direto com o OpenRouteService. O pedido passa pela Edge Function `otimizar-rota`, que confere o login e usa a chave guardada como segredo.

**Motivo:** uma chave no código do navegador pode ser copiada por qualquer pessoa.

**Complemento:** a função aceita uma segunda chave, de reserva. Se a cota do dia da primeira acabar, ela tenta a segunda.

## D5. Otimizar só quando precisa

**Decisão:** a otimização (VROOM) roda quando o conjunto de paradas muda. Quando o motorista escolhe a ordem à mão ou sai do caminho, o sistema só refaz o traçado (Directions).

**Motivo:** as duas cotas são separadas, e a de otimização é a menor. Assim a ordem manual e o desvio de rota não gastam otimizações.

## D6. Navegação com voz fica com o Waze

**Decisão:** o app mostra a rota e a ordem das paradas, e o botão Navegar abre o Waze.

**Motivo:** navegação curva a curva, com voz, trânsito e radares, é um produto pronto e gratuito. Refazer isso não agregaria ao projeto.

## D7. MapLibre com OpenFreeMap

**Decisão:** os mapas usam a biblioteca MapLibre com os mapas do OpenFreeMap.

**Motivo:** os dois são de código aberto, sem chave e sem custo.

## D8. Regras de negócio no banco

**Decisão:** o que cada perfil pode ver e mudar é definido por políticas de acesso (RLS) e gatilhos no PostgreSQL.

**Motivo:** a regra vale mesmo que alguém chame a API sem passar pela tela. Um motorista só vê os próprios serviços, só altera o status deles e só avança o status; a única volta permitida é tirar a parada da rota.

Os detalhes estão em [[Banco de dados]].

## D9. Atraso sem janela de horário

**Decisão:** um serviço está atrasado quando ficou aberto de um dia anterior.

**Motivo:** a empresa não trabalha com horário marcado por parada. A regra é simples de explicar e de conferir.

## D10. A sede é uma empresa

**Decisão:** a sede da Transmas é uma linha da tabela de empresas, marcada como sede.

**Motivo:** toda rota começa e termina na sede, e assim o ponto de partida usa a mesma estrutura de endereço e coordenadas das paradas. O banco garante que só exista uma sede.

## D11. Motorista entra com a placa e o nome

**Decisão:** o motorista digita a placa do veículo e o nome completo. O login interno é derivado do nome, e a placa define qual veículo ele assume.

**Motivo:** placa e nome o motorista sempre sabe de cabeça. Não é preciso criar nem lembrar e-mail e senha.

**Custo:** é uma proteção mais fraca do que uma senha pessoal. O risco é limitado pelas regras do banco: mesmo logado, um motorista só enxerga e altera os próprios serviços.

## D12. k-means próprio, no navegador

**Decisão:** o agrupamento por região foi implementado do zero em TypeScript e roda no navegador do escritório.

**Motivo:** o problema usa só latitude e longitude, não precisa de histórico e roda em milissegundos. Não exige servidor nem biblioteca de aprendizado de máquina, e cada passo pode ser mostrado no mapa. O gerador aleatório tem semente fixa, então o mesmo número de regiões dá sempre o mesmo resultado.

Os detalhes estão em [[Inteligência operacional]].

## D13. Coordenadas gravadas uma vez

**Decisão:** o endereço da empresa vira latitude e longitude uma única vez, ao salvar o cadastro.

**Motivo:** o serviço gratuito de endereços aceita uma consulta por segundo. Consultar a cada rota seria lento e passaria do limite.

## D14. O app se atualiza sozinho

**Decisão:** o app confere a cada 2 minutos se saiu versão nova e recarrega sozinho quando a tela está parada. No celular do motorista, a rota continua de onde estava.

**Motivo:** o celular fica com o app aberto o dia inteiro, e o motorista não vai recarregar a página.

## D15. Testes sem banco nem internet

**Decisão:** nos testes, o Supabase e os serviços externos são trocados por versões de mentira. A lógica da Edge Function fica em um arquivo separado do ponto de entrada.

**Motivo:** os testes rodam em segundos, em qualquer computador, e não gastam as cotas dos serviços.

Os detalhes estão em [[Testes]].
