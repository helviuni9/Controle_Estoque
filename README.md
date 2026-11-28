Sistema de Controle de Estoque — Loja Vitória Utilidades

Autor: HELVIS RALEANDRO DA COSTA CASTRO | RA: 423104968

Modalidade: Projeto Interdisciplinar (Execução Individual)

Ambiente: Google Colab / Python

1. Contexto e Problema da Loja

A Loja Vitória Utilidades atua no varejo de utilidades domésticas, com cerca de 2.500 produtos cadastrados e 12 funcionários. Atualmente, o controle de estoque é feito com inventário apenas uma vez por ano e a reposição das prateleiras acontece "no olho", sem acompanhamento sistemático.

Esse modelo gera dois problemas principais no dia a dia:

Falta de mercadoria (ruptura): itens que saem bastante acabam sem aviso prévio, fazendo a loja perder vendas.

Dinheiro parado: produtos com baixa saída ocupam espaço no depósito e prendem capital de giro sem necessidade.

Meta principal do projeto: reduzir a falta de produtos em 60% e o capital parado em estoque em 20% no prazo de 6 semanas, com orçamento total estimado dentro do teto de R$ 12.000,00.

2. O Que o Código Faz Passo a Passo

O código em Python foi montado para rodar de forma simples e direta no Google Colab, simulando um catálogo de 50 produtos da loja e aplicando as etapas de análise e decisão:

Geração da Base Simulada: cria uma tabela com código do produto (sku), estoque_atual, estoque_minimo, vendas_12m, custo_unitario e dias_parado, incluindo linhas duplicadas e valores vazios de propósito para testar a limpeza.

Limpeza de Dados (ETL):

Remove linhas repetidas com drop_duplicates().

Preenche valores vazios de estoque com 0 usando fillna(0), evitando erros nas contas seguintes.

Indicadores (KPIs) e Estatística Básica:

Calcula o valor total parado em estoque (estoque_atual * custo_unitario).

Mostra média, mediana e desvio padrão das vendas nos últimos 12 meses para entender como o giro varia entre os produtos.

Calcula a correlação entre vendas e estoque atual para verificar se a loja está guardando mais itens justamente onde vende mais.

Curva ABC:

Ordena os itens do que mais vende para o que menos vende e calcula o percentual acumulado de vendas.

Classifica em Classe A (até 80% das vendas acumuladas — foco principal), Classe B (de 80% a 95%) e Classe C (restante de 95% a 100%).

Semáforo de Reposição:

VERMELHO: estoque_atual <= estoque_minimo (repor com urgência).

AMARELO: estoque_atual <= estoque_minimo * 1.20 (atenção, chegando perto do limite).

VERDE: acima de 20% do estoque mínimo (situação tranquila).

Gráfico Comparativo: gera um gráfico de barras dos 15 produtos com maior volume de vendas, pintado conforme a cor do semáforo e com uma linha tracejada marcando o estoque_minimo de cada item.

Pesquisa Operacional (Otimização):

Compra de Kits (Maximização de Lucro): define quantos Kits Cozinha e Kits Organização comprar respeitando o espaço do depósito e o orçamento disponível para gerar o maior lucro possível.

Frete entre Fornecedores (Minimização de Custos): define quantas caixas enviar de cada fornecedor para a loja e para o galpão gastando o mínimo com frete.

Exportação: salva a tabela final tratada e classificada no arquivo relatorio_estoque_loja_vitoria.xlsx.

3. Como Rodar no Google Colab

Acesse o Google Colab (colab.research.google.com) e clique em Novo notebook.

Caso precise de alguma biblioteca extra, rode na primeira célula:

!pip install pandas numpy matplotlib scipy openpyxl


(Se for rodar a versão com PuLP, instale pulp também; caso use scipy.optimize.milp, o scipy já vem disponível).

Cole o código do projeto em uma célula de código e clique no botão Play (▶).

Confira os resultados impressos na tela, o gráfico gerado e o arquivo relatorio_estoque_loja_vitoria.xlsx na aba de arquivos à esquerda do Colab.

4. Resumo das 4 Disciplinas no Projeto

Gestão de Projetos: definição do problema, objetivo SMART, divisão das entregas (EAP), lista de funcionalidades (User Stories), cronograma, orçamento com margem de segurança e plano de riscos.

Análise de Dados (Python): limpeza da tabela, cálculo dos indicadores, estatística básica, Curva ABC, semáforo de estoque, gráfico e exportação para Excel.

Segurança da Informação: identificação dos principais riscos do sistema (como falhas de login e permissões), regras de acesso/senhas e cuidados com dados de clientes e funcionários conforme a LGPD.

Pesquisa Operacional: modelagem matemática simples para apoiar decisões de compra (maior lucro) e logística/frete (menor custo), incluindo testes de cenários (What-If) caso ocorram imprevistos.
