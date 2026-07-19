# Analyse Économétrique de la Transmission du Taux de Change à l'Inflation au Maroc

## 📋 Description du Projet

Ce projet conduit une **analyse économétrique rigoureuse et complète** de la transmission du taux de change effectif nominal (NEER) à l'inflation au Maroc. L'étude couvre la période **janvier 2017 à février 2026** et intègre plusieurs approches économétriques modernes.

### Objectif Principal
Estimer l'**Exchange Rate Pass-Through (ERPT)** — l'effet du taux de change sur l'inflation — en utilisant des séries mensuelles harmonisées pour le Maroc et la zone euro.

---

## 📊 Sources de Données

Le projet utilise quatre séries mensuelles principales :

| Série | Fichier | Description |
|-------|---------|-------------|
| **IPC** | `ipc.csv` | Indice des prix à la consommation au Maroc |
| **NEER** | `NEER_restructured.csv` | Taux de change effectif nominal |
| **HICP** | `hicp.csv` | Indice harmonisé des prix de la zone euro |
| **Taux MM** | `rate_mm.csv` | Taux moyen mensuel du marché monétaire interbancaire |

---

## 🔬 Méthodologie Économétrique

### Phase 1: Diagnostic et Préparation des Données
- Lecture, audit et harmonisation des dates et périodes
- Transformations: logarithmes, différences premières, glissements annuels
- Statistiques descriptives et corrélations

### Phase 2: Tests de Stationnarité
- **Tests ADF** (Augmented Dickey-Fuller) : constante vs. constante+tendance
- **Tests KPSS** (Kwiatkowski-Phillips-Schmidt-Shin)
- **Test Zivot-Andrews** : détection endogène de rupture structurelle
- Analyse de sensibilité aux retards

### Phase 3: Cointégration
- **Approche Engle-Granger** : régression de long terme par OLS + test de stationnarité du résidu
- **Approche Johansen** : test du rang de cointégration en système
- Vérification de la multicolinéarité (VIF)

### Phase 4: Modèles Dynamiques
- **ECM (Error Correction Model)** : modèle à correction d'erreur
- **VECM (Vector Error Correction Model)** : système complet
- **ARDL (AutoRegressive Distributed Lag)** : approche univariée flexible
- **VAR** : analyses de causalité, décomposition de variance, fonctions de réaction

### Phase 5: Diagnostics et Robustesse
- Tests de normalité (Jarque-Bera)
- Tests d'autocorrélation (Breusch-Godfrey, Ljung-Box)
- Tests d'hétéroscédasticité (Breusch-Pagan, ARCH)
- Stabilité du modèle (CUSUM, eigenvalues)
- Sensibilité à différentes spécifications

---

## 📁 Structure du Projet

```
.
├── Analyse_Econometrique_Transmission_Change_Inflation_Maroc.ipynb
│   └── Notebook principal contenant toute l'analyse
├── outputs/
│   ├── base_mensuelle_fusionnee_2017_2026.csv
│   │   └── Dataset fusionné avec toutes transformations
│   ├── figures/
│   │   ├── levels_normalized.png
│   │   ├── differences.png
│   │   ├── yoy_growth.png
│   │   ├── scatter_dneer_dipc.png
│   │   └── ect_series.png
│   └── tables/
│       ├── descriptives_levels.csv
│       ├── descriptives_differences.csv
│       ├── correlations_levels.csv
│       ├── correlations_differences.csv
│       ├── unit_root_tests_adf_kpss_za.csv
│       ├── adf_sensitivity_grid.csv
│       ├── cointegration_engle_granger.csv
│       ├── long_run_ols.csv
│       ├── vif_long_run.csv
│       ├── johansen_det0_kdiff1.csv
│       ├── var_diff_selected_orders.csv
│       ├── ecm_extended.csv
│       ├── ecm_extended_diagnostics.csv
│       ├── ecm_report_spec_hc1.csv
│       ├── ecm_report_spec_diagnostics.csv
│       ├── ardl_robustness.csv
│       ├── vecm_alpha_ci.csv
│       └── vecm_beta_ci.csv
└── README.md (ce fichier)
```

---

## 🛠️ Dépendances

Le projet nécessite les bibliothèques Python suivantes :

```
pandas
numpy
matplotlib
statsmodels
scipy
jupyter
```

### Installation

```bash
pip install pandas numpy matplotlib statsmodels scipy jupyter
```

---

## 📖 Utilisation

1. **Ouvrir le notebook** dans Jupyter :
   ```bash
   jupyter notebook Analyse_Econometrique_Transmission_Change_Inflation_Maroc.ipynb
   ```

2. **Exécuter les cellules séquentiellement** — le notebook est organisé en phases logiques

3. **Résultats** : Tous les tableaux et figures sont sauvegardés automatiquement dans `outputs/tables/` et `outputs/figures/`

---

## 📈 Principaux Résultats

### Stationnarité
- Toutes les séries en **niveaux** sont **I(1)** (non-stationnaires)
- Premières différences sont **I(0)** (stationnaires)
- Ruptures détectées : analyse Zivot-Andrews disponible

### Cointégration
- Relation de long terme significative entre l'inflation et le NEER
- Rang de cointégration Johansen validé
- Résidu (ECT) stationnaire ➜ relation d'équilibre stable

### ERPT
- ERPT **court terme** : analyse via ECM et VAR
- ERPT **long terme** : estimation via régression de long terme
- Résultats robustes à différentes spécifications (constante, tendance, retards)

---

## 📚 Références Théoriques

- **Bourbonnais (2018)** — Économétrie, 9e édition :
  - Chap. 9 : Stationnarité, racines unitaires, ACF/PACF
  - Chap. 10 : VAR, causalité, stabilité
  - Chap. 11 : Cointégration, ECM, VECM

- **Rapport BAM** (Banque Al-Maghrib) — Référence empirique sur l'ERPT au Maroc

---

## 👨‍💼 Auteur

Analyse réalisée : Juillet 2026

---

## 📝 Notes Techniques

### Spécifications Économétriques Clés
- **Données mensuelles** : jan 2017 — fév 2026
- **Transformations** : Log-différences pour stationnarité
- **Choix des retards** : AIC (Akaike) en priorité
- **Valeurs critiques** : MacKinnon adaptées à la taille de l'échantillon
- **Robustesse** : Erreurs standard HC1 (Heteroskedasticity-Consistent)

### Limitations et Considérations
- Période d'étude courte (9 ans) : résultats à interpréter avec prudence
- Stabilité structurelle à vérifier en cas d'extensions temporelles
- Choc COVID-19 en 2020 : brisure potentielle (voir CUSUM)
- Exogénéité du NEER : débatable (endo-exogénéité probable)

---

## 🔗 Ressources Externes

- [Statsmodels Documentation](https://www.statsmodels.org/)
- [Banque Al-Maghrib](https://www.bam.ma/)
- [Eurostat — HICP](https://ec.europa.eu/eurostat/)

---

**Dernière mise à jour** : Juillet 2026
