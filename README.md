![Awesome Digital Experience Management Banner](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=hhite" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Digital-Experience-Management/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Digital-Experience-Management?style=flat-square" alt="GitHub_Stars"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Digital-Experience-Management/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Digital-Experience-Management?style=flat-square" alt="GitHub forks"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome Digital Experience Management (DEM)

**Curated List of SaaS/Commercial Platforms & Open-Source GitHub Projects for Digital Experience Management (DEM)**  
*Focused on Real User Monitoring (RUM), Session Replay, Behavioral Heatmaps, Synthetic Monitoring, Core Web Vitals, Frontend Observability & Digital Network Experience*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source GitHub projects** for **Digital Experience Management (DEM)** and **frontend observability**. These tools measure, visualize, and optimize end-user satisfaction across web and mobile applications—combining Real User Monitoring (RUM), Core Web Vitals (LCP, INP, CLS) tracking, pixel-accurate session replay, click/scroll heatmaps, rage-click and frustration detection, synthetic transaction checks, and end-to-end network path visibility.

**Open-source emphasis**: Includes major active self-hosted projects for privacy-first session replay, Core Web Vitals telemetry, synthetic browser testing, product behavioral analytics, and network path monitoring — ideal for frontend architects, SREs, product engineers, and UX performance teams.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global **Digital Experience Monitoring (DEM)** market is estimated at **$4.15 billion – $4.5 billion in 2026** (up from ~$3.9B–$4.0B in 2025), growing at a **12%–18% CAGR** driven by cloud-native architectures, AI-powered observability, and Core Web Vitals optimization. The sector exhibits **medium concentration**: major unified observability platforms (Cisco ThousandEyes, Datadog, Dynatrace, New Relic) capture the majority of enterprise spend, while a **moderately fragmented** long tail of specialized session-replay, behavioral analytics, and open-source tools competes on privacy, self-hosting, and developer ergonomics.

---

## ☁️ SaaS / Hosted Platforms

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

---

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub Stars_Count (descending):

- **[Playwright](https://github.com/microsoft/playwright)** [![Stars](https://img.shields.io/github/stars/microsoft/playwright?style=social&color=white)](https://github.com/microsoft/playwright/stargazers)  
  Modern open-source cross-browser automation framework widely used to build synthetic user-journey checks, multi-step transaction monitors, and visual regression tests.

- **[Uptime Kuma](https://github.com/louislam/uptime-kuma)** [![Stars](https://img.shields.io/github/stars/louislam/uptime-kuma?style=social&color=white)](https://github.com/louislam/uptime-kuma/stargazers)  
  Self-hosted, easy-to-use synthetic uptime and latency monitoring tool supporting HTTP(s), TCP, Ping, DNS, and status pages with multi-channel alerting.

- **[Sentry (Self-Hosted RUM & Session Replay)](https://github.com/getsentry/sentry)** [![Stars](https://img.shields.io/github/stars/getsentry/sentry?style=social&color=white)](https://github.com/getsentry/sentry/stargazers)  
  Industry-standard open-source error monitoring and frontend performance suite capturing Web Vitals, slow UI renders, network spans, and privacy-scrubbed session replays.

- **[PostHog](https://github.com/PostHog/posthog)** [![Stars](https://img.shields.io/github/stars/PostHog/posthog?style=social&color=white)](https://github.com/PostHog/posthog/stargazers)  
  All-in-one open-source product and digital experience analytics platform combining session recording, heatmaps, Web Vitals, funnels, feature flags, and A/B experimentation.

- **[Umami](https://github.com/umami-software/umami)** [![Stars](https://img.shields.io/github/stars/umami-software/umami?style=social&color=white)](https://github.com/umami-software/umami/stargazers)  
  Simple, fast, privacy-focused open-source web analytics solution providing real-time traffic, user retention, funnel analysis, and custom event tracking.

- **[Grafana k6 (k6 Browser)](https://github.com/grafana/k6)** [![Stars](https://img.shields.io/github/stars/grafana/k6?style=social&color=white)](https://github.com/grafana/k6/stargazers)  
  Open-source hybrid load and browser performance testing tool enabling teams to measure real frontend Core Web Vitals under simulated backend load.

- **[Google Lighthouse](https://github.com/GoogleChrome/lighthouse)** [![Stars](https://img.shields.io/github/stars/GoogleChrome/lighthouse?style=social&color=white)](https://github.com/GoogleChrome/lighthouse/stargazers)  
  Industry-standard open-source automated auditing tool for measuring frontend performance, accessibility, progressive web app quality, and SEO metrics in CI/CD or locally.

- **[Plausible Analytics](https://github.com/plausible/analytics)** [![Stars](https://img.shields.io/github/stars/plausible/analytics?style=social&color=white)](https://github.com/plausible/analytics/stargazers)  
  Lightweight (<1KB script), cookie-free, open-source web analytics platform built with Elixir and ClickHouse for fast, privacy-first user journey and page-performance tracking.

- **[Matomo](https://github.com/matomo-org/matomo)** [![Stars](https://img.shields.io/github/stars/matomo-org/matomo?style=social&color=white)](https://github.com/matomo-org/matomo/stargazers)  
  Leading self-hosted, privacy-compliant open-source web analytics platform supporting page performance timing, user flow tracking, event analytics, and heatmap/session extensions.

- **[rrweb (Record and Replay the Web)](https://github.com/rrweb-io/rrweb)** [![Stars](https://img.shields.io/github/stars/rrweb-io/rrweb?style=social&color=white)](https://github.com/rrweb-io/rrweb/stargazers)  
  Foundational open-source JavaScript library for recording and replaying DOM interactions with high fidelity, serving as the core engine behind many modern session replay platforms.

- **[OpenReplay](https://github.com/openreplay/openreplay)** [![Stars](https://img.shields.io/github/stars/openreplay/openreplay?style=social&color=white)](https://github.com/openreplay/openreplay/stargazers)  
  Flagship self-hosted, open-source session replay and developer debugging suite featuring DOM playback, DevTools network/console inspection, performance metrics, and privacy-first PII masking.

- **[Gatus](https://github.com/TwiN/gatus)** [![Stars](https://img.shields.io/github/stars/TwiN/gatus?style=social&color=white)](https://github.com/TwiN/gatus/stargazers)  
  Developer-oriented open-source health dashboard and synthetic monitoring tool verifying endpoint latency, HTTP assertions, DNS resolution, and TLS health on a schedule.

- **[HyperDX](https://github.com/hyperdxio/hyperdx)** [![Stars](https://img.shields.io/github/stars/hyperdxio/hyperdx?style=social&color=white)](https://github.com/hyperdxio/hyperdx/stargazers)  
  Open-source observability platform built on ClickHouse and OpenTelemetry correlating browser session replays directly with frontend console logs and backend microservice traces.

- **[Highlight.io](https://github.com/highlight/highlight)** [![Stars](https://img.shields.io/github/stars/highlight/highlight?style=social&color=white)](https://github.com/highlight/highlight/stargazers)  
  Open-source, full-stack monitoring platform unifying pixel-perfect session replay, frontend/backend error monitoring, logging, and OpenTelemetry tracing.

- **[web-vitals (GoogleChrome)](https://github.com/GoogleChrome/web-vitals)** [![Stars](https://img.shields.io/github/stars/GoogleChrome/web-vitals?style=social&color=white)](https://github.com/GoogleChrome/web-vitals/stargazers)  
  Official, tiny (~2KB) open-source modular library for measuring all Google Core Web Vitals (LCP, INP, CLS, FCP, TTFB) in real users' browsers accurately.

- **[Trippy (Network Path Diagnostics)](https://github.com/fujiapple852/trippy)** [![Stars](https://img.shields.io/github/stars/fujiapple852/trippy?style=social&color=white)](https://github.com/fujiapple852/trippy/stargazers)  
  Modern open-source network diagnostic and traceroute tool written in Rust combining ping and traceroute to visualize hop-by-hop packet loss, jitter, and ASN paths.

- **[OpenPanel](https://github.com/Openpanel-dev/openpanel)** [![Stars](https://img.shields.io/github/stars/Openpanel-dev/openpanel?style=social&color=white)](https://github.com/Openpanel-dev/openpanel/stargazers)  
  Open-source product and web analytics platform combining Mixpanel-style event tracking with Plausible-style real-time dashboards and user journey funnels.

- **[Countly (Community Edition)](https://github.com/Countly/countly-server)** [![Stars](https://img.shields.io/github/stars/Countly/countly-server?style=social&color=white)](https://github.com/Countly/countly-server/stargazers)  
  Open-source web, mobile, and desktop product analytics platform offering crash reporting, user profiles, retention cohorts, and custom event tracking.

- **[Sitespeed.io](https://github.com/sitespeedio/sitespeed.io)** [![Stars](https://img.shields.io/github/stars/sitespeedio/sitespeed.io?style=social&color=white)](https://github.com/sitespeedio/sitespeed.io/stargazers)  
  Comprehensive open-source synthetic web performance testing suite automating real browsers (Chrome, Firefox) to measure Core Web Vitals, visual speed index, and Lighthouse scores.

- **[OpenTelemetry JS (Browser Instrumentation)](https://github.com/open-telemetry/opentelemetry-js)** [![Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-js?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-js/stargazers)  
  Vendor-neutral open-source browser instrumentation libraries capturing document load times, user interactions, XHR/Fetch timings, and Core Web Vitals in standard OTel format.

- **[Microsoft Clarity (`clarity-js`)](https://github.com/microsoft/clarity)** [![Stars](https://img.shields.io/github/stars/microsoft/clarity?style=social&color=white)](https://github.com/microsoft/clarity/stargazers)  
  Open-source client-side behavioral analytics and session recording engine capturing DOM mutations, pointer/scroll heatmaps, and rage-click signals with minimal performance overhead.

- **[Smokeping](https://github.com/oetiker/SmokePing)** [![Stars](https://img.shields.io/github/stars/oetiker/SmokePing?style=social&color=white)](https://github.com/oetiker/SmokePing/stargazers)  
  Battle-tested open-source network latency and packet-loss monitoring tool visualizing RTT jitter and multi-hop network degradation across global targets.

- **[Boomerang (Akamai / SOASTA)](https://github.com/akamai/boomerang)** [![Stars](https://img.shields.io/github/stars/akamai/boomerang?style=social&color=white)](https://github.com/akamai/boomerang/stargazers)  
  Pioneering open-source JavaScript library for Real User Monitoring (RUM) measuring perceived page load speed and network timing from end-user browsers.

- **[Aptabase](https://github.com/aptabase/aptabase)** [![Stars](https://img.shields.io/github/stars/aptabase/aptabase?style=social&color=white)](https://github.com/aptabase/aptabase/stargazers)  
  Open-source, privacy-first analytics SDK and self-hosted backend engineered specifically for mobile and desktop apps (Swift, Kotlin, Flutter, React Native, Tauri).

- **[Swetrix](https://github.com/Swetrix/swetrix-api)** [![Stars](https://img.shields.io/github/stars/Swetrix/swetrix-api?style=social&color=white)](https://github.com/Swetrix/swetrix-api/stargazers)  
  Open-source, cookie-less web analytics and performance monitoring platform with real-time error tracking and page-speed metrics.

- **[Grafana Faro](https://github.com/grafana/faro-web-sdk)** [![Stars](https://img.shields.io/github/stars/grafana/faro-web-sdk?style=social&color=white)](https://github.com/grafana/faro-web-sdk/stargazers)  
  Open-source frontend observability SDK built by Grafana Labs for collecting Real User Monitoring (RUM) telemetry, Web Vitals, console logs, and JS errors into Grafana Loki and Tempo.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Digital-Experience-Management&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Digital-Experience-Management&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Digital Experience Management**! 🙏

If you found this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize or contribute new DEM tools
- 📢 **Share** it with your SRE, frontend, and product engineering teams

☕ **Buy me a coffee / Sponsor**: [GitHub Sponsors — ishandutta2007](https://github.com/sponsors/ishandutta2007)
