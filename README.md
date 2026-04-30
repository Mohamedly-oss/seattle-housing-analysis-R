# seattle-housing-analysis-R
Analyse statistique et spatiale du marché immobilier de Seattle
# 🏠 Seattle Housing Market Analysis - R

Analyse statistique et spatiale du marché immobilier de **Seattle**
avec R, ggplot2 et Plotly.

## 👨‍💻 À propos
Ce projet analyse **21,613 transactions immobilières** à Seattle
pour identifier les facteurs qui influencent les prix des maisons.

---

## 📄 Rapport en ligne

**👉 [Voir le rapport interactif](https://mohamedly-oss.github.io/seattle-housing-analysis-R/Modeling_Spatial_Analysis.html)**

---

## 🔍 Findings clés

| Finding | Résultat |
|---|---|
| **Corrélation surface~prix** | r = 0.70 → Forte ✅ |
| **Waterfront vs non** | 3x plus cher 🚨 |
| **Prix normaux ?** | Non → Shapiro p << 0.05 ⚠️ |
| **R² modèle linéaire** | 0.49 → Améliorable |
| **Waterfront Odds Ratio** | 15.26 → Impact majeur 🚨 |
| **Tendance 2014-2015** | Légère hausse des prix 📈 |

---

## 📊 Analyses réalisées

### Challenge 1 — Exploration et Corrélations
- Scatter plot surface vs prix
- Corrélation sqft_living ~ price (r = 0.70)
- Table de contingence waterfront × view
- Corrélation condition ~ grade (-0.14)

### Challenge 2 — Visualisations Spatiales
- Carte interactive Plotly de Seattle
- Coloration par prix
- Tooltips personnalisés (zipcode, prix, surface)

### Challenge 3 — Tests d'Hypothèses
- Test de normalité Shapiro-Wilk
- T-test waterfront vs non-waterfront
- Régression linéaire price ~ sqft_living
- Prédictions pour nouvelles maisons

### Challenge 4 — Modélisation Avancée
- Régression logistique (price > médiane)
- Odds Ratios des variables
- Série temporelle des prix 2014-2015
- Moyennes mobiles 7 et 30 jours

---

## 🗺️ Carte interactive Seattle

La carte montre la distribution géographique des prix :
- 🔴 **Rouge** → Maisons les plus chères (centre Seattle)
- 🟡 **Jaune** → Maisons moins chères (périphérie)

---

## 🛠️ Technologies utilisées

- **R** — Analyse statistique
- **tidyverse** — Manipulation des données
- **ggplot2** — Visualisations statiques
- **plotly** — Visualisations interactives
- **broom** — Tidying des modèles
- **zoo** — Moyennes mobiles
- **R Markdown** — Rapport automatisé

---

## 💡 Recommandations

1. Ajouter waterfront, grade et zipcode au modèle linéaire
2. Transformer prix en log(price) pour corriger la non-normalité
3. Segmenter l'analyse par quartier (zipcode)
4. Analyser séparément les maisons waterfront
5. Collecter des données sur une plus longue période

---

## 📬 Contact
- **GitHub** : [Mohamedly-oss](https://github.com/Mohamedly-oss)
- **Portfolio** : [Data Analysis Portfolio](https://data-insight-hub-46.lovable.app)
- **NYC Taxi** : [nyc-taxi-analysis-R](https://github.com/Mohamedly-oss/nyc-taxi-analysis-R)
- **Regression** : [portfolio-data-analysis-R](https://github.com/Mohamedly-oss/portfolio-data-analysis-R)

---

## 📁 Structure du projet
