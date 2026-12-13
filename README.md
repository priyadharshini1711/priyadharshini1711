<h1 align="center">Hi 👋, I'm Priyadharshini Balaji</h1>
<h3 align="center">AI/ML Engineer · MLOps & LLMOps Engineer · Databricks · Generative AI</h3>

<p align="center">
  <a href="https://github.com/priyadharshini1711">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1000&color=0E75B6&center=true&vCenter=true&width=720&lines=AI%2FML+%26+MLOps+Engineer;Databricks+%7C+MLflow+%7C+Apache+Spark+%7C+Delta+Lake;Generative+AI+%7C+LLMs+%7C+RAG+%7C+AI+Agents;Shipping+ML+models+from+notebook+to+production" alt="AI/ML Ops Engineer | Databricks | MLflow | Generative AI | LLMOps" />
  </a>
</p>

<p align="left"> <img src="https://komarev.com/ghpvc/?username=priyadharshini1711&label=Profile%20views&color=0e75b6&style=flat" alt="priyadharshini1711" /> </p>

<p align="center"> <a href="https://github.com/ryo-ma/github-profile-trophy"><img width="100%" src="https://github-trophies.vercel.app/?username=priyadharshini1711&theme=flat&column=8&margin-w=8&no-frame=false&rank=SECRET,SSS,SS,S,AAA,AA,A,B,C" alt="priyadharshini1711 GitHub trophies" /></a> </p>

## 🧠 About Me

I'm a full-time **AI/ML Engineer** specializing in **MLOps and LLMOps**. I build and run the platforms that take **machine learning models and Generative AI (LLM) applications** from experiment to production — reliably, reproducibly and at scale — with **Databricks** at the center of my day-to-day work.

- 🔭 I'm currently working on **production MLOps & LLMOps on the Databricks Lakehouse** — MLflow, Unity Catalog, Model Serving, Delta Lake
- 🤖 Background in **AI architecture** — **Generative AI, Copilot-style assistants and enterprise AI solutions**
- 🌱 I'm currently learning **AI agents, agent evaluation, MCP (Model Context Protocol) & LLM observability**
- 💬 Ask me about **Databricks, MLflow, Spark, MLOps, RAG, LLMs, Python**
- 🏅 **Databricks Academy – Generative AI Fundamentals** accredited
- 📍 Based in **Bengaluru, India**
- ⚡ Fun fact **I think I am an anti-nerd** (who now spends her days tuning ML pipelines 😄)

## 🛠️ What I Work On

| Area | Keywords |
|---|---|
| ⚙️ **MLOps** | ML pipelines, CI/CD/CT for ML, model registry, model versioning, experiment tracking, feature store, model monitoring, data & concept drift detection, automated retraining, reproducible training, champion/challenger, A/B testing, shadow & canary deployments |
| 🧱 **Databricks Lakehouse** | Databricks, MLflow, Unity Catalog, Delta Lake, Delta Live Tables (DLT), Databricks Workflows / Jobs, Databricks Asset Bundles (DABs), Databricks SDK & REST API, Model Serving, Feature Engineering in Unity Catalog, Mosaic AI, AI Gateway, Vector Search, Lakehouse Monitoring, Medallion architecture (bronze/silver/gold) |
| 🤖 **Generative AI & LLMOps** | Large Language Models (LLMs), Retrieval-Augmented Generation (RAG), chunking & embedding strategies, hybrid search & re-ranking, AI agents & tool calling, Model Context Protocol (MCP), prompt engineering & versioning, LLM-as-a-judge evaluation, guardrails, PII redaction, LLM tracing & observability, token cost & latency optimization, fine-tuning (LoRA / PEFT), LangChain, LangGraph, Hugging Face Transformers |
| 📊 **Machine Learning** | supervised & unsupervised learning, deep learning, NLP, computer vision, time-series forecasting, classification & regression, PyTorch, TensorFlow, scikit-learn, XGBoost, LightGBM, hyperparameter tuning (Optuna / Hyperopt), distributed training, model explainability (SHAP), model evaluation |
| 🗄️ **Data Engineering** | Apache Spark / PySpark, Spark SQL, Structured Streaming, ETL/ELT, batch & streaming pipelines, Change Data Capture (CDC), Apache Kafka, Apache Airflow, Parquet, data quality & validation (Great Expectations), data lineage & governance |
| ☁️ **Cloud & Platform** | AWS (S3, SageMaker, Lambda, ECR, EKS), Azure (Azure ML, Azure OpenAI, AKS, ADLS), GCP, Docker, Kubernetes, Helm, Terraform (Infrastructure as Code), GitHub Actions, Azure DevOps, Jenkins, Argo |
| 🚀 **Model Serving & APIs** | real-time & batch inference, REST APIs with FastAPI, model containerization, autoscaling, GPU inference, ONNX, quantization, caching, rate limiting, secrets management |
| 📡 **Observability & Reliability** | Prometheus, Grafana, structured logging, alerting, SLOs for ML services, model performance dashboards, inference tables, cost monitoring, incident response |
| 🧪 **Engineering Practices** | Python packaging, pytest, unit & integration tests for ML, pre-commit, linting (ruff / black), type hints, code review, Git branching strategies, documentation |

## 🔄 How I Ship ML

```text
 Sources ─▶ Ingestion (Kafka / Auto Loader) ─▶ Delta Lake (Bronze ▶ Silver ▶ Gold)
                                                         │
                                         Data Quality Checks & Lineage (Unity Catalog)
                                                         │
                                                         ▼
          Feature Engineering (PySpark) ─▶ Feature Store ─▶ Training & Tuning (MLflow tracking)
                                                         │
                                                         ▼
                     Model Registry (Unity Catalog) ─▶ CI/CD (GitHub Actions / Asset Bundles)
                                                         │
                                                         ▼
          Model Serving / Batch Inference ─▶ Monitoring & Drift Detection ─▶ Automated Retraining
                                                         ▲                          │
                                                         └──────────────────────────┘
```

## 🧩 LLM Application Stack

```text
 User ─▶ API (FastAPI) ─▶ Guardrails ─▶ Agent / Orchestrator (LangGraph) ─▶ Tools & MCP Servers
                                              │
                               Retriever (Vector Search + re-ranking) ◀─ Embeddings ◀─ Chunked Docs
                                              │
                                              ▼
                        LLM (via AI Gateway) ─▶ Tracing & Evaluation (MLflow) ─▶ Feedback Loop
```

## 📐 Principles I Build By

- ♻️ **Reproducibility first** — every model is traceable to its code, data version, parameters and environment
- 🤖 **Automate the path to production** — CI/CD/CT, infrastructure as code, no manual deployments
- 📏 **Measure before you ship** — offline evaluation, LLM-as-a-judge, and online monitoring for every release
- 🔐 **Governance by default** — access control, lineage and auditability through Unity Catalog
- 💸 **Cost-aware ML** — right-sized clusters, autoscaling, caching and token budgets for LLM workloads

## 🔭 Currently Exploring

- 🕸️ Multi-agent systems and agent evaluation frameworks
- 🔌 Model Context Protocol (MCP) servers for tool-using AI agents
- 🧪 Compound AI systems and LLM evaluation pipelines
- ⚡ LLM inference optimization — quantization, batching, speculative decoding
- 📊 LLM observability, tracing and cost governance at scale

<h3 align="left">Connect with me:</h3>
<p align="left">
<a href="https://www.linkedin.com/in/bpriyadharshini/" target="blank"><img align="center" src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/master/src/images/icons/Social/linked-in-alt.svg" alt="https://www.linkedin.com/in/bpriyadharshini/" height="30" width="40" /></a>
<a href="https://www.hackerrank.com/priyaprem08" target="blank"><img align="center" src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/master/src/images/icons/Social/hackerrank.svg" alt="https://www.hackerrank.com/priyaprem08" height="30" width="40" /></a>
<a href="https://leetcode.com/priya_1708/" target="blank"><img align="center" src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/master/src/images/icons/Social/leet-code.svg" alt="https://leetcode.com/priya_1708/" height="30" width="40" /></a>
<a href="https://auth.geeksforgeeks.org/user/priya%20dharshini%2011/profile" target="blank"><img align="center" src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/master/src/images/icons/Social/geeks-for-geeks.svg" alt="https://auth.geeksforgeeks.org/user/priya%20dharshini%2011/profile" height="30" width="40" /></a>
</p>

<h3 align="left">🧱 Data & ML Platform:</h3>
<p align="left">
<a href="https://www.databricks.com/" target="_blank" rel="noreferrer"> <img src="https://cdn.simpleicons.org/databricks" alt="Databricks" title="Databricks" width="40" height="40"/> </a>
<a href="https://mlflow.org/" target="_blank" rel="noreferrer"> <img src="https://cdn.simpleicons.org/mlflow" alt="MLflow" title="MLflow" width="40" height="40"/> </a>
<a href="https://spark.apache.org/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/apachespark/apachespark-original.svg" alt="Apache Spark" title="Apache Spark / PySpark" width="40" height="40"/> </a>
<a href="https://delta.io/" target="_blank" rel="noreferrer"> <img src="https://cdn.simpleicons.org/delta" alt="Delta Lake" title="Delta Lake" width="40" height="40"/> </a>
<a href="https://parquet.apache.org/" target="_blank" rel="noreferrer"> <img src="https://cdn.simpleicons.org/apacheparquet" alt="Apache Parquet" title="Apache Parquet" width="40" height="40"/> </a>
<a href="https://airflow.apache.org/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/apacheairflow/apacheairflow-original.svg" alt="Apache Airflow" title="Apache Airflow" width="40" height="40"/> </a>
<a href="https://kafka.apache.org/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/apachekafka/apachekafka-original.svg" alt="Apache Kafka" title="Apache Kafka" width="40" height="40"/> </a>
<a href="https://www.snowflake.com/" target="_blank" rel="noreferrer"> <img src="https://cdn.simpleicons.org/snowflake" alt="Snowflake" title="Snowflake" width="40" height="40"/> </a>
<a href="https://wandb.ai/" target="_blank" rel="noreferrer"> <img src="https://cdn.simpleicons.org/weightsandbiases" alt="Weights & Biases" title="Weights & Biases" width="40" height="40"/> </a>
<a href="https://dvc.org/" target="_blank" rel="noreferrer"> <img src="https://cdn.simpleicons.org/dvc" alt="DVC" title="DVC - Data Version Control" width="40" height="40"/> </a>
<a href="https://onnx.ai/" target="_blank" rel="noreferrer"> <img src="https://cdn.simpleicons.org/onnx" alt="ONNX" title="ONNX" width="40" height="40"/> </a>
</p>

<h3 align="left">🤖 Machine Learning & Generative AI:</h3>
<p align="left">
<a href="https://www.python.org" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/python/python-original.svg" alt="Python" title="Python" width="40" height="40"/> </a>
<a href="https://pytorch.org/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/pytorch/pytorch-original.svg" alt="PyTorch" title="PyTorch" width="40" height="40"/> </a>
<a href="https://www.tensorflow.org" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/tensorflow/tensorflow-original.svg" alt="TensorFlow" title="TensorFlow" width="40" height="40"/> </a>
<a href="https://keras.io/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/keras/keras-original.svg" alt="Keras" title="Keras" width="40" height="40"/> </a>
<a href="https://scikit-learn.org/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/scikitlearn/scikitlearn-original.svg" alt="scikit-learn" title="scikit-learn" width="40" height="40"/> </a>
<a href="https://huggingface.co/" target="_blank" rel="noreferrer"> <img src="https://cdn.simpleicons.org/huggingface" alt="Hugging Face" title="Hugging Face Transformers" width="40" height="40"/> </a>
<a href="https://www.langchain.com/" target="_blank" rel="noreferrer"> <img src="https://cdn.simpleicons.org/langchain" alt="LangChain" title="LangChain" width="40" height="40"/> </a>
<a href="https://www.langchain.com/langgraph" target="_blank" rel="noreferrer"> <img src="https://cdn.simpleicons.org/langgraph" alt="LangGraph" title="LangGraph" width="40" height="40"/> </a>
<a href="https://www.anthropic.com/" target="_blank" rel="noreferrer"> <img src="https://cdn.simpleicons.org/anthropic" alt="Anthropic Claude" title="Anthropic Claude" width="40" height="40"/> </a>
<a href="https://gemini.google.com/" target="_blank" rel="noreferrer"> <img src="https://cdn.simpleicons.org/googlegemini" alt="Google Gemini" title="Google Gemini" width="40" height="40"/> </a>
<a href="https://github.com/features/copilot" target="_blank" rel="noreferrer"> <img src="https://cdn.simpleicons.org/githubcopilot" alt="GitHub Copilot" title="GitHub Copilot" width="40" height="40"/> </a>
<a href="https://ollama.com/" target="_blank" rel="noreferrer"> <img src="https://cdn.simpleicons.org/ollama" alt="Ollama" title="Ollama (local LLMs)" width="40" height="40"/> </a>
<a href="https://qdrant.tech/" target="_blank" rel="noreferrer"> <img src="https://cdn.simpleicons.org/qdrant" alt="Qdrant" title="Qdrant vector database" width="40" height="40"/> </a>
<a href="https://docs.pydantic.dev/" target="_blank" rel="noreferrer"> <img src="https://cdn.simpleicons.org/pydantic" alt="Pydantic" title="Pydantic" width="40" height="40"/> </a>
<a href="https://pandas.pydata.org/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/pandas/pandas-original.svg" alt="pandas" title="pandas" width="40" height="40"/> </a>
<a href="https://numpy.org/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/numpy/numpy-original.svg" alt="NumPy" title="NumPy" width="40" height="40"/> </a>
<a href="https://matplotlib.org/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/matplotlib/matplotlib-original.svg" alt="Matplotlib" title="Matplotlib" width="40" height="40"/> </a>
<a href="https://opencv.org/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/opencv/opencv-original.svg" alt="OpenCV" title="OpenCV" width="40" height="40"/> </a>
<a href="https://jupyter.org/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/jupyter/jupyter-original.svg" alt="Jupyter" title="Jupyter" width="40" height="40"/> </a>
<a href="https://streamlit.io/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/streamlit/streamlit-original.svg" alt="Streamlit" title="Streamlit" width="40" height="40"/> </a>
<a href="https://developer.nvidia.com/cuda-toolkit" target="_blank" rel="noreferrer"> <img src="https://cdn.simpleicons.org/nvidia" alt="NVIDIA CUDA" title="NVIDIA CUDA / GPUs" width="40" height="40"/> </a>
</p>

<h3 align="left">☁️ Cloud, DevOps & MLOps Infrastructure:</h3>
<p align="left">
<a href="https://aws.amazon.com" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/amazonwebservices/amazonwebservices-original.svg" alt="AWS" title="Amazon Web Services" width="40" height="40"/> </a>
<a href="https://azure.microsoft.com/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/azure/azure-original.svg" alt="Azure" title="Microsoft Azure" width="40" height="40"/> </a>
<a href="https://cloud.google.com/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/googlecloud/googlecloud-original.svg" alt="Google Cloud" title="Google Cloud Platform" width="40" height="40"/> </a>
<a href="https://www.docker.com/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/docker/docker-original.svg" alt="Docker" title="Docker" width="40" height="40"/> </a>
<a href="https://kubernetes.io/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/kubernetes/kubernetes-original.svg" alt="Kubernetes" title="Kubernetes" width="40" height="40"/> </a>
<a href="https://www.terraform.io/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/terraform/terraform-original.svg" alt="Terraform" title="Terraform (IaC)" width="40" height="40"/> </a>
<a href="https://github.com/features/actions" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/githubactions/githubactions-original.svg" alt="GitHub Actions" title="GitHub Actions (CI/CD)" width="40" height="40"/> </a>
<a href="https://azure.microsoft.com/products/devops" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/azuredevops/azuredevops-original.svg" alt="Azure DevOps" title="Azure DevOps" width="40" height="40"/> </a>
<a href="https://www.jenkins.io" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/jenkins/jenkins-original.svg" alt="Jenkins" title="Jenkins" width="40" height="40"/> </a>
<a href="https://argoproj.github.io/" target="_blank" rel="noreferrer"> <img src="https://cdn.simpleicons.org/argo" alt="Argo" title="Argo CD / Argo Workflows" width="40" height="40"/> </a>
<a href="https://prometheus.io/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/prometheus/prometheus-original.svg" alt="Prometheus" title="Prometheus" width="40" height="40"/> </a>
<a href="https://grafana.com/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/grafana/grafana-original.svg" alt="Grafana" title="Grafana" width="40" height="40"/> </a>
<a href="https://fastapi.tiangolo.com/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/fastapi/fastapi-original.svg" alt="FastAPI" title="FastAPI (model serving APIs)" width="40" height="40"/> </a>
<a href="https://flask.palletsprojects.com/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/flask/flask-original.svg" alt="Flask" title="Flask" width="40" height="40"/> </a>
<a href="https://www.linux.org/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/linux/linux-original.svg" alt="Linux" title="Linux" width="40" height="40"/> </a>
<a href="https://www.gnu.org/software/bash/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/bash/bash-original.svg" alt="Bash" title="Bash" width="40" height="40"/> </a>
<a href="https://git-scm.com/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/git/git-original.svg" alt="Git" title="Git" width="40" height="40"/> </a>
</p>

<h3 align="left">🗄️ Databases & Languages:</h3>
<p align="left">
<a href="https://www.postgresql.org" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/postgresql/postgresql-original.svg" alt="PostgreSQL" title="PostgreSQL" width="40" height="40"/> </a>
<a href="https://www.mysql.com/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/mysql/mysql-original.svg" alt="MySQL" title="MySQL" width="40" height="40"/> </a>
<a href="https://www.mongodb.com/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/mongodb/mongodb-original.svg" alt="MongoDB" title="MongoDB" width="40" height="40"/> </a>
<a href="https://redis.io/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/redis/redis-original.svg" alt="Redis" title="Redis" width="40" height="40"/> </a>
<a href="https://www.elastic.co" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/elasticsearch/elasticsearch-original.svg" alt="Elasticsearch" title="Elasticsearch" width="40" height="40"/> </a>
<a href="https://www.sqlalchemy.org/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/sqlalchemy/sqlalchemy-original.svg" alt="SQLAlchemy" title="SQLAlchemy" width="40" height="40"/> </a>
<a href="https://www.java.com" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/java/java-original.svg" alt="Java" title="Java" width="40" height="40"/> </a>
<a href="https://www.typescriptlang.org/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/typescript/typescript-original.svg" alt="TypeScript" title="TypeScript" width="40" height="40"/> </a>
<a href="https://reactjs.org/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/react/react-original.svg" alt="React" title="React" width="40" height="40"/> </a>
<a href="https://code.visualstudio.com/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/vscode/vscode-original.svg" alt="VS Code" title="VS Code" width="40" height="40"/> </a>
</p>

<h3 align="left">📈 GitHub Stats:</h3>

<p><img align="left" src="https://github-readme-stats.vercel.app/api/top-langs?username=priyadharshini1711&show_icons=true&locale=en&layout=compact" alt="priyadharshini1711 top languages" /></p>

<p>&nbsp;<img align="center" src="https://github-readme-stats.vercel.app/api?username=priyadharshini1711&show_icons=true&locale=en" alt="priyadharshini1711 GitHub stats" /></p>

<p><img align="center" src="https://streak-stats.demolab.com/?user=priyadharshini1711" alt="priyadharshini1711 GitHub streak" /></p>

---

<p align="center">
<sub>🔎 <b>Topics:</b> AI Engineer · ML Engineer · MLOps Engineer · LLMOps · AI/ML Ops · Databricks · MLflow · Apache Spark · PySpark · Delta Lake · Delta Live Tables · Unity Catalog · Mosaic AI · Model Serving · Feature Store · Model Monitoring · Drift Detection · Generative AI · LLM · RAG · AI Agents · MCP · LLM Evaluation · LangChain · LangGraph · Hugging Face · PyTorch · TensorFlow · scikit-learn · XGBoost · Python · FastAPI · Kubernetes · Docker · Terraform · CI/CD · AWS · Azure · GCP · Data Engineering · Bengaluru, India</sub>
</p>
