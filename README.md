# Analyse de corrélation : Jeux Olympiques & Performance Socio‑Économique  
**Python + MySQL + Tableau Public**

## 🎯 Objectif du projet
Identifier et visualiser les corrélations entre la **performance sportive** des pays aux Jeux Olympiques (1960–2016) et leur **contexte socio-économique** (PIB, population, alphabétisation, accès à l’électricité, etc.), afin de :
- Évaluer l’efficacité relative des nations en matière de sport
- Mettre en évidence les pays qui **surperforment** malgré des ressources limitées
- Fournir des insights actionnables sur les facteurs clés de la réussite olympique

## 🛠️ Outils & Technologies
- **Langage** : Python 3.13
- **Bibliothèques** : `pandas`, `numpy`, `requests`
- **Base de données** : MySQL (modèle relationnel cohérent)
- **Visualisation** : Tableau Public
- **Gestion de projet** : Git, Trello (méthodologie Kanban)
- **Sources de données** :
  - **Jeux Olympiques** : `athlete_events.csv`, `noc_regions.csv` (120 ans d’histoire)
  - **Indicateurs socio-économiques** : API World Bank (World Development Indicators)

## 📂 Structure du projet
Analyse-JO-SocioEco/
├── Data/
│ ├── Raw/
│ │ ├── athlete_events.csv
│ │ ├── noc_regions.csv
│ │ └── country_mapping.csv
│ └── Processed/
│ ├── olympic_summary_1960+.csv
│ ├── wdi_socioeconomic_1960_2022.csv
│ ├── final_kpi.csv
│ └── final_kpi_with_iso.csv
├── Scripts/
│ ├── 01_create_olympic_summary.py # Nettoyage & agrégation JO
│ ├── 02_fetch_wdi_indicators.py # Appel API World Bank
│ ├── 03_align_and_merge.py # Jointure pays + harmonisation
│ ├── 06_generate_final_kpi.py # Calcul des KPI actionnables
│ └── 07_add_iso_code.py # Ajout codes ISO pour carte
├── MySQL/
│ ├── schema.sql # Modèle relationnel MySQL
│ └── olympics_db_dump.sql # Base peuplée (dump)
├── README.md
└── requirements.txt

## 📈 KPI calculés (actionnables et pertinents)
| KPI | Formule | Utilité |
|-----|--------|--------|
| **Médailles / million d’habitants** | `total_medals / (population / 1_000_000)` | Compare performance indépendamment de la taille démographique |
| **Score pondéré / milliard USD de PIB** | `weighted_score / (gdp_total / 1e9)` | Mesure l’efficacité sportive par richesse nationale |
| **Athlètes / population active (15–64 ans)** | `athletes_count / pop_15_64` | Indicateur d’engagement sportif national |
| **Médailles / PIB par habitant** | `total_medals / gdp_per_capita` | Lie performance à la richesse individuelle |
| **Score pondéré / million d’habitants** | `weighted_score / (population / 1_000_000)` | Version valorisant les médailles d’or |
| **Médailles / taux d’alphabétisation** | `total_medals / literacy_rate` | Teste l’hypothèse éducation → performance |
| **Médailles / % accès électricité** | `total_medals / electricity_access` | Proxy des infrastructures de base |

> ✅ Tous les KPI sont **reproductibles**, **comparables dans le temps**, et **actionnables**.

## 🗃️ Modèle MySQL
- **Base** : `olympics_db`
- **Table principale** : `olympic_performance`
  - Colonnes : `country`, `year`, `total_medals`, `weighted_score`, `population`, `gdp_total`, etc.
- **Relations** : Clé primaire (`id`), index sur (`country`, `year`)
- Fichiers fournis : `schema.sql` et `olympics_db_dump.sql`

## 🌍 Dashboard Tableau Public
Le dashboard interactif inclut :
- **Carte mondiale** : performance par pays (codes ISO)
- **Scatter plot** : PIB/habitant vs médailles/million
- **Bar chart** : efficacité sportive par PIB (top pays)
- **Line chart** : évolution temporelle (1960–2016)
- **Filtres** : année, continent, plage de PIB

Les captures attachées dans le dossier.

## 🔍 Insights clés
- **Corrélation modérée** entre PIB/habitant et performance (`r ≈ 0.45`)
- **Surperformance de petits pays** : **Cuba**, **Jamaïque**, **Kenya** obtiennent des résultats exceptionnels malgré un PIB modeste → impact des **politiques sportives ciblées**
- **La richesse aide, mais ne suffit pas** : des pays riches comme le Qatar ou l’Arabie Saoudite ont une faible performance relative
- **Évolution temporelle** : pics de performance liés à des événements nationaux (ex: Chine 2008, Russie 2014)

## 📝 Reproductibilité
Tous les scripts sont **autonomes**, **modulaires**, et utilisent des **chemins relatifs robustes**.  
Pour reproduire le pipeline :
```bash
pip install -r requirements.txt
python Scripts/01_create_olympic_summary.py
python Scripts/02_fetch_wdi_indicators.py
python Scripts/03_align_and_merge.py
python Scripts/06_generate_final_kpi.py
python Scripts/07_add_iso_code.py

📚 Références
Dataset Olympique : Kaggle - 120 years of Olympic history
API World Bank : World Development Indicators
Documentation Tableau : Tableau Public

