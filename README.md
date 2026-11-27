# Football Transfer Market Analytics with Spark

# 1. Introduction  

European football clubs rely on large amounts of data when making recruitment and transfer  decisions. This project develops a cloud-based big data analytics application using the public  football dataset, covering players, appearances, valuations, transfers, clubs, games, and  competitions. Player recruitment involves significant financial risk. Since market value is only an estimate, clubs  need data-driven evidence to support better recruitment and transfer decisions. 

The analysis focuses on the European Top Five leagues from 2020 to 2025. 

The project  investigates four questions: 

1. What is the correlation between attackers’ market value and attacking performance? 
2. To what extent do summer and winter transfer windows differ in transfer activity and  transfer fees? 
3. How does player market value change with age across different positions? 
4. How does transfer money flow between the European Top Five leagues? 

The dataset contains millions of records across eight related tables. Traditional single-machine  processing can become slow and memory-intensive due to repeated joins and window functions,  with limited scalability. Cloud computing addresses these limits by allowing Spark to scale  processing, HDFS to provide reliable distributed storage, and Docker to create a reproducible  environment. GCP also allows resources to be stopped when not in use to reduce cost.

------

# 2. Key Findings

Analysis of European Top Five leagues (Premier League, LaLiga, Bundesliga, Serie A, Ligue 1), seasons 2020–2025: 10,734 matches and 326,283 player appearances.

|      | Question                                 | Finding                                                      |
| ---- | ---------------------------------------- | ------------------------------------------------------------ |
| 1    | Market value vs attacking performance    | Moderate positive correlation (r ≈ 0.52) between attackers' market value and goal contributions per 90 minutes, but higher market value does not always mean proportionally better performance. |
| 2    | Summer vs winter transfer windows        | The summer window is both busier and pricier: 2,764 paid transfers vs 606 in winter (about 4.6x), with a median fee of €5.0M vs €3.6M (about 39% higher). |
| 3    | Market value across age and position     | Median market value, relative to each player's own career peak, peaks at age 26 for midfielders, 27 for attackers and defenders, and 29 for goalkeepers. |
| 4    | Transfer money flows between the leagues | The Premier League was a net buyer in all six seasons (cumulative net spend ≈ €4.1B). Bundesliga and Ligue 1 were net sellers in every season; LaLiga and Serie A in five of six. The Premier League paid ≈ €6.1B in fees to the other four leagues while receiving ≈ €2.0B from them. |

**Notes on method**

- Q1 uses each attacker's latest valuation before the end of each season; Q3 expresses value as a share of the player's career-peak valuation.
- Q2 counts transfers with a fee above zero into Top Five clubs; summer is June–September and winter is January–February. 2020 may be distorted by COVID-related window changes.
- Q4 counts only paid transfers where both clubs were in a Top Five league in that season.

![Q3](images/Q3.png)

![Q4](images/Q4.png)

------

# 3. **System Architecture**  

A cloud-based big data analytics project for INFS3208 using **Google Cloud Platform, Docker/Docker Compose, Apache Spark, HDFS, PySpark, Spark SQL, Jupyter Notebook, and Matplotlib**.

![structure.png](images/structure.png)

Cloud architecture and analytical workflow. Users access Jupyter Notebook through a browser.  The PySpark driver submits jobs to the Spark Master, which schedules two Spark Workers to  process Transfermarkt data stored in HDFS. Within the notebook, the data is preprocessed,  analysed using Spark SQL, and visualised with Matplotlib to produce the final insights and  conclusions

---

# 4. Deployment Guide

## 4.1 Final Architecture

The deployed environment contains:

- 1 × Jupyter Notebook container
- 1 × Spark Master
- 2 × Spark Workers
- 1 × HDFS NameNode
- 3 × HDFS DataNodes

The notebook uses:

```text
Jupyter
   ↓
Spark Master
   ↓
Spark Worker 1 + Spark Worker 2
   ↓
HDFS
```

---

## 4.2 Create the GCP VM

Create an Ubuntu VM in Google Cloud Compute Engine.

Recommended minimum:

- 4 vCPU
- 8 GB RAM
- 30+ GB disk

Open the following ports in the GCP firewall:

| Port | Purpose |
|---|---|
| 8888 | Jupyter Notebook |
| 8080 | Spark Master UI |
| 8081 | Spark Worker 1 UI |
| 8082 | HDFS NameNode UI |
| 8083 | Spark Worker 2 UI |
| 7077 | Spark Master RPC |
| 9000 | HDFS RPC |

---

## 4.3 Install Docker and Docker Compose

Connect to the VM with SSH and make sure your Docker and Docker Compose are installed.

Check Docker:

```bash
docker --version
```

Check Docker Compose v2:

```bash
docker compose version
```

---

## 4.4 Clone the Repository

Run:

```bash
git clone https://github.com/bytejc-code/football-transfer-market-analytics.git

cd football-transfer-market-analytics
```

---

## 4.5 Prepare the Dataset

Download the following data files from https://github.com/dcaribou/transfermarkt-datasets and put them under `nbs/`

```text
players.csv
appearances.csv
player_valuations.csv
transfers.csv
games.csv
club_games.csv
clubs.csv
competitions.csv
```

---

## 4.6 Fix Jupyter Folder Permissions

The Jupyter container normally runs as user `jovyan` with UID 1000.

Run:

```bash
sudo chown -R 1000:100 nbs
sudo chmod -R u+rwX nbs
```

------

## 4.7 Start the Containers

Start all containers:

```bash
docker compose up -d
```

Check the running containers:

```bash
docker ps
```

You should see:

```text
jupyternb
spark-master
spark-worker-1
spark-worker-2
namenode
datanode1
datanode2
datanode3
```

------

## 4.8 Verify the Spark Cluster

Open the Spark Master UI:

```text
http://external_IP:8080
```

The page should show **2 workers**.

---

## 4.9 Upload the CSV Files to HDFS

First check that the NameNode can see the files mounted from `nbs`:

```bash
docker exec namenode ls /input
```

Create the HDFS folder:

```bash
docker exec namenode hdfs dfs -mkdir -p /transfermarkt/raw
```

Upload the CSV files:

```bash
docker exec namenode bash -c 'hdfs dfs -put -f /input/*.csv /transfermarkt/raw/'
```

Verify the files:

```bash
docker exec namenode hdfs dfs -ls -h /transfermarkt/raw
```

Expected files include:

```text
players.csv
appearances.csv
player_valuations.csv
transfers.csv
games.csv
club_games.csv
clubs.csv
competitions.csv
```

---

## 4.10 Verify HDFS in the Browser

Open:

```text
http://external_IP:8082
```

This is mapped to the NameNode web interface.

---

## 4.11 Open Jupyter Notebook

Get the Jupyter URL or token:

```bash
docker logs jupyternb
```

Open:

```text
http://external_IP:8888/lab?token=YOUR_TOKEN
```

Then open:

```text
Football_Transfer_Market_Analytics.ipynb
```

---

## 4.12 Run the Notebook

Run the notebook from the first cell to the last cell.

------

# 5. Project Files

Main files:

```text
README.md
docker-compose.yml
Football_Transfer_Market_Analytics.ipynb
```

Main dataset files:

```text
players.csv
appearances.csv
player_valuations.csv
transfers.csv
games.csv
club_games.csv
clubs.csv
competitions.csv
```

The football dataset is publicly available from:

```text
https://github.com/dcaribou/transfermarkt-datasets
```

