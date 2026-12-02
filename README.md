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

## SaaS / Hosted Platforms

* [Dynatrace AI Incident Analysis (Davis AI)](https://dynatrace.com) - Causal, predictive, and generative AI engine combining Smartscape topology with automated root-cause analysis and incident impact assessment.
* [Datadog Watchdog & Incident Management](https://datadoghq.com) - Algorithmic observability and incident response suite automatically detecting anomalies, correlating faulty deployments, and streamlining war-room collaboration.
* [BigPanda](https://bigpanda.io) - AI-powered IT operations and event correlation platform turning noisy infrastructure alerts into actionable incidents with probable root-cause insights.
* [Moogsoft (Dell Technologies)](https://moogsoft.com) - Enterprise AI-driven observability and AIOps platform specializing in alert noise reduction, algorithmic correlation, and early incident detection.
* [PagerDuty AIOps & Advance](https://pagerduty.com) - Event intelligence and generative AI incident response platform reducing alert fatigue, surfacing probable root causes, and drafting status updates.
* [Incident.io](https://incident.io) - Modern incident management platform featuring AI-assisted incident summaries, Slack/Teams war-room automation, and post-incident learning workflows.
* [Rootly](https://rootly.com) - AI-native incident management and on-call platform automating alert triage, Slack/Teams coordination, root-cause timelines, and postmortems.
* [Shoreline.io (NVIDIA)](https://shoreline.io) - Real-time incident automation and fleet remediation platform enabling SREs to debug across clusters and automate recurring incident fixes.
* [Resolve AI](https://resolve.ai) - Autonomous AI production engineer that investigates alerts, navigates codebases and live telemetry, and resolves live production incidents.
* [Traversal](https://traversal.com) - Autonomous AI SRE and incident investigation platform correlating telemetry, code changes, and system topology to pinpoint root causes.
* [FireHydrant](https://firehydrant.com) - End-to-end incident management platform with AI-powered retrospective drafting, automated runbooks, and service catalog integration.
* [Blameless](https://blameless.com) - SRE and incident resolution platform offering automated Slack/Teams workflows, SLO error budget tracking, and AI-assisted postmortems.
* [Squadcast](https://squadcast.com) - Reliability automation platform uniting on-call alerting, incident response, deduplication rules, and post-incident reviews.
* [New Relic AI](https://newrelic.com) - Full-stack observability assistant providing proactive alert correlation, guided root-cause analysis, and natural-language incident diagnostics.
