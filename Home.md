# Sistema Inteligente de Kanban para Gerenciamento Logístico

Documentação técnica do sistema feito para a **Transmas Encomendas e Transportes LTDA** como Portfólio de Projeto do curso de Engenharia de Software da Católica SC.

- **Site no ar:** https://n3-pac.vercel.app
- **Código:** https://github.com/Matheus-Lorenzetti/N3_PAC
- **Autor:** Matheus Lorenzetti

## O que o sistema faz

A Transmas controlava coletas, entregas e veículos em planilhas. O sistema troca isso por duas áreas ligadas em tempo real:

- **Motorista (celular):** recebe a rota do dia já otimizada, é avisado com som quando o escritório lança uma coleta, navega pelo Waze e conclui cada parada.
- **Escritório (computador):** lança coletas, acompanha tudo no Dashboard e no Kanban, vê os veículos ao vivo no mapa e consulta os relatórios.

## Páginas

| Página | Conteúdo |
| --- | --- |
| [[Requisitos]] | Requisitos funcionais e não funcionais, com a situação de cada um, e os atores |
| [[Histórias de usuário]] | Os fluxos de negócio do sistema, com os critérios de aceite |
| [[Arquitetura]] | Diagramas C4 (contexto, contêineres e componentes) e o caminho de uma coleta |
| [[Banco de dados]] | Diagrama entidade-relacionamento, dicionário de dados, regras automáticas e controle de acesso |
| [[Decisões técnicas]] | As escolhas de tecnologia e de projeto, com o motivo de cada uma |
| [[Inteligência operacional]] | Agrupamento por região (k-means), detecção de gargalo e sugestão de motorista |
| [[Deploy]] | Ambientes, como publicar e como voltar uma versão |
| [[Testes]] | O que é testado, como rodar e a cobertura |

Para montar o ambiente de desenvolvimento do zero, veja o [docs/setup.md](https://github.com/Matheus-Lorenzetti/N3_PAC/blob/main/docs/setup.md) do repositório.

## Fluxos de negócio

1. **Coleta do pedido à conclusão:** o escritório lança, o motorista é avisado e aceita, a rota é recalculada e a coleta é concluída.
2. **Rota do dia do motorista:** entregas do dia, pendências do dia anterior, ordem otimizada ou escolhida à mão e navegação.
3. **Acompanhamento da operação:** Dashboard, Kanban, mapa ao vivo, atrasos, gargalos e relatórios.
4. **Cadastro e regiões:** cadastro de empresas com localização automática e agrupamento por região.

Os detalhes estão em [[Histórias de usuário]].
