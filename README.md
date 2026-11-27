# WMK Street Food Tycoon 2D

![Logo](assets/logo.svg)

Simulador gastronômico e empresarial em HTML, CSS e JavaScript, com gráficos Canvas 2D procedurais e sem dependências externas.

## Versão 0.11.0
- Cidade, clientes, filas, estoque, caixa e reputação.
- Chapa com posições independentes, temperatura e ação de virar.
- Fritadeira, panela, bebidas, preparo de receitas e ajudante.
- Painéis móveis, redimensionáveis e recolhíveis.
- Laboratório de cozinha para treinamento.

## Como executar
Baixe o repositório e abra [index.html](index.html) no navegador. Também pode servir a pasta pelo XAMPP. O [laboratório de cozinha](labs/kitchen.html) funciona separadamente.

## Controles
WASD ou setas para movimentação; mouse para operar a cozinha; espaço para entregar pedidos. Use o menu superior para abrir os painéis. A velocidade dos clientes é configurável.

## Documentação
- [Roadmap](docs/roadmap.md)
- [Licença MIT](LICENSE)

## Créditos
Walney Moreira Klein — walneyk@hotmail.com

Os tempos, temperaturas e preços são parâmetros fictícios de jogo, não recomendações culinárias ou financeiras. Projeto em desenvolvimento; persistência e partidas longas ainda requerem validação.

## Laboratórios experimentais
- [Kitchen Studio](labs/kitchen-studio.html): instalação, movimentação e rotação de equipamentos, colisões, orçamento e importação/exportação JSON. Ainda independente da economia do jogo.

## Mercado v0.6.0
No painel Estoque, selecione fornecedor, ingrediente e quantidade. Compras são registradas no caixa e no histórico; a reposição completa usa o preço do Atacado WMK. A Distribuidora Prime exige dez unidades por compra. Valores fictícios. Testes unitários da compra e sintaxe executados; teste visual e persistência pendentes.

## Carreira v0.7.0
Abra o painel Negócio. Contrate ajudantes, cozinheiros, atendentes e estoquistas; gerencie salários diários, automação, ampliações e mesas. Evolua de carrinho para trailer, food truck, lanchonete e restaurante. Cada mesa tem dois lugares. A produção ainda utiliza uma bancada compartilhada. A evolução substitui o estabelecimento anterior; múltiplas filiais e edição livre de mesas são futuras. Testes de lógica e sintaxe executados, validação visual pendente.

## Central de pedidos e delivery v0.8.0
Abra Pedidos no menu de painéis. A cozinha usa uma fila FIFO compartilhada por balcão, mesa e delivery. A partir do trailer, contrate um motoboy com moto por W$ 180, salário diário W$ 22, taxa de entrega W$ 5 e custo W$ 2. A moto segue pontos de rota fixos e retorna à base. A venda entra no caixa na conclusão. O histórico mantém até 100 registros; entregas pendentes são salvas e reiniciam o trajeto ao carregar. Para salvar, feche o atendimento e esvazie a cozinha. Limitações: uma bancada e um motoboy, sem navegação A*, sem garçons ou despacho manual; testes de lógica e sintaxe executados, validação visual pendente.

## v0.9.0 — Frota e produção
Até cinco motos conforme tier e expansão; três modelos, despacho paralelo FIFO, custo de viagem e receita delivery, controle de folha atrasada. [Food Production Lab](labs/food-production.html): quatro estações independentes, compra de matéria-prima, produção em lotes, coleta e exportação JSON. Laboratório ainda não integrado ao estoque do jogo. Teste unitário de três entregas com duas motos e sintaxe executado; testes visuais pendentes.

## v0.10.0 — Gestão do expediente e computador
Abra Financeiro para planejar compras, abrir o expediente, encerrar recebimento, concluir pedidos e fechar caixa. CMV + perdas = estoque inicial + compras − estoque final (custo médio ponderado). O resultado operacional exclui investimentos; a conciliação separa fluxo de caixa, folha paga e atrasada. Motoboys: W$ 22/dia + W$ 3 por entrega, além do custo de viagem. Computador: abas Pedidos, Fornecedores (compras pré-pagas com prazo simulado), Motoboys (despacho manual ou automático FIFO) e Financeiro. Celular simulado permite enviar pedidos ao computador; TV mostra a última senha chamada. Não usa dispositivos externos ou rede real. Para fechar o caixa, conclua entregas, retorno dos motoboys e pedidos de fornecedores; ingredientes já preparados e não usados são considerados perdas ao fechar. Salve na preparação ou após o fechamento, sem compras ou entregas pendentes. Testes isolados de lógica, sintaxe e conciliação executados; teste visual e persistência pendentes. Sem impostos, depreciação, aluguel ou contabilidade fiscal real.

## Manuais e v0.11.0
- [Pesquisa de jogos](manuais/pesquisa.html)
- [Roadmap](manuais/roadmap.html)
- [Caderno de estudos](manuais/estudos.html)

Ciclo visual de luz, abertura às 08h/11h/16h/18h, ritmo configurável, fechamento às 23h, vendas do expediente por canal e cupons, veículos fornecedores com percurso visual e desembarque. Testes isolados do fator de iluminação e posições de chegada, além da sintaxe; validação visual e partida longa pendentes. Rotas fixas e iluminação 2D simplificada. Os links HTML são código no GitHub; abra localmente após baixar o repositório.
