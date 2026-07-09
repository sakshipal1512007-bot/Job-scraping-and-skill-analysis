# 🚀 **Job Scraping & Skill Analysis Project** > Web scraping, NLP skill extraction, and visualization of job market trends

## 🔍 Overview
This project demonstrates **web scraping, text cleaning, and skill frequency analysis** using Python.  
It extracts job postings (title, company, location, posted date, skills) from a sample job board, cleans the data, and visualizes the most in-demand skills by city.

## 🛠️ Tech Stack & Tools

| Category        | Tools / Libraries                                                                 |
|-----------------|-----------------------------------------------------------------------------------|
| **Programming** | Python                                                                            |
| **Web Scraping**| Requests, BeautifulSoup                                                           |
| **Data Handling**| Pandas                                                                           |
| **Visualization**| Matplotlib, Seaborn, WordCloud                                                   |
| **NLP**         | spaCy (for skill extraction)                                                      |
| **Data Export** | CSV (Pandas `to_csv`)                                                             |
| **Environment** | Jupyter Notebook, VS Code                                                         |


## 🚀 Features
- Scrapes job listings from structured HTML pages
- Extracts key fields: **Job Title, Company, Location, Posted Date, Skills**
- Implements **keyword + NLP skill extraction**
- Performs **frequency analysis** of skills
- Visualizes results with bar plots, word clouds, heatmaps, and trend graphs

## 📊 Sample Visualizations
![Bar Chart](images/skills_bar.png)
![Word Cloud](images/wordcloud.png)
![Heatmap](images/heatmap.png)

## 📝 How to Run
```bash
git clone https://github.com/## 📝 How to Run
```bash
git clone https://github.com/sakshipal1512007-bot/job-scraping-analysis.git
cd job-scraping-analysis
pip install -r requirements.txt
jupyter notebook JobScraping.ipynb


---

### 7. Insights
```markdown
## 📈 Insights
- Python appeared in 10 job postings, making it the most in-demand skill in this dataset.
- SQL and Machine Learning are also frequently requested in analyst roles.
- Skill demand varies by **city and company type**.
## 🎯 Resume Impact
- Built an **end-to-end data pipeline** for job market analysis
- Delivered **actionable insights** on skill demand trends
- Showcased **data visualization** for professional reporting


## 🔮 Future Work
- Extend scraping to **real job boards** using Selenium
- Add **interactive dashboards** with Power BI / Tableau
- Automate scraping with **Airflow or Cron jobs**
