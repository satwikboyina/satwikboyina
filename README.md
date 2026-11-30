<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:ff6ec7,50:7c3aed,100:22d3ee&height=200&section=header&text=Satwik%20Boyina&fontSize=56&fontColor=ffffff&animation=twinkling&desc=AI%2FML%20Infrastructure%20%E2%80%A2%20GPU%20Fleets%20%E2%80%A2%20Data%20Engineering&descAlignY=72&descSize=18" alt="Satwik Boyina" width="100%"/>
</p>

<p align="center">
  <a href="https://github.com/satwikboyina">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=2800&pause=700&color=22D3EE&center=true&vCenter=true&width=680&lines=Keeping+GPU+servers+healthy+at+fleet+scale;XID+%E2%86%92+reset+%2F+reseat+%2F+RMA+triage;Redfish+BMC+automation+in+async+Python;Data+pipelines+%E2%80%A2+Spark+%E2%80%A2+Snowflake+%E2%80%A2+Airflow" alt="Typing intro"/>
  </a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/satwik-boyina/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://satwikboyina.github.io"><img src="https://img.shields.io/badge/Portfolio-ff6ec7?style=for-the-badge&logo=githubpages&logoColor=white" alt="Portfolio"/></a>
  <img src="https://img.shields.io/badge/AWS%20Certified-Solutions%20Architect%20%E2%80%A2%20Data%20Engineer-FF9900?style=for-the-badge&logo=amazonwebservices&logoColor=white" alt="AWS certifications"/>
</p>

## 💫 About me

I work on **AI/ML infrastructure**: keeping GPU servers, BMCs and optics healthy, and turning raw hardware signals into clear next actions. Before that I built **data pipelines**: ETL, data warehousing, migrations and dashboards on AWS and Azure. I have a **Master's in Computer Science** from Southern Illinois University Carbondale.

- 🔧 Now building open-source fleet tooling from public NVIDIA, DMTF and IEEE specs
- 🧠 Interested in GPU reliability, HPC networking, and observability
- ⚡ I like small tools with tests and CI that answer "what do I do with this node?"

## 🚀 Featured infrastructure projects

<p align="center">
  <a href="https://github.com/satwikboyina/gpu-fleet-doctor"><img src="https://github-readme-stats.vercel.app/api/pin/?username=satwikboyina&repo=gpu-fleet-doctor&theme=radical&border_color=7c3aed&show_owner=false" alt="gpu-fleet-doctor"/></a>
  <a href="https://github.com/satwikboyina/redfish-fleet-audit"><img src="https://github-readme-stats.vercel.app/api/pin/?username=satwikboyina&repo=redfish-fleet-audit&theme=radical&border_color=22d3ee&show_owner=false" alt="redfish-fleet-audit"/></a>
</p>

### 🩺 [gpu-fleet-doctor](https://github.com/satwikboyina/gpu-fleet-doctor) &nbsp; [![ci](https://github.com/satwikboyina/gpu-fleet-doctor/actions/workflows/ci.yml/badge.svg)](https://github.com/satwikboyina/gpu-fleet-doctor/actions/workflows/ci.yml)

Fault triage for 8-GPU ML servers. It reads NVIDIA XID errors, row-remap and DCGM health, optics DDM trends and InfiniBand counters, then decides **reset, reseat, power-cycle or RMA**, with escalation when a fault comes back.

- Seeded fleet simulator, so every injected fault can be checked against ground truth
- Prometheus exporter and Grafana dashboard, plus a ticket draft for each node that needs action
- `Python` `pytest` `Prometheus` `Grafana` `GitHub Actions`

### 🛰️ [redfish-fleet-audit](https://github.com/satwikboyina/redfish-fleet-audit) &nbsp; [![ci](https://github.com/satwikboyina/redfish-fleet-audit/actions/workflows/ci.yml/badge.svg)](https://github.com/satwikboyina/redfish-fleet-audit/actions/workflows/ci.yml)

Audits and controls a fleet of BMCs over the **DMTF Redfish** API. It checks firmware drift against a golden baseline, thermal and power health using each BMC's own thresholds, and the SEL. It also runs power resets and boot overrides, which are **dry-run by default**.

- Async `httpx` client with timeouts and retries. A timed-out power command is never resent.
- Follows Redfish links instead of hardcoding ids, so the same code fits any vendor's BMC
- CI runs it against real DMTF Redfish-Mockup-Server instances
- `Python` `asyncio` `httpx` `Redfish` `pytest` `GitHub Actions`

## 📊 Data and ML projects

| Project | What it does | Stack |
|---|---|---|
| 🕵️ [Corporate Tax Fraud Detection](https://github.com/satwikboyina/Corporate-Tax-Fraud-Detection) | Flags fraudulent income tax filings with boosting models | Python, XGBoost |
| 🍽️ [Sentiment Analysis](https://github.com/satwikboyina/Sentiment_Analysis) | Sorts restaurant reviews by sentiment and finds topics such as food quality, hygiene and staff | NLTK, spaCy, LSTM, scikit-learn |
| 🛵 [Food Delivery Time](https://github.com/satwikboyina/Food-Delivery) | Predicts delivery time using a Haversine distance feature and regularized regression | scikit-learn, Pandas |
| 📈 [Stock Market Prediction](https://github.com/satwikboyina/Stock-Market-Prediction) | Forecasts stock trends with gradient boosting | LightGBM, Pandas |

<details>
<summary>🎓 <b>Academic projects</b></summary>

- **Hexoskin Vest Data Integration for Human Activity Recognition** (SIU Carbondale, 2024): real-time data collection from the Hexoskin smart vest, fed into HAR models, with plans for data cleaning, feature engineering and EHR compatibility.
- **Energy Efficient Clustering and Routing Protocol for WSNs** (Saveetha Engineering College, 2021): an EECRP protocol simulated in MATLAB that extended network lifetime compared with LEACH.

</details>

## 🛠️ Tech stack

**Infrastructure and observability**<br/>
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![NVIDIA](https://img.shields.io/badge/NVIDIA%20GPUs-76B900?style=for-the-badge&logo=nvidia&logoColor=white)
![Redfish](https://img.shields.io/badge/DMTF%20Redfish-e11d48?style=for-the-badge&logo=serverfault&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

**Languages**<br/>
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-005C84?style=for-the-badge&logo=postgresql&logoColor=white)
![R](https://img.shields.io/badge/R-276DC3?style=for-the-badge&logo=r&logoColor=white)

**Data engineering**<br/>
![Spark](https://img.shields.io/badge/Apache%20Spark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=for-the-badge&logo=databricks&logoColor=white)
![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=for-the-badge&logo=snowflake&logoColor=white)
![Airflow](https://img.shields.io/badge/Apache%20Airflow-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white)
![Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white)
![Hadoop](https://img.shields.io/badge/Hadoop-66CCFF?style=for-the-badge&logo=apachehadoop&logoColor=black)
![NiFi](https://img.shields.io/badge/Apache%20NiFi-728E9B?style=for-the-badge&logo=apache&logoColor=white)
![SSIS](https://img.shields.io/badge/SSIS-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)

**Cloud and databases**<br/>
![AWS](https://img.shields.io/badge/AWS-FF9900?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![GCP](https://img.shields.io/badge/Google%20Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![DynamoDB](https://img.shields.io/badge/DynamoDB-4053D6?style=for-the-badge&logo=amazondynamodb&logoColor=white)

**ML and visualization**<br/>
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=for-the-badge&logo=tableau&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)

## 📈 GitHub stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=satwikboyina&show_icons=true&theme=radical&border_color=ff6ec7&rank_icon=github" alt="GitHub stats" height="170"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=satwikboyina&layout=compact&theme=radical&border_color=7c3aed" alt="Top languages" height="170"/>
</p>
<p align="center">
  <img src="https://streak-stats.demolab.com?user=satwikboyina&theme=radical&border=22d3ee" alt="GitHub streak"/>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/satwikboyina/satwikboyina/output/github-snake-dark.svg"/>
    <img src="https://raw.githubusercontent.com/satwikboyina/satwikboyina/output/github-snake.svg" alt="Contribution snake animation"/>
  </picture>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:22d3ee,50:7c3aed,100:ff6ec7&height=120&section=footer" alt="" width="100%"/>
</p>
