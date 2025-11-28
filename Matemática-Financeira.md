Sejam bem-vindos! Este repositório foi criado com o intuito de abrigar diferentes funcionalidades desenvolvidas pelo autor durante seus estudos em Matemática Financeira.

# O que é o matfin?
O matfin é um conjunto de funcionalidades orientadas ao processamento de Fluxos de Caixa para análise e seleção de projetos financeiros. Conta com uma classe **Projeto** voltada à análise individual; e uma classe **CompararProjetos** que possui métodos de comparação entre projetos (dois ou mais) a fim de Selecionar o melhor entre eles.

# Análise Individual: a classe Projeto
A classe **Projeto** é voltada à Análise Individual de viabilidade financeira de acordo com o Fluxo de Caixa de um projeto proposto frente à diversas métricas de análise para diferentes métodos.

## Declaração
A classe Projeto deve ser inicializada usando a sintaxe:
p = Projeto(fluxo,lcm,tr,tf,tmr,tma)
Onde o atributo tma é opcional.

## Atributos

### Fluxo de Caixa Bruto: fluxo_bruto
Corresponde aos lançamentos de fluxo de caixa organizados por período, de modo a evidenciar múltiplos lançamentos no mesmo período. Esta visualização permite analisar a composição do fluxo de caixa em receitas e despesas.

### Fluxo de Caixa Líquido: fluxo_liquido
Corresponde aos lançamentos de fluxo de caixa liquidados em cada período, isto é, evidenciando o saldo em cada período.

### Taxa de Reinvestimento: tr
Representa a capacidade de reinvestir receitas para continuar rendendo juros.

### Taxa de Financiamento: tf
Representa a capacidade de geração de capital para financiar gastos.

### Taxa Mínima de Atratividade: tma
Representa a taxa mínima desejada de retorno financeiro para um projeto ser considerado viável, considerando eventuais riscos associados à implantação do projeto e costuma ser estimada.

### Lucro Contábil Médio: lcm
Representa o lucro médio por período referentes à diferença entre receitas e despesas, isto é, LCm = (Receitas - Despesas) / NúmeroPeríodos

### Tempo Máximo de Recuperação: tmr
Representa o tempo máximo que uma empresa pretende esperar até que recupere o valor investido para implantação de um projeto.

### Vida-útil: n
É a quantidade de períodos que o projeto deve durar.

## Métodos Operadores Financeiros

### Liquidar Fluxo: liquidar(valores)

### Capitalizar Fluxo: capitalizar(valor, taxa, periodos)

### Descapitalizar Fluxo: descapitalizar(valor, taxa, periodos)

### Acumular Fluxos: acumular(valores)

### Valor Presente de Fluxo: presente(valores, taxa)

## Métodos de Cálculo e Análise das Métricas

### Valor Presente Líquido (VPL)
Métodos: _calcular_vpl(taxa)_, _analisar_vpl(taxa)_
O VPL é o valor presente líquido, isto é, o somatório de valores agregados pelo projeto ao longo de sua vida útil trazidos para o tempo presente (agora). O VPL serve como métrica para determinar se o projeto trará lucro ou prejuízo à empresa. Como métrica, o projeto é aprovado caso VPL > 0.

### Taxa Interna de Retorno (TIR)
Métodos: calcular_tir(), analisar_tir(tma)
A TIR é a maior taxa de juros que torna o projeto financeiramente viável, isto é, que, se aplicada ao fluxo de caixa projetado, torna o valor agregado (VPL) do projeto nulo. É uma métrica utilizada para verificar como o projeto se comportará em termos de taxa de juros, permitindo avaliar se não seria mais vantajoso utilizar o valor do investimento inicial (e eventuais despesas intermediárias) em outros projetos ou aplicações com taxas de juros maiores. Como métrica, o projeto é aprovado caso TIR > TMA onde TMA é a Taxa Mínima de Atratividade (vide atributos).

### Taxa Interna de Retorno Modificada (TIRm)
Métodos: calcular_tir(), analisar_tir(tma)
A TIRM é uma modificação da TIR criada para sanar dois problemas do método original: facilitar o cálculo em si; e tornar o valor calculado mais realista. Como consequência da modificação, requer conhecimento de duas taxas para o projeto: a Taxa de Reinvestimento (TR) e a Taxa de Financiamento (TF), esta última relacionada ao custo de capital (CC). Como métrica, o projeto é aprovado caso TIRM > TMA onde TMA é a Taxa Mínima de Atratividade (vide atributos).

### Taxa de Retorno Contábil (TRC)
Métodos: calcular_trc(), analisar_trc(tma)
O TRC é uma taxa que relaciona o lucro contábil de um projeto, isto é, a diferença entre receitas e despesas, com o custo do investimento inicial de implantação do projeto. Como métrica, o projeto é aprovado caso TRC > TMA onde TMA é a Taxa Mínima de Atratividade (vide atributos).

### Tempo de Retorno Simples (Payback Simples)
Métodos: calcular_payback_simples(), analisar_payback_simples()
O Payback Simples é o tempo que um projeto leva para se pagar, isto é, aquele em que o fluxo de caixa acumulado se torna positivo. Como métrica, o projeto é aprovado caso Payback Simples > TMR onde TMR é o Tempo Máximo de Recuperação (vide atributos).

### Tempo de Retorno Descontado (Payback Descontado)
Métodos: calcular_payback_descontado(), analisar_payback_descontado()
O Payback Descontado é o tempo que um projeto leva para se pagar, isto é, aquele em que o fluxo de caixa acumulado trazido a valor presente se torna positivo. Diferente do que é feito no método de Payback Simples, trazer o fluxo a valor presente simula o efeito que valorização de um capital que se possui no presente e que será gasto ao longo do projeto. Assim, o Payback Descontado leva em consideração o valor do dinheiro no tempo. Em geral, isso faz com que o Payback Descontado seja mais realista e, portanto, maior que o Payback Simples. Como métrica, o projeto é aprovado caso Payback Descontado > TMR onde TMR é o Tempo Máximo de Recuperação (vide atributos).

### Análise Completa
Métodos: analisar_tudo(tma)
A Análise Completa realiza a análise financeira por todos os métodos anteriores: VPL, TIR, TIRM, TRC, Payback Simples e Payback Descontado. Esta funcionalidade existe para que o processo de Análise Financeira seja mais rápido, permitindo obter os resultados de forma rápida e condensada.
