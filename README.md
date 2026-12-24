# Awesome-Enterprise-Integration-Hub

## Top Enterprise Integration Hub Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on iPaaS & Workflow Automation, Enterprise Service Buses (ESBs), ELT/ETL Data Connectors, Change Data Capture (CDC), API Gateways & Event-Driven Streaming Hubs*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Enterprise Integration Hubs**. These platforms, integration runtimes, and connector engines unify disparate SaaS applications, cloud data warehouses, legacy ERPs (SAP, Oracle, NetSuite), databases, and REST/GraphQL/EDI APIs—orchestrating event-driven workflows, automated ELT pipelines, log-based Change Data Capture (CDC), schema transformations, and API-led connectivity.



**Examples** include Palantir Foundry Integration Hub (Data Connection & HyperAuto), Workato, MuleSoft Anypoint Platform, Boomi Enterprise Platform, Fivetran, Airbyte Cloud, Tray.ai (Tray.io), SnapLogic, Informatica Intelligent Data Management Cloud (IDMC), and Celigo (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, full-featured open-source iPaaS & workflow automation suites (n8n, Activepieces, Kestra, Windmill, Automatisch), enterprise integration frameworks & ESBs (Apache Camel, Apache NiFi, WSO2 Micro Integrator), ELT & CDC engines (Airbyte, dlt, Debezium, Apache SeaTunnel, Redpanda Connect), and API/event gateways (Kong, Apache APISIX, Apache Kafka) — ideal for integration architects, enterprise developers, data engineers, and platform teams.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Description | Starting Price | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Palantir Integration Hub (Data Connection & HyperAuto)](https://palantir.com)** | Enterprise integration hub automating ERP/SAP, JDBC, REST, and IoT ingestion with software-defined data integration (HyperAuto), ontology mapping, and bi-directional operational writebacks. | Custom enterprise contracts (multi-million/yr); usage-based compute-seconds for developer accounts | Developer/sandbox tier (`build.palantir.com`) for prototyping & low-volume API testing; 1-to-5-day hands-on AIP Boot Camp sprints | ~$491B market cap (~$4.5B+ annual revenue) |
| **[MuleSoft Anypoint Platform (Salesforce)](https://mulesoft.com)** | Enterprise API-led connectivity and integration platform bridging legacy mainframes, SAP, Salesforce, databases, and cloud services via reusable Anypoint Connectors and DataWeave transformations. | $2,000/month ($24,000/year) for starter Mule Credits packages; $50,000/year min for Pre-Commit | 30-day free trial (sandbox/test access to integration & API management tools; no credit card required) | ~$124B parent market cap (~$45B–$46B Salesforce revenue) |
| **[Informatica Intelligent Data Management Cloud (IDMC)](https://informatica.com)** | Comprehensive enterprise cloud integration platform powered by CLAIRE AI uniting Cloud Application Integration (CAI), high-scale ETL/ELT, API management, and Master Data Management. | ~$130,000+/year (cloud marketplace baseline IPU bundles) | 30-day free trial for core modules (CDI, Data Quality, API Management); Free Data Loader utility at $0 | ~$7.6B–$8B valuation (~$1.6B–$1.76B revenue; acquired by Salesforce) |
| **[Fivetran](https://fivetran.com)** | Zero-maintenance automated ELT data integration platform offering 500+ pre-built SaaS and database connectors with automated schema migrations, incremental syncs, and log-based CDC. | ~$500 per million MAR (Standard plan) + $5/connection | Free-forever plan: up to 500,000 MAR/month, 3,500 Reverse ETL MAR/month, and 5,000 transformation model runs/month | ~$5.6B–$5.87B valuation (~$300M+ standalone ARR; ~$600M pro-forma post-dbt Labs merger) |
| **[Boomi Enterprise Platform](https://boomi.com)** | Cloud-native iPaaS and integration hub combining low-code visual pipelines, Master Data Hub synchronization, B2B/EDI trading partner management, and distributed hybrid runtime Atoms. | $99/month (Pay-As-You-Go) + ~$0.05/Boomi Message | 30-day free trial with access to core integration, low-code mapping, and basic API management | $4B acquisition valuation (~$200M+ revenue) |
| **[Workato](https://workato.com)** | Enterprise Integration Platform-as-a-Service (iPaaS) uniting 1,200+ pre-built SaaS, ERP, and database connectors with event-driven recipes, RBAC governance, and API management. | $75/month (Pro plan, up to 3 users) + credit tier | Free-forever plan: $0 with a one-time grant of ~50,000 credits to build and test recipes | $1.7B valuation (~$150M ARR) |
| **[Airbyte Cloud](https://airbyte.com)** | Managed cloud ELT platform built on the open-source Airbyte connector catalog featuring a visual Connector Builder, AI-assisted API mapping, and automated warehouse/lakehouse loading. | $20/month (Standard plan, includes 5 credits / ~1 GB syncs) | 14-day free trial with 400 free credits (~100 GB of syncs, expires at 14 days or 400 credits) | $1.5B valuation (~$10M–$20M ARR) |
| **[SnapLogic](https://snaplogic.com)** | Generative integration and iPaaS platform featuring 700+ pre-built "Snaps" and SnapGPT AI pipelines for connecting enterprise applications, data warehouses, and APIs. | $9,995/year (entry reference tier); ~$125,000+/year median enterprise | Sales-provisioned PoC / evaluation free trial upon request (no self-serve free tier) | ~$1B valuation (~$70M–$100M ARR) |
| **[Tray.ai (formerly Tray.io)](https://tray.ai)** | Composable AI and universal iPaaS automation platform empowering enterprise teams to build complex multi-step API integrations, AI agent workflows, and embedded customer connectors. | $50–$500/month (entry builder/pro tiers) + task usage | Free-to-start option with $100 starter credits (no strict time limit for verified accounts) + sales-led trial | $600M+ valuation (~$70M–$75M+ ARR) |
| **[Celigo](https://celigo.com)** | iPaaS platform renowned for pre-built ERP, e-commerce, and CRM integration templates (NetSuite, Shopify, Salesforce, SAP) with visual flow builders and automated error management. | ~$500–$600/month ($6,000–$7,200+/year Standard Edition) | 30-day free trial (unlimited endpoints/flows), then free-forever plan limited to 2 endpoints and 1 active production flow | ~$250M–$500M+ valuation (~$92M–$100M+ ARR) |



## Open-Source GitHub Projects



- **[n8n (`n8n-io/n8n`)](https://github.com)**  

  Flagship self-hostable workflow and iPaaS automation hub uniting 400+ pre-built SaaS/database integrations, webhook listeners, custom JavaScript/Python code nodes, and LangChain AI agents.



- **[Activepieces (`activepieces/activepieces`)](https://github.com)**  

  Modern, TypeScript-first open-source Workato and Zapier alternative featuring an extensible npm-based "Pieces" connector ecosystem, human-in-the-loop approvals, and self-hosted Docker deployment.



- **[Apache Camel (`apache/camel`)](https://github.com)**  

  Industry-standard open-source enterprise integration framework implementing Enterprise Integration Patterns (EIP) across 300+ components (SAP, JMS, Kafka, JDBC, REST, AMQP, AS4, FTP) with Camel K and Kamelets.



- **[Apache NiFi (`apache/nifi`)](https://github.com)**  

  Comprehensive open-source visual dataflow automation hub built for enterprise routing, schema transformation, system mediation, and end-to-end provenance across HTTP, JDBC, Kafka, SFTP, and IoT.



- **[Airbyte (`airbytehq/airbyte`)](https://github.com)**  

  Leading open-source ELT data integration platform offering 350+ containerized connectors, a low-code YAML/UI Connector Builder, incremental CDC syncs, and Python/Java CDK SDKs.



- **[WSO2 Micro Integrator (`wso2/micro-integrator`)](https://github.com)**  

  Cloud-native, open-source Enterprise Service Bus (ESB) and integration runtime supporting visual VS Code sequence design, message mediation, B2B/EDI, and legacy SOAP/REST transformation.



- **[Kestra (`kestra-io/kestra`)](https://github.com)**  

  Declarative, event-driven open-source orchestration and integration platform using YAML workflows and a rich web UI to coordinate APIs, microservices, SQL, Python, and data pipelines.



- **[Windmill (`windmill-labs/windmill`)](https://github.com)**  

  Ultra-fast open-source developer platform and integration engine written in Rust turning Python, TypeScript, Go, Bash, and SQL scripts into scheduled workflows, webhooks, and internal apps.



- **[Automatisch (`automatisch/automatisch`)](https://github.com)**  

  Open-source, self-hosted Zapier and Tray alternative built with Node.js enabling businesses to automate repetitive workflows between cloud apps while keeping full data sovereignty.



- **[Debezium (`debezium/debezium`)](https://github.com)**  

  Standard open-source distributed Change Data Capture (CDC) platform streaming row-level database changes from PostgreSQL, MySQL, Oracle, SQL Server, and MongoDB into Kafka, NATS, or Pulsar.



- **[Redpanda Connect (formerly Benthos)](https://github.com)**  

  High-performance, single-binary open-source stream processor and integration hub written in Go with stateless Bloblang transformations and native connectors for Kafka, S3, HTTP, gRPC, SQL, and NATS.



- **[Apache SeaTunnel (`apache/seatunnel`)](https://github.com)**  

  High-performance, distributed open-source data integration platform engineered for massive-scale batch and real-time CDC synchronization across 100+ databases, lakes, and message queues.



- **[dlt (`dlt-hub/dlt`) & Meltano (`meltano/meltano`)](https://github.com)**  

  Lightweight open-source Python ELT library and DataOps CLI orchestrating 600+ Singer extractors/loaders with automatic schema evolution, state checkpoints, and Git-native pipelines.



- **[Apache Kafka (`apache/kafka`) & Redpanda (`redpanda-data/redpanda`)](https://github.com)**  

  Foundational open-source distributed event streaming platforms acting as the central nervous system for decoupled, high-throughput enterprise application and microservice integration.



- **[Kong Gateway (`Kong/kong`) & Apache APISIX (`apache/apisix`)](https://github.com)**  

  High-performance open-source API gateways managing authentication, rate limiting, protocol transcoding (REST/gRPC/GraphQL), and traffic routing across enterprise integration hubs.



- **[GraphQL Mesh (The Guild `ardatan/graphql-mesh`)](https://github.com)**  

  Open-source federated API integration gateway unifying REST, OpenAPI, gRPC, SOAP, SQL databases, and Kafka streams behind a single type-safe GraphQL schema.



- **[Apache Hop (`apache/hop`) & KNIME (`knime/knime-core`)](https://github.com)**  

  Enterprise open-source visual ETL and data integration platforms offering drag-and-drop transformation designers as open alternatives to Informatica, Talend, and SnapLogic.



- **[Temporal (`temporalio/temporal`)](https://github.com)**  

  Mission-critical open-source durable execution engine guaranteeing idempotent, fault-tolerant multi-system API sagas, retries, and long-running business integrations.



- **[Model Context Protocol Servers (`modelcontextprotocol/servers`)](https://github.com)**  

  Open-source standard and reference connector ecosystem bridging enterprise databases, SaaS tools, and internal APIs directly into AI agents and automated workflows.



- **[bots (`bots-edi/bots`) & Smooks (`smooks/smooks`)](https://github.com)**  

  Open-source EDI (EDIFACT, X12, Tradacoms) and structured message transformation engines for automating B2B supply-chain, retail, and logistics integrations.
