# AI-Assisted IT Helpdesk Management System

A beginner-friendly ServiceNow internship project demonstrating incident management concepts, workflow automation design, and reporting.

**Author:** Sheshikanth Maddela  
**Roll No.:** 23102A010713  
**Internship context:** ServiceNow Virtual Internship – SmartBridge

## Project overview

This repository contains:
1. A small browser-based helpdesk prototype for demonstrating ticket creation, filtering, state changes, and summary counts.
2. A ServiceNow implementation guide describing how to reproduce the core workflow using the Incident table, Flow Designer, and Reports.
3. Evidence screenshot(s) supplied during the setup process.

> **Important accuracy note:** The browser prototype is a standalone demonstration and does not connect to a live ServiceNow instance. The included screenshot shows the Developer Portal's instance-version selection dialog; it is not evidence of a provisioned instance or completed ServiceNow configuration. Add your own screenshots after you create incidents, configure a flow, and build reports in your instance.

## Features in the browser prototype

- Create support tickets with category and priority.
- Search incidents and filter by state.
- Advance a ticket through New → In Progress → On Hold → Resolved.
- View total, open, high/critical, and resolved ticket counts.
- Responsive layout for desktop and mobile.
- Data persists in the current browser using local storage.

## Run locally

No build tools are required.

1. Download or clone this repository.
2. Open `src/index.html` in a modern browser.
3. Create a ticket, search, filter, and change its state.

## Suggested ServiceNow implementation

Use a Personal Developer Instance or another authorised practice instance.

1. Open **Incidents** and create sample records.
2. Use the standard Incident fields: Caller, Short description, Category, Impact, Urgency, Priority, and State (field availability depends on role and instance configuration).
3. In **Flow Designer / Workflow Studio**, create a flow triggered when an Incident record is created.
4. Add a safe, visible action such as adding a work note or sending a notification if email is configured.
5. Test the flow with a matching sample incident before activating it.
6. Create reports grouped by State and Priority.
7. If ATF is available to your role, add a basic repeatable test; otherwise document manual test cases.

The exact menus, roles, and available actions can vary by ServiceNow release and instance configuration.

## Suggested repository structure

```text
servicenow-it-helpdesk/
├── README.md
├── screenshots/
│   └── 01-developer-portal-instance-version-selection.webp
├── src/
│   ├── index.html
│   ├── styles.css
│   └── app.js
├── data/
│   └── sample-incidents.csv
└── docs/
    ├── service-now-build-plan.md
    └── test-cases.md
```

## Screenshots to add as you build

Replace or supplement the setup screenshot with genuine screenshots from your own instance:
- `02-instance-dashboard.png`
- `03-incident-list.png`
- `04-incident-record.png`
- `05-flow-designer.png`
- `06-flow-execution.png`
- `07-incident-report.png`

Do not present mockups or sample data as screenshots of a live ServiceNow instance.

## Technology mapping

| Internship topic | Project connection |
|---|---|
| ServiceNow fundamentals | Incident records and lists |
| Administration fundamentals | Tables, fields, forms, and records |
| Flow automation | Record-created trigger and action |
| ATF | Repeatable validation (if enabled) |
| Reports | Incidents grouped by state or priority |
| Agentic AI | Future extension for troubleshooting suggestions |

## Limitations and future enhancements

- Current web demo uses browser local storage, not a ServiceNow database.
- No live AI model is integrated.
- No authentication or role-based access is implemented.
- A future version could add AI-generated troubleshooting suggestions, assignment rules, notifications, and ATF tests.

## Academic integrity

Describe only the features you personally configured and tested in ServiceNow as completed. Label the browser page as a prototype/demo and AI assistance as a future enhancement unless genuinely implemented.
