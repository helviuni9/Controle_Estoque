📦 Sistema de Controle e Otimização de Estoque  Loja Vitória Utilidades

Projeto Interdisciplinar Execução Individual

Autor: HELVIS RALEANDRO DA COSTA CASTRO
RA: 423104968
Linguagem: Python
Ambiente de desenvolvimento: Google Colab
Formato de exportação: Excel (.xlsx)

1. 📌 Apresentação do Projeto

O projeto Sistema de Controle e Otimização de Estoque — Loja Vitória Utilidades tem como finalidade desenvolver uma solução computacional para auxiliar no gerenciamento de estoque, na análise de vendas e na tomada de decisões relacionadas à reposição de mercadorias.

A proposta utiliza a linguagem Python para automatizar processos de análise, identificar produtos com maior demanda, detectar possíveis rupturas de estoque e apoiar decisões estratégicas de compras e logística.

O sistema foi desenvolvido para execução no Google Colab, utilizando uma base de dados simulada com 50 produtos, representando parte do catálogo comercial da loja.

2. 🏪 Contextualização e Identificação do Problema

A Loja Vitória Utilidades atua no segmento de varejo de utilidades domésticas, possuindo aproximadamente:

2.500 produtos cadastrados;
12 funcionários;
Controle de estoque realizado por inventário anual;
Reposição de mercadorias baseada principalmente na observação visual das prateleiras.

Esse modelo de gerenciamento apresenta limitações que prejudicam a eficiência operacional e financeira da empresa.

Principais problemas identificados

1. Ruptura de estoque

A ausência de acompanhamento sistemático dificulta a identificação de produtos com baixo estoque, ocasionando falta de mercadorias, perda de vendas e insatisfação dos clientes.

2. Excesso de estoque e capital parado

Produtos com baixa movimentação permanecem armazenados por longos períodos, ocupando espaço físico e comprometendo recursos financeiros que poderiam ser utilizados em mercadorias de maior demanda.

Objetivo geral

Desenvolver um sistema de controle de estoque utilizando Python e técnicas de análise de dados e pesquisa operacional, proporcionando maior eficiência no gerenciamento de mercadorias e apoiando decisões de reposição, compras e logística.

Metas do projeto
Reduzir em 60% as ocorrências de ruptura de estoque.
Reduzir em 20% o capital financeiro parado em estoque.
Alcançar os resultados no prazo de 6 semanas.
Respeitar o orçamento estimado de até R$ 12.000,00.

Observação: as metas representam os resultados esperados com a implantação da solução e deverão ser verificadas por meio de indicadores operacionais.

3. ⚙️ Funcionalidades do Sistema

O sistema foi desenvolvido em Python e contempla diferentes etapas de processamento e análise de dados.

3.1. Geração da Base de Dados Simulada

Inicialmente, o programa cria uma base de dados com 50 produtos, contendo as seguintes informações:

Campo	Descrição
sku	Código de identificação do produto
estoque_atual	Quantidade disponível em estoque
estoque_minimo	Quantidade mínima recomendada
vendas_12m	Total de vendas nos últimos 12 meses
custo_unitario	Custo de aquisição de cada unidade
dias_parado	Quantidade de dias sem movimentação

A base também contém registros duplicados e valores ausentes intencionalmente, permitindo testar os procedimentos de tratamento e validação dos dados.

3.2. Limpeza e Tratamento dos Dados (ETL)

Para garantir maior confiabilidade nas análises, o sistema realiza procedimentos de limpeza utilizando a biblioteca Pandas.

Principais operações:

Identificação e remoção de registros duplicados por meio de drop_duplicates().
Tratamento de valores ausentes com fillna(0) nos campos definidos.
Organização e preparação da base para os cálculos estatísticos.
Padronização dos dados utilizados nas análises.

Essa etapa reduz inconsistências e evita que informações incompletas comprometam os resultados.

3.3. Indicadores de Desempenho (KPIs)

O sistema calcula indicadores importantes para avaliar a situação do estoque.

Valor financeiro armazenado:

Calcula o valor total investido nos produtos disponíveis:

`Valor em estoque = estoque_atual × custo_unitario
