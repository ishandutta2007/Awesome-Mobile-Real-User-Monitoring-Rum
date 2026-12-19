# Awesome Mobile RUM

<p align="center">
  <img src="assets/banner.svg" alt="Awesome Mobile RUM Banner" width="100%"/>
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Mobile-Real-User-Monitoring-Rum/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Mobile-Real-User-Monitoring-Rum?style=flat-square&logo=github&color=gold" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Mobile-Real-User-Monitoring-Rum/forks"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Mobile-Real-User-Monitoring-Rum?style=flat-square&logo=github&color=blue" alt="GitHub Forks" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Mobile-Real-User-Monitoring-Rum/blob/main/LICENSE"><img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Mobile-Real-User-Monitoring-Rum?style=flat-square&color=green" alt="License" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Mobile-Real-User-Monitoring-Rum/issues"><img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Mobile-Real-User-Monitoring-Rum?style=flat-square&color=red" alt="Issues" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Mobile-Real-User-Monitoring-Rum/pulls"><img src="https://img.shields.io/github/issues-pr/ishandutta2007/Awesome-Mobile-Real-User-Monitoring-Rum?style=flat-square&color=purple" alt="Pull Requests" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square&color=brightgreen" /></a>
</p>

---

## 📊 Sector Overview & Market Dynamics

The **Mobile Real User Monitoring (RUM)** market is estimated at **$4.2B–$5.8B ARR (2024)**, growing at ~18–22% CAGR driven by mobile-first digital transformation, App Store/Play Store quality mandates, and privacy-first telemetry requirements. The sector is **moderately concentrated** — the top 5 vendors (Datadog, Sentry, New Relic, Dynatrace, Embrace) capture ~55–60% of enterprise spend, but a vibrant open-source ecosystem (OpenTelemetry, OpenObserve, SigNoz, OpenReplay) and mid-market specialists (Instabug, Bugsnag, Raygun, Firebase) prevent winner-take-all dynamics, giving buyers meaningful choice across price, data residency, and observability depth.

---

## 🏢 SaaS / Hosted Platforms

| Platform | Starting Price (USD/mo) | Free Tier / Trial Limits | Company Size (Revenue / Valuation) | Platforms | Key Features |
|---|---|---|---|---|---|
| **[Datadog Mobile RUM](https://www.datadoghq.com/products/digital-experience/real-user-monitoring/)** | **$31/mo** per 10k sessions (RUM) + $31/mo per 10k session replays | **14-day free trial**; 1M sessions/mo free in Pro trial | **$2.1B ARR (2024)** • Valuation ~$38B | Android, iOS, React Native, Flutter, KMP | Full-stack RUM + Session Replay, backend APM correlation, OTLP native, error tracking, freeze/ANR detection |
| **[Sentry](https://sentry.io)** | **$26/mo** (Team plan, 50k events/mo) | **Free forever**: 5k errors/mo, 10k transactions/mo, 1 user, 30-day retention | **$600M+ ARR (2024)** • Valuation ~$3.2B | Android, iOS, React Native, Flutter, KMP, Unity, Xamarin | Crash reporting, ANR detection, release health, distributed tracing, session replay, mobile vitals |
| **[New Relic Mobile](https://newrelic.com)** | **$99/mo** per 100k sessions (Pro) | **Free tier**: 100 GB data ingest/mo, 1 free full-platform user, unlimited basic users | **$1.1B ARR (2024)** • Valuation ~$6.5B | iOS, Android, React Native, Flutter, Xamarin, Cordova | Crash rates, HTTP errors, slow interactions, device/OS fragmentation, NRQL queries |
| **[Dynatrace Mobile](https://dynatrace.com)** | **~$0.00225/session** (~$225/mo per 100k sessions) | **15-day free trial**; no permanent free tier | **$1.5B ARR (2024)** • Valuation ~$12B | iOS, Android, React Native, Flutter, Xamarin | AI-driven root cause, user journeys, apdex, crash analytics, backend correlation |
| **[Embrace](https://embrace.io)** | **$500/mo** (Startup plan, 100k sessions) | **14-day free trial**; no permanent free tier | **~$50M ARR (est. 2024)** • Valuation ~$500M (Series B $45M) | Android, iOS, React Native, Flutter, KMP, Unity | 100% session capture, OTLP-native, ANR/OOM, network calls, startup performance |
| **[Instabug (Luciq)](https://instabug.com)** | **$299/mo** (Pro, 25k sessions) | **14-day free trial**; **Free forever**: 1 app, 1k sessions/mo, basic crash reporting | **~$30M ARR (est. 2024)** • Valuation ~$200M | iOS, Android, React Native, Flutter, Cordova, Xamarin | Shake-to-report, session replay, APM, crash analytics, bug reporting, user surveys |
| **[BugSnag (SmartBear)](https://bugsnag.com)** | **$59/mo** (Team, 10k events) | **Free tier**: 2k events/mo, 1 seat, 30-day retention | **~$100M ARR (SmartBear, 2024)** • SmartBear valuation ~$1.5B | Android, iOS, React Native, Flutter, Unity, tvOS, watchOS | Release crash-free rates, NDK/native stack traces, diagnostic breadcrumbs, stability score |
| **[Firebase Crashlytics](https://firebase.google.com/products/crashlytics)** | **Free** (included in Firebase) | **Free forever**: Unlimited crashes, 250MB/day export, 90-day retention | **Part of Google Cloud ($43B+ ARR)** • Firebase valued ~$10B+ | iOS, Android, Flutter, Unity, React Native (via SDK) | Real-time crash reporting, non-fatal exceptions, app startup metrics, custom keys |
| **[Cisco AppDynamics Mobile RUM](https://appdynamics.com)** | **Contact sales** (typically $3,000+/mo entry) | **15-day free trial**; no permanent free tier | **Part of Cisco ($57B ARR)** • AppDynamics acquired $3.7B | iOS, Android, React Native, Xamarin, Cordova | Business transaction correlation, crash analytics, network requests, UI responsiveness |
| **[Raygun](https://raygun.com)** | **$29/mo** (Team, 10k sessions) | **14-day free trial**; **Free forever**: 10k sessions/mo, 1 user, 14-day retention | **~$15M ARR (est. 2024)** • Bootstrapped, profitable | iOS, Android, React Native, Flutter, Xamarin, Cordova, Unity | Crash reporting, RUM, app load timing, user session tracking, deployment tracking |

> **Notes on pricing**: Prices reflect publicly listed starting tiers as of **December 2024**. Enterprise contracts often include volume discounts, multi-product bundles, and negotiated terms. "Session" definitions vary: Datadog/Embrace/Instabug count *user sessions*; Sentry/Bugsnag count *error events*; New Relic counts *data ingest (GB)*. Always verify current pricing on vendor sites.

---

## 🌟 Open-Source GitHub Projects

| Project | ⭐ GitHub_Stars | Platforms | Description |
|---|---|---|---|
| **[OpenTelemetry Android](https://github.com/open-telemetry/opentelemetry-android)** | [![Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-android?style=social)](https://github.com/open-telemetry/opentelemetry-android/stargazers) | Android | Official CNCF OpenTelemetry SDK for Android: auto-instruments Activity/Fragment lifecycles, slow/frozen frames, crashes, ANRs, OkHttp calls |
| **[OpenTelemetry Swift](https://github.com/open-telemetry/opentelemetry-swift)** | [![Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-swift?style=social)](https://github.com/open-telemetry/opentelemetry-swift/stargazers) | iOS, iPadOS, tvOS, watchOS | Official CNCF OpenTelemetry SDK for Apple platforms: UIKit/SwiftUI lifecycles, URLSession spans, OTLP export |
| **[Sentry (Self-Hosted & SDKs)](https://github.com/getsentry/sentry)** | [![Stars](https://img.shields.io/github/stars/getsentry/sentry?style=social)](https://github.com/getsentry/sentry/stargazers) | Android, iOS, React Native, Flutter, Unity | Open-source error tracking & performance backend + mobile SDKs; self-hostable via Docker/K8s |
| **[OpenObserve](https://github.com/openobserve/openobserve)** | [![Stars](https://img.shields.io/github/stars/openobserve/openobserve?style=social)](https://github.com/openobserve/openobserve/stargazers) | Android, iOS, React Native | High-performance observability platform: RUM SDKs, session replay, error tracking, Parquet/S3 storage, SQL querying |
| **[OpenReplay](https://github.com/openreplay/openreplay)** | [![Stars](https://img.shields.io/github/stars/openreplay/openreplay?style=social)](https://github.com/openreplay/openreplay/stargazers) | iOS, Android, React Native | Self-hosted session replay + frontend observability; native trackers for mobile, DevTools-like replay UI |
| **[Measure](https://github.com/measure-sh/measure)** | [![Stars](https://img.shields.io/github/stars/measure-sh/measure?style=social)](https://github.com/measure-sh/measure/stargazers) | Android, iOS, Flutter, React Native | Apache 2.0 Crashlytics/Embrace alternative: adaptive capture, ANRs, traces, MCP AI debugging |
| **[SigNoz](https://github.com/SigNoz/signoz)** | [![Stars](https://img.shields.io/github/stars/SigNoz/signoz?style=social)](https://github.com/SigNoz/signoz/stargazers) | Android, iOS (via OTel) | OTel-native APM backend: ingests traces/metrics/logs from OTel Android/Swift into ClickHouse |
| **[PLCrashReporter](https://github.com/microsoft/plcrashreporter)** | [![Stars](https://img.shields.io/github/stars/microsoft/plcrashreporter?style=social)](https://github.com/microsoft/plcrashreporter/stargazers) | iOS, macOS, tvOS | Industry-standard MIT crash reporting engine powering commercial & open-source SDKs |
| **[KSCrash](https://github.com/kstenerud/KSCrash)** | [![Stars](https://img.shields.io/github/stars/kstenerud/KSCrash?style=social)](https://github.com/kstenerud/KSCrash/stargazers) | iOS, macOS, tvOS | Comprehensive crash reporter: Mach exceptions, signals, C++ exceptions, Obj-C/Swift errors, zombies |
| **[xCrash (iQIYI)](https://github.com/iqiyi/xCrash)** | [![Stars](https://img.shields.io/github/stars/iqiyi/xCrash?style=social)](https://github.com/iqiyi/xCrash/stargazers) | Android | Battle-tested crash library: Java exceptions, native C/C++ crashes, ANRs, OOM-safe |
| **[BugSnag Open-Source SDKs](https://github.com/bugsnag/bugsnag-android)** | [![Stars](https://img.shields.io/github/stars/bugsnag/bugsnag-android?style=social)](https://github.com/bugsnag/bugsnag-android/stargazers) | Android, iOS, React Native, Flutter | MIT/Apache SDKs for crash & breadcrumb collection, adaptable to custom OTLP/error backends |
| **[Noibu Session Replay Android](https://github.com/Noibu/session-replay-android)** | [![Stars](https://img.shields.io/github/stars/Noibu/session-replay-android?style=social)](https://github.com/Noibu/session-replay-android/stargazers) | Android, Jetpack Compose | Open-source UI interaction replays, lifecycle milestones, uncaught exceptions |
| **[Mobile OTel SDK (barrysolomon)](https://github.com/barrysolomon/mobile-otel)** | [![Stars](https://img.shields.io/github/stars/barrysolomon/mobile-otel?style=social)](https://github.com/barrysolomon/mobile-otel/stargazers) | Android, iOS, React Native | OTel-native RUM SDK: on-device crash-safe ring buffers, conditional policy-driven export |
| **[Grafana Faro & Mobile O11y Demo](https://github.com/grafana/mobile-o11y-demo)** | [![Stars](https://img.shields.io/github/stars/grafana/mobile-o11y-demo?style=social)](https://github.com/grafana/mobile-o11y-demo/stargazers) | Android, iOS | Reference architecture + dashboards: OTel RUM pipelines → Grafana Loki/Tempo |
| **[PostHog Mobile](https://github.com/PostHog/posthog)** | [![Stars](https://img.shields.io/github/stars/PostHog/posthog?style=social)](https://github.com/PostHog/posthog/stargazers) | iOS, Android, React Native, Flutter | Open-source product OS: session replay, crash capture, feature flags, analytics |
| **[Quash Max](https://github.com/quashai/quash)** | [![Stars](https://img.shields.io/github/stars/quashai/quash?style=social)](https://github.com/quashai/quash/stargazers) | Android, iOS, React Native, Flutter | All-in-one bug reporting & crash analytics: shake-to-report, device logs, self-hosted backend |
| **[ACRA](https://github.com/ACRA/acra)** | [![Stars](https://img.shields.io/github/stars/ACRA/acra?style=social)](https://github.com/ACRA/acra/stargazers) | Android | Mature self-hosted crash collection with customizable senders (Acrarium backend) |
| **[Matrix (Tencent)](https://github.com/Tencent/matrix)** | [![Stars](https://img.shields.io/github/stars/Tencent/matrix?style=social)](https://github.com/Tencent/matrix/stargazers) | Android, iOS | APM framework: UI jank, frame drops, ANRs, memory leaks, I/O bottlenecks |
| **[LeakCanary (Square)](https://github.com/square/leakcanary)** | [![Stars](https://img.shields.io/github/stars/square/leakcanary?style=social)](https://github.com/square/leakcanary/stargazers) | Android | Automated memory leak detection & heap dump analysis |
| **[otel-kmp](https://github.com/open-telemetry/opentelemetry-kotlin)** | [![Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-kotlin?style=social)](https://github.com/open-telemetry/opentelemetry-kotlin/stargazers) | KMP (Android + iOS) | Unified distributed tracing & RUM spans across shared Kotlin Multiplatform codebases |

> **Stars_Counts** are live via badges (style=social). Click any badge to view stargazers. Table sorted by GitHub_Stars **descending** (as of Dec 2024).

---

### 🔧 Frameworks for Building Custom Stacks

Combine **OpenTelemetry Android / Swift** or **Measure** with **OpenTelemetry Collector**, **OpenObserve / SigNoz / Grafana Tempo**, and **OpenReplay** for a complete, vendor-independent mobile RUM and session replay stack. 🛠️

---

## 🤝 How to Contribute

1. **Fork** the repo 🍴
2. **Add/edit** entries in `README.md` (follow existing format)
3. **Include**: name, link, 1–2 sentence description, pricing (SaaS), free tier/trial details, company size, platforms, and whether SaaS or open-source
4. **Submit PR** with a short explanation ✨

---

## 📜 Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement 📋
- Mobile RUM and session replay SDKs capturing user interactions, screen recordings, IP addresses, or device identifiers **must** implement PII masking and comply with **GDPR**, **CCPA**, Apple App Store / Google Play privacy manifests, and **HIPAA** ⚖️

---

## ⭐ Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Mobile-Real-User-Monitoring-Rum&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Mobile-Real-User-Monitoring-Rum&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Mobile-Real-User-Monitoring-Rum&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Mobile-Real-User-Monitoring-Rum&type=date&legend=top-left)

---

## 💖 Support

If you find this curated list helpful, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing improvements
- 📢 **Sharing** with your mobile engineering teams
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support keeps this list updated and comprehensive for the mobile observability community! 🚀

---

<p align="center">
  Made with ❤️ for mobile engineers, SREs, and platform teams worldwide
</p>
