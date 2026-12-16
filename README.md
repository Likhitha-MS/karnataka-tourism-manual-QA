# karnataka-tourism-manual-QA
End-to-end Manual QA testing project for the Karnataka Tourism Portal (karnatakatourism.org) covering STLC deliverables: Functional Requirement Specification (FRS), Master Test Plan, 60 Test Cases (Functional, Integration, UI &amp; System), and a 6-Bug Defect Report with annotated visual evidence.
# End-to-End Manual QA Testing — Karnataka Tourism Web Portal

## Project Overview
A complete Software Testing Life Cycle (STLC) manual quality assurance portfolio project conducted on the live **Karnataka Tourism Official Web Portal** (`https://karnatakatourism.org/`). This project covers requirement analysis, functional specification authoring, test planning, multi-tier test case design and execution, and defect reporting with visual evidence.

* **Application Under Test (AUT):** Karnataka Tourism Official Portal (`https://karnatakatourism.org/`)
* **Architecture Tested:** Decoupled Next.js Frontend & WordPress Headless CMS (`web-cms.karnatakatourism.org`)
* **Testing Scope:** Functional, Integration, User Interface (UI), and End-to-End System Testing (read-only production validation)
* **Tools Used:** Google Chrome DevTools (Console, Network, Device Toolbar), MS Excel, MS Word, Windows Snipping Tool

---

## Repository Contents

| Deliverable | File Name | Description |
| :--- | :--- | :--- |
| **Functional Requirement Specification** | `Karnataka_Tourism_FRS.docx` | Documents 10 core frontend modules, navigation flows, business rules, and input validation criteria. |
| **Master Test Plan** | `Karnataka_Tourism_Test_Plan.docx` | IEEE 829-aligned test plan defining scope, test strategy, environment setup, entry/exit criteria, and safe testing boundaries. |
| **Test Case Suite & Execution Report** | `Karnataka_Tourism_Test_Cases.xlsx` | 60 structured test cases across 4 suites with dynamic `COUNTIF` summary metrics, charts, and a Defect Log tab. |
| **Defect Report** | `Karnataka_Tourism_Bug_Report.docx` | Detailed defect cards for 6 consistently reproducible bugs mapped to failed test cases with annotated screenshots. |

---

## Test Execution Summary

| Test Suite | Total Test Cases | Passed | Failed | Blocked | Pass Rate |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Functional Test Cases (FTC)** | 20 | 17 | 3 | 0 | 85.0% |
| **Integration Test Cases (ITC)** | 20 | 19 | 1 | 0 | 95.0% |
| **UI & Responsive Test Cases (UI)** | 10 | 9 | 1 | 0 | 90.0% |
| **System Test Cases (ST)** | 10 | 9 | 1 | 0 | 90.0% |
| **Total Coverage** | **60** | **54** | **6** | **0** | **90.0%** |

---

## Key Defects Identified

| Defect ID | Linked TC | Module | Issue Summary | Severity | Priority |
| :--- | :--- | :--- | :--- | :---: | :---: |
| **BugID_001** | `FTC_009` | Destinations / Runtime | Uncaught `Minified React error #418` (HTML Hydration Mismatch) logged in DevTools Console on `/destinations/`. | Major | Medium (P2) |
| **BugID_002** | `FTC_011` | Mysuru -> Plan Your Visit | Clicking **"Plan Your Journey"** CTA button fails to scroll or navigate to the target content section. | Major | High (P1) |
| **BugID_003** | `UI_001` | Global Header | Top header navigation layout breaks and overlaps when zooming (`Ctrl +`) at tablet dimensions (`768px`–`1024px`). | Minor | Medium (P2) |
| **BugID_004** | `FTC_015` | Create Account / Forms | **Full Name** and **Username** fields lack minimum-length validation, accepting single characters (`'l'`/`'a'`) or repetitive strings (`'lllllllllllllllllllll'`). | Major | Medium (P2) |
| **BugID_005** | `ST_005` | Global Performance | Noticeable page load latency and delayed asset rendering (`> 3s`) across initial load and route transitions. | Minor | Low (P3) |
| **BugID_006** | `ITC_020` | Resource Preloading | Repeated DevTools Console warnings for unused `<link rel="preload">` scaled banner images. | Minor | Low (P4) |

---

## Test Design Techniques & QA Practices Applied
* **Boundary Value Analysis (BVA) & Equivalence Class Partitioning (ECP):** Validated search queries (whitespace trimming, special characters) and form field length rules.
* **Cross-Viewport & Zoom Responsiveness Testing:** Evaluated desktop (`1920x1080`), tablet (`768px`–`1024px` with browser zoom), and mobile (`375x812`) viewports.
* **Client-Side Runtime & Network Inspection:** Used Chrome DevTools Console and Network panels to capture React hydration exceptions, asset preload mismatches, and page load latency.
* **End-to-End Traceability:** Maintained 1-to-1 mapping across FRS modules $\rightarrow$ Test Case IDs $\rightarrow$ Defect IDs.
