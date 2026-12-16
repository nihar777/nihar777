# Nihar Devmurari

### React Native Platform & Infrastructure Engineer | TypeScript | Open Source Contributor

Contributor to **[react-native-reanimated](https://github.com/software-mansion/react-native-reanimated/pull/11526)** (Software Mansion), **[Mattermost](https://github.com/mattermost/mattermost-mobile/pulls?q=is%3Apr+author%3Anihar777)** and the **[React Native CLI](https://github.com/react-native-community/cli/pulls?q=is%3Apr+author%3Anihar777)**.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://in.linkedin.com/in/nihar-d-a71022116)
[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-2F855A?style=flat&logo=google-chrome&logoColor=white)](https://nihar7.vercel.app)
[![Email](https://img.shields.io/badge/Email-Contact-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:nihardevmurari7@gmail.com)
[![npm](https://img.shields.io/badge/npm-Apollo_Cache_Copilot-CB3837?style=flat&logo=npm&logoColor=white)](https://www.npmjs.com/package/apollo-cache-copilot)

---

## About Me

I'm a React Native engineer with **5+ years of experience**, working on the layer beneath the app: build systems, native module wiring, CLI tooling, caching and cross-platform correctness.

Alongside production mobile work, I contribute to the React Native ecosystem — Android build-system fixes in Reanimated, config loading in the React Native CLI, and platform and caching fixes in Mattermost's React Native client. I also maintain an open-source TypeScript developer tool for diagnosing Apollo cache defects.

- Currently working as a **Software Engineer at IndiaNIC Infotech Limited**.
- Experienced in developing and maintaining production React Native applications.
- Worked with international clients and teams across France, the UK and the USA.
- Contributed to Skill India Digital Hub, a national education platform.
- Experienced in API integrations, payment gateways, notifications, real-time services and third-party SDK integrations.
- Interested in mobile architecture, application performance, developer tooling and AI-assisted engineering.
- Creator of [Apollo Cache Copilot](https://github.com/nihar777/apollo-cache-copilot), an open-source TypeScript developer tool and MCP server.

I enjoy solving engineering problems, improving existing codebases and building reliable mobile experiences.

---

## Open Source Contributions

Merged pull requests in projects maintained by Software Mansion, Mattermost, PostHog and the LMCache team.

| Project | Pull Request | What it fixed |
|---|---|---|
| **react-native-reanimated** <br><sub>Software Mansion</sub> | [#11526](https://github.com/software-mansion/react-native-reanimated/pull/11526) | Android codegen headers were read from the wrong directory; resolved them from the library's own path |
| **mattermost-mobile** | [#10370](https://github.com/mattermost/mattermost-mobile/pull/10370) | Android back gesture was not handled on Settings sub-screens |
| **mattermost-mobile** | [#10365](https://github.com/mattermost/mattermost-mobile/pull/10365) | OpenGraph image cache collided across posts; keyed the cache by image URL |
| **posthog-js** <br><sub>PostHog</sub> | [#6192](https://github.com/PostHog/posthog-js/pull/6192) | React Native plugin failed with 34 compiler errors on Xcode 26.0–26.2; `pod install` now fails early and names the Xcode version |
| **LMCache** | [#6996](https://github.com/LMCache/LMCache/pull/6996) | Observability init tests leaked a running EventBus |

**Open work in review:** [react-native-community/cli #2896](https://github.com/react-native-community/cli/pull/2896) and [#2897](https://github.com/react-native-community/cli/pull/2897) (config loading and command diagnostics) · [mattermost-mobile #10356](https://github.com/mattermost/mattermost-mobile/pull/10356) (URL scheme allowlist for markdown autolinks) · [mattermost-mobile #10421](https://github.com/mattermost/mattermost-mobile/pull/10421) (check cached file size before reusing a downloaded file).

---

## Open Source Project

### Apollo Cache Copilot

[![npm version](https://img.shields.io/npm/v/apollo-cache-copilot?style=flat&logo=npm)](https://www.npmjs.com/package/apollo-cache-copilot)
[![GitHub](https://img.shields.io/badge/GitHub-Repository-181717?style=flat&logo=github)](https://github.com/nihar777/apollo-cache-copilot)

An open-source developer tool and MCP server designed to help diagnose and investigate Apollo Client `InMemoryCache` normalization problems, dangling references and cache consistency issues.

**Problems it helps investigate**
- Dangling or orphaned `__ref` references in the Apollo cache.
- Entities missing `__typename` or required identifiers.
- `keyFields` inconsistencies that can cause entity normalization issues.
- Cache reference and reachability problems.

**Key capabilities**
- `inspectDanglingRefs` — Inspects cache snapshots and identifies dangling references.
- `patchCache` — Supports controlled cache repair operations.
- `cacheAgentGraph` — Provides an inspect → reason → plan workflow.
- CLI — Inspect cache snapshots using `apollo-copilot inspect <file>`.
- MCP server — Integrates with AI development clients such as Claude Desktop and Cursor, enabling AI-assisted cache inspection and troubleshooting.

**Technology:** TypeScript, Apollo Client, Model Context Protocol (MCP), Node.js, Vitest and GitHub Actions.

**Project links:** [npm Package](https://www.npmjs.com/package/apollo-cache-copilot) · [GitHub Repository](https://github.com/nihar777/apollo-cache-copilot)

---

## Technical Skills

### Core Technologies

[![React Native](https://img.shields.io/badge/React_Native-20232A?style=flat&logo=react&logoColor=61DAFB)](https://reactnative.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Expo](https://img.shields.io/badge/Expo-000020?style=flat&logo=expo&logoColor=white)](https://expo.dev/)
[![iOS](https://img.shields.io/badge/iOS-000000?style=flat&logo=apple&logoColor=white)](https://developer.apple.com/ios/)
[![Android](https://img.shields.io/badge/Android-3DDC84?style=flat&logo=android&logoColor=white)](https://developer.android.com/)

### Mobile Development
React Native CLI, Expo Router, React Navigation, Deep Linking, Universal Links, Android App Links, Native Modules, iOS and Android integrations, RTL layouts and internationalization (i18n).

### State Management & Data
Redux, Redux Toolkit, React Query, Apollo Client, GraphQL, REST APIs, WebSockets, Context API, persistent state management, SQLite, MongoDB and Supabase.

### Payments, Notifications & Cloud
Firebase, AWS, Stripe, StoreKit 2, Google Play Billing, Firebase Cloud Messaging (FCM), Apple Push Notification service (APNs), Google Maps API and third-party SDK integrations.

### Testing, Quality & Release
Jest, Vitest, React Native Testing Library, Sentry, SonarQube, GitHub Actions, EAS Build, Xcode, Android Studio, Gradle, CocoaPods, App Store Connect, Google Play Console, OTA updates and production debugging.

### Developer Tools & Collaboration
Git, GitHub, GitLab, AWS CodeCommit, Jira, Trello, Slack, code reviews, pull requests, technical documentation and Agile development.

### AI-Assisted Development
Claude Code, Cursor, GitHub Copilot, ChatGPT, Gemini and Antigravity.

---

## Featured Projects

### voy! — Nightlife & Social Networking

A multilingual nightlife and social networking application featuring club discovery, real-time crowd information, events, friend invitations and a Flirt feature with mutual likes and chat.

**Contributions**
- Worked on application features, codebase improvements and production maintenance.
- Improved caching strategies and memory management.
- Investigated and resolved performance issues and memory leaks.
- Integrated real-time functionality using WebSockets and GetStream.

**Performance improvement**

Contributed to reducing peak memory usage from approximately 900 MB–1 GB or more to around 400 MB during 15–20 minutes of usage through caching improvements, memory leak fixes and optimization.

**Technology:** React Native, TypeScript, WebSockets, Firebase and GetStream.

**Available on:** [App Store](https://apps.apple.com/es/app/voy-salir-ligar-y-amigos/id1480241417) · [Google Play](https://play.google.com/store/apps/details?id=com.jit.voy)

### Emari Roast Cafe — Food & Beverage E-Commerce

A mobile ordering application for browsing products, placing orders, making payments and tracking orders.

**Contributions**
- Developed the mobile ordering lifecycle.
- Integrated payment gateway functionality.
- Implemented real-time order tracking using WebSockets.
- Integrated Google Maps functionality.
- Worked on application UI and API integrations.

**Technology:** React Native, WebSockets, Google Maps API and payment gateways.

**Available on:** [App Store](https://apps.apple.com/us/app/emari-cafe/id6768613013) · [Google Play](https://play.google.com/store/apps/details?id=com.emari.cafe)

### Skill India Digital Hub — Education Platform (NSDC India)

A national digital education and skill development platform developed for India's skilling ecosystem.

**Contributions**
- Worked on complex API integrations.
- Managed the VAPT (security) module.
- Developed listing interfaces and application features.
- Contributed to application maintenance and production releases.

**Technology:** React Native, Firebase and REST APIs.

**Available on:** [App Store](https://apps.apple.com/in/app/skill-india-digital-hub/id1631506973) · [Google Play](https://play.google.com/store/apps/details?id=com.nsdcindia.skillindiaplatform)

### Credit Mountain — Fintech & Credit Reporting (USA)

A financial technology application focused on credit reporting and credit score-related services.

**Contributions**
- Worked with founders and stakeholders on the Credit Score Check UI.
- Integrated application APIs.
- Resolved dependency conflicts during framework upgrades.
- Contributed to application architecture and reliability.

**Technology:** React Native, Redux and REST APIs.

### Whimstay — Travel & Hospitality

A travel booking application focused on last-minute accommodation deals.

**Contributions**
- Developed the Saved Search module.
- Integrated REST APIs.
- Fixed production issues and application bugs.
- Contributed to feature development and application maintenance.

**Technology:** React Native, Redux, TypeScript and REST APIs.

**Available on:** [App Store](https://apps.apple.com/us/app/whimstay-vacation-rentals/id1439647360) · [Google Play](https://play.google.com/store/apps/details?id=com.wemaste)

### Referaly — Professional Networking (France)

A professional networking and referral application.

**Contributions**
- Implemented feature updates and application improvements.
- Collaborated with international stakeholders to understand requirements.
- Prepared meeting notes and requirement documentation.
- Wrote unit tests.
- Worked on memory optimization, rendering improvements and API integrations.

**Technology:** React Native, React Navigation, Sentry and REST APIs.

**Available on:** [App Store](https://apps.apple.com/us/app/referaly/id6502189377) · [Google Play](https://play.google.com/store/apps/details?id=com.referaly)

---

## GitHub Statistics

<p align="center">
  <img src="https://nihar-readme-stats.vercel.app/api?username=nihar777&show_icons=true&hide_border=true&rank_icon=github" alt="Nihar's GitHub Statistics" />
</p>

<p align="center">
  <img src="https://nihar-readme-stats.vercel.app/api/top-langs/?username=nihar777&layout=compact&hide_border=true" alt="Most Used Languages" />
</p>

---


## GitHub Statistics

<p align="center">
  <img src="https://gitshine.com/api?username=nihar777&show_icons=true&hide_border=true&rank_icon=github" alt="Nihar's GitHub Statistics" />
</p>

<p align="center">
  <img src="https://gitshine.com/api/top-langs/?username=nihar777&layout=compact&hide_border=true" alt="Most Used Languages" />
</p>

---




## Professional Experience

| Period | Role | Organization |
|---|---|---|
| Dec 2025 – Present | Software Engineer | IndiaNIC Infotech Limited |
| Aug 2025 – Dec 2025 | Freelance React Native Developer | Independent |
| May 2024 – Aug 2025 | Senior Software Developer | Ninjatech |
| Aug 2023 – May 2024 | Mobile Application Developer | Konzept Solutions |
| Mar 2023 – Aug 2023 | Senior Mobile App Developer | Shine Infosoft |
| Jun 2021 – Mar 2023 | Junior React Native Developer | Shine Infosoft |
| Jan 2021 – Jun 2021 | React Native Developer | Silicon Valley WebDev |

---

## Education

- **Master of Computer Applications (MCA)** — 2025 – Present
- **Bachelor of Computer Engineering** — 2023 – 2025

---

## Let's Connect

I'm always interested in connecting with mobile engineers, developers and teams building products with React Native.

- **Email:** [nihardevmurari7@gmail.com](mailto:nihardevmurari7@gmail.com)
- **Portfolio:** [nihar7.vercel.app](https://nihar7.vercel.app)
- **LinkedIn:** [linkedin.com/in/nihar-d-a71022116](https://in.linkedin.com/in/nihar-d-a71022116)
- **Location:** Ahmedabad, India

---

*Building reliable, scalable mobile experiences through thoughtful engineering.*

[GitHub Profile](https://github.com/nihar777)
