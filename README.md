<p align="center">
  <img src="assets/banner.svg" alt="Awesome Enterprise Integration Hub Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" />
  <img src="https://img.shields.io/badge/Last%20Updated-December%202026-blue?style=flat-square" alt="Last Updated" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome Enterprise Integration Hub

> **Curated Directory of Top Enterprise Integration Platforms (iPaaS), Enterprise Service Buses (ESBs), ELT/ETL Data Connectors, Change Data Capture (CDC), API Gateways & Event-Driven Streaming Hubs**  
> *Last updated: December 2026*

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Enterprise Integration Hubs**. These platforms, integration runtimes, and connector engines unify disparate SaaS applications, cloud data warehouses, legacy ERPs (SAP, Oracle, NetSuite), databases, and REST/GraphQL/EDI APIs—orchestrating event-driven workflows, automated ELT pipelines, log-based Change Data Capture (CDC), schema transformations, and API-led connectivity.

**🔍 Key Categories Covered:**
- **iPaaS & Workflow Automation:** Palantir Foundry, Workato, MuleSoft, Boomi, Tray.ai, SnapLogic, Celigo, n8n, Activepieces, Kestra, Windmill, Trigger.dev, Inngest
- **ELT, ETL & Change Data Capture (CDC):** Fivetran, Airbyte, Debezium, Apache SeaTunnel, Redpanda Connect, dlt, Meltano, Apache Hop
- **ESBs, API Gateways & Event Streaming:** Apache Camel, Apache NiFi, WSO2 Micro Integrator, Kong, Apache APISIX, Apache Kafka, Redpanda, Temporal, MCP Servers

Contributions welcome! Open a PR to add or update entries. Keep descriptions factual and link to official sites.

---

## 📋 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [☕ Support](#-support)
- [⭐ Star History](#-star-history)

---

## 📊 Sector Overview & Market Dynamics

The global Enterprise Integration & iPaaS market is estimated at **$8.7B–$20.3B in 2026** (growing at **16%–22% CAGR**), driven by SaaS sprawl, multi-cloud data routing, and AI-native agentic workflows. The sector exhibits **medium concentration**: large enterprise contracts are concentrated among a handful of dominant leaders (MuleSoft, Boomi, Informatica, Workato), while the broader landscape remains **highly fragmented** across 140+ specialized, mid-market, and open-source challengers.

---

## ☁️ SaaS/Hosted Platforms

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

---

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub Stars_Count (descending):

- **[n8n (`n8n-io/n8n`)](https://github.com/n8n-io/n8n)** [![GitHub_Stars](https://img.shields.io/github/stars/n8n-io/n8n?style=social&color=white)](https://github.com/n8n-io/n8n/stargazers)  
  Flagship self-hostable workflow and iPaaS automation hub uniting 400+ pre-built SaaS/database integrations, webhook listeners, custom JavaScript/Python code nodes, and LangChain AI agents.

- **[Model Context Protocol Servers (`modelcontextprotocol/servers`)](https://github.com/modelcontextprotocol/servers)** [![GitHub_Stars](https://img.shields.io/github/stars/modelcontextprotocol/servers?style=social&color=white)](https://github.com/modelcontextprotocol/servers/stargazers)  
  Open-source standard and reference connector ecosystem bridging enterprise databases, SaaS tools, and internal APIs directly into AI agents and automated workflows.

- **[Huginn (`huginn/huginn`)](https://github.com/huginn/huginn)** [![GitHub_Stars](https://img.shields.io/github/stars/huginn/huginn?style=social&color=white)](https://github.com/huginn/huginn/stargazers)  
  Self-hosted open-source automation system that creates autonomous agents to monitor events, scrape data, and execute conditional webhooks and integrations across services.

- **[Kong Gateway (`Kong/kong`)](https://github.com/Kong/kong)** [![GitHub_Stars](https://img.shields.io/github/stars/Kong/kong?style=social&color=white)](https://github.com/Kong/kong/stargazers)  
  High-performance open-source API gateway managing authentication, rate limiting, protocol transcoding (REST/gRPC/GraphQL), and traffic routing across enterprise integration hubs.

- **[Apache Kafka (`apache/kafka`)](https://github.com/apache/kafka)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/kafka?style=social&color=white)](https://github.com/apache/kafka/stargazers)  
  Foundational open-source distributed event streaming platform acting as the central nervous system for decoupled, high-throughput enterprise application and microservice integration.

- **[Kestra (`kestra-io/kestra`)](https://github.com/kestra-io/kestra)** [![GitHub_Stars](https://img.shields.io/github/stars/kestra-io/kestra?style=social&color=white)](https://github.com/kestra-io/kestra/stargazers)  
  Declarative, event-driven open-source orchestration and integration platform using YAML workflows and a rich web UI to coordinate APIs, microservices, SQL, Python, and data pipelines.

- **[Activepieces (`activepieces/activepieces`)](https://github.com/activepieces/activepieces)** [![GitHub_Stars](https://img.shields.io/github/stars/activepieces/activepieces?style=social&color=white)](https://github.com/activepieces/activepieces/stargazers)  
  Modern, TypeScript-first open-source Workato and Zapier alternative featuring an extensible npm-based "Pieces" connector ecosystem, human-in-the-loop approvals, and self-hosted Docker deployment.

- **[Temporal (`temporalio/temporal`)](https://github.com/temporalio/temporal)** [![GitHub_Stars](https://img.shields.io/github/stars/temporalio/temporal?style=social&color=white)](https://github.com/temporalio/temporal/stargazers)  
  Mission-critical open-source durable execution engine guaranteeing idempotent, fault-tolerant multi-system API sagas, retries, and long-running business integrations.

- **[Airbyte (`airbytehq/airbyte`)](https://github.com/airbytehq/airbyte)** [![GitHub_Stars](https://img.shields.io/github/stars/airbytehq/airbyte?style=social&color=white)](https://github.com/airbytehq/airbyte/stargazers)  
  Leading open-source ELT data integration platform offering 350+ containerized connectors, a low-code YAML/UI Connector Builder, incremental CDC syncs, and Python/Java CDK SDKs.

- **[Windmill (`windmill-labs/windmill`)](https://github.com/windmill-labs/windmill)** [![GitHub_Stars](https://img.shields.io/github/stars/windmill-labs/windmill?style=social&color=white)](https://github.com/windmill-labs/windmill/stargazers)  
  Ultra-fast open-source developer platform and integration engine written in Rust turning Python, TypeScript, Go, Bash, and SQL scripts into scheduled workflows, webhooks, and internal apps.

- **[Apache APISIX (`apache/apisix`)](https://github.com/apache/apisix)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/apisix?style=social&color=white)](https://github.com/apache/apisix/stargazers)  
  Cloud-native, dynamic open-source API gateway built on NGINX and etcd for high-speed traffic routing, service discovery, and enterprise API integration.

- **[Trigger.dev (`triggerdotdev/trigger.dev`)](https://github.com/triggerdotdev/trigger.dev)** [![GitHub_Stars](https://img.shields.io/github/stars/triggerdotdev/trigger.dev?style=social&color=white)](https://github.com/triggerdotdev/trigger.dev/stargazers)  
  Open-source background jobs and long-running workflow integration platform for TypeScript/Node.js with automatic retries, webhooks, and AI agent orchestration.

- **[Automatisch (`automatisch/automatisch`)](https://github.com/automatisch/automatisch)** [![GitHub_Stars](https://img.shields.io/github/stars/automatisch/automatisch?style=social&color=white)](https://github.com/automatisch/automatisch/stargazers)  
  Open-source, self-hosted Zapier and Tray alternative built with Node.js enabling businesses to automate repetitive workflows between cloud apps while keeping full data sovereignty.

- **[Debezium (`debezium/debezium`)](https://github.com/debezium/debezium)** [![GitHub_Stars](https://img.shields.io/github/stars/debezium/debezium?style=social&color=white)](https://github.com/debezium/debezium/stargazers)  
  Standard open-source distributed Change Data Capture (CDC) platform streaming row-level database changes from PostgreSQL, MySQL, Oracle, SQL Server, and MongoDB into Kafka, NATS, or Pulsar.

- **[Redpanda (`redpanda-data/redpanda`)](https://github.com/redpanda-data/redpanda)** [![GitHub_Stars](https://img.shields.io/github/stars/redpanda-data/redpanda?style=social&color=white)](https://github.com/redpanda-data/redpanda/stargazers)  
  Kafka-API-compatible, C++-based streaming data platform engineered for ultra-low-latency enterprise event integration without ZooKeeper or JVM overhead.

- **[Apache SeaTunnel (`apache/seatunnel`)](https://github.com/apache/seatunnel)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/seatunnel?style=social&color=white)](https://github.com/apache/seatunnel/stargazers)  
  High-performance, distributed open-source data integration platform engineered for massive-scale batch and real-time CDC synchronization across 100+ databases, lakes, and message queues.

- **[Redpanda Connect (`redpanda-data/connect`)](https://github.com/redpanda-data/connect)** [![GitHub_Stars](https://img.shields.io/github/stars/redpanda-data/connect?style=social&color=white)](https://github.com/redpanda-data/connect/stargazers)  
  High-performance, single-binary open-source stream processor and integration hub written in Go (formerly Benthos) with stateless Bloblang transformations and native connectors for Kafka, S3, HTTP, gRPC, SQL, and NATS.

- **[Apache Camel (`apache/camel`)](https://github.com/apache/camel)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/camel?style=social&color=white)](https://github.com/apache/camel/stargazers)  
  Industry-standard open-source enterprise integration framework implementing Enterprise Integration Patterns (EIP) across 300+ components (SAP, JMS, Kafka, JDBC, REST, AMQP, AS4, FTP) with Camel K and Kamelets.

- **[Apache NiFi (`apache/nifi`)](https://github.com/apache/nifi)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/nifi?style=social&color=white)](https://github.com/apache/nifi/stargazers)  
  Comprehensive open-source visual dataflow automation hub built for enterprise routing, schema transformation, system mediation, and end-to-end provenance across HTTP, JDBC, Kafka, SFTP, and IoT.

- **[dlt (`dlt-hub/dlt`)](https://github.com/dlt-hub/dlt)** [![GitHub_Stars](https://img.shields.io/github/stars/dlt-hub/dlt?style=social&color=white)](https://github.com/dlt-hub/dlt/stargazers)  
  Lightweight open-source Python ELT library that loads data from any Python source into warehouses and lakes with automatic schema inference and incremental state management.

- **[Inngest (`inngest/inngest`)](https://github.com/inngest/inngest)** [![GitHub_Stars](https://img.shields.io/github/stars/inngest/inngest?style=social&color=white)](https://github.com/inngest/inngest/stargazers)  
  Open-source event-driven durable workflow and queue engine for building reliable multi-step API integrations, fan-out pipelines, and scheduled jobs.

- **[GraphQL Mesh (`ardatan/graphql-mesh`)](https://github.com/ardatan/graphql-mesh)** [![GitHub_Stars](https://img.shields.io/github/stars/ardatan/graphql-mesh?style=social&color=white)](https://github.com/ardatan/graphql-mesh/stargazers)  
  Open-source federated API integration gateway unifying REST, OpenAPI, gRPC, SOAP, SQL databases, and Kafka streams behind a single type-safe GraphQL schema.

- **[Meltano (`meltano/meltano`)](https://github.com/meltano/meltano)** [![GitHub_Stars](https://img.shields.io/github/stars/meltano/meltano?style=social&color=white)](https://github.com/meltano/meltano/stargazers)  
  Open-source DataOps CLI orchestrating 600+ Singer extractors/loaders with Git-native pipelines, dbt transformations, and containerized ELT execution.

- **[Apache Hop (`apache/hop`)](https://github.com/apache/hop)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/hop?style=social&color=white)](https://github.com/apache/hop/stargazers)  
  Enterprise open-source visual ETL and data integration platform offering drag-and-drop transformation designers as an open alternative to Informatica, Talend, and SnapLogic.

- **[Smooks (`smooks/smooks`)](https://github.com/smooks/smooks)** [![GitHub_Stars](https://img.shields.io/github/stars/smooks/smooks?style=social&color=white)](https://github.com/smooks/smooks/stargazers)  
  Open-source Java framework for processing, splitting, and transforming structured EDI, XML, CSV, and JSON messages in enterprise integration pipelines.

- **[WSO2 Micro Integrator (`wso2/micro-integrator`)](https://github.com/wso2/micro-integrator)** [![GitHub_Stars](https://img.shields.io/github/stars/wso2/micro-integrator?style=social&color=white)](https://github.com/wso2/micro-integrator/stargazers)  
  Cloud-native, open-source Enterprise Service Bus (ESB) and integration runtime supporting visual VS Code sequence design, message mediation, B2B/EDI, and legacy SOAP/REST transformation.

- **[bots (`bots-edi/bots`)](https://github.com/bots-edi/bots)** [![GitHub_Stars](https://img.shields.io/github/stars/bots-edi/bots?style=social&color=white)](https://github.com/bots-edi/bots/stargazers)  
  Open-source EDI (EDIFACT, X12, Tradacoms) translator and integration engine for automating B2B supply-chain, retail, and logistics integrations.

---

## 🤝 How to Contribute

Contributions are welcome! Please open a Pull Request to add new enterprise integration platforms, update pricing/metrics, or fix links. Keep descriptions factual and link to official documentation or repositories.

---

## ☕ Support

Thank you for exploring **Awesome Enterprise Integration Hub**! If you find this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize or contribute
- 📢 **Share** it with your engineering and data teams
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)** to support ongoing maintenance and curation!

---

## ⭐ Star History
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Enterprise-Integration-Hub&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Enterprise-Integration-Hub&type=date&legend=top-left)
