# Dynatrace

**Tier:** 2 (incumbent platform, AI features bolted on)
**Last updated:** 2026-07-14
**Sources:** [Dynatrace Pricing - MonitoringCost.com](https://monitoringcost.com/dynatrace-pricing), [Dynatrace Reports Fourth Quarter and Full Year Fiscal 2026 Financial Results](https://ir.dynatrace.com/news-events/press-releases/detail/425/dynatrace-reports-fourth-quarter-and-full-year-fiscal-2026-financial-results), [Dynatrace G2 Reviews](https://www.g2.com/products/dynatrace/reviews), [Davis AI - InvGate](https://invgate.com/itdb/davis-ai), [Dynatrace Pricing - checkthat.ai](https://checkthat.ai/brands/dynatrace/pricing)

## Overview
Dynatrace (NYSE: DT) is a publicly traded, large-scale application performance monitoring (APM) and observability platform. FY2026 total revenue reached $2.02 billion (+19% YoY), with ARR of $2.05 billion (+18% YoY). Rick McConnell is CEO. Its AI engine, "Davis AI," is deeply embedded across the platform for root-cause analysis and anomaly detection.

## Relevant AI/SRE Feature Set
**Davis AI** is Dynatrace's built-in AI engine, combining causal AI, predictive AI, and (more recently) generative AI for root-cause analysis, anomaly detection, and automated remediation suggestions. It is included at no extra charge within Full-Stack Monitoring. However, Dynatrace notably does **not** include native incident management/on-call functionality — it routes incident workflows out to partners like PagerDuty and ServiceNow, meaning Dynatrace is more a data/analysis layer feeding incident tools than a full end-to-end AI-SRE responder like Sherlocks.ai.

## Pricing & Packaging
Consumption-based pricing under the Dynatrace Platform Subscription (DPS): billed per memory-GiB-hour, host-hour, pod-hour, and session (unlimited users at no added cost). Sample rates: Full-Stack Monitoring $0.01/memory-GiB-hour, Infrastructure Monitoring $0.04/host-hour, Kubernetes Platform Monitoring $0.002/pod-hour. Entry list pricing starts around $11/month (Digital Experience Monitoring) up to $69/month (Full-Stack Monitoring) per unit, though actual enterprise deals run much higher. Median enterprise annual contract value observed at ~$182,883 (third-party transaction data).

## Funding/Financials & Leadership
Public company (NYSE: DT). FY2026 revenue: $2.02B (+19% YoY); ARR $2.05B (+18% YoY, 16% constant currency). CEO: Rick McConnell. Reported $224M buyback and $529M free cash flow around FY2026 results.

## Marketing & Positioning
Dynatrace positions Davis AI as a "causal AI" differentiator versus "correlation-only" competitors, emphasizing precision root-cause identification (not just anomaly flagging) across a unified observability data model. It markets toward "preventive," not just reactive, operations. It relies on ecosystem partners for the incident-response/on-call layer rather than competing directly there.

## Customer Sentiment
4.5–4.8/5 stars on G2 depending on source, with 1,369 verified reviews cited. [Source](https://www.g2.com/sellers/dynatrace)

## Relevance to Sherlocks.ai
**Threat level: Medium.** Davis AI is a strong root-cause-analysis engine but Dynatrace explicitly lacks native incident management/on-call, so it competes with Sherlocks.ai only on the "investigation" slice of the workflow, and typically as a data source feeding into partner tools (including potentially Sherlocks.ai itself) rather than as a full substitute.
