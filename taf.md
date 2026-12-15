# TP5 - Installation et configuration d’Apache Hive

* **Établissement :** Université Mohammed 1er — École Nationale de l’Intelligence Artificielle et du Digitale (Berkane)
* **Module :** Ingénierie Big Data
* **Encadrant :** Pr. ALAMI Nabil
* **Année Universitaire :** 2026/2027

---

## 1. Objectif
L’objectif de ce TP est d’installer et de configurer **Apache Hive** et **Apache Tez** en étendant le cluster Hadoop existant sous Docker Compose, tout en conservant les données et les volumes déjà créés. 

Il vise également à exploiter les données stockées dans HDFS à travers des requêtes HiveQL exécutées depuis **Beeline**, en s’appuyant sur **HiveServer2**, **Hive Metastore**, **PostgreSQL** et **YARN**, dans le cadre d’un cas d’utilisation bancaire.

---

## 2. Rappel et Architecture

### 2.1. Rappel de l’environnement Hadoop

| Composant | Configuration retenue |
| :--- | :--- |
| **Répertoire** | `~/bigdata/tp2-hadoop` |
| **Image Hadoop / Java** | `apache/hadoop:3.5.0` / Java 17 |
| **NameNode** | `tp2-namenode` |
| **DataNodes (3)** | `tp2-datanode1`, `tp2-datanode2`, `tp2-datanode3` |
| **ResourceManager** | `tp4-resourcemanager` |
| **NodeManagers (2)** | `tp4-nodemanager1`, `tp4-nodemanager2` |
| **Réseau Docker** | `tp2-hadoop_hadoop-net` (clé Compose : `hadoop-net`) |
| **Adresse HDFS** | `hdfs://namenode:8020` |
| **Interfaces Web** | HDFS : `9870` ; YARN : `8088` |

> **À retenir :** Les noms, les versions et le réseau sont ceux retenus dans la procédure précédente. Contrôler ces valeurs à l’étape 2.4 et adapter si nécessaire. Trois DataNodes et deux NodeManagers sont suffisants pour ce TP.

### 2.2. Choix des versions et des composants

| Technologie | Version retenue | Fonction |
| :--- | :--- | :--- |
| **Hadoop** | `3.5.0` | Cluster HDFS/YARN existant |
| **Hive** | `4.1.0` | Analyse HiveQL et services Hive |
| **Hadoop client de Hive** | `3.4.1` | Accès à HDFS et à YARN |
| **Tez** | `0.10.5` | Moteur de traitement distribué |
| **PostgreSQL** | `16` | Base relationnelle des métadonnées |
| **Pilote JDBC** | `42.7.8` | Connexion à PostgreSQL |
| **Java** | `17` | Exécution des services |

### 2.3. Architecture après intégration de Hive

| Service / conteneur | Rôle et communication |
| :--- | :--- |
| **`tp-hiveserver2`** | Reçoit les requêtes JDBC sur `10000` ; utilise le Metastore et soumet les traitements Tez à YARN. |
| **`tp-hive-metastore`** | Service Thrift (`9083`) : fournit les schémas et localisations des tables ; consulte PostgreSQL. |
| **`tp-hive-postgres`** | Base `metastore_db` (`5432`), conservée dans un volume Docker. |
| **HDFS existant** | Stockage des données et de l’archive Tez ; trois DataNodes. |
| **YARN existant** | ResourceManager et deux NodeManagers : lancement de l’ApplicationMaster et des tâches Tez. |

---

## 3. Étapes du Travail à Faire (TAF)

### Étape 1 : Démarrage et vérification du cluster Hadoop

#### 1.1. Démarrer les services existants
```bash
cd ~/bigdata/tp2-hadoop
docker compose \
  -f compose.yaml \
  -f compose.tp4-yarn.yaml \
  --profile extension up -d
docker ps
```

#### 1.2. Vérifier HDFS et sa configuration
```bash
docker exec tp2-namenode hdfs dfsadmin -report
docker exec tp2-namenode hdfs getconf -confKey fs.defaultFS
```
* **Résultats attendus :** `Live datanodes (3)` et `hdfs://namenode:8020`.

#### 1.3. Vérifier YARN
```bash
docker exec tp4-resourcemanager yarn node -list
```
* **Résultat attendu :** `Total Nodes:2` ; les deux NodeManagers doivent être à l'état `RUNNING`.

#### 1.4. Vérifier le réseau et les noms des services
```bash
docker network ls
docker network inspect tp2-hadoop_hadoop-net
docker compose -f compose.yaml -f compose.tp4-yarn.yaml --profile extension config --services
```

---

### Étape 2 : Préparation de l’installation

#### 2.1. Créer les répertoires de travail
```bash
cd ~/bigdata/tp2-hadoop
mkdir -p hive/conf hive/lib hive/downloads
mkdir -p ~/bigdata/tp-hive
```

**Arborescence finale attendue :**
```text
bigdata/
├── tp2-hadoop/
│   ├── compose.yaml
│   ├── compose.tp4-yarn.yaml
│   ├── compose.tp-hive.yaml
│   └── hive/
│       ├── conf/
│       │   ├── core-site.xml
│       │   ├── hdfs-site.xml
│       │   ├── yarn-site.xml
│       │   ├── hive-site.xml
│       │   └── tez-site.xml
│       ├── lib/
│       │   └── postgresql-42.7.8.jar
│       └── downloads/
│           └── apache-tez-0.10.5-bin.tar.gz
└── tp-hive/
```

#### 2.2. Télécharger les images Docker, le pilote JDBC et l'archive Tez
```bash
# Images Docker
docker pull apache/hive:4.1.0
docker pull postgres:16
docker images

# Pilote JDBC PostgreSQL
cd ~/bigdata/tp2-hadoop
wget https://jdbc.postgresql.org/download/postgresql-42.7.8.jar -O hive/lib/postgresql-42.7.8.jar
ls -lh hive/lib/

# Archive complète Tez
cd ~/bigdata/tp2-hadoop/hive/downloads
wget https://archive.apache.org/dist/tez/0.10.5/apache-tez-0.10.5-bin.tar.gz
ls -lh apache-tez-0.10.5-bin.tar.gz
tar -tzf apache-tez-0.10.5-bin.tar.gz | head
```

---

### Étape 3 : Préparation des répertoires HDFS et publication de Tez

#### 3.1. Créer les répertoires et attribuer les permissions dans HDFS
Entrer dans le conteneur NameNode :
```bash
docker exec -it tp2-namenode bash
```
Exécuter les commandes suivantes dans le conteneur :
```bash
# Création des répertoires
hdfs dfs -mkdir -p /user/hive/warehouse
hdfs dfs -mkdir -p /user/hive/external
hdfs dfs -mkdir -p /tmp/hive
hdfs dfs -mkdir -p /apps/tez
hdfs dfs -mkdir -p /tmp/tp_hive

# Attribution des propriétaires
hdfs dfs -chown hive /user/hive
hdfs dfs -chown hive /user/hive/warehouse
hdfs dfs -chown hive /user/hive/external
hdfs dfs -chown hive /tmp/hive
hdfs dfs -chown hive /tmp/tp_hive

# Attribution des permissions
hdfs dfs -chmod 755 /user/hive
hdfs dfs -chmod 775 /user/hive/warehouse
hdfs dfs -chmod 775 /user/hive/external
hdfs dfs -chmod 733 /tmp/hive
hdfs dfs -chmod 775 /tmp/tp_hive
hdfs dfs -chmod 755 /apps/tez

# Vérification de /tmp (appliquer 1777 si nécessaire)
hdfs dfs -ls -d /tmp
hdfs dfs -chmod 1777 /tmp

# Vérification globale et sortie
hdfs dfs -ls /user/hive
hdfs dfs -ls -d /tmp/hive /tmp/tp_hive
exit
```

#### 3.2. Publier les bibliothèques Tez dans HDFS
```bash
cd ~/bigdata/tp2-hadoop
docker cp hive/downloads/apache-tez-0.10.5-bin.tar.gz tp2-namenode:/tmp/
docker exec tp2-namenode hdfs dfs -put -f /tmp/apache-tez-0.10.5-bin.tar.gz /apps/tez/
docker exec tp2-namenode hdfs dfs -chmod 644 /apps/tez/apache-tez-0.10.5-bin.tar.gz
docker exec tp2-namenode hdfs dfs -ls -h /apps/tez
```

---

### Étape 4 : Configuration des services Hive

#### 4.1. Récupérer les configurations Hadoop existantes
```bash
cd ~/bigdata/tp2-hadoop

docker exec tp2-namenode sh -c 'cat "${HADOOP_CONF_DIR:-$HADOOP_HOME/etc/hadoop}/core-site.xml"' > hive/conf/core-site.xml
docker exec tp2-namenode sh -c 'cat "${HADOOP_CONF_DIR:-$HADOOP_HOME/etc/hadoop}/hdfs-site.xml"' > hive/conf/hdfs-site.xml
docker exec tp4-resourcemanager sh -c 'cat "${HADOOP_CONF_DIR:-$HADOOP_HOME/etc/hadoop}/yarn-site.xml"' > hive/conf/yarn-site.xml

ls -lh hive/conf/
```

#### 4.2. Créer le fichier `hive/conf/hive-site.xml`
```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
    <!-- Répertoire des tables gérées -->
    <property>
        <name>hive.metastore.warehouse.dir</name>
        <value>hdfs://namenode:8020/user/hive/warehouse</value>
    </property>
    <!-- Répertoire des tables externes -->
    <property>
        <name>hive.metastore.warehouse.external.dir</name>
        <value>hdfs://namenode:8020/user/hive/external</value>
    </property>
    <!-- Moteur d'exécution -->
    <property>
        <name>hive.execution.engine</name>
        <value>tez</value>
    </property>
    <!-- Répertoire temporaire dans HDFS -->
    <property>
        <name>hive.exec.scratchdir</name>
        <value>/tmp/hive</value>
    </property>
    <!-- Mode de communication HiveServer2 -->
    <property>
        <name>hive.server2.transport.mode</name>
        <value>binary</value>
    </property>
    <!-- Adresse d'écoute -->
    <property>
        <name>hive.server2.thrift.bind.host</name>
        <value>0.0.0.0</value>
    </property>
    <!-- Port JDBC -->
    <property>
        <name>hive.server2.thrift.port</name>
        <value>10000</value>
    </property>
    <!-- Port de supervision Web -->
    <property>
        <name>hive.server2.webui.port</name>
        <value>10002</value>
    </property>
    <!-- Authentification pédagogique -->
    <property>
        <name>hive.server2.authentication</name>
        <value>NONE</value>
    </property>
    <!-- Exécution avec l'identité du service Hive -->
    <property>
        <name>hive.server2.enable.doAs</name>
        <value>false</value>
    </property>
    <!-- Tables gérées classiques pour le TP -->
    <property>
        <name>hive.create.as.external.legacy</name>
        <value>false</value>
    </property>
    <property>
        <name>hive.create.as.acid</name>
        <value>false</value>
    </property>
    <property>
        <name>hive.create.as.insert.only</name>
        <value>false</value>
    </property>
    <!-- Vérification du schéma des métadonnées -->
    <property>
        <name>hive.metastore.schema.verification</name>
        <value>true</value>
    </property>
</configuration>
```

#### 4.3. Créer le fichier `hive/conf/tez-site.xml`
```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
    <!-- Archive Tez publiée dans HDFS -->
    <property>
        <name>tez.lib.uris</name>
        <value>hdfs://namenode:8020/apps/tez/apache-tez-0.10.5-bin.tar.gz</value>
    </property>
    <!-- Utilisation de l'archive complète -->
    <property>
        <name>tez.use.cluster.hadoop-libs</name>
        <value>false</value>
    </property>
    <!-- Exécution distribuée -->
    <property>
        <name>tez.local.mode</name>
        <value>false</value>
    </property>
    <!-- Mémoire ApplicationMaster -->
    <property>
        <name>tez.am.resource.memory.mb</name>
        <value>1024</value>
    </property>
    <!-- Mémoire d'une tâche Tez -->
    <property>
        <name>tez.task.resource.memory.mb</name>
        <value>1024</value>
    </property>
</configuration>
```

#### 4.4. Vérifier la syntaxe XML des 5 fichiers
```bash
ls -lh hive/conf/
python3 -c 'import glob,xml.etree.ElementTree as E; [E.parse(f) for f in glob.glob("hive/conf/*.xml")]'
```

---

### Étape 5 : Création du fichier Docker Compose Hive (`compose.tp-hive.yaml`)

Créer le fichier `~/bigdata/tp2-hadoop/compose.tp-hive.yaml` avec le contenu complet suivant :

```yaml
services:
  # Base de données des métadonnées Hive
  hive-postgres:
    image: postgres:16
    container_name: tp-hive-postgres
    hostname: hive-postgres
    environment:
      POSTGRES_DB: metastore_db
      POSTGRES_USER: hive
      POSTGRES_PASSWORD: hive_password
    volumes:
      - hive-postgres-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U hive -d metastore_db"]
      interval: 5s
      timeout: 5s
      retries: 20
    networks:
      - hadoop-net
    restart: unless-stopped

  # Service Hive Metastore
  hive-metastore:
    image: apache/hive:4.1.0
    container_name: tp-hive-metastore
    hostname: hive-metastore
    depends_on:
      hive-postgres:
        condition: service_healthy
    environment:
      SERVICE_NAME: metastore
      DB_DRIVER: postgres
      HIVE_CUSTOM_CONF_DIR: /hive_custom_conf
      HADOOP_CONF_DIR: /opt/hive/conf
      TEZ_CONF_DIR: /opt/hive/conf
      SERVICE_OPTS: >-
        -Djavax.jdo.option.ConnectionDriverName=org.postgresql.Driver
        -Djavax.jdo.option.ConnectionURL=jdbc:postgresql://hive-postgres:5432/metastore_db
        -Djavax.jdo.option.ConnectionUserName=hive
        -Djavax.jdo.option.ConnectionPassword=hive_password
    volumes:
      - ./hive/conf:/hive_custom_conf:ro
      - ./hive/lib/postgresql-42.7.8.jar:/opt/hive/lib/postgres.jar:ro
    healthcheck:
      test: ["CMD", "bash", "-c", "echo > /dev/tcp/localhost/9083"]
      interval: 10s
      timeout: 5s
      retries: 30
      start_period: 30s
    networks:
      - hadoop-net
    restart: unless-stopped

  # Service HiveServer2
  hiveserver2:
    image: apache/hive:4.1.0
    container_name: tp-hiveserver2
    hostname: hiveserver2
    depends_on:
      hive-metastore:
        condition: service_healthy
    environment:
      SERVICE_NAME: hiveserver2
      IS_RESUME: "true"
      HIVE_CUSTOM_CONF_DIR: /hive_custom_conf
      HADOOP_CONF_DIR: /opt/hive/conf
      TEZ_CONF_DIR: /opt/hive/conf
      SERVICE_OPTS: >-
        -Dhive.metastore.uris=thrift://hive-metastore:9083
    ports:
      - "127.0.0.1:10000:10000"
      - "127.0.0.1:10002:10002"
    volumes:
      - ./hive/conf:/hive_custom_conf:ro
      - ../tp-hive:/work
    networks:
      - hadoop-net
    restart: unless-stopped

# Volume persistant PostgreSQL
volumes:
  hive-postgres-data:
```

---

### Étape 6 : Validation, démarrage et vérification des services Hive

#### 6.1. Valider la configuration et démarrer
```bash
cd ~/bigdata/tp2-hadoop

# Validation YAML
docker compose -f compose.yaml -f compose.tp4-yarn.yaml -f compose.tp-hive.yaml --profile extension config --services

# Démarrage
docker compose -f compose.yaml -f compose.tp4-yarn.yaml -f compose.tp-hive.yaml --profile extension up -d
docker ps
```
* **Vérification :** S'assurer que les 10 conteneurs permanents sont actifs (4 HDFS, 3 YARN, 3 Hive).

#### 6.2. Vérifier PostgreSQL, Metastore et HiveServer2
```bash
# 1. PostgreSQL
docker exec tp-hive-postgres pg_isready -U hive -d metastore_db
docker exec -it tp-hive-postgres psql -U hive -d metastore_db -c '\dt' -c 'SELECT * FROM "VERSION";'

# 2. Metastore
docker logs --tail 100 tp-hive-metastore
docker exec tp-hive-metastore bash -c 'export HADOOP_CLIENT_OPTS="$SERVICE_OPTS"; schematool -dbType postgres -info'

# 3. HiveServer2
docker logs --tail 100 tp-hiveserver2
```

---

### Étape 7 : Connexion Beeline et tests d'intégration (HDFS & Tez)

#### 7.1. Tester la session Beeline et les propriétés
```bash
docker exec -it tp-hiveserver2 beeline -u "jdbc:hive2://localhost:10000/default" -n hive
```
Dans l'invite Beeline (`0: jdbc:hive2://localhost:10000/default>`) :
```sql
SHOW DATABASES;
SELECT 1;
SELECT VERSION();
SET hive.execution.engine;
SET fs.defaultFS;
SET hive.metastore.uris;
SET hive.metastore.warehouse.dir;
!quit
```

#### 7.2. Préparer les données de test bancaires et les charger dans HDFS
Créer le fichier `~/bigdata/tp-hive/test_transactions.csv` :
```csv
1,RETRAIT,500
2,DEPOT,2000
3,RETRAIT,1000
4,VIREMENT,3000
5,DEPOT,1500
6,VIREMENT,2500
```

Charger le fichier dans HDFS :
```bash
docker exec tp-hiveserver2 cat /work/test_transactions.csv
docker exec tp-hiveserver2 hdfs dfs -mkdir -p /tmp/tp_hive/test_input
docker exec tp-hiveserver2 hdfs dfs -put -f /work/test_transactions.csv /tmp/tp_hive/test_input/
docker exec tp-hiveserver2 hdfs dfs -cat /tmp/tp_hive/test_input/test_transactions.csv
```

#### 7.3. Créer les tables (Externe & Gérée ORC) et exécuter des requêtes Tez
Ouvrir Beeline (`docker exec -it tp-hiveserver2 beeline -u "jdbc:hive2://localhost:10000/default" -n hive`) et exécuter :

```sql
-- 1. Base et table externe
CREATE DATABASE IF NOT EXISTS hive_test;
USE hive_test;

CREATE EXTERNAL TABLE IF NOT EXISTS transactions_test (
    id_transaction INT,
    type_transaction STRING,
    montant DECIMAL(10,2)
)
ROW FORMAT DELIMITED
FIELDS TERMINATED BY ','
STORED AS TEXTFILE
LOCATION '/tmp/tp_hive/test_input';

SELECT * FROM transactions_test ORDER BY id_transaction;

-- 2. Agrégation avec Tez
SET hive.query.results.cache.enabled=false;

SELECT
    type_transaction,
    COUNT(*) AS nombre,
    SUM(montant) AS montant_total
FROM transactions_test
GROUP BY type_transaction
ORDER BY montant_total DESC;

-- 3. Plan d'exécution
EXPLAIN
SELECT type_transaction, SUM(montant)
FROM transactions_test
GROUP BY type_transaction;

-- 4. Table gérée au format ORC
CREATE TABLE IF NOT EXISTS transactions_orc_test (
    id_transaction INT,
    type_transaction STRING,
    montant DECIMAL(10,2)
)
STORED AS ORC;

INSERT OVERWRITE TABLE transactions_orc_test
SELECT id_transaction, type_transaction, montant
FROM transactions_test;

SELECT COUNT(*) FROM transactions_orc_test;
DESCRIBE FORMATTED transactions_orc_test;
```

Vérifier les fichiers ORC écrits dans HDFS depuis Ubuntu :
```bash
docker exec tp-hiveserver2 hdfs dfs -ls -R /user/hive/warehouse/hive_test.db/
```

---

### Étape 8 : Supervision et persistance des métadonnées

#### 8.1. Interfaces Web et CLI YARN
* **HiveServer2 Web UI :** `http://localhost:10002`
* **YARN ResourceManager Web UI :** `http://localhost:8088` (vérifier l'application de type `TEZ`)
* **HDFS NameNode Web UI :** `http://localhost:9870` (explorer `/user/hive/warehouse/`)

Commandes de supervision YARN :
```bash
docker exec tp4-resourcemanager yarn application -list -appStates ALL
# Remplacer APPLICATION_ID par l'identifiant réel :
docker exec tp4-resourcemanager yarn application -status APPLICATION_ID
docker exec tp4-resourcemanager yarn logs -applicationId APPLICATION_ID
```

#### 8.2. Tester la persistance après redémarrage
> **Attention :** Ne jamais utiliser `docker compose down -v` afin de ne pas supprimer les volumes persistants.

```bash
# Arrêt des services Hive uniquement
docker stop tp-hiveserver2 tp-hive-metastore tp-hive-postgres

# Redémarrage
cd ~/bigdata/tp2-hadoop
docker compose -f compose.yaml -f compose.tp4-yarn.yaml -f compose.tp-hive.yaml --profile extension up -d

# Vérification dans Beeline
docker exec -it tp-hiveserver2 beeline -u "jdbc:hive2://localhost:10000/default" -n hive
```
Dans Beeline :
```sql
SHOW DATABASES;
USE hive_test;
SHOW TABLES;
SELECT * FROM transactions_orc_test;
SELECT COUNT(*) FROM transactions_orc_test;
!quit
```

---

### Étape 9 : Scripts d'automatisation

#### 9.1. Script de démarrage (`~/bigdata/tp2-hadoop/start-hive.sh`)
```bash
#!/bin/bash
set -e
cd "$(dirname "$0")"

echo "Demarrage du cluster Hadoop et Hive..."

docker compose \
    -f compose.yaml \
    -f compose.tp4-yarn.yaml \
    -f compose.tp-hive.yaml \
    --profile extension up -d

docker compose \
    -f compose.yaml \
    -f compose.tp4-yarn.yaml \
    -f compose.tp-hive.yaml \
    --profile extension ps
```
Rendre exécutable : `chmod +x ~/bigdata/tp2-hadoop/start-hive.sh`

#### 9.2. Script de connexion Beeline (`~/bigdata/tp2-hadoop/connect-hive.sh`)
*(Complément recommandé pour la section 2.16.2 tronquée dans l'énoncé)*
```bash
#!/bin/bash
set -e
docker exec -it tp-hiveserver2 \
    beeline -u "jdbc:hive2://localhost:10000/default" -n hive
```
Rendre exécutable : `chmod +x ~/bigdata/tp2-hadoop/connect-hive.sh`