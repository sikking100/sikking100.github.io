---
layout: page
title: AI-Powered Consumer Mobile App
description: Cross-platform mobile application featuring generative AI integration, privacy-first local data processing, and subscription management
img: assets/img/cover_abstract.jpeg
importance: 1
category: freelance
---

> **Note:** Due to a Non-Disclosure Agreement (NDA), the application name, client identity, and visual screenshots are omitted. Below is an overview of the core engineering architecture and technical contributions.

## Key Contributions

- **File Parsing & Privacy-First Processing:** Built local file import and parsing workflows supporting compressed and plain-text data formats, implementing privacy-conscious in-memory processing so raw user data is never persisted on external servers.
- **Generative AI Integration:** Integrated **Firebase AI and Gemini** to deliver automated, context-aware insights and recommendations, utilizing Firebase Remote Config for dynamic model configuration and prompt tuning.
- **Cloud Backend & Security:** Implemented end-to-end Firebase infrastructure, including Firebase Authentication (Google & Apple Sign-In), Cloud Firestore, Firebase Storage, Cloud Functions, and Firebase App Check.
- **Monetization & Subscriptions:** Built complete in-app purchase and subscription lifecycles using **RevenueCat**, handling entitlements, cross-device purchase restoration, and account management flows.
- **Clean Architecture & State Management:** Structured maintainable client-side layers using **Riverpod**, **Hooks Riverpod**, and typed routing with **GoRouter**.
- **Local Persistence & Engagement:** Developed scheduled local notifications, notification history storage using **Sembast**, in-app user feedback flows, and compliant account deletion mechanisms.
- **Diagnostics & Automated Testing:** Instrumented production monitoring with Firebase Analytics and Crashlytics, and wrote comprehensive automated unit and service tests covering data parsing, authentication, subscriptions, and local storage.

## Skills & Technologies

- **Mobile Development:** Flutter, Dart, iOS & Android Development
- **State Management & Navigation:** Riverpod, Hooks Riverpod, GoRouter
- **Backend & Cloud Services:** Firebase, Cloud Firestore, Firebase Authentication, Firebase Storage, Cloud Functions
- **AI Integration:** Gemini, Firebase AI
- **Analytics & Security:** Firebase Analytics, Crashlytics, Firebase Remote Config, App Check
- **Payments:** RevenueCat, In-App Purchases
- **Local Storage:** Sembast
- **Engineering Practices:** Privacy-First Architecture, File Processing, REST/API Integration, Automated Testing