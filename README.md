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

Wasatch Outfitters Collective (WOC) is a growing outdoor recreation and retail business operating across **Downtown SLC, Sandy, and Park City**. Its fragmented information systems have created several operational challenges:

- **Disconnected Rental Tracking:** Separate spreadsheets contribute to reservation conflicts and limited cross-store inventory visibility.
- **Unlinked Repair Workflows:** Manual repair tracking creates inconsistent equipment records and risks damaged gear being rented out.
- **Limited Managerial Visibility:** Disconnected data restricts timely reporting, inventory coordination, and operational decision-making.

**Consulting Objective:** Recommend a practical, affordable digital transformation that improves operational efficiency while accounting for WOC's limited IT resources and a 6–12 month implementation horizon.

### Consulting Question

How should WOC redesign fragmented workflows and select a practical digital solution to improve operations?

### Data-Driven Findings

Our Tableau analysis identified a concentration of double-booking errors at Sandy and increased damaged equipment rental incidents during the spring months. These findings suggest weaknesses in inventory scheduling, information sharing, and pre-rental equipment verification.

## Strategic Recommendation

We recommend a configurable, cloud-based Rental & Repair Hub that integrates:

- Centralized inventory and reservation tracking.
- Automated reservation conflict detection and equipment status controls.
- Mobile access for authorized employees.
- Tableau dashboards for managerial reporting.
- Human-supervised AI customer support.

Compared with enhanced spreadsheets or custom software development, a configurable cloud platform offers a practical balance of affordability, functionality, scalability, and implementation effort.

This approach supports improved operational reliability, cross-store coordination, and customer service through a staged digital transformation.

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
  - **Phase 1 (Months 1–3) — Foundation:** Centralize rental, inventory, and repair operations through a cloud-based platform with automated equipment status controls.
  - **Phase 2 (Months 4–6) — Visibility:** Integrate operational data with Tableau dashboards for cross-store reporting and performance monitoring.
  - **Phase 3 (Months 7–12) — Optimization:** Introduce human-supervised AI customer support, role-based access controls, and automated seasonal employee offboarding.

---

## Deliverable Notes

- **Project Documentation:** Repository artifacts demonstrate the team's analysis, prototype development, and strategic recommendations.
- **Executive Presentation:** A 10-minute consulting presentation highlighting key findings, prototype demonstrations, and the proposed implementation strategy.
