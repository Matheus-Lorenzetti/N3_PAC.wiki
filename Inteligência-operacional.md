
# Inteligência operacional

Esta página descreve a parte de inteligência artificial do sistema: o **agrupamento automático dos clientes por região** com o algoritmo **k-means**, e como as regiões são usadas na **detecção de gargalos** e na **sugestão de motorista** ao lançar uma coleta. Atende aos requisitos de agrupamento por região, detecção de gargalos e priorização (RF08, RF10, RF15 e RF16 em [[Requisitos]]).

## Por que k-means

| Critério | Decisão |
|----------|---------|
| Tipo de problema | Agrupar pontos no mapa sem regiões definidas de antemão. É **aprendizado não supervisionado** |
| Dados disponíveis | Latitude e longitude dos clientes. **Não precisa de histórico**, que um sistema novo ainda não tem |
| Custo | Roda no navegador, em milissegundos, sem servidor nem API paga |
| Explicabilidade | Cada etapa pode ser mostrada e conferida no mapa, o que permite ao escritório entender e confiar no resultado |

Modelos supervisionados, como a previsão de atrasos, precisam de meses de histórico. Eles ficam como trabalho futuro, e esse histórico já está sendo gravado em `servico_eventos`.

## Funcionamento

O algoritmo foi implementado do zero, sem biblioteca, em `src/lib/kmeans.ts`:

```mermaid
graph TD
    A[Coordenadas dos clientes] --> B[Projeção em km<br/>a partir da sede]
    B --> C[Centros iniciais<br/>k-means++]
    C --> D[Cada cliente vai para<br/>o centro mais próximo]
    D --> E[Cada centro vai para a<br/>média dos seus clientes]
    E -->|alguém mudou de grupo| D
    E -->|ninguém mudou| F[Inércia e silhueta]
    F --> G[Repete 10 vezes e<br/>fica com a menor inércia]
```

1. **Projeção:** latitude e longitude viram quilômetros num plano centrado na sede (projeção equiretangular). Assim a distância euclidiana passa a valer em km, o que é adequado para algumas centenas de quilômetros.
2. **Inicialização k-means++:** o primeiro centro é sorteado e os seguintes são escolhidos com probabilidade proporcional à distância² até o centro mais próximo. Isso espalha os centros e evita grupos ruins. O gerador aleatório tem **semente fixa**, então o mesmo número de regiões dá sempre o mesmo resultado.
3. **Algoritmo de Lloyd:** alterna entre atribuir cada cliente ao centro mais próximo e mover cada centro para a média do seu grupo, até nenhum cliente mudar de grupo (no máximo 100 iterações).
4. **Reinícios:** o processo roda 10 vezes, e fica a solução de menor **inércia** (soma das distâncias² de cada cliente ao seu centro).
5. **Área de atendimento:** clientes a mais de **150 km** da sede ficam fora do agrupamento. São poucos e muito distantes, e puxariam um centro para o meio do caminho.

## Escolha do número de regiões (k)

O sistema roda o k-means para **k de 2 a 8** e mostra duas medidas:

- **Método do cotovelo:** gráfico da inércia por k. A "dobra" da curva indica o ponto em que mais regiões param de melhorar muito o agrupamento.
- **Coeficiente de silhueta** (de -1 a 1): mede quanto cada cliente está mais perto do próprio grupo do que do grupo vizinho. Quanto maior, mais bem separados os grupos.

**Regra de sugestão:** maior silhueta entre os valores de k em que **todo grupo tem pelo menos 3 clientes**. Isso evita "regiões" de um cliente só.

## Resultado com os dados reais

Aplicado aos 164 clientes da planilha "Clientes com movimento - 90 dias" (03/11/2026): 159 dentro da área de 150 km e 5 fora (Piracicaba, Bento Gonçalves, Betim, Linhares e São Bernardo do Campo). Os 7 valores de k rodam em cerca de **71 ms** no navegador.

| k | Inércia (km²) | Silhueta | Observação |
|---|---------------|----------|------------|
| 2 | 80.639 | 0,586 | |
| 3 | 47.767 | 0,590 | |
| 4 | 34.883 | 0,613 | |
| **5** | **22.766** | **0,660** | **Sugerido** |
| 6 | 17.969 | 0,664 | Surge um grupo de 1 cliente (Araucária) |
| 7 | 14.627 | 0,671 | Grupos de 1 cliente |
| 8 | 10.280 | 0,653 | Grupos de 1 cliente |

Com **k = 5**: Joinville (77), Jaraguá do Sul (45), Blumenau (18), Itajaí (14) e São Bento do Sul (5).

> **Regiões em uso.**
> O escritório pode escolher outro k na tela **Regiões** e salvar. Em 03/11/2026 foi salvo **k = 8**: Joinville (62), Jaraguá do Sul (45), Blumenau (16), Araquari (15), Itajaí (13), São Bento do Sul (4), Brusque (4) e Araucária (1).

Os nomes das regiões são automáticos: a cidade com mais clientes no grupo. Se dois grupos tiverem o mesmo nome, entra a direção (Norte, Sul, Leste ou Oeste).

## Uso das regiões no sistema

| Onde | O que faz |
|------|-----------|
| **Tela Regiões** | Mapa colorido por região, escolha de k, gráfico do cotovelo e botão para salvar |
| **Kanban e Lançar coleta** | Cada cartão e cada empresa mostram a sua região |
| **Dashboard: por região** | Aguardando, em rota, realizadas, atrasados e **tempo médio de atendimento** (do lançamento à conclusão) por região |
| **Detecção de gargalo** | Alerta quando uma região concentra **40% ou mais dos atrasos** (mínimo 2) ou dos serviços abertos (mínimo 4) |
| **Sugestão de motorista** | Ver 9.6 |

## Sugestão de motorista ao lançar coleta

Ao escolher a empresa, o sistema já seleciona o motorista sugerido e mostra o motivo. O escritório pode trocar. A ordem de prioridade é:

1. **Mesma região:** quem já tem paradas abertas na região da empresa. Junta as coletas e evita viagens à toa. Exemplo: "Já tem 3 parada(s) em Joinville hoje".
2. **Mais perto:** quem está mais perto da empresa agora, pelo GPS dos últimos 30 minutos.
3. **Menos carga:** quem tem menos serviços abertos.

Código: `src/features/escritorio/coletas/sugestao.ts`. As quatro situações (região, GPS recente, GPS antigo descartado e carga) têm testes automatizados em `sugestao.test.ts` (ver [[Testes]]).

## Limitações e trabalhos futuros

- O k-means usa **distância em linha reta**, não a distância pelas estradas. Rios e serras podem separar clientes que parecem próximos.
- As regiões são recalculadas quando o escritório salva de novo. Dá para automatizar, por exemplo uma vez por semana.
- **Tipo de veículo** (carro, caminhão, carreta) na sugestão de motorista.
- **Previsão de atrasos** com modelo supervisionado, quando houver histórico suficiente, usando a região como uma das variáveis.
- **Ordem habitual do motorista:** usar o histórico de conclusões (`concluido_em`) para sugerir a sequência que o motorista costuma fazer. O k-means agrupa e o histórico ordena. Horário de funcionamento das empresas e urgência precisariam de campos novos no banco.
