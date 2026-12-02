# Awesome-Aiops-Incident-Analysis

# Awesome AIOps Incident Analysis [![Awesome](https://awesome.re)](https://awesome.re)



Top Aiops Incident Analysis (Opensource) 🌟 Star if you like it! 🌟



A curated list of the best open-source AIOps incident analysis software, autonomous AI SRE & root-cause investigation agents, alert correlation & noise reduction engines, incident response & ChatOps orchestration platforms (Incident.io / Rootly / PagerDuty alternatives), Kubernetes troubleshooting & auto-remediation tools, and commercial SaaS AIOps incident platforms.



## Contents



- [Open-Source Software](#open-source-software)

  - [Autonomous AI Incident Investigation & SRE Agents](#autonomous-ai-incident-investigation--sre-agents)

  - [AIOps Alert Correlation, Deduplication & Event Management](#aiops-alert-correlation-deduplication--event-management)

  - [Open-Source Incident Response, On-Call & ChatOps Platforms (Incident.io / Rootly / PagerDuty Alternatives)](#open-source-incident-response-on-call--chatops-platforms-incidentio--rootly--pagerduty-alternatives)

  - [Kubernetes & Infrastructure Diagnostics & Auto-Remediation (Shoreline Alternatives)](#kubernetes--infrastructure-diagnostics--auto-remediation-shoreline-alternatives)

  - [Log Clustering, Distributed Tracing & Postmortem Analytics](#log-clustering-distributed-tracing--postmortem-analytics)

- [SaaS / Hosted Platforms](#saas--hosted-platforms)

- [Contributing](#contributing)

- [License](#license)



---



## Open-Source Software



### Autonomous AI Incident Investigation & SRE Agents



* [HolmesGPT (Robusta)](https://holmesgpt.dev) - Open-source AI agent for alert investigation and root-cause analysis that connects to Prometheus, Kubernetes, Loki, Tempo, and GitHub to diagnose incidents automatically. ([Source Code](https://github.com))

* [IncidentFox](https://github.com) - Open-source AI SRE agent designed to triage production alerts, correlate metrics/logs/deployments, identify root causes, and draft incident postmortems.

* [OpsMate](https://github.com) - Open-source SRE AI assistant and workflow engine empowering engineers to troubleshoot infrastructure, run diagnostics, and automate runbooks via natural language.

* [RCAgent](https://github.com) - Open-source tool-augmented LLM autonomous agent framework from Alibaba engineered for cloud incident analysis and log diagnostics.

* [AIOpsLab (Microsoft)](https://github.com) - Open-source framework and benchmark suite by Microsoft for building, testing, and evaluating autonomous AIOps and incident resolution agents.



### AIOps Alert Correlation, Deduplication & Event Management



* [Keep](https://keephq.dev) - Open-source AIOps and alert management platform featuring AI-driven alert correlation, deduplication, topology mapping, and automated incident workflows. ([Source Code](https://github.com))

* [Alertmanager (Prometheus)](https://prometheus.io) - Industry-standard open-source alert routing, grouping, inhibition, and deduplication engine for cloud-native observability stacks. ([Source Code](https://github.com))

* [Alerta](https://alerta.io) - Open-source monitoring system that consolidates and deduplicates alerts from multiple sources (Prometheus, Zabbix, CloudWatch, Nagios) for quick at-a-glance triage. ([Source Code](https://github.com))

* [Riemann](https://riemann.io) - Low-latency distributed event stream processor for aggregating, correlating, and alerting on complex infrastructure event patterns. ([Source Code](https://github.com))



### Open-Source Incident Response, On-Call & ChatOps Platforms (Incident.io / Rootly / PagerDuty Alternatives)



* [Dispatch (Netflix)](https://github.com) - Open-source crisis and incident management orchestration framework integrating Slack, Jira, Google Docs, and Zoom for automated incident response and postmortems.

* [OneUptime](https://oneuptime.com) - Complete open-source observability and incident management platform combining status pages, on-call rotation, alerting, logs, traces, and postmortem workflows. ([Source Code](https://github.com))

* [Grafana OnCall (OSS)](https://grafana.com) - Developer-friendly open-source incident response and on-call management tool with alert grouping, escalation chains, and Slack/Telegram chatops. ([Source Code](https://github.com))

* [GoAlert](https://goalert.me) - Open-source on-call scheduling, automated escalation, and incident notification system supporting SMS, voice calls, Slack, and webhooks. ([Source Code](https://github.com))

* [Iris & Oncall (LinkedIn)](https://github.com) - Open-source incident escalation and calendar-based on-call shift management tools built by LinkedIn SREs.



### Kubernetes & Infrastructure Diagnostics & Auto-Remediation (Shoreline Alternatives)



* [Robusta](https://robusta.dev) - Open-source Kubernetes troubleshooting and automation platform that enriches Prometheus alerts with pod logs, events, and automated remediation playbooks. ([Source Code](https://github.com))

* [K8sGPT](https://k8sgpt.ai) - CNCF open-source tool for scanning Kubernetes clusters, diagnosing pod/node/network issues, and explaining incident root causes in plain English. ([Source Code](https://github.com))

* [Botkube](https://botkube.io) - Open-source collaborative troubleshooting and monitoring assistant for Kubernetes integrated with Slack, Microsoft Teams, Discord, and AI diagnostics. ([Source Code](https://github.com))

* [StackStorm](https://stackstorm.com) - Event-driven open-source automation platform ("IFTTT for Ops") used to wire monitoring alerts to automated diagnostic and self-healing remediation runbooks. ([Source Code](https://github.com))

* [Rundeck (Community Edition)](https://rundeck.com) - Open-source runbook automation and self-service operations console enabling safe incident diagnostics and remediation execution. ([Source Code](https://github.com))



### Log Clustering, Distributed Tracing & Postmortem Analytics



* [Drain3 (IBM)](https://github.com) - Open-source online log template mining and streaming log parser used in AIOps pipelines to cluster millions of raw incident logs into structured events.

* [LogAI (Salesforce)](https://github.com) - Open-source library for log analytics and intelligence supporting deep-learning log anomaly detection, clustering, and incident summarization.

* [SigNoz](https://signoz.io) - Open-source APM, logs, and distributed tracing platform built on OpenTelemetry and ClickHouse for isolating failing microservices during incidents. ([Source Code](https://github.com))

* [Jaeger](https://jaegertracing.io) - CNCF open-source distributed tracing platform for visualizing end-to-end request paths and cascading failures during outages. ([Source Code](https://github.com))



---



## Sector Overview & Market Dynamics

The global AIOps market is valued at approximately **$12.4 billion to $21.6 billion** in 2025 and is projected to reach **$40 billion to $50+ billion by 2030** (growing at a ~15%–22% CAGR). The sector is **moderately fragmented** and transitioning toward strategic consolidation: while the top five enterprise observability vendors control roughly 35%–40% of the market, a high volume of specialized AI SRE startups, point solutions, and open-source tools actively compete across niche incident-response and root-cause analysis workflows.

## SaaS / Hosted Platforms

| Platform | Description | Starting Price | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| [Datadog Watchdog & Incident Management](https://datadoghq.com) | Algorithmic observability and incident response suite automatically detecting anomalies, correlating faulty deployments, and streamlining war-room collaboration. | $15/host/month (Infrastructure Pro, billed annually; APM from $31/host/mo) | Free forever up to 5 hosts with 1-day metric retention (core dashboards only) | ~$55B–$65B Market Cap (~$4.28B TTM Revenue) |
| [Dynatrace AI Incident Analysis (Davis AI)](https://dynatrace.com) | Causal, predictive, and generative AI engine combining Smartscape topology with automated root-cause analysis and incident impact assessment. | ~$6–$25/host/month (Foundation/Infra list rate) + $0.17/GiB logs | 15-day full-access free trial (no permanent free tier) | ~$13.0B–$13.6B Market Cap (~$2.02B FY26 Revenue) |
| [New Relic AI](https://newrelic.com) | Full-stack observability assistant providing proactive alert correlation, guided root-cause analysis, and natural-language incident diagnostics. | $10/month for 1st full user ($99/mo per additional full user) + $0.40/GB ingest | Free forever: 100 GB/month data ingest, 1 full user, unlimited basic users, 8-day retention | $6.5B Acquisition Valuation (~$926M FY23 Revenue) |
| [Resolve AI](https://resolve.ai) | Autonomous AI production engineer that investigates alerts, navigates codebases and live telemetry, and resolves live production incidents. | Enterprise contracts (sales-quoted based on infrastructure & telemetry volume) | Guided enterprise Proof-of-Concept (PoC) / demo via sales (no public self-serve trial) | $1.5B Valuation (~$4M ARR) |
| [BigPanda](https://bigpanda.io) | AI-powered IT operations and event correlation platform turning noisy infrastructure alerts into actionable incidents with probable root-cause insights. | ~$6,000/user/year (entry-level commercial packages; 20,000+ credit tiers) | ~4-week structured Proof of Value (POV) via sales (no public self-serve trial) | $1.2B Valuation (~$67M–$80M Est. Revenue) |
| [PagerDuty AIOps & Advance](https://pagerduty.com) | Event intelligence and generative AI incident response platform reducing alert fatigue, surfacing probable root causes, and drafting status updates. | $21/user/month (Professional, billed annually; Starter platform $2,800/yr for 10 seats) | Free forever up to 5 users, 1 schedule, 1 escalation policy, 100 SMS/phone alerts/mo | ~$1.1B–$1.2B Market Cap (~$492.5M Annual Revenue) |
| [Traversal](https://traversal.com) | Autonomous AI SRE and incident investigation platform correlating telemetry, code changes, and system topology to pinpoint root causes. | Enterprise contracts (sales-quoted based on data volume & SaaS/BYOC deployment) | Tailored enterprise Proof-of-Concept (PoC) via demo (no public self-serve trial) | $1.0B Valuation ($173M raised) |
| [Incident.io](https://incident.io) | Modern incident management platform featuring AI-assisted incident summaries, Slack/Teams war-room automation, and post-incident learning workflows. | $15/user/month (Team, billed annually; +$10–$12/user/mo for On-Call add-on) | Free forever up to 5 users, Slack/Teams integration, 1 on-call setup, 1 status page | ~$400M Valuation (~$10M–$20M Est. ARR) |
| [Shoreline.io (NVIDIA)](https://shoreline.io) | Real-time incident automation and fleet remediation platform enabling SREs to debug across clusters and automate recurring incident fixes. | Enterprise contracts (sales-quoted based on managed nodes/hosts) | Guided enterprise Proof-of-Concept (PoC) via NVIDIA/sales (no public self-serve trial) | ~$100M Acquisition Valuation (by NVIDIA) |
| [FireHydrant](https://firehydrant.com) | End-to-end incident management platform with AI-powered retrospective drafting, automated runbooks, and service catalog integration. | $25/responder/month (Pro, billed annually) | Free forever up to 10 responders, 2 runbooks, 1 status page, 3 integrations | ~$88.7M Acquisition Valuation (by Freshworks; ~$42M Est. Revenue) |
| [Moogsoft (Dell Technologies)](https://moogsoft.com) | Enterprise AI-driven observability and AIOps platform specializing in alert noise reduction, algorithmic correlation, and early incident detection. | ~$417–$833/month (baseline directory estimates; enterprise quotes via Dell) | Guided enterprise evaluation / trial via Dell sales (no public self-serve free tier) | Undisclosed Acquisition Valuation (by Dell; $92M–$94M prior funding) |
| [Blameless](https://blameless.com) | SRE and incident resolution platform offering automated Slack/Teams workflows, SLO error budget tracking, and AI-assisted postmortems. | ~$10–$20/user/month (historical Essentials tier; now bundled via FireHydrant) | Limited small-team free tier / trial via FireHydrant ecosystem (strict caps on SSO & analytics) | Undisclosed Acquisition Valuation (by FireHydrant; ~$5M–$7.3M Est. ARR) |
| [Rootly](https://rootly.com) | AI-native incident management and on-call platform automating alert triage, Slack/Teams coordination, root-cause timelines, and postmortems. | $20/user/month (Incident Response) + $20/user/month (On-Call) | 14-day free trial (no credit card required; no permanent free tier) | ~$48M Valuation (Series A; ~$4M–$8M Est. ARR) |
| [Squadcast](https://squadcast.com) | Reliability automation platform uniting on-call alerting, incident response, deduplication rules, and post-incident reviews. | ~$9–$12/user/month (paid tiers) | Limited free tier / trial for small teams (restricted by user count & automation triggers) | ~$4.8M Early Valuation (~$7M–$10.9M Est. Revenue) |
