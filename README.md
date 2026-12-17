# Awesome-Digital-Experience-Management

## Top Digital Experience Management Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Real User Monitoring (RUM), Session Replay, Behavioral Heatmaps, Synthetic Monitoring, Core Web Vitals & Digital Network Experience*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Digital Experience Management (DEM)**. These tools measure, visualize, and optimize end-user satisfaction across web and mobile applications—combining Real User Monitoring (RUM), Core Web Vitals tracking, pixel-accurate session replay, click/scroll heatmaps, rage-click and frustration detection, synthetic transaction checks, and end-to-end network path visibility.



**Examples** include Dynatrace User Experience Management, FullStory, Contentsquare, Quantum Metric, Glassbox, Catchpoint, ThousandEyes, Datadog DEM, New Relic Browser, and Raygun (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, privacy-first session replay, Core Web Vitals telemetry, synthetic browser testing, product behavioral analytics, and network path monitoring — ideal for frontend architects, SREs, product engineers, and UX performance teams.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Product | Description | Starting Tier Pricing | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Cisco ThousandEyes](https://thousandeyes.com)** | Network and digital experience intelligence platform providing hop-by-hop internet path visualization, synthetic web transaction monitoring, and endpoint user experience telemetry. | Annual subscription based on ThousandEyes Units (custom quote per test type, frequency, and agent scale) | **15-day free trial** (no credit card required); limited unit allocation across Cloud/Enterprise Agents with restricted historical retention | **~$460B–$484B** market cap / **$63.33B** FY26 revenue (Cisco Systems) |
| **[Datadog Digital Experience Monitoring (DEM)](https://datadoghq.com)** | Full-stack DEM solution combining Real User Monitoring (RUM), session replay, Core Web Vitals, mobile crash reporting, and synthetic browser tests correlated with APM traces. | **$0.15 / 1,000 sessions/mo** (RUM Measure); **$3.00 / 1,000 sessions/mo** (RUM Investigate); **+$2.50 / 1,000 sessions/mo** (Session Replay) | **14-day free trial** with full DEM/RUM ingestion; permanent Free tier (up to 5 infra hosts) excludes RUM and Synthetics | **~$60B–$62B** market cap / **$3.43B** FY25 revenue ($4.28B+ TTM) |
| **[Dynatrace Digital Experience Management (DEM)](https://dynatrace.com)** | AI-powered DEM suite uniting Real User Monitoring (RUM), 4K session replay, mobile app crash analytics, and global synthetic monitoring tied directly to backend distributed traces. | **$0.00225 / session** (~$2.25 per 1,000 sessions) for RUM; **$0.0045 / session** for RUM + Session Replay | **15-day free trial** with full platform/Grail access (no permanent free tier; public Playground sandbox available) | **~$13B–$14B** market cap / **$2.018B** FY26 revenue |
| **[New Relic Browser & Synthetic Monitoring](https://newrelic.com)** | Frontend observability suite measuring page load timing, AJAX/Fetch latency, JavaScript errors, Core Web Vitals, and globally distributed scripted browser checks. | **$0.005 / additional non-ping synthetic check** on paid tiers (Standard/Pro/Enterprise) | **Free forever tier**: **100 GB/mo** data ingest, **500 non-ping synthetic checks/mo** (unlimited Ping Monitors), **1 Full Platform User**, 8-day retention | **$6.5B** acquisition valuation (2023) / **~$926M** annual revenue |
| **[Contentsquare (including Hotjar & Heap)](https://contentsquare.com)** | Digital experience analytics cloud visualizing customer journeys, zone-based revenue heatmaps, page-speed impact, and struggle scores across web and mobile apps. | **$49/mo** (~$39/mo billed annually) for Growth (~7,000 sessions/mo); Heap Growth starts at **~$3,600/yr** | **Free forever tier**: up to **200,000 sessions/mo** (10,000 replays, 1 project, 1-month retention) on Contentsquare; **10,000 sessions/mo** on Heap | **$5.6B** private valuation / **~$100M–$556M** est. ARR |
| **[FullStory](https://fullstory.com)** | Behavioral data and digital experience intelligence platform offering high-fidelity session replay, heatmaps, frustration signal detection (rage clicks, dead clicks), and conversion funnels. | Custom quote for Business, Advanced, and Enterprise tiers (starts after exceeding free tier) | **Free forever tier** (FullstoryFree): **30,000 sessions/mo**, **10 user seats**, **5,000 server-side events/mo**, 12-month data retention | **$1.8B** private valuation / **~$90M–$100M+** est. ARR |
| **[Quantum Metric](https://quantummetric.com)** | Continuous product design and DEM platform quantifying technical errors, API latency, and UX friction in real-time revenue impact with automated session replay. | **~$25,000/yr** estimated starting enterprise configuration (session-volume based) | **Custom sales-led POC / demo only** (no self-serve free tier or standard trial; POC limits defined per Order Form, e.g., single property) | **$1B** private valuation / **$100M+** ARR |
| **[Catchpoint](https://catchpoint.com)** | Internet Performance Monitoring (IPM) and synthetic DEM platform running active tests from thousands of global backbone, broadband, and wireless nodes to detect DNS, BGP, CDN, and frontend slowdowns. | **$180/yr** entry WebPageTest Pro (~1,000 runs/mo); **$999/mo** (~$11,988/yr) Expert; **$25,000–$50,000+/yr** Enterprise IPM | **14- to 30-day sales-assisted Proof of Value (POV) trial** (no permanent free tier; 15 MB page/file cap, 1,200 URLs/test) | **>$250M** acquisition valuation (LogicMonitor, Dec 2025) / **~$28M+** est. revenue |
| **[Glassbox](https://glassbox.com)** | Enterprise digital experience intelligence solution capturing every web and native mobile interaction, struggle pattern, and technical anomaly for banking, insurance, and retail. | **~$200,000+/yr** median enterprise contract (session-based custom quote) | **Custom sales-led POC / demo only** (no permanent free tier or self-serve free trial) | **~$150M** acquisition valuation (2024) / **$57.3M** ARR |
| **[Raygun](https://raygun.com)** | Developer-focused error, crash, and Real User Monitoring platform pinpointing slow page loads, frontend exceptions, and individual user session performance bottlenecks. | **$80/mo** billed annually (**$120/mo** monthly) for Basic plan (**100,000 sessions/mo**) | **14-day free trial** (no credit card required, unlimited monitoring during trial; no permanent free tier) | **~$14.5M** est. ARR (bootstrapped) |



## Open-Source GitHub Projects



- **[OpenReplay](https://github.com)**  

  Flagship self-hosted, open-source session replay and developer debugging suite featuring DOM playback, DevTools network/console inspection, performance metrics, and privacy-first PII masking.



- **[PostHog](https://github.com)**  

  All-in-one open-source product and digital experience analytics platform combining session recording, heatmaps, Web Vitals, funnels, feature flags, and A/B experimentation.



- **[Highlight.io](https://github.com)**  

  Open-source, full-stack monitoring platform unifying pixel-perfect session replay, frontend/backend error monitoring, logging, and OpenTelemetry tracing.



- **[Microsoft Clarity (Open-Source Core SDK - `clarity-js`)](https://github.com)**  

  Open-source client-side behavioral analytics and session recording engine capturing DOM mutations, pointer/scroll heatmaps, and rage-click signals with minimal performance overhead.



- **[rrweb (Record and Replay the Web)](https://github.com)**  

  Foundational open-source JavaScript library for recording and replaying DOM interactions with high fidelity, serving as the core engine behind many modern session replay platforms.



- **[Sentry (Self-Hosted RUM & Session Replay)](https://github.com)**  

  Industry-standard open-source error monitoring and frontend performance suite capturing Web Vitals, slow UI renders, network spans, and privacy-scrubbed session replays.



- **[HyperDX](https://github.com)**  

  Open-source observability platform built on ClickHouse and OpenTelemetry correlating browser session replays directly with frontend console logs and backend microservice traces.



- **[Elastic RUM / OpenTelemetry Browser Instrumentation](https://github.com)**  

  Vendor-neutral open-source browser instrumentation libraries capturing document load times, user interactions, XHR/Fetch timings, and Core Web Vitals in standard OTel format.



- **[web-vitals (GoogleChrome)](https://github.com)**  

  Official, tiny (~2KB) open-source modular library for measuring all Google Core Web Vitals (LCP, INP, CLS, FCP, TTFB) in real users' browsers accurately.



- **[Grafana Faro](https://github.com)**  

  Open-source frontend observability SDK built by Grafana Labs for collecting Real User Monitoring (RUM) telemetry, Web Vitals, console logs, and JS errors into Grafana Loki and Tempo.



- **[Matomo](https://github.com)**  

  Leading self-hosted, privacy-compliant open-source web analytics platform supporting page performance timing, user flow tracking, event analytics, and heatmap/session extensions.



- **[Plausible Analytics](https://github.com)**  

  Lightweight (<1KB script), cookie-free, open-source web analytics platform built with Elixir and ClickHouse for fast, privacy-first user journey and page-performance tracking.



- **[Umami](https://github.com)**  

  Simple, fast, privacy-focused open-source web analytics solution providing real-time traffic, user retention, funnel analysis, and custom event tracking.



- **[Countly (Community Edition)](https://github.com)**  

  Open-source web, mobile, and desktop product analytics platform offering crash reporting, user profiles, retention cohorts, and custom event tracking.



- **[Sitespeed.io](https://github.com)**  

  Comprehensive open-source synthetic web performance testing suite automating real browsers (Chrome, Firefox) to measure Core Web Vitals, visual speed index, and Lighthouse scores.



- **[Google Lighthouse](https://github.com)**  

  Industry-standard open-source automated auditing tool for measuring frontend performance, accessibility, progressive web app quality, and SEO metrics in CI/CD or locally.



- **[Playwright](https://github.com)**  

  Modern open-source cross-browser automation framework widely used to build synthetic user-journey checks, multi-step transaction monitors, and visual regression tests.



- **[Checkly / Synthetics Open-Source Runner — Gatus](https://github.com)**  

  Developer-oriented open-source health dashboard and synthetic monitoring tool verifying endpoint latency, HTTP assertions, DNS resolution, and TLS health on a schedule.



- **[Smokeping](https://github.com)**  

  Battle-tested open-source network latency and packet-loss monitoring tool visualizing RTT jitter and multi-hop network degradation across global targets.



- **[MTR & Trippy (Network Path Diagnostics)](https://github.com)**  

  Modern open-source network diagnostic and traceroute tool written in Rust combining ping and traceroute to visualize hop-by-hop packet loss, jitter, and ASN paths like ThousandEyes.



### Additional Strong Open-Source Options



- **[Boomerang (Akamai / SOASTA)](https://github.com)** — Pioneering open-source JavaScript library for Real User Monitoring (RUM) measuring perceived page load speed and network timing from end-user browsers.

- **[k6 Browser (Grafana k6)](https://github.com)** — Open-source hybrid load and browser performance testing tool enabling teams to measure real frontend Core Web Vitals under simulated backend load.

- **[Aptabase](https://github.com)** — Open-source, privacy-first analytics SDK and self-hosted backend engineered specifically for mobile and desktop apps (Swift, Kotlin, Flutter, React Native, Tauri).

- **[Swetrix](https://github.com)** — Open-source, cookie-less web analytics and performance monitoring platform with real-time error tracking and page-speed metrics.
