# Detecção de fraude em cartões de crédito

[Notebook executado com tabelas e gráficos](fraude.ipynb) · [Base pública](https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv)

Há **492 fraudes em 284.807 transações**. Aprovar todas as compras daria 99,83% de acurácia e deixaria passar todas as fraudes. Por isso, a primeira pergunta é quantas fraudes o modelo encontra (recall). A segunda é quantos alertas se confirmam (precisão). O F1 resume o equilíbrio entre esses dois indicadores.

## Como reproduzir

Abra o notebook no Google Colab e execute todas as células. Para reproduzir localmente com Python 3.12, crie um ambiente virtual e execute os comandos abaixo na pasta do projeto.

```bash
python -m pip install -r requirements.txt
python -m jupyter lab fraude.ipynb
```

O primeiro acesso baixa cerca de 151 MB para a pasta temporária do sistema. O CSV fica fora do Git. A execução de referência usou a distribuição de CPU do XGBoost. O cálculo de TreeSHAP usa a API nativa do modelo.

## Preparação e validação

Mantive Time e os 28 componentes de PCA, substituí Amount por log1p(Amount) e confirmei a ausência de valores nulos. Com semente 42, separei treino, validação e teste em 60%, 20% e 20%, preservando a proporção de fraudes. Cada pipeline ajustou o StandardScaler nos próprios dados de treino.

Comparei uma regressão logística sem pesos, uma floresta aleatória com pesos balanceados e o XGBoost. Na busca em grade do XGBoost, testei profundidades 3 e 5 e pesos da classe positiva 1 e 20. O critério foi o recall médio em três partições estratificadas do treino.

## Decisão e resultados

O XGBoost com profundidade 3 e peso 20 alcançou recall médio de 83,05% na busca. **Escolhi o limiar 0,5** porque os dois cortes encontraram 79 das 99 fraudes de validação, mas o corte 0,3 elevou os falsos positivos de 22 para 40.

No teste reservado, havia 98 fraudes em 56.962 transações. Todas as métricas da tabela se referem à classe 1.

| Modelo | Limiar | Recall | Precisão | F1 | Fraudes detectadas | Falsos alertas |
|---|---:|---:|---:|---:|---:|---:|
| Regressão logística | 0,5 | 64,29% | 82,89% | 72,41% | 63 | 13 |
| Regressão logística | 0,3 | 69,39% | 76,40% | 72,73% | 68 | 21 |
| Random Forest | 0,5 | 72,45% | 91,03% | 80,68% | 71 | 7 |
| Random Forest | 0,3 | 78,57% | 85,56% | 81,91% | 77 | 13 |
| **XGBoost** | **0,5** | **85,71%** | **72,41%** | **78,50%** | **84** | **32** |
| XGBoost | 0,3 | 85,71% | 60,43% | 70,89% | 84 | 55 |

Para priorizar a detecção, o XGBoost encontrou sete fraudes a mais que a floresta a 0,3, ao custo de 19 falsos alertas adicionais. A floresta a 0,3 obteve o melhor F1. Com apenas 98 fraudes, cada acerto muda o recall em cerca de um ponto percentual.

## O que levou ao alerta

Na amostra de 3.000 transações, V14, V4 e V12 tiveram as maiores médias de contribuição absoluta. Na fraude de índice 40525, o escore ficou em 0,55361. V14 (+3,847) e V4 (+0,895) elevaram o resultado, enquanto V21 (−0,726) e V7 (−0,691) o reduziram. Esses valores SHAP estão em log-odds. O notebook verifica que a soma de todas as contribuições e da referência reproduz o escore após a transformação logística. A anonimização impede associar esses componentes a comportamentos específicos.

## O que acrescentei ao roteiro da aula

Reservei uma validação independente para selecionar o limiar, estendi o pipeline e a comparação de cortes à floresta e medi a carga de revisão por meio dos falsos alertas. Também escolhi um caso perto do limiar para explicar uma decisão menos evidente. Uma avaliação futura deve separar períodos em ordem cronológica para medir o efeito de mudanças no padrão de fraude.
