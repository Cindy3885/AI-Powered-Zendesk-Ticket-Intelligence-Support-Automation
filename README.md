# AI-Powered Zendesk Support Assistant

An AI-assisted customer support and workflow automation project exploring how Zendesk, Make and AI can work together to improve customer service processes.

**Developer:** Cindy Swigelaar  
**Demonstration Business:** 3Tales Solutions  
**Project Status:** In Progress — Temporarily Paused

---

## 1. Project Overview

The original objective was to build an AI-powered customer support assistant that could analyse incoming Zendesk tickets, identify urgency, summarise customer issues, prepare suggested responses and recommend next actions.

The proposed solution uses Zendesk as the central customer support platform and Make to coordinate an external AI workflow.

The project currently contains a partially configured Make scenario connecting:

- Zendesk – Customer support and ticket management.
- Make – Workflow automation.
- Google Gemini – External AI ticket analysis.
- JSON – Structured AI response processing.
- Zendesk – Internal ticket updates.

### Why Is the Project Paused?

Throughout development today, Google Gemini repeatedly returned HTTP 503 errors whenever Make attempted to generate an AI response.

We tried running the scenario again and shortened the prompt to reduce processing requirements. Unfortunately, Gemini continued returning the same service error.

We decided to stop troubleshooting rather than spend the entire day repeating unsuccessful attempts.

The existing work has been preserved.

**This project is temporarily paused because we could not establish a reliable connection to Google Gemini. It has not been abandoned and will be revisited later.**

![](zendesk.png)
![](make_1.png)
![](make_2.png)
![](make_3.png)
---

## 2. Why Not Just Use Zendesk on Its Own?

Zendesk already provides built-in AI capabilities, depending on the subscription and features enabled.

These can include:

- AI-generated ticket summaries.
- Intelligent ticket classification.
- Sentiment analysis.
- Intent and language detection.
- Suggested customer responses.
- AI-assisted agent workflows.
- Automated ticket routing.

This raises an important question:

**Why introduce external AI if Zendesk can already perform many of these tasks?**

The original intention was to demonstrate how external AI and Make automation could extend an existing customer support platform.

However, external integrations should only be introduced when they provide genuine additional business value.

### When Zendesk Alone Is Sufficient

If a business's requirements are already met by Zendesk's built-in functionality, using Zendesk on its own may be the simpler and more cost-effective solution.

There is little benefit in introducing another AI service simply to duplicate existing functionality.

### When External Automation Could Add Value

External automation may be useful when a business needs to:

- Connect Zendesk with CRM systems.
- Update external customer or operations registers.
- Notify managers about urgent complaints.
- Connect support tickets with internal job management systems.
- Coordinate workflows across multiple business applications.
- Apply additional company-specific business rules and approval processes.

### Our Approach

Before introducing additional tools, we should first understand what the existing platform can already do.

**The objective is to improve business processes, not add technology unnecessarily.**

---

## 3. Tools and Technologies

| Technology | Purpose |
|---|---|
| Zendesk | Customer support and ticket management |
| Make | Workflow automation and integration |
| Google Gemini | Initially selected for external AI ticket analysis |
| JSON | Structured AI response processing |
| GitHub | Project documentation and portfolio presentation |

The project follows a free-first approach wherever possible.

### AI Provider Decision

Google Gemini was selected for the initial implementation.

However, repeated HTTP 503 errors prevented successful testing.

We will revisit the existing Gemini connection when we return to the project.

For future projects, we should avoid depending on Google Gemini wherever a suitable and reliable alternative exists.

---

## 4. Zendesk Environment Setup

A Zendesk trial account was created for the fictional business **3Tales Solutions**.

The account was configured as a customer support environment for handling enquiries relating to vehicle repairs, maintenance, service requests and customer complaints.

The following business description was used during setup:

> 3Tales Solutions provides customer support and assistance for vehicle repair and maintenance enquiries. We help customers report problems, request assistance, follow up on repairs and receive updates on their service requests.

The support environment was designed to cover common customer enquiries such as:

- Vehicle repair and maintenance enquiries.
- Unresolved mechanical problems.
- Repair delays and service updates.
- Booking requests.
- Warranty questions.
- Customer complaints.
- Follow-ups on outstanding repairs.

Zendesk Support was accessed and test tickets were created to explore the ticket-management process.

---

## 5. Test Support Tickets

Several test tickets were created to simulate customer support enquiries.

### Test Ticket 1: Unable to Log In

The customer had reset their password but was still unable to log in.

The customer reported receiving an error message and having already attempted to log in several times.

Zendesk displayed information such as:

- Ticket topic: Unable to log in.
- Sentiment: Negative.
- Confidence indicators for its automated classification.

### Test Ticket 2: OTP Verification Problem

A second test scenario involved a customer who could not receive OTP verification codes.

The customer could not verify their account or regain access because the OTP messages were not arriving.

This became the main test scenario for the planned AI workflow.

The intended AI analysis was to identify the account-access problem, assess its urgency, summarise the issue, prepare a suitable response and recommend the next action.

---

## 6. Zendesk API Configuration

The Zendesk Admin Center was accessed through:

**Apps and integrations → APIs**

The API configuration included options for password access and API token access.

API token access was enabled and the settings were saved.

Zendesk also displayed information about changes to its API token system, including a notice that existing API tokens would stop working on 30 April 2027 and that integrations should migrate towards OAuth.

The Make Zendesk connection was successfully established through Make's connection process.

A manually created Zendesk API token was not required as part of the connection process we completed.

### Security Note

No API tokens, passwords or private credentials should be included in this public repository.

---

## 7. Connecting Zendesk to Make

A new scenario was created in Make.

**Scenario name:**

`Project 5 – AI-Powered Zendesk Support Assistant`

The Zendesk application was selected and connected to the 3Tales Solutions account.

The first module added was:

**Zendesk – Watch Tickets**

### Configuration

- Watch for new tickets.
- Starting point: From now on.
- Processing limit: 2 tickets per run.

The purpose of this module is to detect newly created support tickets and pass their information to the following modules.

### Test Result

The Zendesk connection was successful.

A new test ticket was created in Zendesk, and Make successfully detected it through the Watch Tickets module.

This confirmed that the Zendesk-to-Make trigger connection was working.

---

## 8. Google Gemini Configuration

Google Gemini was initially selected as the external AI provider for ticket analysis.

The Gemini integration was configured through the Google Gemini AI application in Make.

A separate Gemini API key was used for the Make integration. This was configured for Make rather than relying on the Gemini interface used separately in a browser.

The Gemini module was added after the Zendesk Watch Tickets module.

### System Instructions

The assistant was configured as an AI Customer Support Ticket Assistant for 3Tales Solutions.

Its instructions included:

- Analyse incoming Zendesk support tickets.
- Identify and categorise the customer's issue.
- Assess urgency as Low, Medium, High or Critical.
- Summarise the customer's problem.
- Draft a professional and empathetic response.
- Recommend the next action for the support team.
- Return valid structured JSON.
- Never invent facts.
- Never promise refunds or make unauthorised commitments.
- Require human approval before any customer response is sent.

### Message Prompt

The message prompt was configured to include the following Zendesk ticket information:

- Ticket ID.
- Subject.
- Description.

The prompt was subsequently shortened in an attempt to reduce processing time and improve reliability.

### API Key Security

The Google Gemini API key is a private credential.

It must never be published in:

- This README.
- GitHub repository files.
- Public screenshots.
- Public documentation.
- Example configuration files.

The key must remain securely stored in the relevant Make connection or private configuration.

---

## 9. Make Scenario Architecture

The existing Make scenario contains four modules.

```text
New Zendesk Support Ticket
          |
          v
Zendesk – Watch Tickets
          |
          v
Google Gemini – Generate a Response
          |
          v
JSON – Parse JSON
          |
          v
Zendesk – Update a Ticket
          |
          v
Private Internal Analysis Note
          |
          v
Human Review and Approval
