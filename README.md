# 🔍 Personal Job Finder Tool

[![Licence: Custom Source-Available](https://img.shields.io/badge/Licence-Custom%20Source--Available-orange.svg)](#-important-licence--legal-notice)
[![Scope: Personal Job Search / As-Is Trial](https://img.shields.io/badge/Scope-Personal%20Job%20Search%20%7C%20As--Is%20Trial-blue.svg)](#-important-licence--legal-notice)
[![Python: 3.10+](https://img.shields.io/badge/Python-3.10%2B-brightgreen.svg)](https://www.python.org/)

An automated job search and application management assistant designed to help **private individuals** streamline, track, and optimize their personal job search across major job portals and AI APIs.

---

## ⚠️ Important Licence & Legal Notice

> **RESTRICTED LICENCE & MANDATORY PENALTY NOTICE**
>
> This repository is governed by the **Custom Source-Available & Personal Job-Search Licence (v1.2)** (`LICENSE.md`).
>
> * **Permitted Use (Personal Job Search):** Full use and private modification are granted to **Private Individuals** strictly for non-commercial personal job-search activities.
> * **Other Uses & Entities ("As-Is" Without Modification Except Configuration):** Outside the scope of searching for a job, individuals or companies may try and run the Software **strictly "as-is" in unmodified form**, **without any right to alter or modify it—except for configuration**. Any modification beyond configuration, commercial deployment, SaaS integration, recruitment agency usage, or commercial product/service integration requires direct prior written authorisation and an executed **Commercial Licence Agreement** from **Adrian Pascut (ESLAMERA LIMITED)**.
> * **Strict Anti-Tampering & Removal Prohibition:** Removing, altering, obscuring, or stripping copyright headers, notices, or the `LICENSE` / `LICENSE.md` file is strictly prohibited.

### Contractual Penalties (Liquidated Damages)

Any breach of this licence triggers mandatory financial penalties plus legal and enforcement costs:

| Breach Type | Standard Breach Penalty | Tampering / Header Removal Penalty |
| :--- | :--- | :--- |
| **Commercial Entity** | **£100,000** per breach/deployment | **£200,000** per breach/deployment |
| **Private Individual** | **£10,000** per breach | **£20,000** per breach |

---

## 🌟 Key Features

* **Multi-Portal Job Search:** Automated aggregation and search filtering across major job platforms.
* **AI Match & Resume Tailoring:** Seamless integration with LLM APIs to evaluate candidate fit and tailor application materials.
* **Application Tracker:** Centralised tracking of application statuses, outreach, and follow-ups.
* **Automated Rate Limiting:** Built-in safeguards to maintain strict compliance with third-party platform API guidelines and rate limits.

---

## 🚀 Quick Start & Installation

### Prerequisites

* Python 3.10 or higher
* Valid API keys for supported third-party AI services and job portals

### Setup Instructions

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/pascuts/JobFinder.git
   cd job-finder-tool
   ```
   *(Note: Cloning, forking, or running this repository constitutes acceptance of the Custom Source-Available & Personal Job-Search Licence v1.2 terms.)*

2. **Create a Virtual Environment**:
   ```bash
   python3 -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install Dependencies**:
   See `requirements.txt`.

4. **Configure Environment Variables**: Copy `.env.example` to `.env` and insert your API credentials:
   ```bash
   cp .env.example .env
   ```

5. **Run the Application**:
   ```bash
   python JobSeachPy.py
   ```

---

## 🛠 Repository Structure & Governance

To maintain repository integrity and compliance, please refer to the following governance files:

| File | Purpose |
| :--- | :--- |
| `LICENSE.md` | Full text of the Custom Source-Available & Personal Job-Search Licence (v1.2). |
| `CONTRIBUTING.md` | Guidelines for opening PRs, maintaining copyright headers, and contribution rules. |
| `SECURITY.md` | Policy for reporting security vulnerabilities and commercial misuse / licence violations. |
| `.github/` | Mandatory PR and Issue templates enforcing licence compliance checkboxes. |

---

## 🛡️ Third-Party Compliance Disclaimer

This software interacts with external third-party platforms, APIs, and job portals. Users are solely responsible for ensuring their usage complies with all third-party Terms of Service, data protection laws (including GDPR), and rate-limiting regulations. Software is provided **"AS IS"**, without warranty of any kind.

---

## ✉️ Commercial Licensing & Contact

For commercial licensing agreements, enterprise queries, or written permissions, please contact:

* **Copyright Holder:** Adrian Pascut
* **Operating Entity:** ESLAMERA LIMITED
* **Email:** `pascutn_pnairda@yahoo.fr`