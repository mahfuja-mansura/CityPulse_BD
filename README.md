# CityPulse BD

**An AI-powered urban problem reporting and analysis platform for Bangladesh.**

CityPulse BD is a proposed platform that connects citizens and relevant authorities through structured urban problem reporting and AI-assisted analysis.

The platform aims to help citizens report local urban issues while providing organized information and analytical insights that can support better urban management and decision-making.

## Problem Overview

Urban areas in Bangladesh face challenges such as:

- Waterlogging
- Improper waste disposal
- Damaged roads and infrastructure
- Traffic congestion
- Other location-specific urban issues

Information about these problems can be scattered across different reporting channels. This makes it difficult to identify recurring issues, understand their geographical distribution, and obtain a consolidated picture of urban challenges.

## Proposed Solution

CityPulse BD aims to provide a centralized platform where registered citizens can submit urban problem reports using text descriptions, photographs, and geographical location information.

The collected reports will be organized and analyzed using proposed AI/ML techniques to identify issue categories, recurring problems, geographical hotspots, and trends.

The resulting insights will be accessible to citizens and relevant authorities through appropriate interfaces and dashboards.

## Key Features

### Citizen Platform
- User registration and authentication
- Urban problem reporting
- Photograph and location submission
- Personal report tracking
- Access to relevant public insights

### AI-Assisted Analysis
- Text-based issue classification
- Image-based issue classification
- Recurring issue identification
- Geographical hotspot analysis
- Trend analysis

### Authority Dashboard
- Report monitoring and review
- Report status management
- Geographical and statistical insights
- Data-supported decision-making

*Note: These are proposed features. Their implementation and technical feasibility will be evaluated during development.*

## Technology Stack

| Component | Technology |
|---|---|
| Web Frontend | HTML, CSS, JavaScript |
| Mobile Application | Flutter |
| Backend Language | Python |
| Backend Framework | FastAPI |
| Database | PostgreSQL |
| Geospatial Extension | PostGIS (proposed) |

### Proposed AI/ML Technologies

- **Scikit-learn:** Text classification
- **PyTorch:** Image classification
- **Hugging Face Transformers:** Advanced NLP
- **Sentence Transformers:** Duplicate detection
- **GeoPandas and DBSCAN:** Hotspot analysis
- **Pandas and Statsmodels:** Trend analysis

The AI/ML libraries and geospatial tools will be evaluated during development.

## System Architecture

The proposed system follows a layered architecture:

1. **Frontend:** Web and mobile applications for citizens and an administrative dashboard for authorities.
2. **Backend:** FastAPI-based services for authentication, report management, and communication between system components.
3. **Database and Storage:** PostgreSQL for structured data and storage for uploaded photographs.
4. **AI Processing:** Proposed machine learning components for analyzing submitted reports.
5. **Insights and Visualization:** Interfaces for presenting relevant information to citizens and authorities.

## Geographical Coverage

The project is intended to support reports from multiple cities across Bangladesh.

## Repository Structure

```text
CityPulse_BD/
├── docs/
│   ├── diagrams/
│   └── research/
├── frontend/
├── backend/
├── ai-model/
├── datasets/
├── screenshots/
├── tests/
├── README.md
├── LICENSE
└── .gitignore
```

## Project Status

**Current Stage:** Preliminary planning and research.

The repository currently contains project documentation and the initial project structure. Application development, dataset collection, and AI/ML implementation are planned for subsequent stages.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
