Hi, I'm Rita 👋

I'm a Data Analyst based in Barcelona, originally from Lisbon. I spent 9+ years at bodas.net, first leading the Portugal and Brazil content markets as Content Team Manager and then moving into data analysis. I know how a business asks questions, and I now answer them with SQL and Python.

I'm looking for a Data Analyst role where I can keep growing toward ML/AI Engineering.

## What I work with

- **Analysis:** SQL (MySQL, BigQuery), Python (Pandas), Excel and Google Sheets
- **Data pipelines:** ETL with Python, Pandas and Parquet, medallion architecture
- **Building:** FastAPI, REST APIs, n8n automations, Streamlit dashboards, pytest
- **Learning now:** AI engineering at the Factoría F5 AI Bootcamp (see below)
- **Visualization:** data storytelling with Plotly, Seaborn, Flourish and Canva. Power BI and Tableau (training level)
- **Credentials:** Google Data Analytics Certificate, allWomen Data Analysis Bootcamp
- **Languages:** Portuguese (native), Spanish (C1), English (C1), Catalan (B1)

## Projects

**[Street Guide Data Cleaning](https://github.com/arita-pereira/street-guide-data-cleaning)**

<img src="assets/street_guide_cleaning_flow.png" alt="Street Guide Data Cleaning: data flow" width="700">

My part of Hack the Map, a one-day charity hackathon in Barcelona (November 2026), on the Arrels Fundació challenge. Our team of four built a prototype digital street guide for people experiencing homelessness, and I handled the data cleaning. The guide came from a Jotform Excel export where each volunteer call added a row, so one place could appear several times between 2022 and 2026 under different names. On the real data (not in the repo), my Python script took 145 rows down to 85 unique resources with 237 services, and 49 of them qualify for the public guide. The repo runs on invented sample data with the same problems and needs only the Python standard library.

**[Marketing Campaign Performance: Exploratory Data Analysis](https://github.com/IA-P1-BCN/EDA_project_by_Rita)**

<img src="assets/eda_marketing_flow.png" alt="Marketing Campaign Performance: analysis flow" width="700">

An end-to-end EDA for the Factoría F5 mini datathon, written up as an executive report for a CEO. I asked which channels, audiences and campaign types acquire users most efficiently. The data said none of them do: differences between groups don't survive statistical tests, and the best-performing combinations change completely when the data is split in two. The real finding is a budget leak, where 9.2% of campaigns take 10.9% of the budget and bring 1.3% of conversions. I also documented the dataset's limits in a data quality report. Includes a [live Streamlit dashboard](https://marketing-campaigns-rita.streamlit.app), a bilingual executive report and a tested cleaning pipeline.

**[Preschool Registration in Barcelona](https://github.com/arita-pereira/BC_Final_Project)**

<img src="assets/preschool_bcn_flow.png" alt="Preschool Registration in Barcelona: analysis flow" width="700">

My final project for the allWomen Data Analysis Bootcamp, and a personal one: my son was about to start preschool in Barcelona, so I used public data to understand the P3 pre-registration process. Births in the city fell 27.1% from the 2008 peak to 2023, and P3 places offered fell 17.4% between 2017/18 and 2024/25 (14,056 to 11,605). In 2024/25 there were fewer places than eligible children (11,605 vs 11,975), and the public/private mix depends heavily on the district. Sarrià-Sant Gervasi is mostly private, Sant Martí mostly public. Data from Idescat and Dades Obertes de Catalunya, analysed in Python and presented as a data story with Flourish and Canva. [Live dashboard](https://preschool-bcn-dashboard.streamlit.app) · [Interactive presentation](https://canva.link/b2ulmjp3ocmfc1i) · [PDF version](https://github.com/arita-pereira/BC_Final_Project/blob/main/Final%20Project%20DA%20Bootcamp%20-%20Preschool%20Registration%20in%20Barcelona.pdf)

**[WooCommerce Data Pipeline](https://github.com/arita-pereira/woocommerce-data-pipeline)**

<img src="assets/woocommerce_pipeline_flow.png" alt="WooCommerce Data Pipeline: data flow" width="700">

A daily ETL pipeline in Python and Pandas. It takes raw WooCommerce exports through Bronze, Silver and Gold layers and ends in a star schema ready for Power BI or Tableau. It answers questions about sales, staff productivity and product mix. Sample data included, so you can run it with `python main.py`.

## Currently learning

I'm enrolled in the AI Bootcamp at Factoría F5, where I'm building the engineering side of my profile on top of my analytics background. So far that means:

- Python beyond notebooks: a digital taximeter with a layered architecture, a command-line app and a Flask web app, a REST API, SQLite history, salted password hashing and unit tests ([taxitech-digital-taximeter](https://github.com/arita-pereira/taxitech-digital-taximeter))
- Backend development with FastAPI: a CRUD API and a user management API, built as a team project ([backend](https://github.com/IA-P1-BCN/APIResto_Backend) and [frontend](https://github.com/IA-P1-BCN/APIResto_Frontend)). I was the Scrum Master and also developed features: invoices with CSV export, statistics with caching, error handling, logging and pagination, and Swagger docs for auth
- AI automation workflows with n8n, built as a pair project ([LUSOGIRLS-N8N](https://github.com/IA-P1-BCN/LUSOGIRLS-N8N))
- Writing tests first: pytest for the cleaning code and the dashboard in my EDA project ([EDA_project_by_Rita](https://github.com/IA-P1-BCN/EDA_project_by_Rita))
- Statistical testing before drawing conclusions (Kruskal-Wallis, Bonferroni correction, split-half checks) and Streamlit dashboards to present the results ([EDA_project_by_Rita](https://github.com/IA-P1-BCN/EDA_project_by_Rita))

Coming up in the bootcamp, and what I'll publish here as I finish each one:

- **Data Analysis and ML:** a classification project, an unsupervised learning project, a data pipeline and visualization project, and a data science project with Keras and MLOps
- **Agents, orchestration and multi-agent systems:** an LLM project with agents and RAG, and an orchestration and multi-agent systems project
- **Final project**

## Background

**Data Analyst, Inetum (Feb 2026 to Mar 2026)**
- Built 12 Python (Pandas) pipelines that automate ingestion and transformation of 4 daily data inputs, cutting the analytics team's manual cleaning from 3 hours to 5 minutes a day (97%).
- Structured the outputs into 6 analysis-ready tables for sales performance, inventory, store and channel comparisons, and ML demand-forecasting reports.

**Data Analyst, bodas.net (Jan 2022 to Jan 2024)**
- Found untapped vendor niches through data analysis, such as beach weddings and destination photographers. Targeted prospecting on them raised revenue by 20% and added €1,000+ per new contract.
- Segmented 500+ vendor profiles in SQL using historical and behavioural data, lifting sales-qualified premium conversion by 40% over the previous targeting.
- Cut new vendor onboarding time by 25% in six months by redesigning the process with Customer Support, Sales and Marketing.

**Content Team Manager, bodas.net (Sep 2014 to Jan 2022)**
- Used vendor performance and engagement data to guide growth strategy, contributing to vendor base growth of 367% in Portugal and 208% in Brazil over 8 years.
- Audited 3,000+ vendor storefronts in SQL and fixed inconsistencies, so couples could compare vendors more easily and vendors received better-quality leads.
- Led a team of 5 content specialists.

## Contact

[LinkedIn](https://www.linkedin.com/in/ritaqpereira) · ritaqpereira@gmail.com
