
# REPORT — Environmental Impacts of Data Centres & Digital Platforms

> **Instructions**: Work in **pairs**. Use this template to write your 2–3 page Markdown report. Replace all prompts with your content and delete helper text.

First, choose:
- **One data‑centre operator** Microsoft Azure
- **One digital platform** Netflix

> Keep claims grounded in the companies’ published reports or reputable analyses. **Link and cite every number.**

---

## 1) Executive summary (≈150 words)
---
- Microsoft has reduced operational emissions through renewable electricity investments and more efficient datacentres, but its overall environmental impact is increasing because AI and cloud expansion are driving growth in Scope 3 emissions.
- Microsoft should publish more region-level location-based emissions and water-use data because this would help customers place workloads in lower-carbon regions.
- Netflix has made progress through renewable electricity procurement and emissions reduction targets, but most of its carbon footprint remains in Scope 3 activities linked to content production and its wider supply chain.
- Netflix should implement carbon-aware scheduling for non-urgent computing workloads because it can reduce emissions without affecting user viewing experience.

## 2) Case A — Data‑centre operator: <microsoft azure>

### 2.1 What they report (energy, carbon by scope, water)
- Microsoft's operational Scope 1 and Scope 2 emissions decreased by 6.3% compared with its 2020 baseline. [1]
- Scope 3 emissions increased by 30.9% compared with 2020 due largely to cloud and AI infrastructure expansion. [1]
- Microsoft used approximately 23.6 million MWh of renewable electricity during FY2023. [1]
- Microsoft has contracted almost 20 GW of renewable energy capacity globally. [1]
- Microsoft reports a global datacentre Power Usage Effectiveness (PUE) of 1.16. [2]
- Microsoft reports a global Water Usage Effectiveness (WUE) of 0.30 litres per kWh. [2]
- Microsoft introduced a zero-water evaporation cooling design that can save more than 125 million litres of water per datacentre each year. [3]

### 2.2 LB vs MB in practice (2–4 sentences)
Location-based (LB) emissions are calculated using the actual carbon intensity of the electricity grid supplying a datacentre. Market-based (MB) emissions are calculated using renewable-energy contracts and certificates purchased by the company.
LB emissions are more useful for engineering decisions because they show the real environmental impact of running workloads in a specific region and time period. A workload running in a coal-intensive region will have higher LB emissions than the same workload running in a region powered by cleaner electricity.
Microsoft's Azure Carbon Optimization tool allows customers to view emissions data by subscription, service, and location, helping them identify lower-carbon deployment options. [4]

### 2.3 Risks & trade‑offs (grid & water) (≈1 paragraph)
- Datacentre operators must balance performance requirements with environmental impacts. Locating datacentres close to users reduces network latency, but these locations may rely on electricity grids with higher carbon intensity. Moving workloads to cleaner regions can reduce location-based emissions but may slightly increase latency. Water use is another important consideration. Many facilities use evaporative cooling because it improves energy efficiency, but it can significantly increase water consumption, especially during hot weather when cooling demand is highest. Peak-day water demand may place pressure on local water resources in water-stressed areas. To reduce this issue, Microsoft has begun deploying datacentre designs that use zero-water evaporation cooling systems while maintaining operational efficiency. [2][3]
---

## 3) Case B — Digital platform: <Netflix>

### 3.1 What’s public (policies, metrics)
Netflix publishes annual environmental reporting and climate targets through its ESG reports.
Netflix reported approximately 1.04 million tonnes CO₂e total emissions in 2024. [5]
Scope 1 emissions were approximately 50,000 tonnes CO₂e. [5]
Market-based Scope 2 emissions were reported as zero due to renewable electricity matching. [5]
Scope 3 emissions accounted for approximately 987,000 tonnes CO₂e and represent the largest share of Netflix's footprint. [5]
Netflix aims to reduce emissions by around 50% by 2030 compared with its baseline. [5]
Netflix matches 100% of its electricity consumption with renewable electricity certificates. [5]

### 3.2 Operational realities & carbon‑aware opportunities (≈1 paragraph)
Netflix's primary workload is video streaming, supported by content delivery networks, video encoding, storage systems, recommendation engines, and analytics platforms. Real-time video streaming cannot easily be shifted because users expect immediate access to content. However, many supporting tasks such as video transcoding, data analytics, reporting, and machine-learning processing do not require immediate execution. Netflix could reduce location-based emissions by scheduling these non-urgent workloads during periods when electricity grids have lower carbon intensity or by running them in lower-carbon regions. This approach would reduce emissions without affecting streaming quality or user experience. [4]

### 3.3 Water awareness (3–5 sentences)
Netflix does not publicly disclose detailed datacentre water-use metrics because much of its infrastructure relies on cloud providers and content delivery networks. As a result, the platform's water footprint is largely indirect. However, workloads hosted by cloud providers in water-stressed regions may contribute to increased cooling-water demand. To improve transparency, Netflix should report estimated infrastructure-related water impacts, regional exposure to water stress, and any associated WUE metrics where available.

---
## 4) Two concrete recommendations (≈150–200 words total)
- **For the operator**:
Microsoft should publish region-level location-based carbon-intensity and water-use data across all Azure regions. This would allow customers to make more informed workload-placement decisions and support carbon-aware computing strategies. Microsoft should also publish regional WUE values and peak-day water-demand information to improve transparency in water-stressed areas. 
- **For the platform**:
  Netflix should automatically schedule non-urgent processing tasks, such as analytics and video encoding, during periods of lower grid carbon intensity. This would reduce emissions without affecting user experience. Netflix should also provide more detailed reporting on infrastructure-related carbon and water impacts so stakeholders can better understand the environmental effects of large-scale streaming operations.

---

## References (numbered list with links)
[1] Microsoft Environmental Sustainability Report 2024
https://blogs.microsoft.com/on-the-issues/2024/05/15/microsoft-environmental-sustainability-report-2024/

[2] Microsoft Datacenter Sustainability Metrics
https://datacenters.microsoft.com/sustainability/efficiency/

[3] Microsoft Zero-Water Datacenter Cooling Design
https://www.microsoft.com/en-us/microsoft-cloud/blog/2024/12/09/sustainable-by-design-next-generation-datacenters-consume-zero-water-for-cooling/

[4] Azure Carbon Optimization Documentation
https://learn.microsoft.com/en-us/azure/carbon-optimization/overview

[5] Netflix ESG Report 2024
https://s22.q4cdn.com/959853165/files/doc_downloads/2025/6/2024-Netflix-Environmental-Social-Governance-Report.pdf

[6] International Energy Agency (IEA) Data Centres and Data Transmission Networks
https://www.iea.org/energy-system/buildings/data-centres-and-data-transmission-networks
