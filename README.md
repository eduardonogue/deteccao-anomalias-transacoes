# Detecção de anomalias em transações

O notebook compara classificadores de fraude com dados de cartão de crédito anonimizados. Na base original, 473 fraudes permanecem após retirar duplicatas. Acurácia sozinha premia o modelo que ignora a classe rara. Por isso, a comparação inclui cobertura das fraudes (recall), proporção de alertas corretos (precisão), F1 e precisão média (AP).

## Resultados no teste reservado

| Modelo | Limiar | Precisão | Recall | F1 | Falsos positivos | Fraudes perdidas |
|---|---:|---:|---:|---:|---:|---:|
| Regressão logística | 0.50 | 0.056 | 0.874 | 0.104 | 1411 | 12 |
| Random Forest | 0.50 | 0.841 | 0.779 | 0.809 | 14 | 21 |
| XGBoost | 0.50 | 0.582 | 0.821 | 0.681 | 56 | 17 |

A validação selecionou **Random Forest** com limiar **0.50**, pelo maior F1 entre 0,30 e 0,50. O teste permaneceu reservado até a comparação final. Na transação explicada, as maiores contribuições TreeSHAP do XGBoost foram V14 (+3.06), V10 (+1.60), V12 (+1.42) em log-odds. Valores positivos aumentam o escore em relação à base do modelo. Os componentes PCA não têm interpretação comercial direta.

## Método e reprodução

Removemos duplicatas, aplicamos log1p ao valor e padronização dentro da regressão. Acrescentamos validação separada e contagem de alertas falsos para justificar o limiar. Apenas o treino usa subamostragem. O notebook inclui relatório por classe, curvas ROC e precisão–recall, importância global e verificação de aditividade do SHAP.

Em Python 3.12, execute `python -m pip install -r requirements.txt`, abra `jupyter lab analise.ipynb` e selecione a execução de todas as células. O notebook também pode ser aberto no Colab. Ele lê a [base pública indicada pela DIO](https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv) diretamente. As tabelas e figuras da execução estão salvas em [analise.ipynb](analise.ipynb).
