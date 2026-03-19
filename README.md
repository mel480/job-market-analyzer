# Job Market Skill Gap Analyzer

An NLP-based system that analyzes 20,000+ real LinkedIn job postings to identify in-demand skills, discover job market clusters, and visualize skill relationships.

## Key Findings
- **Excel, SQL and Python** are the top 3 most demanded skills across all job postings
- **6 distinct job clusters** were discovered using unsupervised K-Means clustering
- **Python + SQL** is the most common skill pair, appearing together in 312 job postings
- **AWS dominates** cloud skills, appearing more than Azure and GCP combined

## Features
- Skill extraction from 20,000+ job descriptions using NLP
- K-Means clustering to discover job market segments
- Skill co-occurrence network graph
- Top skills bar chart with percentage breakdown

## Tech Stack
- **Python** — pandas, numpy, scikit-learn, nltk, matplotlib, networkx
- **NLP** — TF-IDF vectorization, stopword removal, regex cleaning
- **ML** — K-Means clustering, elbow method
- **Visualization** — matplotlib, networkx

## How to Run
```bash
git clone https://github.com/YOUR_USERNAME/job-market-analyzer
cd job-market-analyzer
python3 -m venv venv
source venv/bin/activate
pip install pandas numpy scikit-learn nltk matplotlib seaborn networkx jupyter
jupyter notebook
```

## Dataset
LinkedIn Job Postings 2023-2024 from Kaggle (123,849 job postings)

## Visualizations
### Top 20 Most In-Demand Skills
![Top Skills](top_skills.png)

### Job Market Clusters
![Clusters](clusters.png)

### Skill Co-Occurrence Network
![Skill Network](skill_network.png)
