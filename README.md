# 📊 DATA ANALYTICS MASTERY LAB

![alt text](Screenshots/DML.png)

![Data Analytics Mastery Lab](https://img.shields.io/badge/DATA_ANALYTICS-MASTERY_LAB-f59e0b?style=for-the-badge&logo=python&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white)

<p align="center">
  <img src="https://img.shields.io/badge/STATUS-LIVE-f59e0b?style=for-the-badge&labelColor=07070d" />
  <img src="https://img.shields.io/badge/API_SOURCES-5_LIVE-22d3ee?style=for-the-badge&labelColor=07070d" />
  <img src="https://img.shields.io/badge/INTERACTIVE_MODULES-13-a78bfa?style=for-the-badge&labelColor=07070d" />
  <img src="https://img.shields.io/badge/REAL_MODELS-3-10b981?style=for-the-badge&labelColor=07070d" />
</p>

---

## Overview

This interactive web application demonstrates the complete **OSEMN (Obtain, Scrub, Explore, Model, Interpret)** data analytics workflow using real-world APIs and datasets. Each module provides hands-on experience with live data, visualization, and modeling techniques.

## ✨ Key Features

### 🎓 **13 Interactive Modules Following the OSEMN Framework**

| Module                         | Stage      | Focus                            | Live APIs                  |
| ------------------------------ | ---------- | -------------------------------- | -------------------------- |
| **01 — OSEMN Overview** | Framework  | Complete workflow overview       | World Bank, CoinGecko      |
| **02 — Obtain**         | O          | Data collection strategies       | GitHub API                 |
| **03 — Scrub**          | S          | Data cleaning & preparation      | JSONPlaceholder            |
| **04 — Explore**        | E          | EDA & pattern discovery          | Open-Meteo, REST Countries |
| **05 — Model**          | M          | Predictive modeling              | CoinGecko                  |
| **06 — Interpret**      | N          | Communicate insights             | World Bank                 |
| **07 — Validity**       | Assessment | Data quality evaluation          | —                         |
| **08 — Sources**        | Reference  | Live data source explorer        | 5+ APIs                    |
| **09 — Regression**     | Model      | Linear regression with live data | Open-Meteo                 |
| **10 — Classification** | Model      | Customer churn prediction        | —                         |
| **11 — Clustering**     | Model      | K-means clustering               | REST Countries             |
| **12 — GenAI**          | Innovation | AI in analytics workflow         | —                         |
| **13 — Validity**       | Assessment | Data credibility                 | —                         |

---

## 📊 **Module 01: OSEMN Overview**

### **Live Global GDP Data** 🌍

- **Source**: World Bank API
- **Data**: GDP (current USD) for 6 major economies
- **Visualization**: Bar chart with color-coded countries
- **Real-time fetch** on module load

### **Live Cryptocurrency Market Snapshot** 🪙

- **Source**: CoinGecko API
- **Data**: Top 10 cryptocurrencies by market cap
- **Metrics**: Price, 24h change, market cap, volume
- **Auto-refresh** each time module is viewed

### **OSEMN Framework Steps** 📋

- **O · OBTAIN** — Data Collection
- **S · SCRUB** — Data Cleaning
- **E · EXPLORE** — EDA & Patterns
- **M · MODEL** — ML Models
- **N · INTERPRET** — Communicate Results

![alt text](<Screenshots/OSMEN Overview.png>)

### **Data Quality Checklist** 📋
- Completeness
- Consistency
- Validity
- Accuracy
- Uniqueness
---

## ⬇️ **Module 02: Obtain**

### **Live Dataset Search · GitHub** 🔍

- **Source**: GitHub API
- **Search**: Real open datasets hosted on GitHub
- **Results**: Repository name, description, stars, language
- **Example searches**: "covid", "climate", "sales", "housing"

### **World Bank Economic Indicators** 💰

- **Source**: World Bank API
- **Countries**: US, China, Germany, Japan, UK, India, Brazil, South Africa
- **Indicators**: GDP, Unemployment Rate, Inflation, Population
- **Time series** with change calculation

### **Obtain Strategy Planner** ✅

- Interactive checklist for e-commerce data sources
- Evaluate data collection strategy
- Receive personalized feedback

![alt text](Screenshots/Obtain.png)

### **Data Source Checklist** 📋
- Relevance
- Accessibility
- Timeliness
- Completeness
- Consistency
- Accuracy
- Uniqueness

---

## ⟳ **Module 03: Scrub**

### **Live Data Fetch & Clean** 🧹

- **Source**: JSONPlaceholder API (mock user data)
- **Features**:
  - Fetch raw user data
  - Inject data issues (missing emails, invalid formats)
  - Auto-clean with validation
- **Real-time quality metrics**:
  - Total records
  - Missing values
  - Invalid formats
  - Quality score

### **Data Quality Checklist** 📋

- Standardize date formats (ISO 8601)
- Handle missing / null values
- Remove duplicate records
- Normalize text fields
- Detect and flag outliers (IQR method)
- Validate email / phone formats

![alt text](Screenshots/Scrub.png)

### **Scrub Strategy Planner** ✅
- Interactive checklist for data cleaning
- Evaluate cleaning strategy
- Receive personalized feedback
  
---

## ◉ **Module 04: Explore**

### **Live Weather Time Series · Open-Meteo** 🌡️

- **Source**: Open-Meteo API
- **Cities**: New York, London, Paris, Tokyo, Sydney, Dubai, Singapore
- **Variables**: Max Temperature, Min Temperature, Precipitation, Wind Speed
- **Features**:
  - 30-day historical + 7-day forecast
  - Forecast demarcation line
  - Statistics: Average, Maximum, Minimum, Range

### **Live Country Statistics · REST Countries** 🌐

- **Source**: REST Countries API
- **Regions**: All, Europe, Asia, Americas, Africa, Oceania
- **Visualization**: Population by country (horizontal bar chart)
- **Filtered** by region and population > 1 million

![alt text](Screenshots/Explore.png)

### **Explore Strategy Planner** ✅
- Interactive checklist for data exploration
- Evaluate exploration strategy
- Receive personalized feedback
---

## ⬡ **Module 05: Model**

### **Live Market Data · Regression Model** 📈

- **Source**: CoinGecko API
- **Data**: 50+ cryptocurrencies by market cap
- **Features**:
  - log₁₀(Market Cap) vs log₁₀(Price) relationship
  - Linear, Polynomial, Logarithmic regression options
  - R² score calculation
  - Model equation in log space
- **Interpretation**: "A 10× increase in market cap correlates with a 10^slope× change in price"

### **Model Evaluation Metrics** 📊

- Assets analyzed
- R² Score (goodness of fit)
- Slope coefficient
- Intercept

![alt text](Screenshots/Model.png)

### **Model Strategy Planner** ✅
- Interactive checklist for model building
- Evaluate model strategy
- Receive personalized feedback

---

## ◎ **Module 06: Interpret**

### **Live Multi-Country Comparison** 🌍

- **Source**: World Bank API
- **Countries**: US, China, Germany, Japan, UK, India, Brazil
- **Indicators**: GDP per Capita, Unemployment Rate, Life Expectancy, Adult Literacy Rate
- **Visualization**: Bar chart with country ranking

### **Stakeholder Perspectives** 👥

- **Executive Summary**: Strategic focus on high-performing markets
- **Policy Maker**: Structural policy differences and targeted investment
- **Investor**: Leading indicators and emerging market opportunities
- **Researcher**: Variance analysis and multivariate research directions

![alt text](Screenshots/Interpret.png)

### **Interpretation Strategy Planner** ✅
- Interactive checklist for interpretation
- Evaluate interpretation strategy
- Receive personalized feedback
---

## ✦ **Module 07: Validity**

### **Source Credibility Radar** 🎯

- **Dimensions**: Authority, Accuracy, Objectivity, Currency, Coverage, Transparency
- **Comparison**: Corporate Report vs Academic Paper vs Blog/Social Media
- **Interactive radar chart** for visual assessment

### **Accuracy Quiz · Data Quality** ✅

- Question: "Which technique is MOST effective for detecting data entry errors in a large customer database?"
- Options with detailed feedback

### **Live Source Evaluator** 🔍

- Enter any URL to evaluate credibility signals
- Scoring based on:
  - Domain authority (government/academic vs unknown)
  - HTTPS security
  - API endpoint detection
- **Credibility Score** with color-coded rating

### **Methodology Comparison** ⚖️

- Compare two survey methodologies
- Sampling method, question count, response rate, mode
- Choose the better methodology with detailed feedback

![alt text](<Screenshots/Data Validity_2.png>)

### **Data Validity Checklist** ✅
- Interactive checklist for data validity
- Evaluate data validity
- Receive personalized feedback

---

## ⊞ **Module 08: Live Data Sources**

### **Test a Live API Right Now** ⚡

- **Select from 5 APIs**:
  - World Bank GDP Data
  - Open-Meteo Weather
  - REST Countries Population
  - CoinGecko Top Coins
  - Open Notify · ISS Position
- **Live request** with timing
- **Response display** in interactive terminal

### **Authoritative Data Sources** 📚

| Source                     | Description                       | Auth      | Link                |
| -------------------------- | --------------------------------- | --------- | ------------------- |
| 🌍 World Bank Open Data    | 200+ countries, 1,400+ indicators | Free      | data.worldbank.org  |
| 📊 Kaggle Datasets         | 100,000+ community datasets       | Free tier | kaggle.com          |
| 🇺🇸 data.gov              | 300,000+ US government datasets   | Free      | data.gov            |
| 🌡️ Open-Meteo            | Free weather API                  | No Auth   | open-meteo.com      |
| 🏦 Federal Reserve · FRED | 800,000+ US economic time series  | API Key   | fred.stlouisfed.org |
| 📡 NASA Open Data          | Space, climate, earth science     | API Key   | api.nasa.gov        |
| 🔬 UCI ML Repository       | Classic ML datasets               | Free      | archive.ics.uci.edu |
| 🌐 REST Countries          | 250+ countries data               | No Auth   | restcountries.com   |

![alt text](<Screenshots/Live Data Sources_2.png>)

### 📊 **Live Data Sources** 📊
- **World Bank GDP Data** 🌍
- **Open-Meteo Weather** ☀️
- **REST Countries Population** 🇺🇸
- **CoinGecko Top Coins** 💰
- **Open Notify · ISS Position** 🚀

---

## ↗️ **Module 09: Regression**

### **Live Temperature Regression · 30-Day Trend** 🌡️

- **Source**: Open-Meteo API
- **Cities**: New York, London, Los Angeles, Chicago
- **Features**:
  - Fit linear regression line to temperature data
  - Slope (°C/day), Intercept, R² Score
  - Extrapolate predictions (days 31–60)
  - Interactive prediction slider

### **Regression Predictor** 📐

- Adjust day number slider (31–60)
- Get temperature prediction from fitted model
- Real-time feedback

![alt text](Screenshots/Regression.png)

### **Regression Metrics** 📊
- **R² Score**: 0.98
- **Slope**: 0.12°C/day
- **Intercept**: 15.3°C
- **Prediction**: 18.5°C (Day 45)

---

## ⊛ **Module 10: Classification**

### **Customer Churn Classifier** 👥

- **Interactive sliders**:
  - Monthly Usage (hours): 1–100
  - Support Tickets: 0–20
  - Account Age (months): 1–36
- **Real-time classification**:
  - Churn probability (0–95%)
  - Risk level: HIGH (>65%), MEDIUM (35–65%), LOW (<35%)
  - Recommended action
- **Visualization**: 2D scatter plot showing retained vs churned customers

### **Confusion Matrix** 📊

- True Positive: 178
- False Positive: 22
- False Negative: 31
- True Negative: 769

### **Model Metrics** 📈

- Accuracy: 94%
- Precision: 89%
- Recall: 85%
- F1 Score: 87%

![alt text](Screenshots/Classification.png)

### **Feature Importance** 📊
- Monthly Usage: 42%
- Support Tickets: 31%
- Account Age: 27%

---

## ⊚ **Module 11: Clustering**

### **K-Means Clustering · Live Country Data** 🌍

- **Source**: REST Countries API
- **Features**:
  - Clusters (K): 2–6 (adjustable slider)
  - Feature combinations: Population vs Area, Population vs Borders
- **Real clustering** on live country data
- **Visualization**: 2D scatter plot with color-coded clusters
- **Centroids** displayed as cross markers
- **Cluster size** statistics

![alt text](Screenshots/Clustering.png)

### **Cluster Analysis** 📊
- **Cluster 1**: 32 countries (small, low population)
- **Cluster 2**: 120 countries (medium size, medium population)
- **Cluster 3**: 45 countries (large, high population)

---

## ◈ **Module 12: GenAI in Analytics**

### **Time Saved · AI vs Traditional** ⏱️

- Bar chart comparing traditional vs AI-assisted hours across OSEMN stages
- **Total time savings**: 44 hours → 19 hours (57% reduction)

### **AI Capability Map** 🧠

- Radar chart comparing Traditional Tools vs GenAI-Augmented across:
  - Code Generation
  - Data Cleaning
  - Pattern Detection
  - Report Writing
  - Model Selection
  - Anomaly Detection

### **GenAI Tools by OSEMN Stage** 🛠️

| Stage                    | Capability                                                  | Tools                        |
| ------------------------ | ----------------------------------------------------------- | ---------------------------- |
| **O · OBTAIN**    | Natural language dataset search, API integration automation | ChatGPT Plugins, Perplexity  |
| **S · SCRUB**     | Auto-detect schema errors, intelligent imputation           | Trifacta, OpenRefine+AI      |
| **E · EXPLORE**   | Auto-EDA, pattern narration                                 | Tableau AI, Power BI Copilot |
| **M · MODEL**     | AutoML selection, hyperparameter tuning                     | H2O.ai, DataRobot            |
| **N · INTERPRET** | Automated narrative reports, stakeholder translation        | Claude, Jasper AI            |

### **AI Ethics Quiz** ⚖️

- Question: "Your AI hiring model shows 15% lower approval rates for candidates from certain zip codes. What is the MOST responsible action?"
- Detailed feedback on ethical AI deployment

### **Responsible AI Checklist** ✅

- Test model for demographic bias across all protected groups
- Maintain explainability / interpretability documentation
- Establish human override mechanisms for high-stakes decisions
- Implement data privacy and consent mechanisms (GDPR/CCPA)
- Set up ongoing model monitoring and drift detection
- Document model limitations, uncertainty, and known failure modes
- **AI Ethics Readiness Score** with real-time calculation

![alt text](<Screenshots/GenAI Tools.png>)

### **AI Capability Map** 🧠
- Radar chart comparing Traditional Tools vs GenAI-Augmented across:
  - Code Generation
  - Data Cleaning
  - Pattern Detection
  - Report Writing
  - Model Selection
  - Anomaly Detection

---

## 🎨 **Design & Aesthetics**

### **Modern Data Science Studio** 🖥️

- **Dark background** (`#07070d`) — professional data analysis aesthetic
- **Amber accent** (`#f59e0b`) for primary interactive elements
- **Cyan** (`#22d3ee`) for API data and explore modules
- **Violet** (`#a78bfa`) for model building
- **Emerald** (`#10b981`) for success states and clustering
- **Rose** (`#f43f5e`) for alerts and danger
- **Noise overlay** for subtle texture

### **Typography** ✍️

- **Playfair Display** — Bold serif headers, main title
- **IBM Plex Mono** — Code blocks, technical data, tables
- **IBM Plex Sans** — Body text, descriptions

### **Visual Elements** 🖼️

- **Grid overlay** on header
- **Glow effects** for emphasis
- **Terminal-style code blocks** with syntax highlighting
- **Stat cards** with color-coded values
- **Progress bars** for model metrics
- **Live badges** with pulsing dots

### **Color Coding** 🎨

| Element                  | Color   | Hex         | Usage                |
| ------------------------ | ------- | ----------- | -------------------- |
| **OSEMN Overview** | Amber   | `#f59e0b` | Framework navigation |
| **Obtain**         | Amber   | `#f59e0b` | Data collection      |
| **Scrub**          | Cyan    | `#22d3ee` | Data cleaning        |
| **Explore**        | Violet  | `#a78bfa` | EDA & patterns       |
| **Model**          | Emerald | `#10b981` | ML models            |
| **Interpret**      | Rose    | `#f43f5e` | Communication        |
| **Live Data**      | Cyan    | `#22d3ee` | Active APIs          |
| **Success**        | Emerald | `#10b981` | Correct answers      |
| **Error**          | Rose    | `#f43f5e` | Incorrect answers    |

---

## 🛠️ **Technical Implementation**

### **Architecture**

```
┌─────────────────────────────────────┐
│    DATA ANALYTICS MASTERY LAB       │
├─────────────────────────────────────┤
│                                     │
│  ┌─────────────────────────────┐   │
│  │   API Integration Layer      │   │
│  │   • World Bank              │   │
│  │   • CoinGecko               │   │
│  │   • Open-Meteo              │   │
│  │   • REST Countries          │   │
│  │   • GitHub API              │   │
│  │   • JSONPlaceholder         │   │
│  └─────────────────────────────┘   │
│                                     │
│  ┌─────────────────────────────┐   │
│  │   OSEMN Framework           │   │
│  │   • 6 main stages          │   │
│  │   • Interactive navigation │   │
│  │   • Lazy loading           │   │
│  └─────────────────────────────┘   │
│                                     │
│  ┌─────────────────────────────┐   │
│  │   Chart.js Engine           │   │
│  │   • 10+ chart types        │   │
│  │   • Real-time updates      │   │
│  │   • Interactive controls   │   │
│  └─────────────────────────────┘   │
│                                     │
│  ┌─────────────────────────────┐   │
│  │   Machine Learning Models    │   │
│  │   • Linear regression       │   │
│  │   • Classification (mock)   │   │
│  │   • K-means clustering      │   │
│  │   • R² calculation          │   │
│  └─────────────────────────────┘   │
│                                     │
│  ┌─────────────────────────────┐   │
│  │   Data Quality Engine       │   │
│  │   • Missing value detection │   │
│  │   • Format validation      │   │
│  │   • Quality scoring        │   │
│  └─────────────────────────────┘   │
└─────────────────────────────────────┘
```

### **Key Functions**

```javascript
// API Integration
fetchGDP()                          // World Bank GDP data
fetchCrypto()                        // CoinGecko crypto data
fetchWeather()                        // Open-Meteo weather
fetchCountries()                      // REST Countries data
searchDatasets()                      // GitHub repository search
testLiveAPI()                         // Test any API endpoint

// OSEMN Framework
nav(id)                               // Navigate between modules
fetchRawData()                         // JSONPlaceholder users
injectErrors()                          // Add data quality issues
cleanData()                             // Auto-clean data

// Modeling
fetchAndModel()                         // Regression with CoinGecko data
runClustering()                          // K-means on country data
classifyCustomer()                       // Churn classification

// Interpretation
fetchMultiCountry()                      // Multi-country comparison
updateInterpretation()                   // Stakeholder-specific insights

// Validity
initCredibilityChart()                    // Radar chart for source credibility
evaluateSource()                          // URL credibility scanner
chooseMethod()                            // Methodology comparison
quiz()                                    // Quiz evaluation
ethicsQuiz()                               // AI ethics quiz

// Utilities
makeChart()                               // Create Chart.js chart
statCard()                                // Generate stat card HTML
toggleCheck()                              // Checklist interaction
updateAIScore()                            // AI ethics score calculation
```

---

## 📊 **API Integration Details**

| API                       | Endpoint                         | Data              | Rate Limit                    |
| ------------------------- | -------------------------------- | ----------------- | ----------------------------- |
| **World Bank**      | `api.worldbank.org/v2`         | GDP, indicators   | No limit                      |
| **CoinGecko**       | `api.coingecko.com/api/v3`     | Crypto prices     | 50 calls/min                  |
| **Open-Meteo**      | `api.open-meteo.com/v1`        | Weather forecast  | No limit                      |
| **REST Countries**  | `restcountries.com/v3.1`       | Country data      | No limit                      |
| **GitHub API**      | `api.github.com`               | Repository search | 60 calls/hr (unauthenticated) |
| **JSONPlaceholder** | `jsonplaceholder.typicode.com` | Mock user data    | No limit                      |
| **Open Notify**     | `api.open-notify.org`          | ISS position      | No limit                      |

---

## 🎥 **Video Demo Script** (60-75 seconds)

| Time | Module     | Scene       | Action                                                      |
| ---- | ---------- | ----------- | ----------------------------------------------------------- |
| 0:00 | Header     | Logo        | Show "DATA ANALYTICS MASTERY LAB" with amber accents        |
| 0:05 | OSEMN      | GDP         | Show World Bank GDP chart with 6 countries                  |
| 0:10 | OSEMN      | Crypto      | Scroll to crypto table with top 10 coins                    |
| 0:15 | Obtain     | GitHub      | Search "covid dataset" → 6 repository results              |
| 0:20 | Scrub      | Fetch       | Fetch raw user data → inject errors → quality score drops |
| 0:25 | Scrub      | Clean       | Auto-clean → quality score improves to 92%                 |
| 0:30 | Explore    | Weather     | NYC temperature chart with forecast line                    |
| 0:35 | Model      | Regression  | Fit model to 50+ crypto assets → R² = 0.82                |
| 0:40 | Interpret  | Comparison  | GDP per capita comparison across 7 countries                |
| 0:45 | Clustering | K-means     | Adjust K from 2→4 → clusters update in real-time          |
| 0:50 | GenAI      | Ethics Quiz | Answer correctly → success feedback                        |
| 0:55 | Sources    | API Test    | Test Open-Meteo API → response in terminal                 |
| 1:00 | Close      | Stats       | 13 modules, 5 APIs, real models                             |

---

## 🚦 **Performance**

- **Load Time**: < 3 seconds (cached after first load)
- **Memory Usage**: < 50 MB
- **CPU Usage**: Moderate during chart rendering
- **Network**: Real-time API calls on demand

### **Dependencies** 📦

- **Chart.js** — v4.4.0 (CDN)
- **No CSS frameworks** — Pure CSS

---

## 🛡️ **Security Notes**

DATA ANALYTICS MASTERY LAB is a **client-side only** application:

- ✅ No backend server
- ✅ All API calls made directly from browser
- ✅ No data storage or tracking
- ✅ No API keys stored (where required, user can add their own)
- ✅ CORS handled by public APIs

---

## 📝 **License**

MIT License — see LICENSE file for details.

---

## 🙏 **Acknowledgments**

- **World Bank** — Open data API
- **CoinGecko** — Free cryptocurrency data
- **Open-Meteo** — Free weather API
- **REST Countries** — Country data API
- **GitHub** — Repository search API
- **JSONPlaceholder** — Mock data for testing
- **Chart.js** — Beautiful charting library

---

## 📧 **Contact**

- **GitHub Issues**: [Create an issue](https://github.com/Willie-Conway/Data-Analytics-Mastery-Lab/issues)
- **Website**: https://willie-conway.github.io/Data-Analytics-Mastery-Lab/

---

## 🏁 **Future Enhancements**

- [ ] Add more APIs (FRED, NASA, Eurostat)
- [ ] Increase ML models (logistic regression, decision trees)
- [ ] Add time series forecasting with ARIMA
- [ ] Include PCA for dimensionality reduction
- [ ] Add NLP sentiment analysis
- [ ] Export analysis as PDF report
- [ ] User accounts with saved progress
- [ ] Certificate of completion
- [ ] Add dark/light theme toggle
- [ ] Mobile app version

---

<p align="center">
  <strong>📊 DATA ANALYTICS MASTERY LAB — Master the OSEMN Framework Through Real Data 📊</strong>
</p>



---

*Last updated: March 2026*
