# IS 3060 KPMG Consulting Challenge — Track A: Digital Transformation

**Client:** Wasatch Outfitters Collective (WOC)  
**Consulting Track:** Track A — Digital Transformation  
**Course:** IS 3060 (David Eccles School of Business, University of Utah)

## Quick Navigation
- [About the Consulting Team](#about-the-consulting-team)
- [Executive Problem Statement](#executive-problem-statement)
- [Repository Structure & Lab Artifacts](#repository-structure--lab-artifacts)
  - [1. Business Intelligence & Problem Definition (Milestone 01)](#1-business-intelligence--problem-definition---milestone-01-lab2-tableau)
  - [2. User Experience Prototype (Milestone 02)](#2-user-experience-prototype---milestone-02-lab3-mobile-app)
  - [3. Process & Web Application Prototype (Milestone 03)](#3-process--web-application-prototype---milestone-03-lab7-web-app)
  - [4. AI-Enabled Customer Engagement Prototype (Milestone 04)](#4-ai-enabled-customer-engagement-prototype---milestone-04-lab8-ai-social-media-assistant)
  - [5. AI Opportunity Evaluation & Outsourcing (Milestone 05)](#5-ai-opportunity-evaluation--outsourcing---milestone-05-lab10-ai-outsourcing)
  - [Final Consulting Recommendation](#final-consulting-recommendation)
- [Deliverable Notes](#deliverable-notes)

---

## About the Consulting Team

We are a student consulting team in **IS 3060** at the **University of Utah's David Eccles School of Business**, partnering on the **KPMG-Sponsored IS Consulting Challenge** for **Track A: Digital Transformation** (`Wasatch Outfitters Collective`).

- **Jackson Palmer**
- **Bessie Ibanez**
- **Samuel Meyers**
- **Landon Peartree**

Together, we examine WOC's disconnected rental spreadsheets, unlinked repair logs, and cross-store coordination gaps across **Downtown SLC**, **Sandy**, and **Park City** to recommend a practical, staged 6–12 month digital solution backed by progressive lab evidence.

---

## Executive Problem Statement

Wasatch Outfitters Collective (WOC) is a growing outdoor recreation and retail business operating three store locations (**Downtown SLC**, **Sandy**, and **Park City**) with offerings spanning retail gear sales, equipment rentals, repair services, guided outdoor experiences, and corporate team events. As demand has grown, WOC's internal operational workflows have remained fragmented:

- **Disconnected Rental Tracking:** Each store manages rentals in separate Google Sheets, forcing staff to manually check availability across locations and call other stores to confirm inventory.
- **Unlinked Repair Workflows:** Repair activities are tracked separately using paper tags and a standalone repair log, creating conflicting status records and risking damaged gear being reserved or rented out.
- **Limited Managerial Visibility:** Managers lack unified, real-time visibility into utilization, repair bottlenecks, and cross-location inventory to support purchasing, maintenance scheduling, and customer service.

**Consulting Objective:** Recommend and prototype a practical, affordable, and staged digital transformation (6–12 month horizon) tailored to a mid-sized organization with limited IT staff—integrating people, processes, and technology across store associates, repair technicians, store managers, and customers.

### Consulting Question

How should WOC redesign fragmented workflows and select a practical digital solution to improve operations?

Our recommendation focuses on process improvement, technology evaluation, systems integration, and staged implementation while accounting for WOC's limited IT resources.

## Data-Driven Findings

The Tableau analysis identifies several operational weaknesses across WOC's three store locations.

- Double-booking errors are heavily concentrated at the Sandy location.
- Backpacks and skis are prominent categories affected by double-booking.
- Damaged equipment rental incidents increase during the spring months.
- Operational errors appear to be concentrated in specific locations and equipment categories.

These findings suggest that localized inventory scheduling bottlenecks, fragmented information sharing, and inadequate pre-rental quality checks may be contributing to operational errors rather than insufficient overall fleet capacity alone.

The results support the following digital interventions:

- Centralized inventory and reservation tracking.
- Automated reservation conflict detection.
- Equipment locking rules that prevent damaged or unavailable gear from being reserved.
- Standardized pre-checkout equipment verification.
- Integrated rental and repair status management.

Sandy should be considered as the initial pilot location before expanding the system across all three stores.

## Technology Solution Evaluation

Three potential approaches can be considered to address WOC's fragmented operational workflows.

| Solution | Advantages | Limitations |
| --- | --- | --- |
| Enhanced spreadsheet system | Low initial cost and familiar tools | Limited integration, automation, and centralized visibility |
| Configurable cloud-based platform | Centralized data, scalability, automated controls, and faster implementation | Subscription costs, data migration, and vendor dependency |
| Custom-built information system | Greater customization and workflow flexibility | Higher development costs, longer implementation, and ongoing maintenance |

### Recommended Solution

A configurable cloud-based rental and repair management platform is recommended because it balances operational functionality, implementation speed, affordability, and scalability.

Vendor selection should consider integration capabilities, mobile accessibility, security controls, total cost of ownership, reporting functionality, and ongoing technical support.

## Proposed Information System Design

The recommended solution connects rental operations, inventory management, repair workflows, and management reporting through a centralized information system.

### Core System Capabilities

- Real-time equipment availability across all three locations.
- Automated reservation conflict detection.
- Integrated equipment condition and repair status tracking.
- Mobile access for authorized employees.
- Centralized management dashboards and operational reporting.
- Human-supervised AI customer support.

This integrated approach would reduce reliance on disconnected spreadsheets, improve communication between departments, and establish a shared source of reliable operational information.

---

## Repository Structure & Lab Artifacts

All artifacts are organized under [`IS3060 - KPMG - TrackA/`](IS3060%20-%20KPMG%20-%20TrackA/):

### 1. Business Intelligence & Problem Definition - milestone-01 (`lab2-tableau/`)

Analyzes rental and repair operations data ([`woc_track_a_rentals.csv`](IS3060%20-%20KPMG%20-%20TrackA/lab2-tableau/woc_track_a_rentals.csv)) to identify operational bottlenecks, inventory/repair visibility gaps, and utilization patterns. *(Browse folder: [`lab2-tableau/`](IS3060%20-%20KPMG%20-%20TrackA/lab2-tableau/))*

- [`Part2_WOC_Dashboard.twbx`](IS3060%20-%20KPMG%20-%20TrackA/lab2-tableau/Part2_WOC_Dashboard.twbx) — Tableau workbook containing WOC rental/operations visualizations.
- [`Tableu Reflection & Memo.docx`](IS3060%20-%20KPMG%20-%20TrackA/lab2-tableau/Tableu%20Reflection%20%26%20Memo.docx) — Consulting memo and analytical reflection on findings from the WOC dataset.
- **Dashboard & worksheet screenshots:** [`Tableu1.png`](IS3060%20-%20KPMG%20-%20TrackA/lab2-tableau/Tableu1.png), [`Tableu2.png`](IS3060%20-%20KPMG%20-%20TrackA/lab2-tableau/Tableu2.png), [`Tableu3.png`](IS3060%20-%20KPMG%20-%20TrackA/lab2-tableau/Tableu3.png), [`Tableu4.png`](IS3060%20-%20KPMG%20-%20TrackA/lab2-tableau/Tableu4.png), [`Tableu5.png`](IS3060%20-%20KPMG%20-%20TrackA/lab2-tableau/Tableu5.png) — Exported visuals illustrating key metrics and findings.

### 2. User Experience Prototype - milestone-02 (`Lab3-mobile-app/`)

Demonstrates a mobile/user-facing interface prototype and workflow design for interacting with equipment/rental processes. *(Browse folder: [`Lab3-mobile-app/`](IS3060%20-%20KPMG%20-%20TrackA/Lab3-mobile-app/))*

- **User interface screens:** [`User_Page1.png`](IS3060%20-%20KPMG%20-%20TrackA/Lab3-mobile-app/User_Page1.png), [`User_Page2.png`](IS3060%20-%20KPMG%20-%20TrackA/Lab3-mobile-app/User_Page2.png), [`User_Page3.png`](IS3060%20-%20KPMG%20-%20TrackA/Lab3-mobile-app/User_Page3.png) — Mobile prototype UI screens.
- **Build & logic views:** [`Code_Page1.png`](IS3060%20-%20KPMG%20-%20TrackA/Lab3-mobile-app/Code_Page1.png), [`Code_Page2.png`](IS3060%20-%20KPMG%20-%20TrackA/Lab3-mobile-app/Code_Page2.png), [`Code_Page3.png`](IS3060%20-%20KPMG%20-%20TrackA/Lab3-mobile-app/Code_Page3.png) — Underlying build/logic/code views supporting the prototype.
- [`Lab 3 Reflection_Consulting.pdf`](IS3060%20-%20KPMG%20-%20TrackA/Lab3-mobile-app/Lab%203%20Reflection_Consulting.pdf) — Reflection and consulting notes connecting the UX prototype to WOC's operational needs.

### 3. Process & Web Application Prototype - milestone-03 (`lab7-web-app/`)

Iterates on a web-based prototype across multiple versions to support a more unified digital workflow. *(Browse folder: [`lab7-web-app/`](IS3060%20-%20KPMG%20-%20TrackA/lab7-web-app/))*

- **Iterative prototype versions:** [`index_v1.html`](IS3060%20-%20KPMG%20-%20TrackA/lab7-web-app/index_v1.html), [`index_v2.html`](IS3060%20-%20KPMG%20-%20TrackA/lab7-web-app/index_v2.html), [`index_v3.html`](IS3060%20-%20KPMG%20-%20TrackA/lab7-web-app/index_v3.html) — Iterative versions of the web application prototype.
- **Web prototype screenshots:** [`web_screenshot_1.png`](IS3060%20-%20KPMG%20-%20TrackA/lab7-web-app/web_screenshot_1.png), [`web_screenshot_2.png`](IS3060%20-%20KPMG%20-%20TrackA/lab7-web-app/web_screenshot_2.png), [`web_screenshot_3.png`](IS3060%20-%20KPMG%20-%20TrackA/lab7-web-app/web_screenshot_3.png), [`web_screenshot_4.png`](IS3060%20-%20KPMG%20-%20TrackA/lab7-web-app/web_screenshot_4.png) — Capturing the web prototype interface and features.
- [`Lab7_Web_Evidence.pdf`](IS3060%20-%20KPMG%20-%20TrackA/lab7-web-app/Lab7_Web_Evidence.pdf) — Documentation/evidence summarizing the web prototype build and functionality.

### 4. AI-Enabled Customer Engagement Prototype - milestone-04 (`lab8-ai-social-media-assistant/`)

Explores AI-assisted customer communication/engagement to help address multi-channel inquiries and responsiveness. *(Browse folder: [`lab8-ai-social-media-assistant/`](IS3060%20-%20KPMG%20-%20TrackA/lab8-ai-social-media-assistant/))*

- [`Lab8_AI_Social_Media_Assistant_Evidence.pdf`](IS3060%20-%20KPMG%20-%20TrackA/lab8-ai-social-media-assistant/Lab8_AI_Social_Media_Assistant_Evidence.pdf) — Evidence and documentation for the AI social media assistant prototype.

### 5. AI Opportunity Evaluation & Outsourcing - milestone-05 (`lab10-ai-outsourcing/`)

Evaluates AI models, external/outsourced options, and strategic/executive considerations for responsible AI adoption and implementation. *(Browse folder: [`lab10-ai-outsourcing/`](IS3060%20-%20KPMG%20-%20TrackA/lab10-ai-outsourcing/))*

- [`Lab_10_Decathlon_AI_Executive_Proposal (1).docx`](IS3060%20-%20KPMG%20-%20TrackA/lab10-ai-outsourcing/Lab_10_Decathlon_AI_Executive_Proposal%20(1).docx) — Executive proposal document evaluating AI/outsourcing options and recommendations.
- [`Teach_Machine_AI_model.png`](IS3060%20-%20KPMG%20-%20TrackA/lab10-ai-outsourcing/Teach_Machine_AI_model.png) — Teachable Machine AI model setup/training visual evidence.
- **Model evaluation screenshots:** [`AI_model_Test_01.png`](IS3060%20-%20KPMG%20-%20TrackA/lab10-ai-outsourcing/AI_model_Test_01.png), [`AI_model_Test_02.png`](IS3060%20-%20KPMG%20-%20TrackA/lab10-ai-outsourcing/AI_model_Test_02.png) — Test results and evaluation screenshots for the AI model.
- **Outsourcing candidate screenshots:** [`outsource_candidate_01.png`](IS3060%20-%20KPMG%20-%20TrackA/lab10-ai-outsourcing/outsource_candidate_01.png), [`outsource_candidate_02.png`](IS3060%20-%20KPMG%20-%20TrackA/lab10-ai-outsourcing/outsource_candidate_02.png), [`outsource_candidate_03.png`](IS3060%20-%20KPMG%20-%20TrackA/lab10-ai-outsourcing/outsource_candidate_03.png) — Candidate evaluation screenshots/evidence for outsourcing/solution options.

### Final Consulting Recommendation

- **File Link:** [`WOC Track A Final Consulting Recommendation.pdf`](IS3060%20-%20KPMG%20-%20TrackA/WOC%20Track%20A%20Final%20Consulting%20Recommendation.pdf)
- **File Description:** Executive consulting brief synthesizing our team's end-to-end Track A (Digital Transformation) solution for Wasatch Outfitters Collective. It connects our semester dependency chain—from multi-store Tableau utilization analysis ([`lab2-tableau`](IS3060%20-%20KPMG%20-%20TrackA/lab2-tableau/)) and interactive rental/repair prototypes ([`Lab3-mobile-app`](IS3060%20-%20KPMG%20-%20TrackA/Lab3-mobile-app/), [`lab7-web-app`](IS3060%20-%20KPMG%20-%20TrackA/lab7-web-app/)) to AI support evaluation ([`lab8`](IS3060%20-%20KPMG%20-%20TrackA/lab8-ai-social-media-assistant/), [`lab10`](IS3060%20-%20KPMG%20-%20TrackA/lab10-ai-outsourcing/))—into a practical, three-phase **6–12 month implementation roadmap**.
- **Summary of Recommendation:**
  - **Phase 1 (Months 1–3) — Centralized Rental & Repair Hub:** Consolidate Downtown SLC, Sandy, and Park City onto a single cloud rental and repair platform with automated repair status locks to eliminate double-bookings and damaged-gear checkouts.
  - **Phase 2 (Months 4–6) — Real-Time Managerial BI:** Connect unified operational data into standardized Tableau dashboards for cross-store inventory visibility, utilization tracking, and repair turnaround monitoring.
  - **Phase 3 (Months 7–12) — AI Support Triage & Access Governance:** Roll out human-supervised AI assistance for routine customer inquiries alongside Role-Based Access Control (RBAC) and automated seasonal employee offboarding.

---

## Deliverable Notes

- **Audit Trail:** Artifacts are maintained progressively in this repository to support our final consulting recommendation.
- **Executive Presentation:** A 10-minute (~10–12 slide) narrated presentation drawing directly from the committed lab artifacts above, including prototype walkthroughs and a practical 6–12 month rollout/change management plan for WOC.
