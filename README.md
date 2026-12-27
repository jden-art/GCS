<div align="center" style="border-top: 6px solid #DFFF00; padding-top: 20px;">

`JDM SUPREME // GCS-01 | INDIA | GROUND CONTROL | REV 0.1`

# JDM SUPREME GCS-01

### Integrated Fixed-Wing Simulation and Ground Control Station -- Technical Documentation

`ONE VEHICLE | THREE SURFACES | SIGNED MAVLINK 2`


> [!NOTE]
> We have already built the prototype ahead of schedule, as our semester exams overlap with the Round 2 submission period. Once the round is live, we will provide all the necessary documentation.




</div>

**Table 1 -- Document control**

| Item | Detail |
|---|---|
| Document title | JDM Supreme GCS-01 -- Technical Documentation (README) |
| Document ID | JDM-GCS-TD-001 |
| Revision | 1.1 |
| Date | 2026-12-02 |
| Owner | JDM Supreme, India |
| System | JDM Supreme GCS-01, fixed-wing ALPHA-1 demonstrator |
| Verified baseline | Integrated simulation on a Fedora workstation over signed loopback MAVLink 2 (see Section 13) |
| Companion documents | 37-page technical documentation, presentation deck and judge preparation guide -- see Section 19 |

> **Scope statement.** This document describes the verified software baseline: a Python fixed-wing simulator, a native Qt ground control station (GCS), a Three.js 3D viewer and a read-only MAVLink wire monitor, integrated over signed loopback MAVLink 2. Aircraft, handheld-tablet and RF-link imagery in project presentations represents target form factors and future direction. It is not a claim of validated field hardware, measured RF performance, or operational approval. Section 14 lists every such boundary explicitly.

---

## Index

### Contents

1. [Introduction](#1-introduction)
   - 1.1 [Purpose](#11-purpose)
   - 1.2 [Audience and how to use this document](#12-audience-and-how-to-use-this-document)
   - 1.3 [Conventions](#13-conventions)
2. [Problem statement](#2-problem-statement)
3. [Proposed solution](#3-proposed-solution)
   - 3.1 [Design principles](#31-design-principles)
   - 3.2 [The three surfaces](#32-the-three-surfaces)
4. [System architecture](#4-system-architecture)
   - 4.1 [Components](#41-components)
   - 4.2 [Data paths and ports](#42-data-paths-and-ports)
   - 4.3 [State ownership and startup](#43-state-ownership-and-startup)
   - 4.4 [Trace one command](#44-trace-one-command)
5. [Operator interfaces](#5-operator-interfaces)
   - 5.1 [FLY window](#51-fly-window)
   - 5.2 [PLAN window](#52-plan-window)
   - 5.3 [CHECKS window](#53-checks-window)
   - 5.4 [LOGS window](#54-logs-window)
   - 5.5 [SETUP window](#55-setup-window)
   - 5.6 [Three.js 3D viewer](#56-threejs-3d-viewer)
   - 5.7 [MAVLink wire monitor](#57-mavlink-wire-monitor)
6. [Mission and flight behaviour](#6-mission-and-flight-behaviour)
   - 6.1 [Mission upload and download protocol](#61-mission-upload-and-download-protocol)
   - 6.2 [Supplied six-item sortie](#62-supplied-six-item-sortie)
   - 6.3 [Checked ground start](#63-checked-ground-start)
   - 6.4 [Flight phases](#64-flight-phases)
   - 6.5 [Terminal landing](#65-terminal-landing)
7. [Commands, interlocks, geofence and failsafes](#7-commands-interlocks-geofence-and-failsafes)
8. [Fault injection and recovery](#8-fault-injection-and-recovery)
9. [MAVLink 2 security](#9-mavlink-2-security)
   - 9.1 [Signing, integrity and replay protection](#91-signing-integrity-and-replay-protection)
   - 9.2 [What signing does not provide](#92-what-signing-does-not-provide)
10. [Technology stack](#10-technology-stack)
11. [Installation and operation](#11-installation-and-operation)
    - 11.1 [Repository layout expected by the launcher](#111-repository-layout-expected-by-the-launcher)
    - 11.2 [Native dependencies (Fedora)](#112-native-dependencies-fedora)
    - 11.3 [Python environment](#113-python-environment)
    - 11.4 [Build and first launch](#114-build-and-first-launch)
    - 11.5 [Re-running and stopping](#115-re-running-and-stopping)
12. [Demonstration procedure](#12-demonstration-procedure)
13. [Verification and evidence](#13-verification-and-evidence)
14. [Limitations and assumptions](#14-limitations-and-assumptions)
15. [Future scope](#15-future-scope)
16. [Repository guide](#16-repository-guide)
17. [Troubleshooting](#17-troubleshooting)
18. [Glossary and abbreviations](#18-glossary-and-abbreviations)
19. [Related documents and references](#19-related-documents-and-references)
- [Appendix A. Stream and message summary](#appendix-a-stream-and-message-summary)
- [Appendix B. Evidence file index](#appendix-b-evidence-file-index)

### List of figures

| Figure | Caption | Location |
|---|---|---|
| Figure 1 | Integrated system architecture | Section 4.1 |
| Figure 2 | FLY window (native capture) | Section 5.1 |
| Figure 3 | FLY window during live integrated flight | Section 5.1 |
| Figure 4 | PLAN window (native capture) | Section 5.2 |
| Figure 5 | CHECKS window (native capture) | Section 5.3 |
| Figure 6 | LOGS window (native capture) | Section 5.4 |
| Figure 7 | SETUP window (native capture) | Section 5.5 |
| Figure 8 | 3D viewer, ORBIT camera | Section 5.6 |
| Figure 9 | 3D viewer, CHASE camera | Section 5.6 |
| Figure 10 | 3D viewer, MAP camera | Section 5.6 |
| Figure 11 | MAVLink 2 wire monitor | Section 5.7 |
| Figure 12 | Mission transfer and execution sequence | Section 6.1 |
| Figure 13 | Checked ground-start sequence | Section 6.3 |
| Figure 14 | Flight profile | Section 6.4 |
| Figure 15 | Live waypoint state in the Qt GCS | Section 6.4 |
| Figure 16 | Terminal landing sequence | Section 6.5 |
| Figure 17 | Signing validation and fault behaviour | Section 9.1 |
| Figure 18 | Verification layers | Section 13 |

All screenshots in this document are raw, unmodified PNG captures taken from the project verification folders (`gcs01-field-station/verification/` and `fury_sim_demo/verification/`). No composite or edited imagery is used. Where an interface title inside a capture predates the JDM Supreme rename (for example "FURY-CLASS" in the 3D viewer), the capture is intentionally preserved exactly as recorded; the caption says so.

### List of tables

| Table | Caption | Location |
|---|---|---|
| Table 1 | Document control | Front matter |
| Table 2 | The three operator surfaces | Section 3.2 |
| Table 3 | Data paths and ports | Section 4.2 |
| Table 4 | Supplied six-item sortie | Section 6.2 |
| Table 5 | Commands, guards and confirmation | Section 7 |
| Table 6 | Geofence and failsafe behaviour | Section 7 |
| Table 7 | Software stack | Section 10.1 |
| Table 8 | Hardware: today versus target | Section 10.2 |
| Table 9 | Verification results | Section 13 |
| Table 10 | Troubleshooting | Section 17 |
| Table 11 | Repository folders and key files | Section 16 |

---

## 1. Introduction

### 1.1 Purpose

This README is the top-level technical documentation for JDM Supreme GCS-01. It describes what the system is, how its parts fit together, how to build and run it, how to operate and demonstrate it, what evidence supports its claims, and -- equally important -- what it does not claim. It is written to be read cold by an examiner, a hackathon judge, a new team member or a future maintainer, and to serve as the entry point into the full repository folders listed in Section 16.

### 1.2 Audience and how to use this document

| Reader | Read first |
|---|---|
| Judge / examiner | Index, Sections 2-4 (problem, solution, architecture), Section 13 (evidence), Section 14 (limitations) |
| Operator / demonstrator | Sections 5-8 (interfaces, mission, commands, faults), Section 12 (demonstration procedure) |
| Builder / maintainer | Sections 4, 10, 11, 16, 17 (architecture, stack, install, repository, troubleshooting) |
| Security reviewer | Sections 4.2, 9, 13, Appendix A |

### 1.3 Conventions

- `monospace` text denotes commands, file paths, ports, message names and literal UI labels.
- "Vehicle" and "aircraft" refer to the simulated fixed-wing ALPHA-1 unless a future-work section explicitly says otherwise.
- **ACK** means a MAVLink `COMMAND_ACK` / `MISSION_ACK` was received and accepted. An ACK confirms the vehicle *handled* a command; physical outcomes (liftoff, waypoint capture, touchdown) are always confirmed from telemetry and state.
- Times, rates and thresholds quoted are the current default configuration of the verified baseline. Where a value is configurable, the document says so.
- Relative links (for example `gcs01-field-station/README.md`) point at folders and files in this repository. This README is intended to sit at the repository root, beside `fury_sim_demo/`, `gcs01-field-station/`, `JDM-Supreme-Project/` and the `images/` folder shipped with it.

---

## 2. Problem statement

Why not simply import a foreign ground-control / UAS system, or copy a US or Chinese advanced system wholesale?

These global "advanced" systems have five structural flaws for India:

1. **Prohibitive cost.** Imported systems cost crores per site or unit. Scaling across defence, agriculture and surveying use cases demands thousands of crores before a single data point is generated.
2. **Foreign dependency.** Mission control is a national-security system. Importing it hands control to foreign governments and corporations who can restrict access, raise prices, or withdraw support at will.
3. **Proprietary lock-in.** Patented hardware and closed-source software mean every update, repair and calibration requires foreign engineers and imported components -- a permanent outflow of Indian revenue to foreign economies.
4. **Imported hardware.** Built for foreign vendors and terrain, with no local repair chain when equipment fails in the field.
5. **Unsustainable power demand.** Continuous heavy draw per station (hundreds of watts to kilowatts class for imported station hardware) is unviable at remote field sites with no grid access.

**Requirement.** India needs an indigenous, understandable and repairable ground-control stack: one that Indian engineers can study, modify, repair and extend themselves, without seeking permission from a foreign vendor.

---

## 3. Proposed solution

**JDM Supreme GCS-01** is an Indian-origin ground-control and autonomous mission-management platform for a fixed-wing aircraft, conceived on the lines of a modern autonomous-operations platform such as Anduril's Lattice OS -- but built indigenously, in open auditable software.

Like such a platform, JDM Supreme creates **one common operating picture**: a single operator environment in which vehicle, mission, telemetry and safety state are visible and controllable in real time, and in which every action leaves protocol-level evidence.

### 3.1 Design principles

1. **One source of truth.** Exactly one component owns vehicle state. Every other surface renders or observes that state; no surface keeps a competing copy of the truth.
2. **Intent is not outcome.** A button click expresses operator intent. The vehicle's ACK/denial and subsequent telemetry decide what actually happened, and the UI shows all three distinctly.
3. **Guards explain themselves.** When an action is ineligible, the interface states the reason. Denial is a first-class, visible result -- never silent, never a fake success.
4. **Separate the human from the machine check.** Data-backed conditions are evaluated automatically. Physical inspections are recorded as human confirmations and labelled as such.
5. **Prove it on the wire.** The exact binary frames behind every display are captured by an independent, read-only monitor so claims can be re-validated after the fact.
6. **Simulation first, honestly.** Everything is proved in a high-fidelity software simulation before any claim is made about real hardware, and the boundary between the two is stated wherever it matters.

### 3.2 The three surfaces

**Table 2 -- The three operator surfaces**

| Surface | Implemented with | Responsibility | Explicit non-responsibility |
|---|---|---|---|
| Native Qt GCS | C++17 / Qt 6 Widgets | Mission planning, upload/download, flight commands, telemetry, checks, logs, setup; ACK/denial presentation | Owning integrated live vehicle state; treating ACK as physical proof |
| Three.js 3D viewer | Three.js / WebGL2, HTTP + WebSocket | Renders aircraft, runway, terrain, route, home and fence from signed simulator telemetry; 7 cameras | Running a second aircraft or independent physics |
| MAVLink wire monitor | Native application | Captures copied TX/RX datagrams; decodes fields; exact raw hex; CRC, signature, replay decisions; JSONL export | Injecting vehicle commands -- read-only by design |

The Qt application also contains a native **offline** demonstration mode with its own UI model. Offline captures evidence the interface in isolation; integrated-live captures evidence the full stack. This document labels which is which and never mixes the two as a single proof. See the evidence split in Section 13.

---

## 4. System architecture

### 4.1 Components

![Integrated system architecture](images/fig_01_architecture.png)

<p align="center"><em>Figure 1 — Integrated system architecture. Vehicle-facing transport is binary MAVLink 2. JSON remains inside local process/browser boundaries. One ephemeral 32-byte session key exists per managed launch and is deleted during cleanup.</em></p>

Components, in data-flow order:

- **Operator / Qt GCS (`gcs01-field-station/`).** Native windows for FLY, PLAN, CHECKS, LOGS and SETUP. Sends operator intent to a local Python MAVLink adapter over the machine boundary; renders ACKs, denials, telemetry and health.
- **Vehicle simulator (`fury_sim_demo/sim/`).** The single authority for integrated live state: 100 Hz fixed-wing physics, mission store and execution, geofence, failsafes, telemetry scheduling and fault injection.
- **Signed MAVLink endpoints.** Binary MAVLink 2 (ArduPilotMega dialect, system/component 1/1) with CRC-16/X.25 and signing (Section 9) on every vehicle-facing path.
- **Viewer bridge (`fury_sim_demo/bridge/`).** Receives signed simulator traffic and republishes browser telemetry over WebSocket; the HTTP server delivers the Three.js assets.
- **3D viewer (`fury_sim_demo/viewer/`).** Browser-rendered digital twin: aircraft model, runway, terrain, route, home, fence, HUD and event strip, with seven camera modes.
- **Wire monitor (`gcs01-field-station/monitor/`).** Receives *copies* of the GCS<->simulator datagrams. It decodes and validates independently and can export the exact capture as JSONL. It has no path back to the vehicle.
- **Unified launcher (`gcs01-field-station/run_fury_qt.sh` + `run_fury_qt.py`).** Builds the native targets, creates the ephemeral signing key, starts services in dependency order, waits for signed readiness, opens the windows/browser, and cleans up every child process on exit.

### 4.2 Data paths and ports

**Table 3 -- Data paths and ports**

| Path | Transport | Contents |
|---|---|---|
| Qt GCS <-> Simulator | Signed MAVLink 2 UDP **14550** | Commands, mission transfer, telemetry, heartbeats, ACKs |
| Simulator -> Viewer bridge | Signed MAVLink 2 UDP **14551** | Telemetry for the 3D viewer |
| Viewer bridge <-> Browser | WebSocket **8765**, HTTP **8080** | Live browser telemetry; viewer page/assets at `http://127.0.0.1:8080` |
| Simulator -> Wire monitor | Copied datagrams UDP **14553** | Read-only TX/RX capture for decode, validation and JSONL export |

Direction convention in the monitor: **TX** means Qt GCS -> simulator; **RX** means simulator -> Qt GCS.

### 4.3 State ownership and startup

- The simulator owns physics, mission progress, geofence state, failsafe state and the telemetry clocks. Neither the GCS nor the viewer can advance vehicle time on their own.
- The launcher generates a fresh random 32-byte session key for each managed launch, distributes it only to the processes that need to sign/verify, and removes key material during cleanup. No key material is shipped in the repository.
- Startup is staged: build (unless `--no-build`) -> services -> signed-heartbeat readiness -> windows/browser. An open window is never treated as readiness.
- Ports are vehicle-global: a second launcher on the same port set is rejected rather than allowed to alias onto the same endpoints. Stop the previous instance (Ctrl+C in its terminal) before starting again.

### 4.4 Trace one command

```text
1. Operator clicks a command control in Qt.
2. Qt validates UI eligibility for the current displayed state (Section 7).
3. Request crosses the local adapter boundary to the MAVLink sender.
4. Binary MAVLink 2 (signed) is sent over loopback UDP :14550.
5. Simulator validates the request against true vehicle state.
6. Simulator replies COMMAND_ACK (accepted or denied + reason code)
   and continues streaming telemetry/heartbeats.
7. Qt presents the outcome; the monitor independently shows the exact
   TX command frame, RX ACK frame, CRC and signature decision.
8. Physical confirmation (altitude, on-ground, mode, MISSION_CURRENT)
   is read from telemetry -- never inferred from step 6 alone.
```

---

## 5. Operator interfaces

All screenshots below are raw files from the verification folders. File provenance for each figure is listed in Appendix B.

### 5.1 FLY window

![FLY window, native capture](images/fly.png)

<p align="center"><em>Figure 2 — FLY window (native offline-interface capture): vector map with trail, labelled mission items and home; FOLLOW DRONE / NORTH-UP / RECENTER controls; layer toggles (trail, fence, grid, mission); attitude indicator (roll/pitch/heading); telemetry block (ALT REL, ALT MSL, GND/AIR SPD, VERT SPD, HEADING, DIST HOME, BATT); SYSTEMS block; guarded command bar (ARM, TAKEOFF, HOLD, RTL, LAND, MISSION START, mode selector, alerts).</em></p>

Region-by-region behaviour:

- **Header strip:** vehicle identity, flight mode, ARM state, link quality, GPS summary, battery, home, UTC/T+ clock.
- **Map:** local vector rendering (no external tiles, no network dependency), grid + coordinates, vehicle marker, planned route, current-item highlight, flown trail, home point, geofence circle, cursor coordinates and scale bar.
- **Attitude:** roll/pitch ladder with heading readout, driven by the ATTITUDE stream (20 Hz default).
- **Telemetry:** relative altitude is shown separately from MSL altitude; battery shows percent, voltage and current with recent-value trend bars.
- **Systems:** link, GPS fix type/satellites/HDOP, derived EKF/NAV health, battery, geofence state, active failsafes, RC input and related health rows.
- **Command bar:** buttons enable only when the current state admits the command; ineligible actions explain themselves when attempted through guarded paths.

Default stream rates (see Appendix A): ATTITUDE 20 Hz; GLOBAL_POSITION_INT and VFR_HUD 10 Hz; GPS_RAW_INT 5 Hz; SYS_STATUS 2 Hz; HEARTBEAT 1 Hz. EKF/NAV is derived from heartbeat + GPS health in this simulator.

![FLY window during live integrated flight](images/live-flight.png)

<p align="center"><em>Figure 3 — FLY window in the integrated live stack: ground speed, altitude and mission state driven by simulator telemetry over signed MAVLink 2. Values are live-simulation interface content, not RF-link measurements.</em></p>

### 5.2 PLAN window

![PLAN window, native capture](images/plan.png)

<p align="center"><em>Figure 4 — PLAN window (native capture): numbered mission items with per-item altitude, map-side item geometry, and upload/download controls. The supplied sortie shown is the six-item mission defined in Section 6.2.</em></p>

Functions: inspect/edit/delete/clear/undo mission items; add items from the map; edit numeric values (including via the native keypad); altitude and segment-distance presentation; save/load through the application store; **upload** to and **download** from the vehicle over MAVLink (Section 6.1). Navigation items use mission type 0 and fence-geometry items type 1. Local editing/saving and vehicle upload are distinct operations and are labelled distinctly in the UI.

### 5.3 CHECKS window

![CHECKS window, native capture](images/checks.png)

<p align="center"><em>Figure 5 — CHECKS window (native capture): automatic (AUTO) rows evaluated from vehicle data beside manual (MANUAL) rows awaiting operator confirmation. The product rule is printed on the window: no arm until all AUTO checks pass; manual checks stay PENDING until confirmed.</em></p>

- **Automatic:** GPS health, derived EKF/NAV, geofence configured/enabled, telemetry link condition.
- **Manual:** propellers clear, payload locked, battery secured, RC tested, home point confirmed, area clear.
- **Semantics:** a manual tick records that a human confirmed an inspection the software cannot perform. It is never presented as a sensor measurement.
- The live vehicle additionally enforces GPS, battery, active-failsafe and loaded/enabled-fence conditions at ARM time (Section 7).

### 5.4 LOGS window

![LOGS window, native capture](images/logs.png)

<p align="center"><em>Figure 6 — LOGS window (native capture): session event review -- operator actions, acknowledgments, faults, mode/state transitions.</em></p>

LOGS answers "what happened in this session, in order?" For byte-exact protocol evidence use the wire monitor's JSONL export (Section 5.7); LOGS is an operator-readable event view, not a binary capture.

### 5.5 SETUP window

![SETUP window, native capture](images/setup.png)

<p align="center"><em>Figure 7 — SETUP window (native capture): connection/vehicle configuration surface, including geofence parameters.</em></p>

Configuration that affects the vehicle (notably fence enable/state and operational-volume parameters) is confirmed by `PARAM_VALUE` replies from the vehicle, not by assuming a UI action succeeded. Current defaults: **2,000 m radius, 500 m relative-altitude ceiling**, default breach action RTL. The integrated launcher runs fixed signed loopback UDP; a legacy UDP/TCP selector remains visible in the product lineage, but live TCP switching is **not** implemented by the launcher and is not claimed.

### 5.6 Three.js 3D viewer

![3D viewer, ORBIT camera](images/demo-wings.png)

<p align="center"><em>Figure 8 — 3D viewer, ORBIT camera (raw capture from `fury_sim_demo/verification/`). The HUD title reads FURY-CLASS AS recorded before the rename; this capture is preserved unmodified, as are all figures in this document. The route, waypoint markers, runway environment and telemetry overlay all come from the signed simulator bridge.</em></p>

![3D viewer, CHASE camera](images/roam-chase-fixed.png)

<p align="center"><em>Figure 9 — 3D viewer, CHASE camera.</em></p>

![3D viewer, MAP camera](images/viewer-map.png)

<p align="center"><em>Figure 10 — 3D viewer, MAP camera.</em></p>

Cameras: **AUTO, CHASE, NOSE, ORBIT, TOWER, MAP, FREE.** The viewer shows the fixed-wing model (with navigation lights), runway, terrain, structures, planned route, home and fence, plus HUD telemetry and an event strip. It is served locally (HTTP 8080) with live state over WebSocket (8765); there is no external map-tile or CDN dependency at runtime. Rendering quality depends on the host browser/GPU (WebGL2) and is not evidence of GPU-independent performance. An optional ground-started ROAM demonstration circuit exists in the viewer stack; it is separate from the uploaded reference mission and is always labelled as such when shown.

### 5.7 MAVLink wire monitor

![MAVLink wire monitor](images/monitor-ui.png)

<p align="center"><em>Figure 11 — Wire monitor (raw capture): every copied frame with UTC time, direction, message, SYS/COMP, sequence, CRC result, signature result and decoded command/data. Selecting a row exposes the protocol string, decoded fields, raw hexadecimal bytes, CRC received/calculated values, signature bytes/link ID/timestamp and the replay/sequence decision. Toolbar: direction filter, text search, PAUSE DISPLAY (capture continues), CLEAR VIEW (full-session capture is retained), EXPORT JSONL.</em></p>

The monitor is the independent witness of record. Post-flight, the exported JSONL can be re-validated byte-for-byte outside the UI (Section 13). One recorded limitation is stated openly: the evidence set does not include a genuine invalid-frame monitor-UI/filter demonstration; invalid-frame *rejection* is covered by the security suite, while that specific UI exercise is not claimed.

---

## 6. Mission and flight behaviour

### 6.1 Mission upload and download protocol

![Mission transfer and execution sequence](images/fig_04_mission_sequence.png)

<p align="center"><em>Figure 12 — Mission transfer handshake and execution phases.</em></p>

Upload sequence:

```text
GCS       -> MISSION_COUNT
Vehicle   -> MISSION_REQUEST_INT   (one per item)
GCS       -> MISSION_ITEM_INT      (items in sequence)
Vehicle   -> MISSION_ACK           (final; only now is upload "successful")
```

Download mirrors the exchange and repopulates the PLAN editor from vehicle-stored items. Editor speed metadata does not generate `DO_CHANGE_SPEED` items in the current upload; it is planning information only.

### 6.2 Supplied six-item sortie

**Table 4 -- Supplied six-item sortie (say "six-item mission", not "six waypoints")**

| Seq | Item | Altitude / behaviour |
|---|---|---|
| 0 | TAKEOFF | Runway departure to 20 m |
| 1 | WAYPOINT | 40 m |
| 2 | WAYPOINT | 50 m |
| 3 | LOITER_TIME | 45 m, 30 s timed loiter, 150 m default radius |
| 4 | WAYPOINT | 35 m -- mission continues after the loiter |
| 5 | RTL | Return to launch, then terminal landing (Section 6.5) |

### 6.3 Checked ground start

![Checked ground-start sequence](images/fig_05_ground_start.png)

<p align="center"><em>Figure 13 — Checked ground start: stored intent, ordinary ARM, ACK + armed-heartbeat gate, then AUTO. Any denial, disconnect or reset clears the pending intent and aborts the start; force-arm is never used in this path.</em></p>

### 6.4 Flight phases

![Flight profile](images/fig_06_flight_profile.png)

<p align="center"><em>Figure 14 — Flight profile from runway takeoff through waypoint capture and the intentional loiter to return.</em></p>

- **Takeoff:** runway acceleration and rotation at the configured demonstration speed, then climb to the takeoff altitude. Liftoff is confirmed by altitude/on-ground telemetry.
- **Waypoint flight:** L1-inspired lateral guidance with bounded roll commands; waypoint acceptance radius 45 m minimum in the supplied profile; coordinated fixed-wing turns throughout (no hover, no lateral translation).
- **Loiter:** on capture of item 3 the vehicle flies a coordinated circle for the timed 30 s at 45 m / 150 m radius, then continues. Circling in this phase is correct behaviour, not a guidance fault -- check mode and `MISSION_CURRENT` before diagnosing.
- **Continuation:** after the loiter the mission proceeds to item 4 at 35 m.

![Live waypoint state in the Qt GCS](images/live-ground-waypoints.png)

<p align="center"><em>Figure 15 — Live waypoint state (raw capture from the integrated ground-start evidence set): mission progress, trail and fence rendering while the uploaded mission executes.</em></p>

The underlying model is a fixed 100 Hz demonstration point-mass simulation (thrust/drag, attitude response, coordinated turns, runway/weight-on-wheels, gear/flap effects, energy and seeded turbulence for repeatability). It is a capable demonstration and training model; it is not identified from a real airframe (Section 14).

### 6.5 Terminal landing

![Terminal landing sequence](images/fig_07_landing.png)

<p align="center"><em>Figure 16 — Five terminal states: RETURN, APPROACH (220 m capture gate), FINAL (4-degree glide reference), FLARE, ROLLOUT (braking to automatic disarm).</em></p>

Landing timings for these five states are covered by 13/13 deterministic test cases (Section 13).

---

## 7. Commands, interlocks, geofence and failsafes

**Table 5 -- Commands, guards and confirmation**

| Control | Implemented meaning | Guard / confirmation |
|---|---|---|
| ARM | Request normal arming | Accepted ACK + armed heartbeat; GPS, battery, active-failsafe and fence checks apply |
| DISARM | Request disarm | Deliberate-hold UI guard; normal live in-flight DISARM is denied by the vehicle |
| MISSION START | Start uploaded mission from landed/disarmed | Stored items required; ordinary ARM -> ACK -> AUTO; denial aborts, pending intent cleared on reset/disconnect |
| TAKEOFF | Command fixed-wing takeoff | Armed + on-ground eligibility; telemetry confirms liftoff |
| HOLD | Request LOITER mode | Confirm via heartbeat mode; coordinated circle, not a hover |
| MISSION PAUSE / RESUME | Pause / continue mission behaviour | Current item + mode distinguish paused progress |
| RTL | Return to launch | Eligible airborne state; proceeds into the five-stage landing |
| LAND | Begin terminal landing | Armed + airborne eligibility; ends in rollout + auto-disarm |
| GO TO | Guided reposition request | Armed + airborne only; geofence interaction still applies |
| Mode selector | MANUAL / FBWA / AUTO / LOITER / RTL / GUIDED (as applicable) | Selector click = intent; heartbeat mode + ACK outcome = confirmation |

Core rule for presenters and judges: **a gesture expresses intent; ACK/denial plus telemetry determine what happened.**

**Table 6 -- Geofence and failsafe behaviour**

| Condition / setting | Behaviour |
|---|---|
| Default fence | 2,000 m radius, 500 m relative-altitude ceiling; default breach action RTL (LOITER configurable via documented action setting) |
| Departure grace | Takeoff/first-leg capture avoids an inappropriate immediate fence response |
| Low battery | At or below 15% in flight, RTL is requested under documented logic |
| Link loss | Sustained muted-link condition beyond the long timeout activates the link failsafe |
| GPS loss / RC loss | Controlled injection exercises alerts and recovery behaviour (Section 8) |
| Active failsafe | Blocks ordinary ARM until cleared/resolved |
| On-ground state | No airborne RTL/LOITER response is fabricated while disarmed or still on the ground |

---

## 8. Fault injection and recovery

The simulator exposes controlled fault inputs for negative testing: **low battery, GCS link loss, GPS loss, fence breach, RC loss**, plus recovery controls (clear faults, reset simulator) and sim time-scale (1x-10x).

Standard drill:

```text
1. INJECT one fault.            4. CLEAR / RESET.
2. OBSERVE alerts, telemetry,   5. Re-run relevant CHECKS.
   active failsafe, mode change. 6. ARM again only when eligible.
3. Record the denial/recovery in LOGS
   and locate the frames in the monitor.
```

Active failsafes block ordinary ARM (Section 7). These injections are software test inputs that exercise alert, guard and recovery logic; they are not experiments on real RF, GPS or battery hardware, and no such claim is made anywhere in this document.

---

## 9. MAVLink 2 security

### 9.1 Signing, integrity and replay protection

![Signing validation and fault behaviour](images/fig_08_security.png)

<p align="center"><em>Figure 17 — Signed-link validation: signature verification, replay-timestamp handling and fault/failsafe interaction.</em></p>

- Dialect `ArduPilotMega`; vehicle system/component 1/1.
- Fresh random **32-byte session key** per managed launch (owner-only temporary file, removed at cleanup; never displayed, exported or committed).
- **CRC-16/X.25** on every frame for corruption detection.
- **MAVLink 2 signing:** SHA-256 truncated to a **48-bit signature**, with link ID and signature timestamp carried per frame.
- Wrong-key, unsigned, corrupted, replayed and stale-timestamp frames are rejected.
- Replay state is tracked per link. On a **failed signature verification, the timestamp state is rolled back** to its pre-frame value, so invalid input cannot poison the acceptance window for later valid traffic.
- Sequence continuity is evaluated **separately** from signature validity (see the reconnect note in Section 13).

### 9.2 What signing does not provide

Signing authenticates origin and protects integrity. It does **not** encrypt payloads: confidentiality is not provided, traffic on a real future RF link must be assumed observable, and link-layer encryption/TRANSEC decisions belong to the future real-link engineering (Section 15). No formal military certification is claimed or implied by the use of MAVLink signing.

---

## 10. Technology stack

### 10.1 Software

**Table 7 -- Software stack (verified baseline)**

| Layer | Technology | Notes |
|---|---|---|
| Simulator / autopilot model | Python (`pymavlink`, `numpy`, `websockets`, `fastcrc`, `lxml` -- see `fury_sim_demo/requirements.txt`) | 100 Hz fixed-step model; mission store/execution; geofence; failsafes; fault injection |
| Ground control station | C++17 / Qt 6 Widgets | Native FLY/PLAN/CHECKS/LOGS/SETUP; custom map, attitude, mission and rail widgets |
| Wire monitor | Native Qt application | Read-only copied-frame capture, decode, validation display, JSONL export |
| 3D viewer | Three.js / WebGL2 (browser), WebSocket bridge | Local HTTP assets; no runtime CDN/tile dependency |
| Protocol | MAVLink 2 signed UDP (loopback) | JSON confined to local process/browser boundaries |
| Build / launch | CMake + Ninja for Qt targets; shell + Python unified launcher | Ephemeral key management, readiness gating, child cleanup |

### 10.2 Hardware

**Table 8 -- Hardware: verified today versus target**

| Aspect | Verified today | Target (future work, not claimed) |
|---|---|---|
| Compute | Fedora workstation (CPU + GPU rendering) | Rugged handheld tablet form factor |
| Vehicle link | Signed loopback UDP | Real RF MAVLink link with measured performance |
| Aircraft | Software fixed-wing ALPHA-1 demonstrator | Identified real airframe; SITL/HIL validation |
| Power / enclosure | Host workstation power | Field power budget, endurance, transport case |

---

## 11. Installation and operation

### 11.1 Repository layout expected by the launcher

The launcher resolves the simulator relative to the GCS tree, so the two runtime folders must remain siblings (see also Section 16):

```text
<repository-root>/
  fury_sim_demo/
  gcs01-field-station/
  JDM-Supreme-Project/
  images/            (figures used by this README)
  README.md          (this document)
```

### 11.2 Native dependencies (Fedora)

```bash
sudo dnf install cmake ninja-build gcc-c++ qt6-qtbase-devel \
  qt6-qtmultimedia-devel libglvnd-devel libxkbcommon-devel \
  python3 python3-pip chromium psmisc
```

### 11.3 Python environment

```bash
cd fury_sim_demo
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
```

Operational notes learned from real installs:

- Do **not** add `--verbose` to `python3 -m venv`: this Python's `venv` rejects that option (`unrecognized arguments`).
- If `venv` creation stalls on your host (observed on the project Fedora machine), use `virtualenv` instead:

  ```bash
  pip install --user virtualenv
  python3 -m virtualenv .venv
  ```

- If PyPI is unreachable (`SSLEOFError` / read-timeout / network-unreachable while fetching `pymavlink`), do not loop on online installs: use the offline wheels bundle supplied with the project (`JDM-Fedora-Python314-Offline-Dependencies.zip` and its installer script, which verifies imports before launching). The bundle targets CPython 3.14 x86_64 wheels (`pymavlink`, `fastcrc`).

### 11.4 Build and first launch

```bash
cd gcs01-field-station
bash ./run_fury_qt.sh --time-scale 4
```

The first run builds the Qt targets, creates the ephemeral signing key, starts simulator/viewer-bridge/GCS/monitor in order, and waits for signed readiness. Expected visible results: 3D viewer window (or `http://127.0.0.1:8080` in the browser), Qt GCS window, wire monitor window. `--time-scale 4` speeds simulated progression 4x (supported range 1x-10x) for demonstration pacing; it does not change telemetry scheduling claims.

### 11.5 Re-running and stopping

After the first build, re-running needs no reinstall:

```bash
cd gcs01-field-station
bash ./run_fury_qt.sh --no-build --time-scale 4
```

- If `--no-build` reports a missing executable, rerun without `--no-build`.
- Stop the stack with **Ctrl+C** in the launcher terminal; the launcher cleans up vehicle, viewer/browser, GCS, monitor and helpers.
- Run only one launcher per port set. If ports are reported occupied, a previous instance is still alive -- stop it properly (above) rather than killing processes broadly.

---

## 12. Demonstration procedure

Preparation: build once, verify Python imports, stop every old launcher, launch per Section 11.5, wait for signed readiness, and arrange the three windows so each is reachable. Keep recorded evidence (Section 13) open as fallback.

1. **Architecture (30 s).** Identify Qt GCS, 3D viewer, wire monitor. State the single-state-ownership rule (Section 4.3).
2. **PLAN (45 s).** Show the six items and the 2,000 m / 500 m fence; upload; wait for `MISSION_ACK`.
3. **Monitor (20 s).** Identify `MISSION_COUNT`, item requests, `MISSION_ITEM_INT` and the final ACK. Do not read every row.
4. **CHECKS (30 s).** Automatic data checks versus manual human confirmations (Section 5.3).
5. **Ground start (30 s).** FLY `MISSION START` while landed/disarmed; narrate `ARM -> ACK -> AUTO` (Section 6.3).
6. **Flight (60 s).** Runway takeoff in Qt and the same vehicle in 3D; switch to CHASE/ORBIT; name the loiter circle as planned behaviour (Section 6.4).
7. **Guards (30 s).** Explain HOLD/LOITER, RTL, LAND and fence defaults (Section 7). Click additional controls only if rehearsed.
8. **Optional fault (30 s).** One rehearsed injection -> observe -> clear/reset (Section 8). Otherwise show the recorded low-battery evidence.
9. **Landing (30 s).** RETURN -> APPROACH -> FINAL -> FLARE -> ROLLOUT to auto-disarm, or use recorded evidence if time is short.
10. **Close with proof (30 s).** Monitor export / evidence summary; quote only Section 13 results, with Section 14 boundaries attached.

---

## 13. Verification and evidence

![Verification layers](images/fig_09_verification.png)

<p align="center"><em>Figure 18 — Verification layers from offline UI checks to the independent raw-wire audit.</em></p>

**Table 9 -- Recorded verification results (verified baseline)**

| Layer | Result | What it proves |
|---|---|---|
| Native Qt live control | **88/88 passed** | Integrated live workflow incl. landed/disarmed MISSION START through flight and landing |
| Native offline UI | **207/207 passed** | Qt windows against the offline model (separate from live proof) |
| Shared browser backend | **56/56 passed** | Backend logic shared by browser-side components |
| Native wire monitor | **16/16 passed** | Decode, CRC/signature display, filtering, pause/clear behaviour, JSONL export |
| Signing / security | **15/15 passed** | Accept/reject decisions incl. wrong-key, corrupt, unsigned, replayed, stale and rollback cases |
| Deterministic LAND timings | **13/13 passed** | Five-stage terminal landing timing/state cases |
| Raw-wire audit | **4,259/4,259 valid; 0 invalid; 0 decision mismatches** | Independent recomputation from captured bytes: 104 TX / 4,155 RX, 20 command ACKs + 2 mission ACKs accepted; 3D viewer HTTP/WebSocket passed in the same baseline |

Capture honesty note: the audited capture contains one explicitly reported TX sequence discontinuity caused by an intentional GCS helper restart. It is reported as a discontinuity (not strict continuity) and does not invalidate the CRC/signature/replay decisions, which are assessed separately. Reproduction details and artifact names: `gcs01-field-station/VERIFICATION.md`; compact machine-readable index: `gcs01-field-station/verification/qt-live/evidence-summary.json`.

These are functional software results. They are not airworthiness, RF-range, latency, reliability, military-performance or real-airframe benchmarks.

---

## 14. Limitations and assumptions

1. **Simulation-only baseline.** No physical aircraft, tablet or RF link validated. The flight model is a simplified 100 Hz demonstration model, not identified from a real airframe.
2. **Illustrative interface values.** Link/latency/RSSI-type numbers visible in offline captures and concept artwork are loopback-simulation interface content. No RF latency, range or signal-strength benchmark is claimed anywhere (in particular, no "<60 ms" or "zero lag" guarantee).
3. **Stream truth is per-stream.** Only ATTITUDE is scheduled at 20 Hz by default; other streams run at their own rates (Appendix A). EKF/NAV is derived, not a separate sensor stream.
4. **Manual checks are human confirmations.** The software cannot verify propellers, straps, payload or area conditions.
5. **Signing is not encryption.** Authentication + integrity only; see Section 9.2.
6. **No live TCP switching.** The integrated launcher is fixed signed loopback UDP.
7. **No multi-vehicle verification.** Scalability to multiple vehicles needs a designed identity/endpoint/key/state architecture and its own tests.
8. **ACK is not physical proof.** Behaviour is confirmed from telemetry (Section 4.4).
9. **Editor metadata is not vehicle command.** Mission speed fields do not insert speed-change commands during upload.
10. **Monitor evidence boundary.** No genuine invalid-frame UI/filter demonstration exists in the recorded evidence set (rejection logic itself is covered by the security suite).
11. **Assumptions.** Host provides a WebGL2-capable browser/GPU for the viewer; loopback UDP ports in Table 3 are free; one launcher instance at a time; Python environment per Section 11.3.

---

## 15. Future scope

1. **Real vehicle link:** airframe identification and validation; SITL/HIL interoperability exercising the same GCS logic; measured RF-link trials reporting real latency/range/link-budget data.
2. **Log replay:** flight-log recording, deterministic replay of faults and sorties, and operator-training tooling built on the wire monitor's JSONL evidence format.
3. **Field hardening:** rugged handheld computing, display/power/endurance engineering, enclosure and transport design, and field usability studies.
4. **Multi-vehicle operations:** designed per-vehicle identity, endpoints, key management, replay state and UI separation -- explicitly not duplicate processes sharing ports.
5. **Safety and regulatory path:** independent safety assessment of interlocks, failsafes and geofence; applicable Indian regulatory review before any real-aircraft operation.

---

## 16. Repository guide

**Table 11 -- Repository folders and key files (relative links resolve on GitHub from the repository root)**

| Path | Contents |
|---|---|
| [`fury_sim_demo/`](fury_sim_demo/) | Simulator, signed backend, viewer bridge and Three.js viewer. Start with [`fury_sim_demo/README.md`](fury_sim_demo/README.md); dependencies in [`fury_sim_demo/requirements.txt`](fury_sim_demo/requirements.txt); evidence notes in [`fury_sim_demo/VERIFICATION.md`](fury_sim_demo/VERIFICATION.md) |
| [`gcs01-field-station/`](gcs01-field-station/) | Native Qt GCS, wire monitor and unified launcher. Start with [`gcs01-field-station/README.md`](gcs01-field-station/README.md); launch via [`gcs01-field-station/run_fury_qt.sh`](gcs01-field-station/run_fury_qt.sh); build definition [`gcs01-field-station/CMakeLists.txt`](gcs01-field-station/CMakeLists.txt) |
| [`gcs01-field-station/verification/`](gcs01-field-station/verification/) | Recorded evidence suites: `native/` (offline UI), `qt-live/` + `qt-ground-start/` + `qt-jdm-supreme/` (integrated live), `screenshots/`, `reference/` (design references, not evidence) |
| [`JDM-Supreme-Project/`](JDM-Supreme-Project/) | Controlled documentation set: [`docs/documentation.md`](JDM-Supreme-Project/docs/documentation.md) (Markdown source), [`docs/BUILD.md`](JDM-Supreme-Project/docs/BUILD.md), [`docs/project-file-tree.txt`](JDM-Supreme-Project/docs/project-file-tree.txt), [`JDM-Supreme-Technical-Documentation-37-Pages.pdf`](JDM-Supreme-Project/JDM-Supreme-Technical-Documentation-37-Pages.pdf) (fixed 37-page edition; matching `.docx` alongside), presentation decks, judge-preparation guide, figure generators under `docs/scripts/` and figures under `docs/images/` |
| [`images/`](images/) | Raw figures used by this README (unmodified captures/diagrams from the verification folders) |

Source layout (runtime trees must stay siblings):

```text
<repository-root>/
|-- fury_sim_demo/            simulator + signed backend + browser viewer
|   |-- sim/                  vehicle model, mission store, geofence, failsafes
|   |-- bridge/               signed viewer bridge (UDP 14551 -> WebSocket 8765)
|   |-- viewer/               Three.js viewer (HTTP 8080)
|   |-- gcs/ gcs_ui/ sitl/    browser-side backend helpers / SITL support
|   |-- tools/                protocol and verification helpers
|   `-- verification/         recorded viewer/GCS captures
|-- gcs01-field-station/      native Qt GCS + monitor + launcher
|   |-- src/                  Qt application (views, widgets, mission, map, rail, overlays)
|   |-- monitor/              read-only MAVLink 2 wire monitor
|   |-- tools/                build/verification utilities
|   |-- verification/         native + integrated-live evidence suites
|   |-- run_fury_qt.sh/.py    unified launcher
|   `-- CMakeLists.txt
|-- JDM-Supreme-Project/      documentation, presentation, judge preparation
`-- images/                   this README's figures
```

Compatibility names `fury_sim_demo` and `run_fury_qt.sh` are intentional; scripts, docs and evidence paths throughout the project refer to them.

---

## 17. Troubleshooting

**Table 10 -- Troubleshooting**

| Symptom | Likely cause | Resolution |
|---|---|---|
| `python3 -m venv` rejects an option | `--verbose` (or similar) passed; this Python's `venv` does not accept it | Use plain `python3 -m venv .venv`; if creation stalls, use `virtualenv .venv` (Section 11.3) |
| pip fails with SSL/timeout/network errors | No PyPI route from the host | Use the offline wheels bundle + installer supplied with the project; verify imports before launching |
| Ports reported occupied on launch | A previous launcher instance is still running | Ctrl+C in its terminal and wait for cleanup; do not terminate processes broadly (`fuser -k`); one launcher per port set |
| `--no-build` says executable missing | Qt targets not built yet (or cleaned) | Rerun without `--no-build` |
| Browser viewer does not auto-open | Default-browser handling on the host | Open `http://127.0.0.1:8080`; check bridge/WebSocket startup lines in launcher output |
| Viewer blank or very slow | No WebGL2 / GPU-driver problem on the host | Use a WebGL2-capable Chromium; treat software-rendering fallbacks as diagnostic only |
| Mission will not start | Not uploaded, not landed/disarmed, or ARM denied | Upload and await final `MISSION_ACK`; read the denial reason in FLY/CHECKS; clear active failsafes (Sections 6-7) |
| Vehicle circles "unexpectedly" | Planned loiter, HOLD/LOITER, or fence recovery | Check mode + `MISSION_CURRENT` + fence/failsafe state before calling it a guidance fault (Section 6.4) |
| Values look inconsistent between screenshots | Captures come from separate recorded runs/modes | Use live telemetry in-session; treat captures as illustrations of state, not one continuous record (Sections 5, 13) |

---

## 18. Glossary and abbreviations

| Term | Meaning |
|---|---|
| ACK | MAVLink acknowledgement (`COMMAND_ACK` / `MISSION_ACK`) confirming handling of a command/transaction |
| AUTO | Autopilot mode executing the uploaded mission |
| EKF/NAV | Estimator/navigation health as presented by the GCS; in this simulator, derived from heartbeat + GPS health |
| FLY / PLAN / CHECKS / LOGS / SETUP | The five Qt GCS windows (status: flight, planning, pre-flight assurance, event review, configuration) |
| GCS | Ground Control Station (here: JDM Supreme GCS-01 software stack) |
| Geofence | Cylindrical + ceiling operational volume (default 2,000 m / 500 m) with a configured breach action |
| HIL / SITL | Hardware-in-the-loop / software-in-the-loop simulation (future-work validation stages, Section 15) |
| JSONL | JSON Lines export format used by the wire monitor for exact captured frames |
| LOITER | Fixed-wing coordinated-circle holding behaviour (requested by HOLD); never a hover |
| MAVLink 2 | Binary telemetry/command protocol; here always signed (Section 9) |
| MISSION_ACCEPTED intent | The stored "start on ARM" intent used by checked ground start (Section 6.3) |
| RTL | Return to launch (proceeds through the five-stage landing) |
| RX / TX | Monitor direction: RX = simulator -> Qt GCS; TX = Qt GCS -> simulator |
| UAS | Unmanned Aerial System |

---

## 19. Related documents and references

| Document | Location |
|---|---|
| Full technical documentation (Markdown source) | [`JDM-Supreme-Project/docs/documentation.md`](JDM-Supreme-Project/docs/documentation.md) |
| Fixed 37-page technical documentation (PDF) | [`JDM-Supreme-Project/JDM-Supreme-Technical-Documentation-37-Pages.pdf`](JDM-Supreme-Project/JDM-Supreme-Technical-Documentation-37-Pages.pdf) |
| Documentation build instructions | [`JDM-Supreme-Project/docs/BUILD.md`](JDM-Supreme-Project/docs/BUILD.md) |
| Project file tree | [`JDM-Supreme-Project/docs/project-file-tree.txt`](JDM-Supreme-Project/docs/project-file-tree.txt) |
| Judge preparation guide (scripts, UI guide, viva Q&A) | [`JDM-Supreme-Project/JDM-Judge-Preparation-Guide-11-Slides.md`](JDM-Supreme-Project/JDM-Judge-Preparation-Guide-11-Slides.md) |
| GCS operator documentation | [`gcs01-field-station/README.md`](gcs01-field-station/README.md) |
| Verification reproduction | [`gcs01-field-station/VERIFICATION.md`](gcs01-field-station/VERIFICATION.md) |
| Known deviations | [`gcs01-field-station/DEVIATIONS.md`](gcs01-field-station/DEVIATIONS.md) |
| Simulator documentation | [`fury_sim_demo/README.md`](fury_sim_demo/README.md) |
| Simulator verification notes | [`fury_sim_demo/VERIFICATION.md`](fury_sim_demo/VERIFICATION.md) |
| Python dependencies | [`fury_sim_demo/requirements.txt`](fury_sim_demo/requirements.txt) |
| Presentation (19 slides, speaker notes) | `JDM-Supreme-Project/JDM_Supreme_GCS-01_Final-Updated.pptx` |
| Judge-facing 11-slide deck (speaker notes) | `JDM-Supreme-Project/JDM-Supreme-GCS-01_Final-11-Slides.pptx` |

External references (concepts, not bundled): MAVLink 2 messaging and signing specification (mavlink.io); ArduPilotMega dialect definitions (`pymavlink`); Qt 6 / CMake / Ninja toolchain documentation; Three.js WebGL viewer documentation. Runtime operation of this project needs none of these online -- all viewer assets are served locally.

---

## Appendix A. Stream and message summary

Default simulator-to-GCS streams on the 14550 link:

| Message | Default rate | GCS use |
|---|---|---|
| HEARTBEAT | 1 Hz | Link liveness, vehicle mode, ARM state, derived EKF source |
| ATTITUDE | 20 Hz | Attitude indicator (roll/pitch/heading) |
| GLOBAL_POSITION_INT | 10 Hz | Map position, ALT REL/MSL inputs |
| VFR_HUD | 10 Hz | Speeds, heading, vertical speed |
| GPS_RAW_INT | 5 Hz | Fix type, satellites, HDOP (GPS + derived EKF inputs) |
| SYS_STATUS | 2 Hz | Battery/health inputs |

Mission-transfer messages: `MISSION_COUNT`, `MISSION_REQUEST_INT`, `MISSION_ITEM_INT`, `MISSION_ACK`. Command path: `COMMAND_LONG` with `COMMAND_ACK` replies; parameter confirmation via `PARAM_VALUE`. The monitor decodes each captured frame into fields (for example `roll`, `pitch`, `yaw`, `lat/lon/alt`, `airspeed/groundspeed/heading`, `fix_type`, servo outputs) and retains the exact raw bytes alongside CRC (received/calculated), signature bytes, link ID, signature timestamp, sequence number and the replay decision. See Figure 11.

## Appendix B. Evidence file index

Raw-image provenance for this README (paths relative to the repository root):

| Figure | File in `images/` | Raw source file |
|---|---|---|
| Figure 1 | `fig_01_architecture.png` | `JDM-Supreme-Project/docs/images/fig_01_architecture.png` |
| Figure 2 | `fly.png` | `gcs01-field-station/verification/native/fly.png` |
| Figure 3 | `live-flight.png` | `gcs01-field-station/verification/qt-live/live-flight.png` |
| Figure 4 | `plan.png` | `gcs01-field-station/verification/native/plan.png` |
| Figure 5 | `checks.png` | `gcs01-field-station/verification/native/checks.png` |
| Figure 6 | `logs.png` | `gcs01-field-station/verification/native/logs.png` |
| Figure 7 | `setup.png` | `gcs01-field-station/verification/native/setup.png` |
| Figure 8 | `demo-wings.png` | `fury_sim_demo/verification/demo-wings.png` |
| Figure 9 | `roam-chase-fixed.png` | `fury_sim_demo/verification/roam-chase-fixed.png` |
| Figure 10 | `viewer-map.png` | `fury_sim_demo/verification/viewer-map.png` |
| Figure 11 | `monitor-ui.png` | `gcs01-field-station/verification/qt-live/monitor-ui.png` |
| Figure 12 | `fig_04_mission_sequence.png` | `JDM-Supreme-Project/docs/images/fig_04_mission_sequence.png` |
| Figure 13 | `fig_05_ground_start.png` | `JDM-Supreme-Project/docs/images/fig_05_ground_start.png` |
| Figure 14 | `fig_06_flight_profile.png` | `JDM-Supreme-Project/docs/images/fig_06_flight_profile.png` |
| Figure 15 | `live-ground-waypoints.png` | `gcs01-field-station/verification/qt-live/live-ground-waypoints.png` |
| Figure 16 | `fig_07_landing.png` | `JDM-Supreme-Project/docs/images/fig_07_landing.png` |
| Figure 17 | `fig_08_security.png` | `JDM-Supreme-Project/docs/images/fig_08_security.png` |
| Figure 18 | `fig_09_verification.png` | `JDM-Supreme-Project/docs/images/fig_09_verification.png` |

Evidence suites by directory: offline UI captures in [`gcs01-field-station/verification/native/`](gcs01-field-station/verification/native/); integrated-live suites in [`gcs01-field-station/verification/qt-live/`](gcs01-field-station/verification/qt-live/), [`gcs01-field-station/verification/qt-ground-start/`](gcs01-field-station/verification/qt-ground-start/) and [`gcs01-field-station/verification/qt-jdm-supreme/`](gcs01-field-station/verification/qt-jdm-supreme/); simulator/viewer captures in [`fury_sim_demo/verification/`](fury_sim_demo/verification/). The compact results index is `gcs01-field-station/verification/qt-live/evidence-summary.json` (see [`gcs01-field-station/VERIFICATION.md`](gcs01-field-station/VERIFICATION.md)).

---

<div align="center" style="border-top: 3px solid #DFFF00; padding-top: 14px;">

`JDM SUPREME // GCS-01 | ALPHA-1 | JDM SUPREME FIXED-WING`

**ONE VEHICLE | THREE SURFACES | SIGNED MAVLINK 2**

*An indigenous ground-control platform -- designed in India, proved frame by frame.*

</div>
