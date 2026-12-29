<div align="center">

<img src="https://roadwise-labs.vercel.app/media/traffic-signal.svg" alt="Animated RoadWise Traffic Signal" width="60" />

# 🚦 RoadWise

### **Learn. Drive. Assess. Improve.**

<img src="https://readme-typing-svg.demolab.com?font=Space+Grotesk&weight=700&size=20&duration=3200&pause=900&color=233D40&center=true&vCenter=true&width=640&lines=Indian+Left-Hand+Traffic+Simulation+%F0%9F%87%AE%F0%9F%87%B3;Real-Time+IDM+%2B+SAT%2FOBB+Physics+%2B+Roundabouts;Interactive+Driving+School+%26+City+World;Zero+Runtime+Dependencies+%E2%80%A2+EN+%2F+HI+%2F+MR" alt="RoadWise typing banner" />

**Live Demo:** **[https://roadwise-labs.vercel.app/](https://roadwise-labs.vercel.app/)**

</div>

> RoadWise is an educational simulation (not official driver licensing). Source code is currently maintained privately; client-side assets remain inspectable in the browser with source maps disabled.

## 🎯 About

Most road-safety education relies on static slides or multiple-choice PDFs. **RoadWise** is an interactive **Indian Left-Hand Traffic (LHT)** road-safety learning and virtual driving platform built to run entirely in the browser with **zero runtime dependencies**. It connects theory, hands-on driving, real-time traffic engineering, and self-assessment inside one cohesive application.

<p align="center">
  <img src="https://roadwise-labs.vercel.app/media/road-scene.svg" alt="Animated car driving along a road past a cycling traffic signal" width="680" />
</p>

## 🗺️ Project Mind Map

```mermaid
flowchart LR
  ROOT(("🚦 RoadWise\nLearn • Drive • Assess"))

  %% Traffic Signal Branches
  RED["🔴 Safety & Risk"]
  YEL["🟡 Learn & Simulate"]
  GRN["🟢 Drive & Assess"]

  ROOT --> RED
  ROOT --> YEL
  ROOT --> GRN

  %% Red Branch: Safety, Hazards & Incidents
  RED --> R1["🚨 8-State Incidents\nTrigger • Detour • Clear"]
  RED --> R2["🏥 India 112 Emergency\nAmbulance Priority"]
  RED --> R3["📐 SAT/OBB Safety\nCollisions & Clearances"]
  RED --> R4["🌧️ Weather Grip\nClear • Fog • Rain"]

  %% Amber/Yellow Branch: Education & Traffic Engineering
  YEL --> Y1["📚 Traffic Academy\n13 Chapters • 52 Signs"]
  YEL --> Y2["🧪 Traffic Control Lab\nRoundabout • 6 Signals"]
  YEL --> Y3["🔬 Safety Science Labs\nStopping • Headway • TTC"]
  YEL --> Y4["🌍 EN / HI / MR\nAccessible & Mobile"]

  %% Green Branch: Practice, Audio & Assessment
  GRN --> G1["🚗 City World\n220m×160m • 10 Districts"]
  GRN --> G2["🕹️ Driving Controls\nSimple & P/R/N/D Modes"]
  GRN --> G3["📝 Examinations\n3 Tiers • Practical"]
  GRN --> G4["🔊 Procedural Audio\n& Local Progress"]

  %% Traffic Signal Theme Styles
  classDef hub fill:#233D40,stroke:#4F7478,stroke-width:3px,color:#FFFFFF,font-weight:bold;
  classDef redMain fill:#D94338,stroke:#8F241C,stroke-width:2px,color:#FFFFFF,font-weight:bold;
  classDef yelMain fill:#E8AD1E,stroke:#9C7108,stroke-width:2px,color:#1D2426,font-weight:bold;
  classDef grnMain fill:#239165,stroke:#145A3E,stroke-width:2px,color:#FFFFFF,font-weight:bold;
  classDef redLeaf fill:#FCEAE8,stroke:#D94338,stroke-width:1.5px,color:#5C1813;
  classDef yelLeaf fill:#FFF6DC,stroke:#E8AD1E,stroke-width:1.5px,color:#5A4104;
  classDef grnLeaf fill:#E6F7EF,stroke:#239165,stroke-width:1.5px,color:#104630;

  class ROOT hub;
  class RED redMain;
  class YEL yelMain;
  class GRN grnMain;
  class R1,R2,R3,R4 redLeaf;
  class Y1,Y2,Y3,Y4 yelLeaf;
  class G1,G2,G3,G4 grnLeaf;
```

## ✨ Features

- 🏠 **Home** — Full-viewport entry with a live traffic backdrop and guided onboarding into the learning journey.
- 📚 **Traffic Academy** — 13 structured chapters, 52 Indian traffic signs & road markings, 26 chapter knowledge checks, and 5 emergency awareness lessons (India **`112`**).
- 🚗 **Driving School & City World** — `220m × 160m` semantic vector city with 10 educational districts and 8 optional guided missions. Includes **Simple Driving Mode** (`W`/`↑` forward, `S`/`↓` brake → deliberate reverse, `Space` emergency brake) and optional **Advanced `P/R/N/D`** gear selection, dynamic zebra-crossing pedestrians, kerb-lane cyclists, weather modes (`Clear`, `Rain`, `Fog`), Day / Sunset / Night lighting, and optional road hazards.
- 🧪 **Traffic Control Lab** — Live Indian LHT urban network featuring curved approaches, a clockwise central roundabout, conflict-zone reservations, and 6 synchronized traffic signals (**Fixed** & **Adaptive** modes). Includes emergency ambulance priority, **City View ↔ Engineering View** toggle, and an optional **Incident Experiment** panel (Trigger / Clear / Reset with live telemetry).
- 🔬 **Safety Labs** — **Safety Science Lab** (6 interactive stopping-distance, headway, and time-to-collision experiments) and **Safer City Lab** (3 scenario-based design exercises).
- 📝 **Examination** — 3 progressive tiers (**Beginner**, **Intermediate**, **Comprehensive**) covering Theory, Hazard Perception, and Practical Driving stages.
- 🔊 **Procedural Audio** — Built-in Web Audio API sound engine generating speed-scaled engine hum, horn (`K`), brake hiss, deduplicated collision thud, siren pulse, rain ambient, distant city traffic noise, and UI feedback tones, with persisted mute and volume settings.
- 🌍 **Multilingual & Accessible** — Support for English, Hindi, and Marathi (core UI, chapters, and signs), keyboard navigation, `Escape` fullscreen exit, reduced-motion CSS support, and compact mobile layouts (`<= 768px`).
- 📊 **My Progress** — Browser-persisted learner progress, examination history, and session event review (`localStorage`).

## 🔬 Simulation & Physics Concepts

- 🏎️ **Intelligent Driver Model (IDM)** — Continuous car-following acceleration, smooth braking, and safe headway maintenance for autonomous traffic.
- 🛞 **Kinematic Bicycle Model** — Fixed-timestep (`1/60s`) player steering and longitudinal motion with sub-stepped anti-tunnelling (`<= 0.35m` per step).
- 🌧️ **Weather-Dependent Stopping Distance** — Reaction + braking distance model (`d = v · t_r + v² / (2a)`) scaling deceleration grip across **Clear** (`11.0 m/s²`), **Fog** (`8.5 m/s²`), and **Rain** (`6.2 m/s²`).
- 📐 **SAT / OBB Collision Detection** — 4-axis Separating Axis Theorem oriented bounding box checks across vehicles, cyclists, barriers, buildings, and solid islands, plus signed OBB-to-pedestrian circle clearance.
- 🚦 **Upstream Junction Reservations** — Conflict-box reservation management verifying downstream clearance and full footprint exit, with safe emergency-vehicle preemption.
- 🚨 **8-State Incident Lifecycle** — `inactive → triggered → scene_active → traffic_response → emergency_response → clearance → recovery → resolved`, with live shortest-path detouring around blocked lanes.

## 🛠️ Technology Stack

- **Core:** Vanilla JavaScript (ES Modules), HTML5 Canvas 2D, Inline SVG, CSS3
- **Audio:** Procedural Web Audio API (no external audio assets)
- **Tooling:** Vite 7 (production bundling with source maps disabled)
- **Dependencies:** `0` runtime npm dependencies
- **Testing:** Standalone Node.js automated regression & stress suites
- **Hosting:** Vercel (HTTPS, auto-deployed from the private source repository)

## 🧭 Quick Walkthrough

1. Open **[roadwise-labs.vercel.app](https://roadwise-labs.vercel.app/)** and click anywhere once to unlock audio.
2. Browse **Traffic Academy** to explore chapters, signs, and India **`112`** emergency awareness.
3. Launch **Driving School → City World** to drive the city and test **Rain** weather or **Night** lighting.
4. Open **Safety Labs → Traffic Control Lab** to switch **Fixed ↔ Adaptive** signals, spawn an **Ambulance**, or trigger an **Incident Experiment**.
5. Explore **Examination** and **My Progress**.

## ✅ Verification & Status

- **Automated Tests:** `33/33` local suites passing (`29/33` clean-checkout + `4` skipped legacy private-fixture suites).
- **Production Build:** `vite build` clean (`66` modules, `0` warnings, source maps disabled).
- **Security:** `npm audit --audit-level=moderate` — `0` vulnerabilities.
- **Status:** Completed — Public Educational Beta (Maintenance Mode).
- **Known Limitations:** Simplified educational physics (not certified automotive dynamics), `localStorage`-only persistence, autoplay requires an initial click/key for audio, and some long-form Hindi/Marathi items retain English fallbacks pending native educator review.

---

👤 **Author:** Labhesh Prashant Sarode ([@Labhesh08](https://github.com/Labhesh08)) · *All rights reserved (no open-source license assigned).*
