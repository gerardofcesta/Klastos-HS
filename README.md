# Klastos Study & Temporal HS — Algorithmic Scheduling & Cognitive Architecture

[![Live WebApp](https://img.shields.io/badge/Live%20Platform-klastos.khuman.app-8b5cf6)](https://klastos.khuman.app)
[![Ecosystem](https://img.shields.io/badge/Ecosystem-K--HS%20%2F%2F%20Human%20System-0ea5e9)](https://github.com/gerardofrancescocesta-bot/K-Human-System)
[![Companion](https://img.shields.io/badge/Sibling%20Platform-Kairos%20Financial%20HS-10b981)](https://github.com/gerardofrancescocesta-bot/Kairos-HS)
[![Security](https://img.shields.io/badge/Security-Zero--IDOR%20%7C%20OWASP%20ASVS%20L2-16a34a)](docs/SRS_AND_SANDBOX_SECURITY.md)

**Klastos Study & Temporal HS** (from Ancient Greek *κλαστός*, "broken down into manageable fragments") is a deterministic temporal operating system, spaced-repetition cognitive workspace, and physical performance tracker within **[K-HS // Human System](https://khuman.app)**.

Rather than acting as a passive calendar or static to-do list, Klastos decomposes complex multi-month syllabi, professional certifications, 3-level skill trees, and athletic training cycles into an **adaptive 30-day liquid schedule (`PERIO`)** that dynamically reflows around real human energy constraints.

> **Public Showcase Scope:** **Klastos** is currently live in **open public beta** at [**`https://klastos.khuman.app`**](https://klastos.khuman.app). Application source code is proprietary; this repository documents the **scheduling algorithms, cognitive retention loops, multi-tenant isolation invariants, and sandboxed document rendering architecture**.

---

## System Architecture Overview

```mermaid
flowchart TB
    subgraph SURFACES["Multi-Device Responsive Shell (Zero-Sourcemap React 18)"]
        WKS["Desktop Workstation (>=768px)\nCollapsible Shell · Day-First Side-Panel Planner · 3-Level Skill Tree"]
        COMP["Mobile Companion (<768px)\n4 Essential Tabs: Agenda · Offline Audio Focus · Gym · Profile"]
    end

    subgraph ENGINE["Klastos Core Domain Engines (FastAPI + Pydantic v2)"]
        PERIO["PERIO Liquid Scheduler\n30-Day Rolling Solver · Post-Workout Energy Rule · 5s Atomic Undo"]
        SRS["Active Recall SRS & Skill Loop\nLesson -> Quiz -> Retention Interval Scheduling"]
        GYM["Biomechanics & Gym Engine\nProgressive Overload · Epley/Brzycki 1RM · Tonnage & Rest Timer"]
        PDF["Hardened PDF & Calendar Studio\nNetwork-Blocked Chromium Sandbox (15s cap) · 256-bit webcal:// .ics"]
    end

    subgraph TENANT["Multi-Tenant Persistence & Isolation"]
        GUARD["Zero-IDOR Tenant Dependency\nArgon2id · Anti-CSRF · Strict user_id Scoping"]
        DB[("SQLite WAL / PostgreSQL Ready")]
    end

    WKS --> GUARD
    COMP --> GUARD
    GUARD --> PERIO
    GUARD --> SRS
    GUARD --> GYM
    GUARD --> PDF
    PERIO --> DB
    SRS --> DB
    GYM --> DB
```

---

## Core Algorithmic & Product Subsystems

### 1. `PERIO` Deterministic 30-Day Liquid Scheduler
Static calendars collapse the moment an unexpected commitment or missed study block occurs. `PERIO` treats time allocation as a constrained rolling-horizon optimization problem:
- **Granular Task Decomposition:** Splits academic courses, projects, and multi-level **Language / Skill Trees** (`Macro-Domain -> Sub-Skill -> Atomic Unit`) into standardized focus blocks (`50m` default) validated against strict schemas.
- **Two-Step Unplaced Task Tray & 1-Click Unpin:** Tasks removed from a daily slot (`clear_slot`) are never lost—they return atomically to the hierarchical Unplaced Tray with a **5-second non-destructive Undo** buffer.
- **Physiological Post-Workout Cognitive Modulation:** Integrates directly with the **Gym Engine**—automatically avoiding placement of high-cognitive-load analytical blocks immediately after high-volume/high-RPE resistance training sessions unless explicitly pinned by the user.
- **Routine & Rest Constraints:** Respects `sunday_rest`, protected lunch windows, fixed recurring commitments, and weekly minimum skill-maintenance quotas.

### 2. Closed-Loop Spaced Repetition (`SRS`) & Biomechanical Gym Studio
- **Active Recall SRS Loop:** Couples structured study units with active recall checkpoints (`Lesson -> Verification Quiz -> Confidence Grade`), dynamically computing next-review intervals and injecting due reviews directly into the `PERIO` horizon.
- **Progressive Overload & 1RM Analytics:** Tracks resistance training sets, reps, and loads with automatic prior-session prefill, estimated **1RM** and weekly muscle-group tonnage trends, an offline **WebAudio Rest Timer**, and portable `.klastos` JSON curriculum/workout blueprints.

### 3. Multi-Tenant Zero-IDOR Security & Sandboxed PDF Engine
- **Strict Tenant Isolation:** Every database query, unpin mutation, blueprint export, and attachment lookup is bound at the FastAPI dependency layer to the authenticated `user_id` (`0` cross-tenant IDOR findings across `199/199` automated tests).
- **Revocable `256-bit` `webcal://` Feeds:** Users can project their 30-day `PERIO` schedule into Apple/Google/Outlook calendars via a high-entropy secret `.ics` token revocable in 1 click, backed by `.ics` parser fuzzing guards.
- **Anti-SSRF / Anti-DoS PDF Renderer:** Exporting study plans or gym sheets runs inside a concurrency-throttled (`asyncio.Semaphore`), network-isolated headless rendering pipeline with a hard `15s` execution timeout, blocking `file://`, loopback, and external SSRF vectors.

---

## Engineering & Quality Gate Metrics

- **Backend & Security Suite:** `199/199` `pytest` tests passing (`0` High/Critical SAST/SCA findings).
- **Responsive Viewport Verification:** `27/27` automated layout-overflow guards passing across `375px` mobile, `1280x720` 13" laptop, and `1920x1080` desktop resolutions.
- **Internationalization:** `1,238/1,238` translation keys verified in strict `IT/EN` parity mode.

---

## Technical Deep-Dives

* [`docs/PERIO_SCHEDULING_ENGINE.md`](docs/PERIO_SCHEDULING_ENGINE.md) — Rolling 30-day slot allocation state machine, energy constraints, and hierarchical Skill Tree model
* [`docs/SRS_AND_SANDBOX_SECURITY.md`](docs/SRS_AND_SANDBOX_SECURITY.md) — Spaced repetition interval mechanics, OWASP ASVS L2 controls, `.ics` fuzzing, and PDF sandbox isolation
* **Live Platform:** [**`https://klastos.khuman.app`**](https://klastos.khuman.app) · **Ecosystem:** [**`https://khuman.app`**](https://khuman.app)
