# Project-Ops
Reducing the "noise" of manual status reporting so the team can focus on execution!

# Linear ➜ Slack: Automated Weekly Project Pulse

![n8n](https://img.shields.io/badge/n8n-workflow-orange?style=flat-square) ![Linear](https://img.shields.io/badge/Linear-Integration-5E6AD2?style=flat-square) ![Slack](https://img.shields.io/badge/Slack-Automation-4A154B?style=flat-square)

## 📖 Overview
As a Product Manager, keeping stakeholders aligned on sprint progress often requires manual data gathering and status meetings. This project is an **Automated Product Tasks Operation Workflow** designed to increase visibility and reduce administrative overhead.

This n8n workflow automatically fetches active engineering tasks from **Linear** and broadcasts a strategic summary to **Slack** every Monday morning.

## 🚀 The Problem
* **Visibility Silos:** Stakeholders often have to log into Linear to check status or they interrupt developers for updates.
* **Manual Overhead:** PMs spend valuable time manually curating "Monday Morning" status emails/contents.
* **Lack of Forecast:** Teams often focus on "what are we doing" but lose sight of "when will it be done."

## 🛠 The Solution
This workflow runs on a Cron schedule (Monday, 9:00 AM) and performs the following logic:

1.  **Ingest:** Queries the Linear API for all active issues (filtering out 'Done', 'Canceled' or 'Rejected').
2.  **Process:** Aggregates data points including:
    * Task Title & Project Association
    * Assignee & Estimation Points
    * Priority Level (Urgent/High/Medium/Low)
    * **Completion Forecast:** Specifically highlights Target Dates vs. Creation Dates.
3.  **Report:** Formats the data into a clean, readable Markdown summary and posts it to the `#project-updates` Slack channel.

## 📋 Data Points Tracked
The automation ensures every update contains the critical "Iron Triangle" of project management (Scope, Time, Resources):

| Data Point | Description |
| :--- | :--- |
| **Project Title** | Context for where the task belongs |
| **Assignee** | Accountability (User Email) |
| **Priority** | Risk assessment (Urgent to Low) |
| **Estimation** | Complexity sizing |
| **Target Date** | Delivery forecasting |

## ⚙️ Technical Stack
* **n8n:** Workflow automation platform (self-hosted or cloud).
* **Javascript:** Used within n8n `Code Nodes` for custom data transformation and Markdown formatting.
* **Linear API:** GraphQL-based fetching of issue objects.
* **Slack Webhooks:** For message delivery.

## 📦 How to Use
1.  Import `workflow.json` into your n8n instance.
2.  Configure your **Linear Credentials** (API Key).
3.  Configure your **Slack Credentials** (Bot User OAuth Token).
4.  Adjust the *Filter* in the Linear node to match your team's specific workflow states (e.g., "In Review", "QA", "In Progress").
5.  Activate the workflow.

---
*Created by [Berk Baykan] - Cyber Security Engineer & Product Manager*
