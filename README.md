# 🚀 Jornada Machine Learning: Semana 4
## Ensembles: Random Forest, Gradient Boosting e Seleção de Features

> **Foco:** Superar as limitações de uma única Árvore de Decisão utilizando técnicas de Ensemble (Bagging e Boosting) para aumentar a acurácia, estabilidade e identificar as variáveis mais relevantes do negócio.

---

### 🎯 Objetivos de Aprendizado
- [x] Diferenciar as estratégias de **Bagging** (Paralelismo/Democracia) e **Boosting** (Sequencial/Correção de Erros).
- [x] Implementar e comparar **Random Forest** vs. **Gradient Boosting**.
- [x] Analisar o trade-off de **Tempo de Treinamento vs. Ganho Marginal de Acurácia**.
- [x] Utilizar **Feature Importance** para interpretar modelos "Black Box" e guiar decisões de redução de custos (Feature Selection).

---

### 🛠️ Stack Tecnológico
* **Modelos:** `RandomForestClassifier`, `GradientBoostingClassifier`.
* **Conceito:** `n_estimators` (número de árvores), `n_jobs` (processamento paralelo).
* **Atributo:** `feature_importances_`.

---

### 🔬 O Duelo de Modelos

Em um dataset com alto nível de ruído (3000 amostras, 40 features, sendo apenas 10 úteis):

| Modelo | Acurácia Teste | Tempo de Treino | Observação |
| :--- | :---: | :---: | :--- |
| **Árvore Simples** | ~82% | 0.02s | Instável (Baseline). |
| **Random Forest** | **~88%** | 0.45s | Melhor equilíbrio. Rápido (Paralelo) e Robusto. |
| **Gradient Boosting** | ~88.5% | ~3.00s | Ligeiramente melhor, mas 6x mais lento. |

**Decisão de Engenharia:** Optou-se pela **Random Forest** devido ao custo-benefício computacional. O ganho de 0.5% do Boosting não justificava o aumento no tempo de processamento para este cenário.

---

### 💰 Decisão de Negócio (Corte de Custos)

Ao analisar o gráfico de `feature_importances_`, identificamos que o modelo utilizou efetivamente cerca de **13 variáveis** para tomar decisões, ignorando o ruído das outras 27.

**Recomendação:**
Reduzir o escopo de coleta de dados, mantendo apenas as features com importância relativa > 0.03. Isso elimina o custo de processamento e armazenamento de ~65% das colunas sem degradar a performance preditiva do modelo.