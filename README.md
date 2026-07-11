<p align="center">
  <img src="www/carte1_production_totale.jpeg" alt="Distribution des productions agricoles au Burkina Faso, saison 2022-2023" width="640">
</p>

<h1 align="center">Analyse spatiale de la répartition des cultures vivrières et de rente au Burkina Faso</h1>

<p align="center">
  Cartographie thématique sous QGIS des superficies, rendements, productions et niveaux de concentration agricole par province<br>
  Licence Professionnelle en Analyse Statistique (LPAS-2), module Système d'Information Géographique (SIG)<br>
  Institut Supérieur des Sciences de la Population, Université Joseph KI-ZERBO<br>
  Auteurs : <strong>NIAMPA Abdoul Fataho</strong>, <strong>NIKIEMA Moïse</strong> (Groupe 3)<br>
  Enseignant : Dr Gabriel SANGLI, Géographe-Démographe
</p>

<p align="center">
  <img src="https://img.shields.io/badge/QGIS-analyse%20spatiale-589632?style=flat-square&logo=qgis&logoColor=white" alt="QGIS">
  <img src="https://img.shields.io/badge/Données-MARAH%2FINSD-orange?style=flat-square" alt="Source des données">
  <img src="https://img.shields.io/badge/Licence-Apache%202.0-blue?style=flat-square" alt="Licence Apache 2.0">
</p>

---

## Sommaire

- [Aperçu](#aperçu)
- [Contexte et objectifs](#contexte-et-objectifs)
- [Méthodologie](#méthodologie)
- [Indicateurs calculés](#indicateurs-calculés)
- [Résultats](#résultats)
- [Structure du projet](#structure-du-projet)
- [Données](#données)
- [Références](#références)
- [Licence](#licence)

## Aperçu

Ce projet analyse la répartition spatiale des cultures vivrières (mil, sorgho, maïs) et de rente (coton, sésame) dans les 45 provinces du Burkina Faso, à partir des données agricoles de la saison 2022-2023 fournies par le Ministère de l'Agriculture et des Ressources Animales et Halieutiques (MARAH). L'étude s'appuie sur les Systèmes d'Information Géographique (SIG), via QGIS, pour produire six cartes thématiques et identifier les disparités régionales en matière de superficies cultivées, de production, de rendement et de concentration des cultures.

## Contexte et objectifs

Le secteur agricole occupe environ 80 % de la population burkinabè, avec une répartition spatiale des cultures marquée par des disparités provinciales en termes de productivité, d'accès aux ressources et de résilience face aux contraintes climatiques et pédologiques.

La problématique posée par l'étude est la suivante : quels sont les déterminants de la répartition géographique des cultures vivrières et de rente au Burkina Faso, et comment l'analyse SIG peut-elle identifier les déséquilibres régionaux afin d'orienter les politiques agricoles ?

L'étude vise à cartographier les indicateurs clés (superficies cultivées, rendements, production totale, ratio vivrières/rente, indice de concentration) à l'échelle provinciale, afin d'identifier les zones de forte concentration et les déséquilibres tels que l'empiètement des cultures de rente sur les cultures vivrières ou la forte dépendance aux cultures pluviales.

## Méthodologie

Les données mobilisées couvrent les superficies cultivées par type de culture, les rendements agricoles (kg/ha) et la production totale (tonnes) des 45 provinces du Burkina Faso pour la période 2022-2023, fournies par le MARAH.

Deux outils ont été utilisés :

- **QGIS** pour la cartographie thématique, l'analyse spatiale et le calcul des indicateurs.
- **Excel** pour l'organisation et la préparation des données en amont.

L'analyse combine une cartographie thématique (production de cartes représentant chaque indicateur clé) et une analyse spatiale par superposition des données, afin d'identifier les zones de concentration des cultures, les déséquilibres provinciaux et les zones à fort potentiel agricole.

## Indicateurs calculés

| Indicateur | Formule | Interprétation |
|---|---|---|
| Superficie cultivée (ha) | Somme des superficies de chaque parcelle | Identifie les provinces où les superficies dominent |
| Rendement (kg/ha) | Production totale (kg) / Superficie cultivée (ha) | Évalue l'efficacité des pratiques agricoles |
| Production totale (tonnes) | Somme de la production de chaque type de culture | Mesure la contribution de chaque province à la sécurité alimentaire |
| Ratio vivrières/rente | Production totale cultures vivrières / Production totale cultures de rente | Compare le poids des deux types de culture dans une province |
| Indice de concentration | Somme des carrés du ratio (superficie de la culture i / superficie totale cultivée) | Distingue provinces spécialisées (indice élevé) et provinces diversifiées (indice faible) |

## Résultats

### Carte 1 : Répartition des productions totales

<p align="center">
  <img src="www/carte1_production_totale.jpeg" alt="Distribution des productions agricoles par province" width="600">
</p>

La province de **Houet** enregistre la production agricole la plus élevée du pays, tandis que **Loroum**, au nord, présente la production la plus faible. Les provinces à forte production (ouest et sud-ouest) jouent un rôle économique majeur, tandis que les provinces à faible production nécessitent des interventions ciblées pour améliorer leur productivité et leur résilience.

### Carte 2 : Répartition des superficies cultivées

<p align="center">
  <img src="www/carte2_superficies_cultivees.jpeg" alt="Superficie agricole par province" width="600">
</p>

**Mouhoun** occupe la plus grande superficie agricole du pays, contre **Loroum** qui en occupe la plus faible. Ces écarts s'expliquent par les conditions climatiques (pluviométrie), la qualité des sols et le relief, ainsi que par l'accès aux infrastructures et aux ressources en eau.

### Carte 3 : Ratio cultures vivrières / cultures de rente

<p align="center">
  <img src="www/carte3_ratio_vivrieres_rente.jpeg" alt="Ratio cultures vivrières sur cultures de rente par province" width="600">
</p>

Trois profils régionaux se dégagent : un ratio élevé au nord, à l'est et au sud-est (Oudalan, Noumbiel), où dominent les cultures vivrières destinées à l'autosuffisance alimentaire ; un ratio modéré au centre et à l'ouest (Passoré, Zondoma, Poni), correspondant à une agriculture mixte ; et un ratio faible au sud-ouest (Houet, Kénédougou, Comoé), où les cultures de rente (coton, sésame) dominent grâce à un meilleur accès aux marchés.

### Carte 4 : Indice de concentration des cultures

<p align="center">
  <img src="www/carte4_indice_concentration.jpeg" alt="Indice de concentration des cultures par province" width="600">
</p>

La plus forte concentration de cultures (spécialisation) est observée à **Oudalan**, **Séno** et **Bam**, dominées par le mil, le sorgho, le maïs et le sésame. Cette spécialisation peut apporter des avantages économiques mais expose davantage ces provinces aux chocs climatiques ou économiques, contrairement aux zones de concentration modérée qui reflètent une agriculture plus diversifiée.

### Carte 5 : Cartographie multicritère production / superficies

<p align="center">
  <img src="www/carte5_multicritere.jpeg" alt="Analyse jointe de la production et des superficies utilisées" width="600">
</p>

Les grandes superficies agricoles se concentrent à l'ouest et au sud-ouest (Kossi, Mouhoun, Houet, Comoé, Poni), contre des superficies plus réduites au nord et au centre-est. La répartition des productions ne suit toutefois pas strictement celle des superficies : l'ouest et le sud-ouest combinent vastes superficies et forte densité de production, signe d'une exploitation intensive des terres. Le nord et certaines zones du centre-est affichent au contraire des productions localisées malgré des superficies réduites, ce qui peut traduire une meilleure optimisation des terres cultivées ou des contraintes environnementales spécifiques.

### Carte 6 : Rendements agricoles (kg/ha) par type de culture

<p align="center">
  <img src="www/carte6_rendements.jpeg" alt="Rendement des cultures par province" width="600">
</p>

L'ouest et le sud-ouest (Houet, Kénédougou, Comoé, Léraba) affichent les rendements les plus élevés, portés par une meilleure pluviométrie et des sols plus fertiles. Le centre et l'est (Zoundwéogo, Ganzourgou, Koulpélogo, Tapoa) enregistrent des rendements moyens à élevés. Le nord et certaines zones du centre (Oudalan, Séno, Bam, Gnagna) présentent les rendements les plus faibles, en lien avec des conditions climatiques plus arides et des sols moins fertiles.

### Synthèse

L'analyse SIG met en évidence des disparités spatiales marquées entre cultures vivrières et cultures de rente au Burkina Faso. Certaines provinces privilégient les cultures de rente au détriment des cultures vivrières, ce qui pose des enjeux pour la sécurité alimentaire locale. Le renforcement des infrastructures agricoles dans les zones à faible rendement, la diversification des cultures et les investissements en irrigation et en gestion des sols constituent des leviers identifiés pour un développement agricole plus équilibré.

## Structure du projet

```
analyse-spatiale-cultures-burkina-faso/
├── Base de données/
│   ├── Base_brute_MARAH.xls          # Données brutes MARAH (2022-2023)
│   └── Base_de_données.xlsx          # Données consolidées, 45 provinces, indicateurs calculés
├── Cartes/                            # Cartes thématiques sources (résolution originale)
├── Rapport/
│   ├── Rapport.docx                  # Rapport d'étude complet
│   └── Rapport.pdf                   # Rapport d'étude complet (PDF)
├── www/                               # Cartes utilisées dans ce README
└── LICENSE
```

## Données

`Base de données/Base_de_données.xlsx` regroupe, pour chacune des 45 provinces du Burkina Faso, les colonnes suivantes : identifiant et nom de la province, production de céréales, de cultures de rente et d'autres cultures vivrières (en tonnes et en superficie), superficie totale cultivée, production totale, rendement en pourcentage, ratio vivrières/rente et indice de concentration. `Base_brute_MARAH.xls` contient les données sources avant consolidation.

Sources : Ministère de l'Agriculture et des Ressources Animales et Halieutiques (MARAH) pour les données agricoles, Institut Géographique du Burkina (IGB) pour le fond de carte, Institut National de la Statistique et de la Démographie (INSD) pour les données démographiques associées.

## Références

- Rapport d'étude complet : `Rapport/Rapport.pdf`
- MARAH, données agricoles 2022-2023, 45 provinces du Burkina Faso
- IGB, fond de carte administratif du Burkina Faso

## Licence

Ce projet est distribué sous licence [Apache 2.0](LICENSE).
