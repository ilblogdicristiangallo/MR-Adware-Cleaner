# MR Adware Cleaner

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Android%207.0%2B%20(API%2024%2B)-00F0FF?style=for-the-badge&logo=android" alt="Android API 24+" />
  <img src="https://img.shields.io/badge/Flutter-3.x-02569B?style=for-the-badge&logo=flutter" alt="Flutter" />
  <img src="https://img.shields.io/badge/Kotlin-2.x-7F52FF?style=for-the-badge&logo=kotlin" alt="Kotlin" />
  <img src="https://img.shields.io/badge/Privacy-100%25%20On--Device-00FF66?style=for-the-badge" alt="100% Privacy" />
  <img src="https://img.shields.io/badge/License-Proprietary-FF007A?style=for-the-badge" alt="License" />
</p>

<p align="center">
  <strong>Advanced real-time Android adware detector and rogue popup interceptor.</strong><br>
  Built with Flutter for a reactive Cyber Neon dashboard and powered by native Kotlin background heuristics.
</p>

---

## Overview

**MR Adware Cleaner** (`com.mrcleaner.mr_cleaner`) solves one of the most frustrating Android security issues: **rogue background applications that force unrequested fullscreen ads, popups, and deceptive redirects** over legitimate apps or the device launcher.

Unlike traditional antivirus apps that rely on slow, outdated static virus signatures, MR Adware Cleaner uses a **real-time heuristic state machine** combined with an ultra-lightweight **Native Touch Probe**. It monitors window state transitions and identifies the exact culprit process the instant an intrusive ad appears, immediately dismissing the rogue overlay and providing the user with direct uninstallation tools.

---

## Key Features

### 1. Real-Time Adware Shield (Zero False Positives)
* **Human Intent Detection:** Uses a 1-pixel invisible touch probe to record genuine user gestures across any app, game, or gesture bar without reading screen content.
* **Armed State Machine:** Authorizes valid foreground navigation within the same application (`pkg == primaryApp`) and allows legitimate cross-app launches initiated by user touch.
* **Instant Auto-Dismiss:** Automatically triggers an on-device `GLOBAL_ACTION_BACK` the millisecond an unauthorized third-party background activity forces an overlay.
* **Culprit Identification:** Resolves both the human-readable App Label and technical Package Name of the intruder, identifying exactly which app generated the popup.

### 2. Device Rescue Center (Pronto Soccorso)
A diagnostic suite designed for device triage and technical repairs:
* **Active Device Administrators:** Detects apps holding elevated privileges that prevent standard uninstallation.
* **Accessibility & Notification Abuse:** Scans third-party apps granted accessibility or notification listener permissions.
* **System Overlay (`SYSTEM_ALERT_WINDOW`):** Enumerates all user apps holding draw-over-other-apps permissions.
* **Hijacked Defaults:** Identifies suspicious default launchers and default browsers installed outside official stores.
* **One-Click Batch Removal:** Sequential deletion queue targeting identified high-risk apps.

### 3. Application Risk Scanner (AppRisk Engine)
* **Ad-SDK Signature Analysis:** Detects integration with aggressive ad networks (AdMob, Unity, AppLovin, Pangle, Mintegral, IronSource, Vungle, etc.).
* **Deceptive Clones:** Identifies counterfeit packages mimicking trusted system utilities or popular applications.
* **Hidden Apps:** Pinpoints installed packages deliberately omitting a launcher intent (`CATEGORY_LAUNCHER`) to remain invisible in the app drawer.
* **Sideload Detection:** Audits installation source flags to flag non-store APKs.

### 4. Preventative Security Guards
* **APK Install Guard:** Intercepts package installer screens and warns users before sideloading dangerous APKs.
* **Unknown Sources Guard:** Alerts users when settings screens attempt to enable installation from untrusted sources.
* **Action Protection PIN:** Allows securing settings, exemptions, and uninstallation actions with a SHA-256 encrypted security PIN.

### 5. 100% Privacy & Policy Compliant
* **No Screen/Text Reading:** `canRetrieveWindowContent` is strictly disabled. The app never captures keystrokes, personal messages, banking data, or photos.
* **100% On-Device:** Zero telemetry, zero analytics tracking, and zero external server communication.
* **Google Play Store Ready:** Fully compliant with Google Play Prominent Disclosure guidelines and Android 13/14 restricted accessibility policies.

---

## Visual Design

The UI is built with a custom **Cyber Neon** aesthetic:
* **Background Canvas:** `#090A1A` (Deep Cyber Navy)
* **Card Surfaces:** `#13152C` (Midnight Blue)
* **Neon Accents:** `#00F0FF` (Cyan Glow), `#FF007A` (Pink Threat), `#00FF66` (Safe Green)
* **Adaptive Typography:** Supports dynamic system text scaling and high-contrast accessibility modes.

---

## Architecture & Tech Stack

Release APP in the Playstore.
