# 🎯 Previsão de Score de Crédito com Machine Learning

## 📌 Problema de Negócio
Classificar clientes como **Poor**, **Standard** ou **Good** com base em histórico financeiro, permitindo que instituições otimizem a aprovação de crédito e reduzam o risco de inadimplência.

## 🛠️ Stack Técnica
- `Python 3.10+` | `pandas` | `scikit-learn` | `Jupyter Notebook`

## 🔄 Pipeline Implementado
1. **Pré-processamento**: Codificação de variáveis categóricas (`LabelEncoder`)
2. **Split**: 70/30 (`train_test_split`)
3. **Modelos testados**:
   - `RandomForestClassifier` → **82.6% accuracy** ✅
   - `KNeighborsClassifier` → 73.9% accuracy
4. **Avaliação**: `accuracy_score` no conjunto de teste

## 📊 Resultados
| Modelo | Acurácia |
|--------|----------|
| RandomForest | **82.6%** |
| KNN | 73.9% |

## 🚀 Como Executar Localmente
```bash
git clone https://github.com/SEU-USUARIO/credit-score-ml.git
cd credit-score-ml
pip install pandas scikit-learn jupyter
jupyter notebook inicial.ipynb