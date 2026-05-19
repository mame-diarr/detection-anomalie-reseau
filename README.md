# Détection d'anomalies réseau par Machine Learning — POC

## Contexte

Dans un environnement industriel (OT/IT), détecter des comportements réseau anormaux est critique.
Ce POC simule des logs réseau et applique un algorithme de Machine Learning non supervisé pour identifier automatiquement les connexions suspectes — sans avoir besoin de données labellisées au préalable.

## Algorithme : Isolation Forest

L'**Isolation Forest** isole les points aberrants en les séparant du reste des données via des arbres de décision aléatoires. Les anomalies, étant rares et différentes, sont isolées en moins d'étapes.

**Pourquoi ce choix ?**
- Non supervisé : pas besoin de données labellisées "attaque/normal"
- Efficace sur des données de haute dimension
- Interprétable et rapide à entraîner

## Dataset

Dataset simulé de **1000 connexions réseau** avec 4 features :

| Feature | Description |
|---|---|
| `duree` | Durée de la connexion (secondes) |
| `bytes_envoyes` | Volume de données envoyées |
| `bytes_recus` | Volume de données reçues |
| `nb_connexions` | Nombre de connexions simultanées |

- 950 connexions normales
- 50 anomalies simulant une **exfiltration de données**

## Résultats

| | Connexion normale | Anomalie détectée |
|---|---|---|
| Durée moyenne | 4.91s | 0.46s |
| Bytes envoyés | 509 | **4843** |
| Bytes reçus | 501 | 50 |
| Nb connexions | 5 | **127** |

**Taux de détection : 100% (50/50 anomalies détectées)**

La signature de l'anomalie est claire : connexion courte qui envoie 10x plus de données que la normale — comportement typique d'une exfiltration.

## Structure du projet

```
projet-cyber/
├── detection_anomalies.ipynb   # Notebook principal
├── anomalies_detectees.csv     # Anomalies extraites
├── dataset_complet.csv         # Dataset avec prédictions
└── anomalies_reseau.png        # Visualisation
```

## Lancer le projet

```bash
python3 -m venv venv
source venv/bin/activate
pip install pandas scikit-learn matplotlib notebook
jupyter notebook detection_anomalies.ipynb
```

## Stack technique

- **Python** — Pandas, NumPy, Matplotlib
- **Scikit-learn** — Isolation Forest, StandardScaler
- **Jupyter Notebook**

## Liens avec la cybersécurité

- Ce type de modèle s'intègre dans une architecture **SIEM/SOAR** pour automatiser le triage des alertes
- Les anomalies détectées correspondent à des **IoC** (Indicateurs de Compromission)
- Applicable au **Blue Teaming** pour la surveillance réseau en temps réel
