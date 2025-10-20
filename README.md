### Resumo do Projeto em Power BI – Análise de RH e Serviços

Este projeto tem como objetivo desenvolver um dashboard interativo no Power BI para a análise de informações de Recursos Humanos e Serviços Prestados a Clientes, permitindo a visualização de métricas estratégicas e indicadores de desempenho por meio de gráficos, filtros e medidas criadas com DAX.

1. Estrutura e Fontes de Dados

Foram utilizadas duas bases principais:

BaseFuncionários: contendo dados sobre cargos, salários, status (ativo ou desligado), tipo de contratação (efetivo ou terceirizado), área de atuação, férias, e horas extras.

BaseClientes: reunindo informações sobre contratos, valores anuais e clientes atendidos.

Essas bases foram integradas e tratadas no Power BI, possibilitando análises cruzadas entre recursos humanos e desempenho de serviços.

2. Painéis e Principais Análises
🔹 Análise de Contratações

Apresenta indicadores sobre a força de trabalho:

Quantidade de funcionários efetivos (252) e terceirizados (288);

Total de salário dos funcionários ativos (R$ 5,13 milhões);

Distribuição de contratações por tipo e por nível hierárquico (estagiário, analista, coordenador, gerente e diretor);

Comparativo de salários e pagamentos por tipo de contratação.

Essa página permite observar a estrutura organizacional e o custo de mão de obra de forma segmentada.

🔹 Análise Humana

Foca no comportamento e localização dos colaboradores:

514 funcionários com direito a folga;

Status de férias (53% vencidas e 47% no prazo);

Evolução das contratações ao longo dos anos (1985–2020);

Identificação das áreas com mais horas extras, destacando o setor Administrativo e Operações;

Mapa geográfico mostrando a distribuição dos funcionários ativos por cidade.

🔹 Análise de Clientes

Apresenta métricas de desempenho comercial:

Valor total dos contratos: R$ 80,4 milhões;

Total de contratos ativos: 18 mil;

321 clientes cadastrados;

Ranking dos Top 15 clientes com maior uso de serviços;

Distribuição dos níveis de importância dos clientes e cargos com mais demandas, permitindo insights sobre a carteira e priorização de atendimento.

3. Medidas e Fórmulas DAX Utilizadas

Foram criadas 14 medidas DAX para realizar cálculos dinâmicos e precisos, destacando o domínio das principais funções analíticas do Power BI:

Medida	Descrição	Função DAX Principal
01_Total_Contrato	Soma o valor anual dos contratos de clientes	SUM()
02_soma_salario	Soma total dos salários dos funcionários	SUM()
03_soma_dias_trabalhados	Soma dos dias úteis trabalhados	SUM()
04_Salario_por_dia_trabalhado	Cálculo do valor médio pago por dia trabalhado	Divisão entre medidas
05_Qtde_funcionarios	Contagem de CPFs (funcionários totais)	COUNT()
07_Qtde_funcionarios_ativos	Quantidade de funcionários com status “Ativo”	COUNT() + Filtro
08_Qtde_cargos_ativos	Número de cargos distintos ativos	DISTINCTCOUNT()
10_Salario_total_ativos	Soma dos salários apenas dos funcionários ativos	CALCULATE() + filtro lógico
11_Total_contrato_ALL	Soma dos contratos ignorando filtros	CALCULATE() + ALL()
12_Menor_salario / 13_Maior_salario	Identifica os extremos salariais	MIN() / MAX()
14_Salario_medio	Média salarial geral	AVERAGE()

Essas medidas demonstram o uso de funções DAX fundamentais, como SUM, COUNT, DISTINCTCOUNT, CALCULATE, MIN, MAX e AVERAGE, além de expressões compostas para relacionar medidas e aplicar filtros contextuais.

4. Destaques do Trabalho

Painéis com layout padronizado e intuitivo, facilitando a leitura e comparação de métricas.

Uso eficiente de segmentações de dados para filtrar informações por ano e status.

Inclusão de gráficos de barras, pizza e mapas interativos para uma visão visual completa dos dados.

Aplicação de DAX para gerar indicadores dinâmicos e atualizáveis automaticamente.

5. Conclusão

O projeto demonstra domínio na modelagem de dados, criação de medidas DAX e design de dashboards interativos no Power BI.
As análises permitem monitorar contratações, custos de pessoal, desempenho operacional e relacionamento com clientes, oferecendo uma ferramenta poderosa de suporte à decisão para o setor de RH e gestão de serviços.
