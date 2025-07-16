**# Tableau Architecture**

1. Tableau has a highly scalable, n-tier client-server architecture that serves mobile clients, web clients, and desktop-installed software.

2. Tableau Desktop is the authoring and publishing tool that is used to create shared views on Tableau Server.

3. Tableau Server is an enterprise-class business analytics platform to level up thousands of clients. Tableau Server presents powerful mobile- and browser-based analytics and workings among a company’s presented data strategy and security protocols.

**Tableau Architecture [Overview](https://data-flair.training/blogs/tableau-architecture/):**
+-------------------------------------------------------------+
|                   Client Layer (Frontend)                   |
|-------------------------------------------------------------|
|                      Tableau Desktop
|                        Tableau Web  
|                      Tableau Mobile  
|                       Tableau Prep 
+-------------------------------------------------------------+

                           ⇅

+-------------------------------------------------------------+

|                  Server Layer (Middle Tier)                 |
|-------------------------------------------------------------|
| Tableau Server / Tableau Online                             |
|   - Application Server (VizPortal)                          |
|   - VizQL Server                                            |
|   - Data Server                                             |
|   - Backgrounder                                            |
|   - Repository (PostgreSQL - pgsql / repository)            |
|   - Gateway                                                 |
|   - Cache Server                                            |
+-------------------------------------------------------------+

                           ⇅

+-------------------------------------------------------------+
|                  Data Layer (Backend)                       |
|-------------------------------------------------------------|
|   - RDBMS (SQL Server, Oracle, MySQL, etc.)                 |
|   - Cloud (Snowflake, Google BigQuery, AWS Redshift, etc.) |
|   - Excel, CSV, Google Sheets, etc.                         |
|   - Tableau Extracts (.hyper files)                         |
+-------------------------------------------------------------+

Components of Tableau Architecture:-[Source site](https://www.guru99.com/tableau-architecture.html)

**1. Client Layer (Front-End)**
This is where users interact with Tableau:

* Tableau Desktop: Authoring tool for dashboards, reports, and data connections.

* Tableau Web: Web interface (in Tableau Server/Online) for viewing or editing dashboards.

* Tableau Mobile: App-based dashboard access on iOS and Android.

* Tableau Prep: Data preparation tool for cleaning, shaping, and combining data.

**2. Server Layer (Application & Analytics Engine)**
This is the core of Tableau Server/Online. It manages authentication, interactivity, scheduling, and data processing.

1. Application Server (VizPortal):
Handles user authentication, session management, and permissions.

Serves web pages, dashboard metadata, and content browsing.

2. VizQL Server :
Converts user actions into VizQL (Visualization Query Language).

Translates user interactions into optimized SQL and renders charts.

Sends visual results back to the client (not raw data).

3. Data Server:
Manages data source metadata, connections, extracts, and published sources.

Handles data blending and security.

4. Backgrounder
Runs scheduled tasks: extract refreshes, subscriptions, alerts, and flows.

Executes Tableau Prep Conductor jobs (data prep workflows).

5. Gateway
The load balancer in Tableau.

Routes requests to appropriate components (VizQL, App Server, etc.)

6. Cache Server
Speeds up dashboard loads by caching data query results.

Reduces load on backend databases.

**3. Data Layer (Data Sources / Connectors)**
Tableau connects to a wide variety of live or extracted data sources.

1. Live Connections:
Tableau directly queries the underlying database in real time.

Examples: Oracle, MySQL, SQL Server, Redshift, BigQuery.

2. Extracts (.hyper):
In-memory data snapshots created by Tableau.

Faster performance, especially for large datasets.

3. Files:
Excel, CSV, PDF, JSON, Google Sheets, spatial files.

4.Web Data Connectors (WDC):
Connects to REST APIs (e.g., Salesforce, Facebook, custom services).
