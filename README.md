<p align="center">
  <img src="assets/banner.svg" alt="Awesome Cloud Infrastructure Monitoring Banner" width="100%" />
</p>

# Awesome-Cloud-Infrastructure-Monitoring

### Top Cloud Infrastructure Monitoring Tools Ecosystem

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-✔-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Cloud-Infrastructure-Monitoring?style=flat-square&logo=github&color=gold" alt="Stars"/>
  <img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Cloud-Infrastructure-Monitoring?style=flat-square&logo=github&color=blue" alt="Forks"/>
  <img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Cloud-Infrastructure-Monitoring?style=flat-square&logo=github&color=green" alt="Issues"/>
  <img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Cloud-Infrastructure-Monitoring?style=flat-square&color=orange" alt="License"/>
  <img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square&logo=github" alt="PRs Welcome"/>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square" /></a>
</p>

---

# 🚀 Awesome Cloud Infrastructure Monitoring

> 🌟 A curated directory of leading Cloud Infrastructure Monitoring platforms, full-stack observability & AIOps suites, and open-source time-series metrics (`Prometheus`, `VictoriaMetrics`), visualization (`Grafana`), host/network monitoring (`Zabbix`, `Checkmk`, `Netdata`, `Beszel`), and OpenTelemetry repositories.

---

## 📌 Overview

Modern **Cloud Infrastructure Monitoring** delivers real-time visibility across ephemeral **Kubernetes clusters**, **multi-cloud VMs & serverless functions**, **bare-metal servers**, **containers**, and **cloud VPC networks**. Combining high-resolution metrics, eBPF kernel telemetry, OpenTelemetry collectors, and automated root-cause AIOps, these platforms ensure SLA reliability and cloud cost efficiency.

This repository tracks the modern Cloud Infrastructure Monitoring landscape across two distinct layers:

- ☁️ **SaaS / Hosted Platforms**: Enterprise cloud observability, AIOps infrastructure monitoring, and hybrid cloud/network monitoring suites (e.g., Amazon CloudWatch, Datadog, Dynatrace, Zoho Site24x7, New Relic, Grafana Cloud, SolarWinds Observability, LogicMonitor, Zabbix Cloud, Checkmk Cloud).

- 🛠️ **Open-Source GitHub Projects**: Cloud-native metrics & TSDB engines (`Prometheus`, `VictoriaMetrics`, `InfluxDB`, `Thanos`, `Grafana Mimir`), real-time host/server monitors (`Netdata`, `Glances`, `Beszel`, `Zabbix`, `Checkmk Raw`), OpenTelemetry collectors (`OpenTelemetry Collector`, `Telegraf`, `Node Exporter`), and alerting/status engines (`Uptime Kuma`, `Alertmanager`, `SigNoz`).

---

## 📑 Table of Contents

- [💡 Core Cloud Infrastructure Monitoring Concepts](#-core-cloud-infrastructure-monitoring-concepts)
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
  - [Top Open-Source Repositories (Ranked by Stars)](#-top-open-source-repositories-ranked-by-stars)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚖️ Disclaimer](#️-disclaimer)

---

## 💡 Core Cloud Infrastructure Monitoring Concepts


| Concept / Layer | Full Form / Mechanism | Primary Focus |
|:---|:---|:---|
| **MELT & OpenTelemetry** | Metrics, Events, Logs & Traces (`OTLP` + `PromQL`) | 📡 Standardizing vendor-neutral telemetry ingestion across cloud APIs, Linux/Windows hosts, and container runtimes. |
| **eBPF & Zero-Instrumentation Probing** | Extended Berkeley Packet Filter Kernel Observability | 🐝 Capturing socket-level network flows, CPU/memory pressure, and process metrics at near-zero overhead without code changes. |
| **USE & RED Infrastructure Methods** | Utilization, Saturation & Errors (`USE`) + Rate, Errors & Duration (`RED`) | 📊 Pinpointing hardware/cloud resource bottlenecks and service-level latency anomalies before outages occur. |

---

## 📊 Sector Overview & Market Dynamics

> The global **Cloud Infrastructure Monitoring and Observability** market exceeds **$28 billion+** in 2026 and is projected to surpass **$64 billion by 2033** (**12.8%+ CAGR**), propelled by Kubernetes density, AI GPU cluster telemetry, and OpenTelemetry standardization. The sector is **moderately fragmented with a concentrated enterprise tier**: hyperscalers and public leaders (**Amazon CloudWatch**, **Datadog**, **Dynatrace**, **New Relic**, **Grafana Cloud**) capture a large share of enterprise spend, while a vibrant, fragmented ecosystem of specialized SaaS vendors and open-source tools (**Prometheus**, **Grafana**, **Netdata**, **VictoriaMetrics**, **Zabbix**, **Beszel**, **OpenTelemetry**) serves cloud-native, hybrid, and cost-sensitive SRE teams.

---

## ☁️ SaaS / Hosted Platforms

Below is a detailed comparison of commercial Cloud Infrastructure Monitoring and Observability platforms. Platforms are **sorted by size (market cap/valuation/parent scale, descending)**:

| Product | Company Size (Valuation / Funding / Scale) | Focus & Core Features | Monitored Targets & Integrations | Pricing & Starting Tiers | Free Tier & Free Trial Limits |
|:---|:---|:---|:---|:---|:---|
| **[Amazon CloudWatch](https://amazon.com)** | **~$2T+ Parent Market Cap** (NASDAQ: AMZN) | 🟧 Native AWS infrastructure monitoring, Container Insights, Application Signals, logs, and automated anomaly alarms. | EC2, EKS, ECS, Lambda, RDS, S3, VPC Flow Logs, plus on-prem/hybrid via CloudWatch Agent | **Pay-as-you-go** (**$0.30/custom metric/month** first 10K; Logs ingest **$0.50/GB**; Alarms **$0.10/mo**) | **Permanent Free Tier**: **10 custom metrics**, 10 alarms, 5 GB log ingestion, & 3 dashboards **free forever** |
| **[Datadog Infrastructure Monitoring](https://datadoghq.com)** | **~$40B+ Market Cap** (NASDAQ: DDOG) | 🐕 Cloud-scale infrastructure observability uniting 900+ integrations, live container maps, eBPF network monitoring, and Watchdog AI. | AWS, Azure, GCP, OCI, Kubernetes, Docker, VMware, Linux/Windows, NVIDIA GPUs | **$15/host/month** (Pro plan billed annually; **$23/host/month** Enterprise with live processes & forecasts) | **Permanent Free Tier**: Up to **5 hosts** with 1-day metric retention + **14-day full-feature free trial** |
| **[Dynatrace Cloud Infrastructure](https://dynatrace.com)** | **~$15B–$18B+ Public Market Cap** (NYSE: DT) | 🧠 AI-powered full-stack observability featuring OneAgent auto-discovery, Smartscape topology, and Davis causal AI root-cause engine. | AWS, Azure, GCP, Kubernetes/OpenShift, VMware, Cloud Foundry, bare-metal Linux/Windows | **Consumption-based (DPS)** (Infrastructure Monitoring from **~$0.04/hr** (~$29/mo per 8 GiB host)) | **No permanent free tier**; **15-day full-platform free trial** with automatic cloud & K8s discovery |
| **[Zoho Site24x7](https://site24x7.com)** | **~$10B+ Est. Private Scale** (Zoho Corp bootstrapped giant) | 🌐 All-in-one cloud infrastructure, server, Kubernetes, network, website, and APM monitoring suite at SMB-friendly pricing. | AWS, Azure, GCP, VMware, Nutanix, Kubernetes, Docker, Linux, Windows, SNMP network gear | **$9/month** (Starter Infrastructure bundle; Pro **$35/mo**; Classic **$89/mo** billed annually) | **Permanent Free Tier**: Free plan monitoring up to **5 websites/servers** + **30-day full free trial** |
| **[New Relic Infrastructure](https://newrelic.com)** | **~$6.5B Valuation** (Acquired by Francisco Partners & TPG) | 🔭 Unified telemetry data platform correlating cloud host metrics, Kubernetes clusters, logs, and APM traces in one NRDB lake. | AWS, Azure, GCP, Kubernetes, Docker, Prometheus, OpenTelemetry, Linux, Windows | **Consumption-based** (**$0.30–$0.50/GB** ingested beyond free tier + **$49–$349+/mo** per user) | **Permanent Free Tier**: **100 GB/month** free data ingest + 1 Full Platform user & infinite Basic users |
| **[Grafana Cloud](https://grafana.com)** | **$6B+ Valuation** ($535M+ raised, Series D unicorn) | 📈 Composable managed observability stack uniting Prometheus/Mimir metrics, Loki logs, Tempo traces, and Kubernetes Monitoring. | AWS, Azure, GCP, Kubernetes, Prometheus, OpenTelemetry, Linux/Windows, 150+ plugins | **$19/month** (Pro base + usage-based active series, logs & traces; Enterprise custom-quoted) | **Permanent Free Tier**: **10,000 Prometheus metric series**, 50 GB logs, & 50 GB traces **free forever** |
| **[SolarWinds Observability](https://solarwinds.com)** | **~$4.4B Acquisition Scale** (Turn/River Capital private equity) | ☀️ Hybrid and multi-cloud IT infrastructure, network, database, and virtualization monitoring built for enterprise IT operations. | AWS, Azure, Kubernetes, VMware, Hyper-V, Cisco/Juniper SNMP, Windows & Linux servers | **Per-node / Per-host** (Self-Hosted & SaaS Observability starting around **~$12–$25+/node/month**) | **No permanent free tier**; **30-day fully functional free trial** for SaaS and self-hosted editions |
| **[LogicMonitor](https://logicmonitor.com)** | **~$2.4B+ Valuation** (Vista Equity Partners; $800M+ recent round) | 🔵 Automated SaaS-based hybrid infrastructure and AI observability platform (**LM Envision**) with 3,000+ pre-built collector templates. | AWS, Azure, GCP, Kubernetes, VMware, NetApp, Cisco, Linux/Windows, Storage & Firewalls | **Quote-based** (Per-resource/device monthly subscription; Infrastructure & Hybrid Observability tiers) | **No permanent free tier**; **14-day free trial** with agentless collector auto-discovery |
---

## 🛠️ Open-Source GitHub Projects

### ⭐ Top Open-Source Repositories (Ranked by Stars)

Below are leading open-source **Cloud Infrastructure Monitoring, Time-Series Metrics, Observability, and Telemetry** repositories on GitHub, **sorted by Stars_Count (descending)**. Click any Stars_Badge to view the repository's stargazers.

| Repository | GitHub_Stars | Category | Core Capabilities & Stack |
|:---|:---|:---|:---|
| **[netdata/netdata](https://github.com/netdata/netdata)** | [![GitHub_Stars](https://img.shields.io/github/stars/netdata/netdata?style=social&color=white)](https://github.com/netdata/netdata/stargazers) | Real-Time Host & Container Monitor | Per-second, zero-configuration infrastructure, eBPF, Kubernetes, and systemd monitoring with built-in anomaly detection. |
| **[grafana/grafana](https://github.com/grafana/grafana)** | [![GitHub_Stars](https://img.shields.io/github/stars/grafana/grafana?style=social&color=white)](https://github.com/grafana/grafana/stargazers) | Visualization & Dashboards | Industry-standard open-source observability dashboards, alerting, and unified query layer for Prometheus, Loki, Tempo, and cloud APIs. |
| **[louislam/uptime-kuma](https://github.com/louislam/uptime-kuma)** | [![GitHub_Stars](https://img.shields.io/github/stars/louislam/uptime-kuma?style=social&color=white)](https://github.com/louislam/uptime-kuma/stargazers) | Uptime & Endpoint Monitoring | Self-hosted, lightweight uptime monitoring for HTTP(S), TCP, DNS, Docker containers, and status pages with 90+ notification integrations. |
| **[prometheus/prometheus](https://github.com/prometheus/prometheus)** | [![GitHub_Stars](https://img.shields.io/github/stars/prometheus/prometheus?style=social&color=white)](https://github.com/prometheus/prometheus/stargazers) | Metrics & TSDB Engine | CNCF graduated time-series database and pull-based metrics collector powering Kubernetes and cloud-native monitoring via PromQL. |
| **[nicolargo/glances](https://github.com/nicolargo/glances)** | [![GitHub_Stars](https://img.shields.io/github/stars/nicolargo/glances?style=social&color=white)](https://github.com/nicolargo/glances/stargazers) | Cross-Platform System Monitor | Python-based CLI, Web UI, and REST/Prometheus exporter for real-time CPU, memory, disk I/O, network, and container metrics. |
| **[SigNoz/signoz](https://github.com/SigNoz/signoz)** | [![GitHub_Stars](https://img.shields.io/github/stars/SigNoz/signoz?style=social&color=white)](https://github.com/SigNoz/signoz/stargazers) | OpenTelemetry Full-Stack APM | Open-source Datadog/New Relic alternative built natively on OpenTelemetry and ClickHouse for metrics, traces, and logs. |
| **[influxdata/influxdb](https://github.com/influxdata/influxdb)** | [![GitHub_Stars](https://img.shields.io/github/stars/influxdata/influxdb?style=social&color=white)](https://github.com/influxdata/influxdb/stargazers) | Time-Series Database | High-throughput time-series database purpose-built for infrastructure telemetry, IoT sensors, and real-time analytics. |
| **[influxdata/telegraf](https://github.com/influxdata/telegraf)** | [![GitHub_Stars](https://img.shields.io/github/stars/influxdata/telegraf?style=social&color=white)](https://github.com/influxdata/telegraf/stargazers) | Plugin-Driven Telemetry Agent | Lightweight server agent with 300+ input/output plugins for collecting system, cloud, database, and network metrics. |
| **[VictoriaMetrics/VictoriaMetrics](https://github.com/VictoriaMetrics/VictoriaMetrics)** | [![GitHub_Stars](https://img.shields.io/github/stars/VictoriaMetrics/VictoriaMetrics?style=social&color=white)](https://github.com/VictoriaMetrics/VictoriaMetrics/stargazers) | High-Performance TSDB | Fast, cost-effective, Prometheus-compatible time-series database and monitoring solution engineered for high-cardinality workloads. |
| **[thanos-io/thanos](https://github.com/thanos-io/thanos)** | [![GitHub_Stars](https://img.shields.io/github/stars/thanos-io/thanos?style=social&color=white)](https://github.com/thanos-io/thanos/stargazers) | Highly Available Prometheus | CNCF project adding global query view, unlimited object-storage retention, and downsampling to multi-cluster Prometheus setups. |
| **[prometheus/node_exporter](https://github.com/prometheus/node_exporter)** | [![GitHub_Stars](https://img.shields.io/github/stars/prometheus/node_exporter?style=social&color=white)](https://github.com/prometheus/node_exporter/stargazers) | Host Hardware & OS Exporter | Official Prometheus exporter for Linux/Unix kernel, CPU, memory, disk, and network interface metrics. |
| **[henrygd/beszel](https://github.com/henrygd/beszel)** | [![GitHub_Stars](https://img.shields.io/github/stars/henrygd/beszel?style=social&color=white)](https://github.com/henrygd/beszel/stargazers) | Lightweight Server Hub | Minimalist, Docker-friendly server monitoring hub with historical stats, container metrics, and configurable alerts. |
| **[open-telemetry/opentelemetry-collector](https://github.com/open-telemetry/opentelemetry-collector)** | [![GitHub_Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-collector/stargazers) | Vendor-Neutral Telemetry Pipeline | CNCF collector for receiving, processing, and exporting OpenTelemetry metrics, logs, and traces across any backend. |
| **[zabbix/zabbix](https://github.com/zabbix/zabbix)** | [![GitHub_Stars](https://img.shields.io/github/stars/zabbix/zabbix?style=social&color=white)](https://github.com/zabbix/zabbix/stargazers) | Enterprise Infrastructure & Network | Mature open-source monitoring platform for servers, virtual machines, cloud services, and SNMP network devices. |
| **[Checkmk/checkmk](https://github.com/Checkmk/checkmk)** | [![GitHub_Stars](https://img.shields.io/github/stars/Checkmk/checkmk?style=social&color=white)](https://github.com/Checkmk/checkmk/stargazers) | Hybrid IT & Cloud Monitoring | Scalable IT infrastructure monitoring combining agent-based, SNMP, Kubernetes, and cloud API checks. |

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Cloud-Infrastructure-Monitoring&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Cloud-Infrastructure-Monitoring&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Cloud Infrastructure Monitoring**! If you find this directory helpful, please consider:
- ⭐ **Starring** the repository to help others discover it.
- 🔀 **Forking** or sharing it with your DevOps, SRE, and Cloud Engineering teams.
- ☕ **Buying me a coffee** via the [GitHub Sponsor Dashboard](https://github.com/sponsors/ishandutta2007).

---

## 🤝 How to Contribute

Contributions are welcome! Whether you want to add a new **Cloud Infrastructure Monitoring SaaS platform**, an **open-source observability tool**, or update pricing/benchmarks:
1. Fork this repository.
2. Add your tool in the appropriate table (keeping SaaS sorted by company size and Open-Source sorted by GitHub_Stars).
3. Open a Pull Request with a brief description of your addition.

---

## ⚖️ Disclaimer

Pricing, free tier limits, valuations, and feature sets are provided for informational purposes and may change over time. Always verify current details on each vendor's official website.

<!-- SEO Keywords: Cloud Infrastructure Monitoring, Kubernetes Monitoring, Multi-Cloud Observability, OpenTelemetry, Prometheus, Grafana, eBPF Monitoring, AIOps, Server Monitoring, Time-Series Database, SRE Tools, DevOps Monitoring -->
