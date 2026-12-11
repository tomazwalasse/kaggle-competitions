# Kaggle Competitions

Repositório com os notebooks das competições do [Kaggle](https://www.kaggle.com/competitions) de que participo.

## Propósito

Este repositório funciona como um **portfólio** e um **diário de aprendizado** em ciência de dados. Cada competição é uma oportunidade de praticar o ciclo completo de um projeto de machine learning em problemas reais e variados:

- **Entender o problema:** a métrica de avaliação, o tipo de alvo e o formato da submissão.
- **Explorar e tratar os dados:** identificar tipos de variáveis, otimizar memória e escolher o encoding certo para cada modelo.
- **Modelar:** de modelos lineares a gradient boosting e ensembles, com otimização de hiperparâmetros.
- **Validar com rigor:** separar treino, validação e teste, evitar vazamento de dados e medir o desempenho de forma honesta.
- **Documentar:** explicar cada decisão, para que o notebook possa ser lido e reaproveitado por mim e por outras pessoas.

Com o tempo, o repositório reúne as técnicas que funcionaram (e as que não funcionaram) em cada tipo de problema, servindo de ponto de partida para as próximas competições.

## Estrutura

```
kaggle-competitions/
├── notebooks/        # um notebook (ou mais) por competição
└── README.md
```

## Competições

| Competição | Problema | Abordagem | Métrica | Validação local | Notebook |
|---|---|---|---|---|---|
| Playground Series S6E12 | Classificação binária: prever a saída de funcionários (*attrition*) | Regressão Logística + SVM linear + Naive Bayes em `VotingClassifier` | ROC AUC | 0,8325 | [s6e12-votingclassifier-predicting-employee-att.ipynb](s6e12-votingclassifier-predicting-employee-att.ipynb) |

<!-- Modelo para novas linhas:
| Nome da competição | Tipo de problema e alvo | Modelos e técnicas | Métrica | Score | [nome](notebooks/arquivo.ipynb) |
-->

## Como rodar os notebooks

### No Kaggle

Os notebooks foram escritos para rodar direto no Kaggle: os arquivos de dados são encontrados automaticamente em `/kaggle/input` e a submissão é salva em `/kaggle/working`.

1. Abra a página da competição e crie um novo notebook (*Code → New Notebook*).
2. Importe o `.ipynb` deste repositório (*File → Import Notebook*).
3. Rode todas as células (*Run All*). O arquivo `submission.csv` aparece na aba *Output*.

### Localmente

Os dados das competições **não ficam no repositório**: baixe-os na página de cada competição (aba *Data*) ou pela [API do Kaggle](https://github.com/Kaggle/kaggle-api) e coloque os arquivos na mesma pasta do notebook.

Com o [uv](https://docs.astral.sh/uv/):

```bash
git clone <url-do-repositório>
cd kaggle-competitions
uv init
uv add pandas numpy scikit-learn joblib ipykernel
```

Algumas competições usam bibliotecas adicionais, indicadas no início de cada notebook. Por exemplo, para os modelos de gradient boosting:

```bash
uv add optuna xgboost lightgbm catboost
```

Depois, abra o notebook no Jupyter ou no VS Code selecionando o ambiente criado pelo uv.

## Boas práticas adotadas

- **Validação honesta:** o conjunto de teste local só é usado na avaliação final. Hiperparâmetros, pesos de ensemble e limiares de decisão são sempre escolhidos na validação.
- **Sem vazamento de dados:** o pré-processamento fica dentro de `Pipeline`s do scikit-learn, então médias, desvios e categorias são aprendidos só com os dados de treino.
- **Tratamento por modelo:** cada modelo recebe o encoding mais adequado a ele (ex.: one-hot com `drop="first"` em modelos lineares, categorias nativas em modelos de árvore).
- **Eficiência de memória:** tipos de dados reduzidos (`int8`, `float32`, `category`) ao carregar bases grandes.
- **Reprodutibilidade:** semente fixa em todos os sorteios e versões das bibliotecas indicadas.
- **Documentação:** cada notebook começa com o objetivo, o resultado e as decisões tomadas, e termina com conclusões e próximos passos.

## Aviso sobre os dados

Os dados pertencem aos organizadores de cada competição e estão sujeitos às regras do Kaggle. Por isso, não são redistribuídos aqui. Os notebooks contêm apenas código, análises e resultados.