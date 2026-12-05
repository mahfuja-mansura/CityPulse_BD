# System Architecture

## 1. Overview

CityPulse BD is proposed as a citizen reporting and AI-powered urban analysis platform. The system will support both web and mobile applications, allowing registered citizens to report urban problems and access relevant insights.

Authorities will access a separate administrative dashboard to monitor reports and explore analytical information.

## 2. Proposed Architecture Components

### 2.1 Frontend Layer

The frontend will provide interfaces for citizens and authorities.

- Web application for citizens.
- Mobile application for citizens.
- Separate administrative dashboard for authorities.
- Interactive map interface for selecting report locations.
- Reporting form for submitting urban issues.

### 2.2 Backend Layer

The backend will manage communication between the frontend, database, file storage, and AI processing components.

**Selected technologies:**
- Programming language: Python.
- Backend framework: FastAPI.

Proposed responsibilities:

- User registration and authentication.
- Report submission and management.
- API development.
- Data validation and processing.
- Communication with AI components.

### 2.3 Database and File Storage Layer

This layer will store and manage platform information.

Expected data includes:

- User information.
- Urban problem reports.
- Report descriptions.
- Geographical coordinates.
- Uploaded photographs.
- Report status and related information.

PostgreSQL has been selected as the planned relational database. PostGIS will be evaluated for geospatial data management.

### 2.4 AI Processing Layer

The AI processing layer is intended to analyze submitted reports and generate useful information.

Potential capabilities include:

- Text-based issue categorization.
- Image-based issue analysis.
- Identification of recurring urban problems.
- Geographical hotspot analysis.

The final AI capabilities and models will be determined during the research and development phase.

### 2.5 Insights and Visualization Layer

This layer will present analyzed information through dashboards and visualizations.

- Public insights for citizens.
- Analytical dashboards for authorities.
- Geographical distribution of reported problems.
- Visual summaries of recurring urban issues.

## 3. System Workflow

1. A registered citizen accesses the web or mobile application.
2. The citizen submits an urban problem report using a reporting form and map interface.
3. The backend validates and processes the submitted information.
4. Report details and uploaded photographs are stored.
5. The AI processing layer analyzes the available report data.
6. Relevant insights are generated and made available through visualizations.
7. Citizens and authorities access insights according to their permissions.

## 4. Architecture Status

This document describes the proposed system architecture.

Python and FastAPI have been selected for backend development, while PostgreSQL is the planned relational database. PostGIS and the AI/ML components will be evaluated during research and development.

The detailed implementation of the architecture will evolve as the project progresses.
