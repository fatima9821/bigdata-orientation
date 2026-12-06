# 🎓 Traitement Big Data des candidatures et affectations par filière

Projet Big Data basé sur **Hadoop (HDFS + MapReduce)** et **Python**, déployé avec **Docker Compose**.
Il traite des données de candidats (notes, choix de filières, rangs) afin de calculer des classements et des statistiques par filière.

> ⚠️ Les passages marqués `À adapter` sont à ajuster selon le contenu exact de ton code et de tes fichiers.

---

## 📑 Sommaire

1. [Objectifs](#-objectifs)
2. [Architecture](#-architecture)
3. [Structure du projet](#-structure-du-projet)
4. [Description des données](#-description-des-données)
5. [Prérequis](#-prérequis)
6. [Installation et lancement](#-installation-et-lancement)
7. [Exécution des jobs MapReduce](#-exécution-des-jobs-mapreduce)
8. [Résultats](#-résultats)
9. [Technologies](#-technologies)
10. [Auteurs](#-auteurs)

---

## 🎯 Objectifs

- Stocker les données de candidatures dans **HDFS** (système de fichiers distribué).
- Traiter ces données à grande échelle avec le paradigme **MapReduce**.
- Calculer, par exemple :
  - la moyenne / le score de chaque candidat à partir de ses notes ;
  - le classement (rang) des candidats ;
  - l'affectation des candidats aux filières selon leurs choix et leur rang ;
  - des statistiques par filière (nombre de candidats, moyenne, etc.).

*(À adapter selon les traitements réellement implémentés.)*

---

## 🏗 Architecture

```
┌──────────────┐     ┌─────────────────────────────┐     ┌────────────┐
│  data/*.txt  │ ──▶ │  HDFS (NameNode + DataNodes) │ ──▶ │ MapReduce  │
│  Filiere.json│     └─────────────────────────────┘     │ (Python)   │
└──────────────┘                                          └─────┬──────┘
                                                                │
                                                        Résultats dans HDFS
```

L'ensemble du cluster Hadoop est lancé dans des conteneurs Docker via `docker-compose.yml`.

---

## 📂 Structure du projet

```
.
├── data/                 # Jeux de données d'entrée
│   ├── CandNotes.txt
│   ├── Candidats.txt
│   ├── Choix.txt
│   ├── Filiere.json
│   ├── Notes.txt
│   └── Rang.txt
├── hadoop/dfs/           # Volumes HDFS (NameNode / DataNode)
├── mapreduce/            # Scripts mapper / reducer
├── python/               # Scripts Python utilitaires (préparation, analyse…)
├── docker-compose.yml    # Définition du cluster Hadoop
└── README.md
```

---

## 🗃 Description des données

| Fichier | Description | Contenu (À adapter) |
|---|---|---|
| `Candidats.txt` | Liste des candidats | identifiant, nom, prénom, … |
| `Notes.txt` | Notes des candidats | identifiant candidat, matière, note |
| `CandNotes.txt` | Jointure candidats / notes | identifiant, nom, notes ou moyenne |
| `Choix.txt` | Vœux des candidats | identifiant candidat, filière, ordre du choix |
| `Rang.txt` | Classement des candidats | identifiant candidat, rang |
| `Filiere.json` | Référentiel des filières | code, intitulé, nombre de places |

---

## ✅ Prérequis

- [Docker](https://docs.docker.com/get-docker/) et Docker Compose
- Python 3.x (dans les conteneurs ou en local pour les scripts du dossier `python/`)
- Git

---

## 🚀 Installation et lancement

### 1. Cloner le dépôt

```bash
git clone <URL_DU_DEPOT>
cd <NOM_DU_PROJET>
```

### 2. Démarrer le cluster Hadoop

```bash
docker-compose up -d
```

Vérifier que les conteneurs tournent :

```bash
docker ps
```

### 3. Accéder aux interfaces web (À adapter selon les ports du `docker-compose.yml`)

| Service | URL |
|---|---|
| NameNode (HDFS) | http://localhost:9870 |
| ResourceManager (YARN) | http://localhost:8088 |

### 4. Charger les données dans HDFS

```bash
# Entrer dans le conteneur
docker exec -it <nom_conteneur_namenode> bash

# Créer le dossier d'entrée et y copier les fichiers
hdfs dfs -mkdir -p /input
hdfs dfs -put /data/*.txt /input/
hdfs dfs -put /data/Filiere.json /input/

# Vérifier
hdfs dfs -ls /input
```

---

## ⚙️ Exécution des jobs MapReduce

Exemple avec **Hadoop Streaming** et des scripts Python (À adapter avec tes vrais noms de fichiers) :

```bash
hadoop jar $HADOOP_HOME/share/hadoop/tools/lib/hadoop-streaming-*.jar \
  -files /mapreduce/mapper.py,/mapreduce/reducer.py \
  -mapper "python3 mapper.py" \
  -reducer "python3 reducer.py" \
  -input /input/Notes.txt \
  -output /output/resultat
```

> Si le dossier `/output/resultat` existe déjà, le supprimer avant de relancer :
> ```bash
> hdfs dfs -rm -r /output/resultat
> ```

---

## 📊 Résultats

Afficher les résultats du job :

```bash
hdfs dfs -cat /output/resultat/part-*
```

Récupérer les résultats en local :

```bash
hdfs dfs -get /output/resultat ./resultats
```

*(Ajoute ici un extrait de sortie ou une capture d'écran.)*

---

## 🛠 Technologies

- **Apache Hadoop** (HDFS, YARN, MapReduce)
- **Python 3**
- **Docker / Docker Compose**
- **GitHub**

---

## 👥 Auteurs

- Prénom NOM — *rôle / contribution*
- Prénom NOM — *rôle / contribution*

Projet réalisé dans le cadre de : *(module / école / année universitaire)*
