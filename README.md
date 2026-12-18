# Detecção de Fraudes em Transações de Cartão de Crédito

Projeto de Machine Learning desenvolvido em Python para identificar possíveis transações fraudulentas em cartões de crédito. O trabalho compara modelos de classificação e considera o forte desbalanceamento entre transações normais e fraudulentas.

## Objetivo

Construir e avaliar modelos capazes de identificar fraudes em transações de cartão de crédito, utilizando métricas adequadas para bases desbalanceadas e técnicas de interpretabilidade.

## Dataset

- **Fonte:** [Credit Card Fraud Detection](https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv)
- **Registros:** 284.807 transações.
- **Transações normais:** 284.315 (99,83%).
- **Fraudes:** 492 (0,17%).
- **Variável-alvo:** `Class` — 0 representa transação normal e 1 representa fraude.

As variáveis `V1` a `V28` são componentes resultantes de uma transformação PCA e não possuem interpretação direta de características originais. O dataset é carregado pela URL no notebook e não é armazenado neste repositório.

## Tecnologias

- Python
- Pandas e NumPy
- Matplotlib e Seaborn
- Scikit-learn
- XGBoost
- SHAP

## Etapas desenvolvidas

1. Carregamento e exploração dos dados.
2. Análise do desbalanceamento e verificação de valores ausentes.
3. Separação estratificada dos dados em treino e teste.
4. Pré-processamento das variáveis `Time` e `Amount`.
5. Treinamento de Regressão Logística, Random Forest e XGBoost.
6. Comparação de precisão, recall, F1-score e acurácia.
7. Seleção de limiar para o XGBoost usando uma partição de validação retirada do conjunto de treino.
8. Avaliação com ROC-AUC e PR-AUC (Average Precision).
9. Análise de importância das variáveis e interpretação com SHAP.

## Resultados

### Métricas de classificação

Resultados da classe positiva (fraude) no conjunto de teste:

| Modelo | Acurácia | Precisão | Recall | F1-score |
|---|---:|---:|---:|---:|
| Regressão Logística | 0,9752 | 0,0602 | 0,9184 | 0,1129 |
| Random Forest | 0,9995 | 0,9605 | 0,7449 | 0,8391 |
| XGBoost Inicial | 0,9986 | 0,5548 | 0,8776 | 0,6798 |
| XGBoost Otimizado (limiar 0,8) | 0,9992 | 0,7281 | 0,8469 | 0,7830 |

### ROC-AUC e PR-AUC

| Modelo | ROC-AUC | PR-AUC |
|---|---:|---:|
| Random Forest | 0,95291 | 0,85433 |
| XGBoost Inicial | 0,98101 | 0,84924 |
| XGBoost Otimizado | 0,98101 | 0,84924 |
| Regressão Logística | 0,97117 | 0,71131 |

O Random Forest obteve o maior F1-score (0,8391) e a maior PR-AUC (0,85433). O XGBoost obteve a maior ROC-AUC (0,98101). A escolha do modelo depende do equilíbrio desejado entre falsos positivos e falsos negativos.

O limiar 0,8 do XGBoost foi escolhido com base no maior F1-score entre os limiares testados na validação. A avaliação final foi realizada no conjunto de teste separado.

## Interpretabilidade com SHAP

A análise SHAP destacou V14 e V4 como as variáveis de maior impacto absoluto médio nas previsões, seguidas por V10 e V12.

A importância e os valores SHAP explicam o comportamento aprendido pelo modelo, mas não demonstram causalidade. Como V1 a V28 são componentes PCA, não é possível associá-las diretamente a atributos originais da transação.

## Como executar

1. Abra o notebook `deteccao_fraudes_cartao.ipynb` no Google Colab.
2. Execute as células em ordem, do início ao fim.
3. O notebook carrega o dataset diretamente da URL indicada na seção Dataset.
4. Instale as dependências com:

```bash
pip install -r requirements.txt
```

## Estrutura do repositório

```text
deteccao-fraudes-cartao/
├── deteccao_fraudes_cartao.ipynb
├── README.md
└── requirements.txt
```

## Limitações

- Este é um projeto acadêmico e de portfólio, não um sistema de prevenção a fraudes pronto para produção.
- O dataset é desbalanceado e contém variáveis transformadas por PCA.
- As métricas obtidas não garantem o mesmo desempenho em transações reais ou em outros períodos.
- A escolha do limiar depende dos custos associados a falsos positivos e falsos negativos.

## Autor

Desenvolvido por [Tsilveira-dev](https://github.com/Tsilveira-dev).
