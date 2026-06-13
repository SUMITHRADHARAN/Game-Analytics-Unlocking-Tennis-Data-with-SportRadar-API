# Game Analytics: Unlocking Tennis Data with SportRadar API 🎾

An end-to-end sports data analytics pipeline designed to extract, transform, and store professional tennis data using the **Sportradar API**, manage it inside a relational **SQL database**, and serve actionable business insights through an interactive **Streamlit dashboard**.

---

## 📌 Project Architecture
The **SportRadar Event Explorer** system simplifies the navigation of massive tournament hierarchies. It converts nested, unstable JSON responses from active sport data feeds into flat, relational database schemas optimized for high-speed analysis.

```text
  [Sportradar API] ──(Python ETL)──> [SQL Database] ──(SQL Queries)──> [Streamlit UI Dashboard]
```

### 💼 Key Business Use Cases
1. **Event Exploration**: Trace tournament paths and competition structures (e.g., ATP Vienna brackets).
2. **Trend Analysis**: Evaluate competition layouts categorized by match types, player gender, and rank tiers.
3. **Performance Insights**: Map specific participant numbers across both singles and doubles brackets.
4. **Resource Support**: Provide historical data tables to event bodies to improve logistics and resource planning.

---

## 🛠️ Technology Stack
* **Programming Core**: Python (Scripting, modular structures, API interfaces)
* **Data Sources**: Sportradar Developer Tennis API Endpoints
* **Database Engine**: MySQL / PostgreSQL
* **Front-End Platform**: Streamlit UI Framework

---

## 📐 Relational Database Schema Design
The relational layer handles three distinct sports data domains across standard normalization guidelines:

### 1. Competitions Domain
* **`Categories`**: Base classification partitions (`category_id` [PK], `category_name`).
* **`Competitions`**: Concrete tournament records (`competition_id` [PK], `competition_name`, `parent_id`, `type`, `gender`, `category_id` [FK]).

### 2. Complexes & Venues Domain
* **`Complexes`**: Master facilities hosting professional events (`complex_id` [PK], `complex_name`).
* **`Venues`**: Target courts inside a specific complex (`venue_id` [PK], `venue_name`, `city_name`, `country_name`, `country_code`, `timezone`, `complex_id` [FK]).

### 3. Competitor Rankings Domain
* **`Competitors`**: Global profiles of active tennis athletes (`competitor_id` [PK], `name`, `country`, `country_code`, `abbreviation`).
* **`Competitor_Rankings`**: Live metrics tracing performance variations (`rank_id` [PK], `rank`, `movement`, `points`, `competitions_played`, `competitor_id` [FK]).

---

## 📊 Embedded SQL Analytics
The system contains specialized analytic queries to uncover patterns from the structural arrays:
* **Tournament Scopes**: Generates count profiles and isolates standalone parent hierarchies vs sub-tier extensions.
* **Geographic Audits**: Computes complex volumes grouped by active timezones and hosting nations.
* **Player Rankings**: Isolates stable seeds (no movement), tracks aggregate regional points, and reveals live table leaders.

---

## 🚀 Interactive Dashboard Features
The front-end web client delivers real-time access to the database layer with custom dashboard modules:
* **KPI Metrics**: Showcases high-level summaries including Total Player Pool, Countries Represented, and Peak Record Points.
* **Search Filters**: Supports dynamic parameters to filter competitors by name, range limits, or active nationality.
* **Country Analytics**: Graphs player density distributions against regional point averages.
* **Live Leaderboards**: Builds responsive tabular breakdowns ranking top performers across tour cycles.

---

## 🔧 Installation & Setup

### 1. Clone the Repository
```bash
git clone https://github.com
cd tennis-data-analytics
```

### 2. Install Required Dependencies
```bash
pip install -r requirements.txt
```

### 3. Setup Local Credentials (`.env`)
Create a file named `.env` in your root project folder to secure database connections and endpoints:
```env
SPORTRADAR_API_KEY="your_secret_api_key"
DB_HOST="localhost"
DB_USER="root"
DB_PASSWORD="your_password"
DB_NAME="tennis_analytics_db"
```

### 4. Run the Initialization & Extraction Pipe
Run your data ingestion script to initialize your tables and call the API endpoints:
```bash
python scripts/ingest_data.py
```

### 5. Launch the Dashboard Application
Boot the Streamlit web engine interface to preview live records:
```bash
streamlit run app.py
```

---

## 📂 Project Directory Structure
```text
├── README.md                 # Detailed deployment handbook
├── requirements.txt          # Library dependencies specification
├── app.py                    # Core Streamlit multi-page interface engine
├── sql/
│   ├── schema.sql            # Table execution declarations with FK bounds
│   └── queries.sql           # Target analytical database queries file
└── scripts/
    ├── database_setup.py     # Automates system table initialization
    └── ingest_data.py        # Connects API endpoints to format raw JSON to rows
```

---

## 📝 Best Practices Adhered To
* **PEP 8 Compliance**: Code blocks feature uniform layout patterns, comments, and spacing rules.
* **Robust Error Handling**: Outfitted with dedicated `try-except` wrappers to isolate API rate drops or database key constraints safely.
* **Modular Design**: Separates the UI views from extraction files to keep maintenance costs minimal.

---

## 🏁 Conclusion
The **Game Analytics: Unlocking Tennis Data** project serves as a comprehensive roadmap for transforming raw, unorganized live sports data feeds into structured business intelligence. By resolving the problem of nested JSON parsing through a normalized relational database schema, the application effectively bridges the gap between raw data collection and user-centric data analysis. 

The resulting Streamlit web application addresses core operational objectives:
* It provides sports analysts and organizations with structured, high-speed visibility into tournament and competitor hierarchies.
* It demonstrates practical proficiency in building complete, scalable ETL pipelines using Python and robust SQL querying.
* It proves that interactive, low-latency reporting dashboards can seamlessly scale to empower stakeholders with real-time, data-driven decisions.
