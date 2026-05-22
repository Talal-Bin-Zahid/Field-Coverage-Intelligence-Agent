# Field Coverage Intelligence Agent (FCIA)

<img width="1206" height="373" alt="Field Coverage Intelligence Agent (FCIA)" src="https://github.com/user-attachments/assets/560a5306-f8b4-45eb-b597-25aee140ba1b" />

> AI-powered field sales attendance, outlet coverage tracking, route compliance monitoring, and suspicious activity detection for FMCG distributor networks.

---

## Overview

Field sales operations in FMCG distribution networks often suffer from:

* Missed outlet visits
* Fake or proxy check-ins
* Route deviations
* Delayed reporting
* Zero real-time visibility for management

The **Field Coverage Intelligence Agent (FCIA)** solves this problem using:

* **Google Forms** for field rep check-ins
* **Google Sheets** as the operational database
* **n8n** as the workflow orchestration engine
* **AI analysis (GPT-4o mini / Claude)** for intelligent performance insights
* **Automated email reporting** for management visibility

The system continuously monitors field rep activity throughout the day and produces a comprehensive **End-of-Day (EOD) Coverage Intelligence Report** with:

* Coverage performance
* Missed outlets
* Suspicious check-in patterns
* Rep rankings
* Behavioural analysis
* Management recommendations

---

# Business Impact

## Revenue Recovery Potential

For a distributor with:

* 8 field reps
* 200 daily outlet visits
* Average order value: **PKR 2,500**

If each rep misses only **3 outlets/day**:

```text
8 reps × 3 outlets × PKR 2,500
= PKR 60,000 lost daily revenue
= PKR 1.8M monthly
= PKR 21.6M annually
```

FCIA directly addresses this operational leakage.

---

# Key Features

## Real-Time Check-In Monitoring

* Google Form based outlet check-ins
* Timestamp capture
* GPS/location support
* Automatic logging into Google Sheets

## Route Compliance Tracking

* Planned vs actual outlet coverage
* Coverage percentage calculation
* Missed outlet identification

## Fraud & Suspicious Activity Detection

Detects:

* Impossible travel timings
* Duplicate submissions
* After-hours check-ins
* Route manipulation patterns

## AI-Powered Intelligence Layer

The AI agent generates:

* Daily management briefings
* Rep performance analysis
* Pattern detection
* Behavioural insights
* Actionable recommendations

## Automated Reporting

### Management Reports

* Mid-day alerts
* End-of-day coverage reports
* Critical activity notifications

### Rep Reports

* Personal scorecards
* Coverage summaries
* Missed outlet lists
* Performance tiering

## Full Audit & Logging System

* Validation logging
* Workflow audit trails
* Error tracking
* Historical coverage analytics

---

# System Architecture

```text
┌───────────────────────┐
│   Google Forms        │
│ Rep Check-ins         │
└──────────┬────────────┘
           │
           ▼
┌───────────────────────┐
│   Google Sheets       │
│ Data Storage Layer    │
└──────────┬────────────┘
           │
           ▼
┌───────────────────────┐
│        n8n            │
│ Workflow Engine       │
└──────────┬────────────┘
           │
           ▼
┌───────────────────────┐
│  Intelligence Layer   │
│ GPT-4o mini / Claude  │
└──────────┬────────────┘
           │
           ▼
┌───────────────────────┐
│ Email Reporting Layer │
│ Alerts + EOD Reports  │
└───────────────────────┘
```

---

# Tech Stack

| Component          | Purpose                       |
| ------------------ | ----------------------------- |
| Google Forms       | Rep check-in submissions      |
| Google Sheets      | Operational data storage      |
| n8n                | Workflow orchestration        |
| Gmail SMTP         | Email delivery                |
| OpenAI GPT-4o mini | AI analysis                   |
| Anthropic Claude   | Alternative AI engine         |
| JavaScript         | Validation & processing logic |

---

# Core Workflows

---

## Workflow A — Real-Time Check-In Logger

### Purpose

Processes every incoming rep check-in instantly.

### Flow

```text
Google Sheets Trigger
        ↓
Validate & Enrich Data
        ↓
Valid Submission?
   ↙           ↘
YES             NO
 ↓               ↓
Update Sheets   Error Log
 ↓
Suspicious?
 ↙      ↘
YES      NO
 ↓
Alert Manager
```

### Main Functions

* Validation
* Deduplication
* Timestamp analysis
* Suspicious activity detection
* Route updates
* Error logging

---

## Workflow B — EOD Intelligence Engine

### Purpose

Runs daily at 5:30 PM to generate management intelligence reports.

### Flow

```text
Schedule Trigger
       ↓
Read Today's Check-ins
       ↓
Read Planned Routes
       ↓
Coverage Analysis
       ↓
AI Intelligence Layer
       ↓
Build HTML Report
       ↓
Send Emails
       ↓
Write Coverage Logs
```

### Main Functions

* Coverage analysis
* Rep ranking
* AI reasoning
* Trend detection
* HTML report generation
* Historical logging

---

# Google Sheets Data Structure

## 1. Daily Check-ins

Stores all incoming field rep submissions.

| Column            | Description                  |
| ----------------- | ---------------------------- |
| Timestamp         | Submission timestamp         |
| Rep_Name          | Rep name                     |
| Outlet_Name       | Outlet visited               |
| Processing_Status | LOGGED / INVALID / DUPLICATE |
| Suspicious_Flag   | YES / NO                     |

---

## 2. Planned Routes

Manager-defined planned outlet coverage.

| Column           | Description         |
| ---------------- | ------------------- |
| Plan_Date        | Route date          |
| Rep_Name         | Assigned rep        |
| Outlet_Name      | Assigned outlet     |
| Planned_Sequence | Planned visit order |
| Visit_Status     | VISITED / MISSED    |

---

## 3. Coverage Log

Stores daily rep-level summaries.

| Column            | Description         |
| ----------------- | ------------------- |
| Coverage_Rate_Pct | Coverage percentage |
| Missed_Outlets    | Missed outlet list  |
| Suspicious_Flags  | Fraud indicators    |
| Performance_Tier  | EXCELLENT / AT RISK |

---

## 4. System Config

Central configuration layer.

Supports:

* Email recipients
* Alert thresholds
* AI enable/disable
* Timing thresholds
* EOD report timing

---

## 5. Error Log

Captures:

* Validation failures
* API errors
* Workflow exceptions
* Retry failures

---

# AI Intelligence Layer

The AI agent receives structured operational data and generates management-level insights.

## AI Input

The model receives:

* Planned outlets
* Actual visited outlets
* Missed outlet lists
* Suspicious timing flags
* Check-in timelines
* Rep rankings

---

## AI Output

### Team Coverage Summary

* Overall performance
* Coverage trends
* Team-level health

### Top & Bottom Performer Analysis

* Best rep identification
* Weakest rep analysis
* Specific behavioural observations

### Behavioural Flags

Examples:

* Impossible travel timings
* Route inconsistencies
* Repeated outlet skipping

### Management Recommendations

Examples:

* Route redesign suggestions
* Rep coaching recommendations
* Verification actions
* Operational adjustments

---

# Suspicious Activity Detection Logic

The system automatically flags:

## Timing Fraud

Example:

```text
Outlet A → Outlet B within 3 minutes
when travel time should be 20+ minutes
```

## Duplicate Check-ins

Same rep checking into same outlet multiple times in one day.

## After-Hours Activity

Check-ins outside operational window:

```text
Before 7:00 AM
After 7:00 PM
```

## Route Sequence Violations

Outlets visited in highly irregular order.

---

# Performance Tiering

| Coverage Rate | Tier      |
| ------------- | --------- |
| 90%+          | EXCELLENT |
| 70–89%        | ON TRACK  |
| 50–69%        | AT RISK   |
| Below 50%     | CRITICAL  |

---

# Error Handling

## Google Sheets Failures

* Automatic retry
* Failure logging
* Manual intervention alerts

## AI Service Failures

If OpenAI/Claude fails:

* Workflow continues
* Falls back to rule-based analysis
* Email still delivered

## Gmail Failures

* Retry logic enabled
* Logs preserved even if email fails

---

# Scalability

## Current Capacity

Supports:

* 400,000+ Google Sheets rows
* Multi-region operations
* Multi-distributor deployments

## Performance

Optimised processing:

* Single-pass analysis
* In-memory computations
* Sub-2-second processing for 20+ reps

---

# Configuration Flexibility

All operational settings are editable directly from the **System Config** sheet.

No n8n modifications required.

### Adjustable Settings

* Email recipients
* Coverage thresholds
* Fraud timing thresholds
* AI enable/disable
* EOD report timing
* Individual rep emails

---

# Setup Guide

---

## Phase 1 — Google Sheets Setup

Create:

```text
1. Daily Check-ins
2. Planned Routes
3. Coverage Log
4. System Config
5. Error Log
```

Add all required headers and configuration values.

---

## Phase 2 — Google Form Setup

Create fields:

* Rep Name
* Outlet Name
* Notes

Link form responses to the Google Sheet.

---

## Phase 3 — Build Workflow A

### Workflow Name

```text
FCIA — Real-Time Logger
```

### Required Nodes

* Google Sheets Trigger
* Code Node
* IF Nodes
* Google Sheets Update
* Gmail Alert

---

## Phase 4 — Build Workflow B

### Workflow Name

```text
FCIA — EOD Intelligence Report
```

### Required Nodes

* Schedule Trigger
* Google Sheets Reads
* Coverage Analysis Engine
* AI Agent Node
* HTML Email Builder
* Gmail Sender

---

# Example AI Output

```text
TEAM COVERAGE SUMMARY:
Team achieved 74% coverage today across 8 reps.
3 reps fell into At Risk or Critical tier.

TOP PERFORMER:
Omar Sheikh — 95% coverage.

BOTTOM PERFORMER:
Kamran Baig — 45% coverage.

BEHAVIOURAL FLAGS:
Ahmed Khan triggered 3 suspicious timing flags.

MANAGEMENT RECOMMENDATIONS:
1. Verify suspicious check-ins
2. Reassign Model Town cluster
3. Conduct morning route review

URGENCY LEVEL: AMBER
```

---

# Demo Scenario

## Sample Test Setup

### Planned Routes

* 8 reps
* 20 outlets each

### Simulated Behaviour

* One high performer
* One low performer
* One suspicious rep
* One inactive rep

### Expected Output

* Suspicious activity alerts
* Coverage intelligence email
* Historical logs populated

---

# ROI Summary

| Impact Area         | Estimated Improvement |
| ------------------- | --------------------- |
| Coverage Compliance | +35–55%               |
| Fraud Reduction     | Significant           |
| Manager Time Saved  | 250+ hours/year       |
| Revenue Recovery    | PKR 5M+ annually      |

---

# Pricing Model

| Version             | Price Range         |
| ------------------- | ------------------- |
| Rule-Based Version  | PKR 80,000–120,000  |
| Full AI Version     | PKR 180,000–280,000 |
| Monthly Maintenance | PKR 15,000–25,000   |

---

# Future Enhancements

Planned upgrades:

* GPS distance verification
* Route optimisation AI
* Mobile app integration
* WhatsApp alerts
* Power BI dashboards
* Territory heatmaps
* Rep productivity scoring
* Predictive missed outlet forecasting

---

# License

This project is intended for commercial FMCG field sales operations and distributor intelligence systems.

---

# Author

**Field Coverage Intelligence Agent (FCIA)**
AI-powered operational intelligence for FMCG distribution networks.

---
