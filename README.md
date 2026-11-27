# 📚 Online Book Store — Software Requirement Analysis & Sprint Plan

**Candidate Name:** Muhammad Tayyab  
**Domain:** QA (Manual + Automation) Internship  
**Assignment:** Assignment 1 — Requirement Analysis & Documentation  
**Deliverable File:** `Online_Bookstore_Requirement_Analysis.docx`  

---

## 📌 Project Overview
This repository contains the complete **Software Requirement Analysis, Agile User Stories, Gherkin Acceptance Criteria, and Sprint Planning** documentation for an **Online Book Store** e-commerce platform. 

The goal of this project is to translate core e-commerce business needs into clear, structured, and testable QA documentation before development and manual/automated testing begin.

---

## 📂 Repository Contents
* **`Online_Bookstore_Requirement_Analysis.docx`** — The complete, formatted Microsoft Word deliverable containing all 6 required assignment sections:
  1. **Project Overview & Requirement Understanding (S1):** Business goals, platform capabilities, and the end-to-end customer workflow.
  2. **Functional Requirements (S2):** 10 traceable requirements (`FR-01` to `FR-10`) covering registration, login, catalog browsing, search, book details, shopping cart, checkout, order confirmation, and order history.
  3. **Non-Functional Requirements (S3):** 5 measurable quality attributes (`NFR-01` to `NFR-05`) covering performance, security, usability/accessibility, availability, and scalability.
  4. **Agile User Stories (S4):** 8 user stories (`US-01` to `US-08`) written in standard `As a [role], I want [goal], so that [benefit]` format.
  5. **Acceptance Criteria in Gherkin Syntax (S5):** 7 testable scenarios (`Given / When / Then`) covering both positive flows and negative/boundary edge cases.
  6. **Mock Sprint Planning & Backlog:** A 2-sprint Agile backlog organizing all user stories by priority, story points, and QA readiness.
* **`README.md`** — Project summary and quick reference guide for evaluators.

---

## 🔍 Summary of Key Requirements Covered

| Requirement Area | Scope & Coverage |
| :--- | :--- |
| **User Management** | Account registration (`FR-01`), secure authentication (`FR-02`), and past order history (`FR-10`). |
| **Catalog & Search** | Category-based browsing (`FR-03`), keyword search by title/author/ISBN (`FR-04`), and product details view (`FR-05`). |
| **Cart & Checkout** | Adding in-stock books (`FR-06`), updating/removing cart items (`FR-07`), payment processing (`FR-08`), and Order ID confirmation (`FR-09`). |
| **Quality Benchmarks** | `< 2.0s` page/search load (`NFR-01`), password hashing & HTTPS (`NFR-02`), mobile responsiveness (`NFR-03`), `99.9%` uptime (`NFR-04`), and `3x` traffic scalability (`NFR-05`). |

---

## 🧪 Sample Gherkin Acceptance Criteria
Below is a sample scenario included in the main deliverable (`Online_Bookstore_Requirement_Analysis.docx`):

```gherkin
Scenario: Successful search for an existing book
  Given the user is on the Online Book Store homepage
  When the user enters "Clean Code" into the search bar and clicks the Search button
  Then the system should display a list of matching books containing "Clean Code" in the title
```

---

## 🛠️ Tools & Methodologies Used
* **Requirement Analysis & Traceability:** Structured `FR` and `NFR` ID mapping
* **Agile Documentation:** User Stories & 2-Sprint Backlog Estimation (Story Points)
* **Behavior-Driven Development (BDD):** Gherkin Syntax (`Given-When-Then`)
* **Documentation:** Microsoft Word (`.docx`) & GitHub Markdown (`README.md`)

---

## 📥 How to View the Full Document
Click on **`Online_Bookstore_Requirement_Analysis.docx`** in the file list above and select **Download** (or **View raw**) to inspect the complete formatted Word report.
