# O que é o matfin?
O matfin é um conjunto de funcionalidades orientadas ao processamento de Fluxos de Caixa para análise e seleção de projetos financeiros. Conta com uma classe **Projeto** voltada à análise individual; e uma classe **CompararProjetos** que possui métodos de comparação entre projetos (dois ou mais) a fim de Selecionar o melhor entre eles.

# Análise Individual
A classe **Projeto** é voltada à _Análise Individual_ de viabilidade financeira de acordo com o _Fluxo de Caixa_ de um projeto proposto frente à diversas métricas de análise para diferentes métodos.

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

## Declaração
A classe Projeto deve ser inicializada usando a sintaxe:
p = Projeto(fluxo,lcm,tr,tf,tmr,tma)
Onde o atributo tma é opcional. Em geral, a Taxa Mínima de Atratividade é global e não precisa ser declarada como atributo próprio de um projeto.

## Métodos Operadores Financeiros
### Liquidar Fluxo: liquidar(valores)
### Capitalizar Fluxo: capitalizar(valor, taxa, periodos)
### Descapitalizar Fluxo: descapitalizar(valor, taxa, periodos)
### Acumular Fluxos: acumular(valores)
### Valor Presente de Fluxo: presente(valores, taxa)

## Métodos de Cálculo e Análise das Métricas
### Valor Presente Líquido (VPL): calcular_vpl(taxa), analisar_vpl(taxa)
### Taxa Interna de Retorno (TIR): calcular_tir(), analisar_tir(tma)
### Taxa Interna de Retorno Modificada (TIRm): calcular_tir(), analisar_tir(tma)
### Taxa de Retorno Contábil (TRC): calcular_trc(), analisar_trc(tma)
### Tempo de Retorno simples (Payback simples): calcular_payback_simples(), analisar_payback_simples()
### Tempo de Retorno descontado (Payback descontado): calcular_payback_descontado(), analisar_payback_descontado()
### Análise completa: analisar_tudo(tma)