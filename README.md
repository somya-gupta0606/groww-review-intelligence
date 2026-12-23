# Groww Review Intelligence & Weekly Product Pulse

## 🚀 Live Prototype

**[Open Groww Review Intelligence — Product Pulse Studio](https://groww-review-intelligence-product-pulse-studio.ai.studio/)**

Explore the interactive prototype featuring:
- Review Intelligence Dashboard
- Weekly Product Pulse
- Customer Fee Explainer
- Human-in-the-loop Approval Workflow

> Note: The published AI Studio prototype demonstrates the workflow through a simulation. The separately implemented Make + Claude MCP workflows and their execution evidence are documented below.

## 1. Project Overview

This project explores how customer reviews of Groww can be converted into structured product insights and customer-facing communication.

The workflow takes public Google Play reviews as its input and supports:
- Identifying recurring customer feedback themes.
- Highlighting important product issues and fee-related confusion.
- Preparing a weekly Product Pulse for internal stakeholders.
- Creating a reusable customer support clarification about trading charges.
- Using MCP-connected tools to append approved updates to Google Docs and create Gmail drafts.

## 2. Problem Statement

Customer reviews contain valuable feedback, but manually reading and organising large volumes of unstructured feedback is time-consuming.

The goal is to make this feedback more actionable by turning it into concise product insights and consistent communication, while keeping human approval in control of external actions.

## 3. Data and Analysis

**Source:** Public Google Play reviews for the Groww application.

**Collection details:**
- App ID: `com.nextbillion.groww`
- Country: India
- Language: English
- Review period: 28 September – 20 December 2026
- Total reviews collected: 10,269

The dataset contains review IDs, dates, ratings, review text, country, language and source URLs.

### Identified themes

| Theme | Keyword-matched candidate reviews |
|---|---:|
| App reliability and order execution | 282 |
| Portfolio, dashboard and usability | 276 |
| Brokerage, fees and charges | 203 |
| Customer support and issue resolution | 191 |
| Payments, withdrawals and fund access | 83 |

**Methodology note:** Theme counts are overlapping keyword-matched candidate reviews. They are directional signals, not verified unique complaints or statistically representative estimates.

## 4. Tools and Technology

| Tool | Purpose |
|---|---|
| Google Play | Public customer review source |
| Google Colab | Review collection and analysis |
| Google Sheets | Dataset inspection and organisation |
| Make.com | Workflow automation |
| Claude | AI interaction with MCP tools |
| MCP Toolbox | Connecting Claude to Make scenarios |
| Google Docs | Weekly Product Pulse storage |
| Gmail | Customer communication draft creation |

## 5. Workflow Architecture

1. Collect public Groww reviews.
2. Clean and organise the review dataset.
3. Identify recurring feedback themes and fee-related issues.
4. Prepare the Weekly Product Pulse and customer support clarification.
5. Invoke the relevant MCP action through Claude.
6. Check the approval input in Make.
7. If approval is false, return `SKIPPED — Approval not confirmed`.
8. If approval is true, append the approved update to Google Docs or create a Gmail draft.

### MCP actions

**Action 1: Weekly Product Pulse and Google Docs**

- Receives the pulse, themes, fee issue, explanation bullets and source links.
- Requires `approval_confirmed`.
- Appends the approved record to Google Docs.

**Action 2: Create Weekly Pulse Email Draft**

- Receives the weekly pulse and customer support snippet.
- Requires `approval_confirmed`.
- Creates a Gmail draft using the configured recipient and subject.
- Does not send the email.

### How to Run the Project

**A. Explore the prototype**
1. Open the [Live Prototype](https://groww-review-intelligence-product-pulse-studio.ai.studio/).
2. Navigate through Review Intelligence, Weekly Product Pulse and Fee Explainer.
3. Test the simulated approval and rejection flows.

**B. Run the actual MCP workflows**
1. Connect Claude to the `Groww Product Pulse MCP` connector using the configured OAuth connection.
2. Invoke `t18440_groww_weekly_product_pulse_mcp_actions` to append an approved Product Pulse to Google Docs.
3. Invoke `t18441_groww_create_weekly_pulse_email_draft` to create a Gmail draft.
4. Review the content and set `approval_confirmed` to true only when ready to approve.
5. If approval is false, the Make filter prevents the corresponding action from proceeding.

**Note:** The actual MCP workflows require the configured Claude connector and Make scenarios. The public prototype can be explored independently.

## 6. Fee Transparency Opportunity

Review feedback indicates recurring confusion about the total charges applicable to a trade, particularly brokerage and associated transaction charges, before an order is placed. Users also want clearer visibility into taxes and total deductions.

The project translates this feedback into a neutral customer-facing fee explanation using Groww's official pricing and help documentation.

This is an opportunity identified from user feedback, not an independently verified claim that Groww fails to disclose charges.

## 7. Key Deliverables

- Groww public reviews dataset (CSV).
- Weekly Product Pulse (Google Doc).
- Fee Explainer (Google Doc).
- Customer support clarification (Gmail draft).
- Make.com MCP automation scenarios.
- Claude MCP integration.
- Approval-gated workflow.

## 8. Safety and Human Approval

Both MCP actions use an explicit approval input.

Testing confirmed:
- Approval false: action skipped.
- Approval true: Google Docs append succeeded.
- Approval true: Gmail draft creation succeeded.

Gmail drafts are not automatically sent. Human review is required before sending.

The approval input is a workflow gate, not a standalone security or identity-verification mechanism.

## 9. Limitations

- Google Play reviews represent a public review sample, not all Groww customers.
- Keyword-based theme counts may overlap and require human interpretation.
- User-reported issues are not independently verified product defects.
- Fee information may change; official pricing pages should be checked before reuse.
- The workflow prepares insights and communication; it does not independently make product decisions.

## 10. Official Sources

1. [Groww on Google Play](https://play.google.com/store/apps/details?id=com.nextbillion.groww)
2. [Groww Pricing](https://groww.in/pricing)
3. [Groww Brokerage Help](https://groww.in/help/stocks%2C-f%26o-%26ipo/searchable/how-much-is-the-brokerage)
4. [Where can I see the fees I've been charged?](https://groww.in/help/payments/payments-charges/where-can-i-see-the-fees-i-ve-been-charged--43)
5. [Groww Brokerage Calculator](https://groww.in/calculators/brokerage-calculator)
6. [Groww Contract Note Help](https://groww.in/help/my-account/ma-others/where-can-i-get-the-contract-note)

## 11. Project Deliverables

| Deliverable | File |
|---|---|
| Review dataset | [groww_reviews_final.csv](groww_reviews_final.csv) |
| Weekly Product Pulse | [View PDF](<weekly-product-pulse.pdf (2).pdf>) |
| Fee Explainer | [Groww — Fee Explainer.pdf](<Groww — Fee Explainer.pdf>) |
| Workflow and execution evidence | [Evidence folder](evidence/) |

### Project Evidence

The evidence folder contains screenshots of:
- Gmail draft creation.
- Claude MCP tool invocations and successful execution results.
- Make.com automation scenarios.
- Approval rejection test (`approval_confirmed = false`).
---

**Project:** NextLeap Product Management Fellowship — Milestone 5  
**Product:** Groww  
**Focus:** Review Intelligence, Product Communication and MCP Automation
