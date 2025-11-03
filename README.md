# 🧠 Plan complet de 14 zile – Pregătire Interviu Machine Learning (Junior)

---

## 🔹 Ziua 1 – Fundamentul: Ce este Machine Learning-ul?
**Obiectiv:** Înțelege conceptele mari și categoriile de ML.

### Ce studiezi:
- Ce este ML și diferența față de programarea clasică.
- Tipuri de învățare:
  - **Supervised Learning** (Regresie, Clasificare)
  - **Unsupervised Learning** (Clustering, Dimensionality Reduction)
  - **Reinforcement Learning** (agenți, recompense)
- Noțiuni: *features*, *labels*, *training set*, *test set*, *validation set*.
- Flux complet ML: date → curățare → feature engineering → model → evaluare → deploy.

### Practică:
- Instalează: `python`, `jupyter notebook`, `pandas`, `numpy`, `matplotlib`, `scikit-learn`.
- Încarcă datasetul `Iris` și explorează-l (`head()`, `describe()`).

---

## 🔹 Ziua 2 – Curățarea și înțelegerea datelor
**Obiectiv:** Să știi să pregătești datele înainte de model.

### Ce studiezi:
- Cum tratezi valori lipsă, outliers, duplicări.
- *Label Encoding*, *One-Hot Encoding*.
- *StandardScaler*, *MinMaxScaler*.
- *train/test split*.

### Practică:
- Dataset: **Titanic** (Kaggle).
- Curăță valorile lipsă (`fillna`), transformă categoricele (`get_dummies`).
- Normalizează și împarte în train/test.

---

## 🔹 Ziua 3 – Regresie Liniară și Logistică
**Obiectiv:** Înțelege modelele de bază.

### Ce studiezi:
- **Regresie liniară:** \( y = a + b_1x_1 + b_2x_2 + ... \)
- **Logistic Regression:** pentru clasificare binară.
- Noțiuni: *Cost function*, *Gradient Descent*, *Underfitting* vs *Overfitting*.

### Practică:
- Regresie liniară pe `Boston Housing`.
- Logistic Regression pe `Titanic`.
- Analizează coeficienții și performanța.

---

## 🔹 Ziua 4 – Metrici de evaluare
**Obiectiv:** Măsurarea performanței modelului.

### Ce studiezi:
- Regresie: **MAE**, **MSE**, **RMSE**, **R²**.
- Clasificare: **Accuracy**, **Precision**, **Recall**, **F1-score**, **ROC-AUC**.
- **Confusion Matrix**, **Cross-validation**.

### Practică:
- `classification_report`, `roc_curve`, `confusion_matrix` din scikit-learn.
- Interpretează metricele și explică-le.

---

## 🔹 Ziua 5 – Modele bazate pe arbori
**Obiectiv:** Înțelege ensemble methods.

### Ce studiezi:
- **Decision Trees** – concepte și vizualizare.
- **Random Forests** – *bagging*.
- **Gradient Boosting** – *boosting*.
- Diferență între *bagging* și *boosting*.

### Practică:
- Compară `DecisionTreeClassifier`, `RandomForestClassifier`, `XGBClassifier`.
- Analizează `feature_importances_`.

---

## 🔹 Ziua 6 – Feature Engineering & Dimensionality Reduction
**Obiectiv:** Îmbunătățirea datelor pentru modele mai bune.

### Ce studiezi:
- Crearea de noi features.
- *Normalization*, *Encoding*, *Standardization*.
- **PCA (Principal Component Analysis)**.
- *Feature selection* vs *feature extraction*.

### Practică:
- PCA pe `Iris dataset` (vizualizare 2D).
- Creează features noi pe Titanic (`FamilySize`, `IsAlone`).

---

## 🔹 Ziua 7 – Clustering (Unsupervised Learning)
**Obiectiv:** Învață metodele fără etichete.

### Ce studiezi:
- **K-Means**, **DBSCAN**, **Hierarchical Clustering**.
- Alegerea numărului de clustere (Elbow Method, Silhouette Score).

### Practică:
- K-Means pe `Iris` și vizualizare 2D.
- Compară cu etichetele reale.

---

## 🔹 Ziua 8 – Rețele Neuronale (Introducere în Deep Learning)
**Obiectiv:** Să știi principiul de bază al NN.

### Ce studiezi:
- Cum funcționează un neuron artificial.
- *Forward propagation*, *Activation functions* (ReLU, sigmoid).
- *Loss function*, *Optimizer*.
- Introducere în **Keras/TensorFlow**.

### Practică:
- Creează o rețea simplă în Keras pentru **MNIST** (recunoaștere cifre).
- 1–2 straturi dense, `relu`, `softmax`.

---

## 🔹 Ziua 9 – Prelucrarea textelor (NLP Basics)
**Obiectiv:** Învață conceptele de bază NLP.

### Ce studiezi:
- *Tokenization*, *Stopwords*, *TF-IDF*, *Bag of Words*.
- *Word embeddings* (Word2Vec, GloVe).
- Aplicații: analiză de sentiment, clasificare text.

### Practică:
- `TfidfVectorizer` pe recenzii simple.
- Clasificare pozitive/negative cu Logistic Regression.

---

## 🔹 Ziua 10 – Proiect personal complet
**Obiectiv:** Creează un proiect pe care îl poți povesti la interviu.

### Exemple:
- Predicția supraviețuirii pasagerilor Titanic.
- Clasificarea florilor Iris.
- Analiza sentimentului în recenzii de filme.

### Pași:
1. Curățare și preprocesare.
2. Creare și antrenare modele.
3. Evaluare și comparație.
4. Alegerea celui mai bun model.
5. Scrie un mic raport (problemă → metodă → rezultat).

---

## 🔹 Ziua 11 – Regularizare și Optimizare
**Obiectiv:** Prevenirea overfitting-ului.

### Ce studiezi:
- **L1 (Lasso)** și **L2 (Ridge)** regularization.
- **Dropout**, *Early stopping*.
- *Hyperparameter tuning* (GridSearchCV, RandomizedSearchCV).

### Practică:
- Optimizează un Random Forest cu GridSearchCV.
- Aplică regularizare L2 la Logistic Regression.

---

## 🔹 Ziua 12 – Machine Learning în producție
**Obiectiv:** Înțelege procesul real end-to-end.

### Ce studiezi:
- Salvarea modelelor (`pickle`, `joblib`).
- *Model drift*, *data drift*.
- Noțiuni de **MLOps**: monitorizare, A/B testing.
- Interpretabilitate: **SHAP**, **LIME**.

### Practică:
- Salvează modelul tău cu `joblib.dump()` și reîncarcă-l.
- Creează un mic script de predicție (simulare producție).

---

## 🔹 Ziua 13 – Simulare interviu tehnic
**Obiectiv:** Testare finală a cunoștințelor.

### Exercițiu 1 – Teorie:
- Ce este overfitting?
- Diferența Random Forest vs Gradient Boosting?
- Cum alegi metrica potrivită pentru un model dezechilibrat?

### Exercițiu 2 – Cod:
- Creează un pipeline ML rapid (preprocesare + model + evaluare).

### Exercițiu 3 – Soft Skills:
- Povestește un proiect ML.
- Explică unui manager ce înseamnă AUC.

---

## 🔹 Ziua 14 – Recapitulare completă și fixare
**Obiectiv:** Consolidare și relaxare înainte de interviu.

### Ce faci:
- Revizuiește toate notițele și codurile.
- Reia proiectul tău personal.
- Repetă definițiile și conceptele principale.
- Citește 2–3 articole ușoare (ex: *Towards Data Science*, *Kaggle Learn*).

---

# ✅ REZULTATE
După cele 14 zile:
- Stăpânești fundamentele ML.
- Poți antrena și evalua modele clasice.
- Poți construi și explica un proiect ML.
- Ești pregătit pentru întrebări de interviu tehnic și comportamental.
