<img src="assets/banner.svg" alt="Padmapriya Venkatesh, machine learning engineering and data science" width="100%">

## Hi, I'm Padmapriya 👋

I'm an MS Data Science student at NYU's Center for Data Science (class of 2027), working toward machine learning engineering and data science roles. The part of ML I enjoy most comes after the notebook: getting a model served, watching it for drift, explaining its decisions, and retraining it when the data changes.

Right now I'm a Research Assistant at the NYU Infant Action Lab, where I build a config driven ETL pipeline that merges 40+ years of infant body-measurement studies into one ML-ready dataset. Before NYU, I worked as a Data Analyst at Shri Lakshmi Narayana Industries in Nagpur, after completing a BTech in Computer Science with an AI/ML specialization at SRM Institute of Science and Technology.

I'm open to ML engineering and data science opportunities. If something here interests you, I'd love to hear from you at **px451@nyu.edu**.

<img src="assets/lifecycle.svg" alt="My projects mapped to the ML lifecycle: data, model, serve, monitor, automate" width="100%">

## Featured projects

<a href="https://github.com/10padmapriya/GRPO-Credit-assignment"><img src="assets/grpo-credit.svg" alt="Step-Level Credit for GRPO" width="100%"></a>

With a teammate, I tested whether rewarding each reasoning step works better than rewarding only the final answer. It did not reliably help at the training length. It did help on longer problems, mostly because the model finished more answers.

<a href="https://github.com/ArmanSam17/Benchmark-Cartography"><img src="assets/benchmark-cartography.svg" alt="Benchmark Cartography" width="100%"></a>

With a teammate, I used 150 LLMs to flag MMLU answer keys that are likely wrong, and to see how they affect leaderboard rankings. [Try the interactive tool](https://armansam17.github.io/Benchmark-Cartography/).

<a href="https://github.com/10padmapriya/criteo-causal-uplift"><img src="assets/ad-incrementality.svg" alt="Ad Incrementality A/B Test" width="100%"></a>

A full A/B test analysis in SQL and Python. It includes why the adjusted estimate moved and why comparing exposed with unexposed users misleads.

<a href="https://github.com/10padmapriya/churn-prediction-Model"><img src="assets/churn-dashboard.svg" alt="Churn Prediction Dashboard" width="100%"></a>

<details>
<summary><b>See the architecture</b></summary>

```mermaid
flowchart LR
    A[Customer data] --> B[Feature engineering + SMOTE]
    B --> C[LogReg vs XGBoost vs LightGBM]
    C --> D[Cost tuned Logistic Regression]
    D --> E[SHAP explanations]
    D --> F[FastAPI service in Docker]
    F --> G[React dashboard]
    F --> H[PSI drift monitoring]
    I[GitHub Actions CI/CD, 92 tests] -.-> F
```

</details>

<!-- When the repo has code, wrap this image in <a href="https://github.com/10padmapriya/Visual-Search-Pipeline-model"> ... </a> -->
<img src="assets/visual-search.svg" alt="Visual Search Pipeline" width="100%">

<details>
<summary><b>See the architecture</b></summary>

```mermaid
flowchart LR
    A[44K images] --> B[CLIP ViT B/32 encoder]
    B --> C[FAISS HNSW index]
    Q[User query] --> E[CLIP encoder]
    E --> C
    C --> D[Top candidates]
    D --> F[Cross encoder reranking]
    F --> G[Streamlit results]
```

</details>

<!-- When the repo is public, wrap this image in <a href="https://github.com/10padmapriya/REPO_NAME"> ... </a> -->
<img src="assets/agentic-assistant.svg" alt="Agentic Churn Assistant" width="100%">

<!-- When the repo is public, wrap this image in <a href="https://github.com/10padmapriya/REPO_NAME"> ... </a> -->
<img src="assets/book-recommender.svg" alt="Book Recommendation System" width="100%">

<!-- When the repo is public, wrap this image in <a href="https://github.com/10padmapriya/REPO_NAME"> ... </a> -->
<img src="assets/dbo-package.svg" alt="Dung Beetle Optimization package" width="100%">

## More on my GitHub

* [Customer Segmentation and Pricing Strategy](https://github.com/10padmapriya/Customer-Segmentation-Pricing-Strategy)
* [Diabetic Retinopathy Detection](https://github.com/10padmapriya/Diabetic-Retinopathy-Detection-and-Classification-): ResNet50 transfer learning, 0.904 quadratic weighted kappa on 3,662 retinal images

## Toolbox

Python, SQL, scikit learn, XGBoost, PyTorch, Hugging Face, DuckDB, D3.js, SHAP, FastAPI, Docker, GitHub Actions, LangGraph, FAISS, CLIP, Dagster, Spark, Streamlit, React

## Get in touch

📫 px451@nyu.edu | 🌐 [Portfolio](https://10padmapriya.github.io/portfolio) | 💼 [LinkedIn](https://linkedin.com/in/padmapriya-venkatesh-6476891a6)
