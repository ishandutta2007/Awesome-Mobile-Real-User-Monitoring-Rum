# Awesome-Mobile-Real-User-Monitoring-Rum

# Top Mobile Real User Monitoring (RUM) Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Mobile App Performance, Crash & ANR Reporting, Session Replay, Cold Start Latency & OTLP Telemetry*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Mobile Real User Monitoring (RUM)**. These tools passively capture real-world client-side telemetry across iOS, Android, React Native, Flutter, and Kotlin Multiplatform apps—measuring cold/warm app launch times, UI frame drops/frozen frames, Application Not Responding (ANR) events, native NDK/Swift crashes, network latency, and visual session replays.

**Examples** include Datadog Mobile Real User Monitoring (RUM), Sentry, Embrace, Firebase Crashlytics, Instabug (Luciq), New Relic Mobile, Dynatrace Mobile, Bugsnag, AppDynamics, and Raygun (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for OpenTelemetry mobile RUM SDKs, self-hosted Crashlytics alternatives, open-source mobile session replay, adaptive on-device crash buffers, and cross-platform error-tracking backends — ideal for mobile engineers, SREs, and platform teams building privacy-first mobile observability.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Datadog Mobile Real User Monitoring (RUM)](https://www.datadoghq.com/products/digital-experience/real-user-monitoring/)**  
  Full-stack mobile RUM and Session Replay across Android, iOS, React Native, Flutter, and Kotlin Multiplatform correlated directly with backend APM traces.

- **[Sentry](https://sentry.io)**  
  Application monitoring platform delivering mobile crash reporting, ANR detection, release health tracking, distributed tracing, and mobile session replay.

- **[Embrace](https://embrace.io)**  
  OpenTelemetry-powered mobile observability platform capturing 100% of user sessions, ANRs, OOMs, network calls, and technical performance metrics.

- **[Firebase Crashlytics](https://google.com)**  
  Lightweight real-time crash reporter and performance monitoring suite by Google tracking fatal crashes, non-fatal exceptions, and app startup stability.

- **[Instabug (Luciq)](https://instabug.com)**  
  Mobile observability and in-app bug reporting platform combining shake-to-report feedback, crash analytics, session replay, and APM performance monitoring.

- **[New Relic Mobile](https://newrelic.com)**  
  Mobile APM and RUM solution monitoring crash rates, HTTP network errors, slow interaction traces, and device/OS fragmentation across iOS and Android.

- **[Dynatrace Mobile](https://dynatrace.com)**  
  AI-driven mobile real user monitoring capturing user journeys, crash analytics, apdex ratings, and automated root-cause correlation with backend services.

- **[BugSnag (SmartBear)](https://bugsnag.com)**  
  Mobile stability management and error monitoring platform tracking release crash-free rates, NDK/native stack traces, and diagnostic breadcrumbs.

- **[Cisco AppDynamics Mobile RUM](https://appdynamics.com)**  
  Enterprise mobile real user monitoring correlating mobile app crashes, network requests, and UI responsiveness with end-to-end business transactions.

- **[Raygun](https://raygun.com)**  
  Crash reporting and real user monitoring suite providing granular stack traces, app load timing, and user session tracking for mobile and cross-platform apps.

## Open-Source GitHub Projects

- **[Measure](https://github.com/measure-sh/measure)**  
  Apache 2.0 open-source alternative to Firebase Crashlytics and Embrace supporting Android, iOS, Flutter, and React Native with adaptive capture, ANRs, traces, and MCP AI debugging.

- **[OpenTelemetry Android (`opentelemetry-android`)](https://github.com/open-telemetry/opentelemetry-android)**  
  Official CNCF OpenTelemetry mobile RUM SDK for Android automatically instrumenting Activity/Fragment lifecycles, slow/frozen rendering, crashes, ANRs, and OkHttp calls.

- **[OpenTelemetry Swift (`opentelemetry-swift`)](https://github.com/open-telemetry/opentelemetry-swift)**  
  Official CNCF OpenTelemetry SDK for iOS, iPadOS, tvOS, and watchOS capturing UIKit/SwiftUI view lifecycles, URLSession network spans, and OTLP telemetry.

- **[Sentry (Self-Hosted & Mobile SDKs)](https://github.com/getsentry/sentry)**  
  Open-source error tracking and mobile performance monitoring backend paired with open-source Android, iOS, React Native, and Flutter SDKs.

- **[OpenObserve (Mobile RUM & Session Replay)](https://github.com/openobserve/openobserve)**  
  High-performance open-source observability platform featuring native Android, iOS, and React Native RUM SDKs with session replay, error tracking, and Parquet/S3 storage.

- **[OpenReplay](https://github.com/openreplay/openreplay)**  
  Self-hosted open-source session replay and frontend observability suite offering native session replay trackers for iOS, Android, and React Native (`openreplay/android-tracker`).

- **[Mobile OTel SDK (`barrysolomon/mobile-otel`)](https://github.com/barrysolomon/mobile-otel)**  
  OpenTelemetry-native mobile RUM SDK for Android, iOS, and React Native featuring on-device crash-safe ring buffers and conditional policy-driven export around crashes/ANRs.

- **[GlitchTip](https://gitlab.com)**  
  Lightweight, open-source Sentry-compatible error tracking and uptime monitoring platform working out-of-the-box with official Sentry mobile SDKs.

- **[Grafana Faro & Mobile O11y Demo](https://github.com/grafana/mobile-o11y-demo)**  
  Open-source reference architecture and Grafana dashboards connecting native Android and iOS OpenTelemetry RUM pipelines into Grafana Loki and Tempo.

- **[PostHog (Mobile Session Replay & Analytics)](https://github.com)**  
  Open-source product OS providing mobile SDKs (iOS, Android, React Native, Flutter) with mobile session replay, crash/exception capture, and feature flags.

- **[Quash Max](https://github.com)**  
  Open-source all-in-one mobile bug reporting and crash analytics tool with shake-to-report replays, device logs, and Spring Boot/Next.js self-hosted backend.

- **[SigNoz](https://github.com)**  
  OpenTelemetry-native APM and observability backend ingesting OTLP traces, metrics, and logs from `opentelemetry-android` and `opentelemetry-swift` into ClickHouse.

- **[PLCrashReporter](https://github.com)**  
  Industry-standard MIT-licensed in-process crash reporting engine for iOS, macOS, and tvOS powering leading commercial and open-source mobile crash SDKs.

- **[KSCrash](https://github.com)**  
  Comprehensive open-source iOS/Apple crash reporter handling Mach exceptions, signals, C++ exceptions, uncaught Objective-C/Swift errors, and zombie objects.

- **[xCrash (iQIYI)](https://github.com)**  
  Battle-tested open-source Android crash reporting library capturing Java exceptions, native C/C++ crashes, and ANRs reliably even under out-of-memory conditions.

- **[BugSnag Open-Source Mobile SDKs](https://github.com/bugsnag/bugsnag-android)**  
  MIT/Apache-licensed open-source Android, Cocoa, React Native, and Flutter crash and breadcrumb collection SDKs adaptable to custom OTLP/error backends.

- **[Noibu Android Session Replay](https://github.com/Noibu/session-replay-android)**  
  Open-source Android and Jetpack Compose SDK for capturing UI interaction session replays, lifecycle milestones, and uncaught exceptions.

### Additional Strong Open-Source Options

- **[OpenRUM](https://github.com/topics/openrum)** for a self-hosted high-throughput frontend and client-side error, API latency, and user journey console.
- **[ACRA (Application Crash Reports for Android)](https://github.com)** for mature, self-hosted Android crash report collection with customizable backend senders (Acrarium).
- **[Matrix (Tencent)](https://github.com)** for an Android/iOS APM framework detecting UI jank, frame drops, ANRs, memory leaks, and I/O bottlenecks.
- **[LeakCanary (Square)](https://github.com)** for automated memory leak detection and heap dump analysis in Android applications.
- **[otel-kmp (Kotlin Multiplatform OpenTelemetry)](https://www.myhappyplace.dev/blog/opentelemetry-kotlin-multiplatform-tracing-android-ios/)** for unified distributed tracing and RUM spans across shared Android and iOS codebases.

**Frameworks for building custom systems**: Combine **OpenTelemetry Android / Swift** or **Measure** with **OpenTelemetry Collector**, **OpenObserve / SigNoz / Grafana Tempo**, and **OpenReplay** for a complete, vendor-independent mobile RUM and session replay stack.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Mobile RUM and session replay SDKs capturing user interactions, screen recordings, IP addresses, or device identifiers must implement PII masking and comply with GDPR, CCPA, Apple App Store / Google Play privacy manifests, and HIPAA.
