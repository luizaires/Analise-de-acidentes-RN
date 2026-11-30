# Análise de Acidentes de Trânsito

## Introdução

O Brasil enfrenta um cenário preocupante em relação à segurança viária, marcado por elevados índices de acidentes e mortes no trânsito. Em 2025, foram registrados mais de 72 mil sinistros nas rodovias federais, uma média de aproximadamente oito ocorrências por hora, que resultaram em mais de 6 mil mortes. Esse problema também possui dimensão global: segundo a Organização Mundial da Saúde (OMS), os acidentes de trânsito representam a principal causa de morte entre jovens de 5 a 29 anos.

Diante desse cenário, a análise de dados de acidentes de trânsito constitui uma ferramenta importante para compreender os padrões de ocorrência, identificar regiões críticas e fornecer subsídios para o planejamento de ações voltadas à segurança viária. Entretanto, a quantidade de ocorrências, isoladamente, não representa necessariamente o nível de risco de uma determinada região, uma vez que locais com maior concentração de acidentes não coincidem obrigatoriamente com aqueles em que há maior probabilidade de desfechos graves ou fatais. Assim, torna-se relevante considerar não apenas a distribuição espacial dos sinistros, mas também suas características e consequências.

Nesse contexto, técnicas de análise espacial e *Machine Learning* apresentam potencial para investigar padrões e relações complexas nos dados. Algoritmos de clusterização, como o DBSCAN (*Density-Based Spatial Clustering of Applications with Noise*), permitem identificar concentrações espaciais de acidentes, inclusive em agrupamentos de formatos irregulares, distinguindo ocorrências isoladas de regiões com maior densidade de registros. Complementarmente, modelos de classificação podem ser empregados na investigação dos fatores associados à severidade dos acidentes e na identificação de padrões relacionados à ocorrência de vítimas fatais e não fatais.

A avaliação desses modelos também exige atenção a diferentes métricas de desempenho, especialmente *Precision* e *Recall*, que representam aspectos complementares da classificação. Enquanto a precisão está relacionada à confiabilidade das previsões positivas, a revocação permite avaliar a capacidade do modelo de identificar corretamente os casos pertencentes a determinada classe. Em aplicações de segurança viária, esse equilíbrio é particularmente importante, considerando os impactos de não identificar ocorrências associadas a maior gravidade.

Dessa forma, a integração de análise espacial, técnicas de clusterização e modelos de classificação possibilita uma abordagem mais abrangente dos acidentes de trânsito, contribuindo para a identificação de áreas prioritárias e para a produção de informações que possam apoiar a tomada de decisões e o desenvolvimento de medidas preventivas.

## Objetivos

### Objetivo geral

Analisar os acidentes de trânsito por meio de técnicas de análise espacial e aprendizado de máquina, buscando identificar padrões de distribuição geográfica, regiões com maior concentração de ocorrências e fatores associados à severidade dos sinistros.

### Objetivos específicos

- Realizar o tratamento, a organização e a análise exploratória dos dados de acidentes de trânsito, identificando inconsistências, características e padrões relevantes.
- Investigar a distribuição espacial e temporal dos acidentes, identificando regiões e períodos com maior concentração de ocorrências.
- Aplicar algoritmos DBSCAN para identificar concentrações espaciais de acidentes e possíveis trechos críticos.
- Investigar os fatores associados à severidade dos acidentes, considerando suas características e os desfechos registrados.
- Avaliar o desempenho dos modelos de classificação por meio de métricas como precisão (*Precision*), revocação (*Recall*) e F1-score.

## Metodologia

O desenvolvimento do projeto está organizado em etapas que envolvem a obtenção e preparação dos dados, análise exploratória, identificação de padrões espaciais e aplicação de algoritmos de aprendizado de máquina para classificação da severidade dos acidentes.

### 1. Obtenção e delimitação dos dados

A base de dados utilizada é proveniente dos dados abertos da Polícia Rodoviária Federal (PRF), compreendendo registros de acidentes de trânsito entre os anos de 2017 e 2026. Para este estudo, são considerados exclusivamente os registros referentes ao estado do Rio Grande do Norte (RN), estabelecendo a delimitação geográfica da investigação.

### 2. Pré-processamento dos dados

Antes da aplicação dos algoritmos, os dados passam por uma etapa de preparação, com o objetivo de garantir sua qualidade e consistência. São realizadas operações de identificação e tratamento de valores ausentes, remoção de registros duplicados e verificação de inconsistências. Também são avaliadas as distribuições das variáveis e a integridade das informações utilizadas nas análises.

### 3. Análise exploratória e espacial

Nesta etapa, são investigadas as características dos acidentes, considerando aspectos temporais, geográficos e relacionados à sua gravidade. A análise espacial busca identificar concentrações de ocorrências e possíveis trechos críticos. Para isso, é explorada a aplicação do algoritmo DBSCAN (*Density-Based Spatial Clustering of Applications with Noise*), que permite agrupar registros espacialmente próximos e identificar ocorrências isoladas, contribuindo para a identificação de regiões com maior concentração de acidentes.

### 4. Classificação da severidade dos acidentes

Para a modelagem preditiva, os registros são organizados em duas classes de saída, representando, respectivamente, acidentes com vítimas fatais e acidentes sem vítimas fatais.

A distribuição dessas classes é analisada para identificar possíveis desequilíbrios. Caso necessário, são consideradas técnicas de reamostragem, como SMOTE (*Synthetic Minority Over-sampling Technique*) e *undersampling*, visando reduzir os efeitos do desbalanceamento e melhorar a capacidade de aprendizagem dos modelos.

### 5. Treinamento dos modelos de Machine Learning

São utilizados algoritmos de aprendizado supervisionado para investigar a capacidade de classificação da severidade dos acidentes. Os modelos considerados são:

- **Decision Tree:** modelo baseado em regras de decisão organizadas em estrutura de árvore.
- **Random Forest:** método de conjunto (*ensemble*) que combina múltiplas árvores de decisão.
- **XGBoost (Extreme Gradient Boosting):** algoritmo de aprendizado baseado em árvores de decisão, que utiliza uma estratégia de *boosting* para aprimorar progressivamente o desempenho preditivo.

Os dados são divididos em conjuntos de treinamento e teste, na proporção de 70% e 30%, respectivamente. O primeiro é utilizado para o ajuste dos modelos, enquanto o segundo é reservado para avaliar seu desempenho em registros não utilizados durante o treinamento.

### 6. Avaliação dos modelos

O desempenho dos classificadores é avaliado por meio de métricas de classificação, considerando especialmente:

- **Accuracy (Acurácia):** proporção de previsões corretas em relação ao total de registros.
- **Precision (Precisão):** proporção de previsões positivas que foram classificadas corretamente.
- **Recall (Revocação):** capacidade do modelo de identificar corretamente os registros pertencentes à classe analisada.
- **F1-score:** média harmônica entre precisão e revocação.

A análise conjunta dessas métricas permite comparar os modelos e compreender seus diferentes comportamentos, especialmente diante da necessidade de identificar acidentes com vítimas fatais e reduzir a ocorrência de classificações incorretas.
