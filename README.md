
# Análise do Mercado de Aluguel de Apartamentos

## Descrição do Projeto

Este projeto apresenta uma análise exploratória de dados do mercado de aluguel residencial, com foco em apartamentos. Utilizando uma base com 32.960 registros e 9 variáveis, foram investigados padrões de preços, características dos imóveis, distribuição geográfica e fatores que influenciam os valores dos aluguéis.

O objetivo da análise é gerar insights que auxiliem na compreensão do mercado e apoiem a tomada de decisão de uma imobiliária.

## Objetivo

Uma imobiliária deseja compreender o comportamento do mercado de aluguel residencial e identificar os fatores que mais influenciam os preços dos imóveis.

Para isso, a análise busca:

- Identificar os tipos de imóveis com maior representatividade na base de dados;
- Analisar a distribuição dos preços de aluguel;
- Investigar a influência da localização nos valores dos imóveis;
- Avaliar a relação entre características físicas e preço dos apartamentos;
- Segmentar o mercado em diferentes perfis de imóveis com base no preço por metro quadrado.

## Dataset

A análise foi realizada utilizando uma base de dados de aluguel residencial composta por **32.960 registros** e **9 variáveis** relacionadas às características dos imóveis.

### Principais Variáveis

| Coluna | Descrição |
|---------|------------|
| Bairro | Localização do imóvel |
| Area | Área total (m²) |
| Quartos | Número de quartos |
| Vagas | Número de vagas |
| Suites | Número de suítes |
| Valor | Valor do aluguel |


### Qualidade dos Dados

A base apresentou boa qualidade geral, sem valores nulos nas variáveis essenciais para a análise.

As colunas **Condominio** e **IPTU** apresentaram valores ausentes. Esses registros foram mantidos, pois não impactavam diretamente os objetivos do projeto e não havia informações suficientes para determinar se os valores nulos representavam ausência de cobrança, erro de preenchimento ou dados não informados.


## Tecnologias Utilizadas

- Python
- Pandas
- Matplotlib
- Jupyter Notebook

## Principais Etapas da Análise

- Avaliação da qualidade e consistência dos dados;
- Análise exploratória dos tipos de imóveis presentes na base;
- Estudo da distribuição dos preços de aluguel;
- Definição do recorte de apartamentos para aprofundamento da análise;
- Análise geográfica dos bairros e preços por metro quadrado;
- Avaliação da relação entre características físicas e valor do aluguel;
- Segmentação dos apartamentos em diferentes perfis de mercado utilizando quartis do preço por m²;
- Identificação dos principais insights e conclusões do estudo.

## Principais Insights

- **Apartamentos são o tipo de imóvel mais representativo da base**, com 19.532 registros, representando 59,26% dos imóveis analisados. Por esse motivo, foram selecionados para uma análise mais aprofundada.

- **A mediana foi mais adequada que a média para analisar os valores de aluguel**, pois a presença de imóveis com valores muito elevados distorce a média e pode levar a interpretações menos precisas.

- **A localização apresentou forte influência nos preços dos aluguéis**, com diferenças relevantes entre bairros em relação ao aluguel mediano e ao preço médio por metro quadrado.

- **As características físicas dos imóveis apresentaram baixa correlação com o valor do aluguel**, indicando que variáveis como área, quartos, suítes e vagas não explicam sozinhas a variação dos preços.

- **A segmentação por quartis do preço por metro quadrado permitiu classificar os apartamentos** em quatro perfis: Popular, Intermediário, Alto Padrão e Luxo.

- **Os segmentos de Alto Padrão e Luxo se concentram em bairros específicos**, reforçando a importância da localização na valorização dos apartamentos.

## Conclusão

A análise permitiu compreender o comportamento do mercado de aluguel residencial, com foco em apartamentos, segmento que representa a maior parte dos imóveis da base analisada.

Os resultados mostraram que a localização exerce forte influência sobre os preços dos aluguéis, apresentando impacto mais significativo do que características físicas como área, quantidade de quartos, suítes e vagas. Além disso, a segmentação dos apartamentos por preço médio por metro quadrado permitiu identificar diferentes perfis de mercado, desde imóveis populares até imóveis de luxo concentrados em bairros específicos.

De modo geral, os resultados sugerem que decisões relacionadas à precificação, posicionamento e prospecção de imóveis devem considerar a localização como um dos principais fatores de valorização no mercado de aluguel residencial.

## Como Executar

### Instalação

```bash
pip install pandas matplotlib jupyter
```

### Executar o Projeto

```bash
jupyter notebook database.ipynb
```
