# AI-Powered Zendesk Support Assistant

An AI-assisted customer support and workflow automation project demonstrating how Zendesk, external AI, Make, Google Sheets and Zapier can work together to analyse support tickets, record structured insights and notify a human support team.

**Developer:** Cindy Swigelaar  
**Demonstration Business:** 3Tales Solutions  
**Project Status:** Completed — Working Demonstration  
**AI Provider:** GroqCloud — `openai/gpt-oss-20b`

---

## 1. Project Overview

The objective of this project was to build an AI-powered customer support assistant that can analyse incoming Zendesk tickets, identify urgency, summarise customer issues, prepare suggested responses and recommend next actions.

The solution uses Zendesk as the central customer support platform, Make as the primary workflow automation platform, GroqCloud for AI-powered ticket analysis, Google Sheets for structured reporting and Zapier for downstream email notifications.

The final working solution demonstrates the following workflow:

1. A new support ticket is detected in Zendesk.
2. Make retrieves the ticket information.
3. GroqCloud analyses the ticket using structured AI instructions.
4. The AI response is processed into structured JSON.
5. Make updates the Zendesk ticket with a private internal analysis note.
6. Make records the AI analysis in Google Sheets.
7. Zapier detects the new spreadsheet row.
8. Zapier sends an email notification containing the support report.

The AI-generated response is not automatically sent to the customer. Human review remains part of the process before any customer-facing response is issued.

### Final Technology Architecture

- **Zendesk** – Customer support and ticket management.
- **Make** – Primary workflow automation and orchestration.
- **GroqCloud** – External AI ticket analysis.
- **JSON** – Structured AI response processing.
- **Google Sheets** – External support report register.
- **Zapier** – Downstream email notification.
- **GitHub** – Project documentation and portfolio presentation.

### Development History

The project originally used Google Gemini as its external AI provider.

However, repeated HTTP 503 errors prevented the Gemini integration from reliably generating responses through Make.

Rather than abandoning the project or spending excessive time troubleshooting an unreliable connection, the AI provider was replaced with GroqCloud.

The existing workflow and prompt structure were retained and adapted to the new provider.

The final implementation was successfully tested, including the Google Sheets reporting step and the Zapier email notification.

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

**Why introduce external AI and automation if Zendesk can already perform many of these tasks?**

The intention was not to duplicate Zendesk functionality unnecessarily. It was to demonstrate how external AI and workflow automation can extend an existing customer support environment.

### When Zendesk Alone Is Sufficient

If a business's requirements are already met by Zendesk's built-in functionality, using Zendesk on its own may be the simpler and more cost-effective solution.

There is little benefit in introducing additional services simply to duplicate existing functionality.

### When External Automation Adds Value

External automation can be useful when a business needs to:

- Connect Zendesk with external CRM systems.
- Maintain separate customer or operations registers.
- Notify managers about urgent complaints.
- Connect support tickets with internal job management systems.
- Coordinate processes across multiple business applications.
- Apply additional company-specific business rules.
- Introduce approval steps before customer-facing actions.
- Send selected support information to other departments.

### Our Approach

Before introducing additional tools, we should first understand what the existing platform can already do.

The objective is to improve business processes, not add technology unnecessarily.

---

## 3. Tools and Technologies

| Technology | Purpose |
|---|---|
| Zendesk | Customer support and ticket management |
| Make | Primary workflow automation and orchestration |
| Google Gemini | Original AI provider; replaced after repeated HTTP 503 errors |
| GroqCloud | Final AI provider for ticket analysis |
| `openai/gpt-oss-20b` | AI model used through GroqCloud |
| JSON | Structured AI response processing |
| Google Sheets | External support reporting register |
| Zapier | Downstream email notification |
| GitHub | Project documentation and portfolio presentation |

The project follows a free-first approach wherever possible, subject to the limits and availability of the platforms used.

### AI Provider Decision: Gemini to GroqCloud

Google Gemini was initially selected for external AI ticket analysis.

During development, the Gemini integration repeatedly returned HTTP 503 service errors when Make attempted to generate an AI response.

The prompt was shortened and the scenario was tested again, but the service errors continued.

Instead of allowing this provider issue to prevent completion of the project, an alternative was selected.

GroqCloud was configured using the model:

`openai/gpt-oss-20b`

The existing AI instructions were adapted for the Groq chat completion module.

The replacement allowed the workflow to proceed through AI analysis, JSON processing, Zendesk updates and external reporting.

**Development lesson:** An automation workflow should not depend unnecessarily on one unreliable service. Selecting an alternative provider can preserve the wider solution and prevent an otherwise functional project from being abandoned.

---

## 4. Zendesk Environment Setup

A Zendesk trial account was created for the fictional business 3Tales Solutions.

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

This became one of the scenarios used to explore the AI workflow.

The intended AI analysis was to:

- Identify the account-access problem.
- Assess its urgency.
- Summarise the issue.
- Prepare a suitable response.
- Recommend the next action.

### Final Workflow Test

A further test ticket involving an account-access problem was successfully processed through the completed Make scenario.

The AI identified:

- **Category:** Account access.
- **Urgency:** Medium.
- **AI Summary:** The user was unable to log in because they had forgotten their password and needed guidance to reset it.
- **Recommended Action:** Send a password reset email and confirm receipt. If no response or email arrives, verify the email address or check whether the account is locked.
- **Review Status:** Pending human review.

The resulting report was successfully recorded in Google Sheets and the Zapier email notification was received.

---

## 6. Zendesk API Configuration

The Zendesk Admin Center was accessed through:

**Apps and integrations → APIs**

The API configuration included options for password access and API token access.

API token access was enabled and the settings were saved.

Zendesk also displayed information about changes to its API token system, including a notice that existing API tokens would stop working on 30 April 2027 and that integrations should migrate towards OAuth.

The Make Zendesk connection was successfully established through Make's connection process.

A manually created Zendesk API token was not required as part of the connection process completed for this project.

### Security Note

No API tokens, passwords or private credentials should be included in this public repository.

Credentials must remain securely stored in the relevant platform connections or private configuration.

---

## 7. Connecting Zendesk to Make

A new scenario was created in Make.

**Scenario name:**

`Project 5 – AI-Powered Zendesk Support Assistant`

The Zendesk application was selected and connected to the 3Tales Solutions account.

### First Module: Zendesk – Watch Tickets

Configuration:

- Watch for new tickets.
- Starting point: From now on.
- Processing limit: 2 tickets per run.

The purpose of this module is to detect newly created support tickets and pass their information to the following modules.

### Test Result

The Zendesk connection was successful.

A new test ticket was created in Zendesk, and Make successfully detected it through the Watch Tickets module.

This confirmed that the Zendesk-to-Make trigger connection was working.

---

## 8. Original Google Gemini Configuration — Historical Development

Google Gemini was initially selected as the external AI provider for ticket analysis.

The Gemini integration was configured through the Google Gemini AI application in Make.

A separate Gemini API key was configured for the Make integration rather than relying on the Gemini interface used separately in a browser.

The Gemini module was originally added after the Zendesk Watch Tickets module.

### Original System Instructions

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

### Original Message Prompt

The message prompt included the following Zendesk ticket information:

- Ticket ID.
- Subject.
- Description.

The prompt was subsequently shortened in an attempt to reduce processing time and improve reliability.

### Why Gemini Was Removed

During development, the Gemini integration repeatedly returned HTTP 503 errors when Make attempted to generate an AI response.

Multiple attempts were made, including shortening the prompt and running the scenario again.

Unfortunately, the same service errors continued.

The decision was made to replace Gemini rather than continue troubleshooting a provider that was preventing progress.

The original Gemini configuration and development screenshots are retained as historical evidence of the initial implementation.

**The original Gemini configuration is no longer the active AI provider in the completed workflow.**

### Historical Gemini Screenshots

These screenshots document the original Zendesk and Make configuration using Gemini.

They are retained as historical development evidence and are not screenshots of the final working implementation.

![Original Zendesk Setup](zendesk.png)

![Original Make Scenario - Gemini Setup](make_1.png)

![Original Make Configuration - Gemini](make_2.png)

![Original Make Configuration - Gemini](make_3.png)

### API Key Security

The original Google Gemini API key was a private credential.

API keys and other credentials must never be published in:

- This README.
- GitHub repository files.
- Public screenshots.
- Public documentation.
- Example configuration files.

---

## 9. Final GroqCloud AI Configuration

Following the Gemini reliability issues, GroqCloud was selected as the replacement AI provider.

The Make scenario uses the Groq chat completion module.

### AI Provider

**Provider:** GroqCloud  
**Model:** `openai/gpt-oss-20b`

The existing AI customer support instructions were retained and adapted for the Groq integration.

### Ticket Information Sent for Analysis

The prompt includes information mapped from the Zendesk Watch Tickets module:

- Ticket ID.
- Subject.
- Description.
- Requester.
- Priority.
- Status.

### AI Analysis Requirements

The AI assistant is instructed to:

1. Analyse the incoming support ticket.
2. Identify and categorise the customer's issue.
3. Assess urgency as Low, Medium, High or Critical.
4. Summarise the customer's problem.
5. Draft a professional and empathetic suggested response.
6. Recommend the next action for the support team.
7. Return valid structured JSON.
8. Avoid inventing facts or making unauthorised commitments.
9. Keep customer-facing communication subject to human review.

The maximum token allowance configured for the Groq chat completion module was 1,000 tokens.

### Structured JSON Output

The AI response is processed using Make's JSON Parse JSON module.

The final output contains five structured fields:

| JSON Field | Purpose |
|---|---|
| `ticket_category` | Identifies the type of support issue |
| `urgency` | Assigns a priority level |
| `ai_summary` | Summarises the customer's problem |
| `suggested_response` | Prepares a suggested customer response |
| `recommended_next_action` | Recommends the next step for the support team |

This structure allows individual AI-generated values to be mapped into other applications without manually extracting information from an unstructured response.

---

## 10. Zendesk Internal Ticket Updates and Human Review

After the AI response is processed, Make updates the relevant Zendesk ticket.

The Zendesk Update a Ticket module uses:

- Ticket ID from the original Zendesk ticket.
- Ticket category from the parsed JSON.
- Urgency from the parsed JSON.
- AI summary from the parsed JSON.
- Suggested response from the parsed JSON.
- Recommended next action from the parsed JSON.

### Internal Note Configuration

The AI-generated analysis is written to Zendesk as a **private internal note**.

The public comment option is set to **No**.

This is an important safeguard.

The AI can analyse a ticket and prepare a suggested response, but it does not automatically send that response to the customer.

A human support agent can review the analysis, assess the recommendation and decide what action should be taken.

The workflow therefore demonstrates AI-assisted support rather than unrestricted autonomous customer communication.

---

## 11. Google Sheets – External Support Reporting

Google Sheets was added as an additional Make module after the Zendesk Update a Ticket module.

The purpose of this step is to maintain an external record of the AI-generated support analysis.

### Spreadsheet

`Zendesk AI Support Reports`

### Worksheet

`Sheet1`

### Spreadsheet Structure

| Column | Field |
|---|---|
| A | Ticket ID |
| B | Category |
| C | Urgency |
| D | AI Summary |
| E | Recommended Action |
| F | Review Status |

### Field Mapping

The Make Google Sheets Add a Row module maps:

- Ticket ID from the Zendesk ticket information.
- Category from the parsed JSON.
- Urgency from the parsed JSON.
- AI Summary from the parsed JSON.
- Recommended Action from the parsed JSON.
- Review Status as a fixed value: `Pending human review`.

A new spreadsheet row is created for each successfully processed ticket reaching this step.

### Business Value

The external reporting register provides a structured view of support activity outside Zendesk.

It can help a business:

- Review AI-generated ticket classifications.
- Monitor urgency levels.
- Track recommended next actions.
- Maintain a separate support reporting register.
- Identify tickets awaiting human review.
- Share selected support information with other business applications.

The spreadsheet is not intended to replace Zendesk. It provides an additional reporting and integration layer.

### Google Sheets Screenshots

The following screenshots show the resulting support reports recorded in Google Sheets.

![Zendesk AI Support Report - Google Sheets 1](zendesk_report_google_sheets_1.png)

![Zendesk AI Support Report - Google Sheets 2](zendesk_report_google_sheets_2.png)

---

## 12. Why Use Both Make and Zapier?

This project deliberately demonstrates the use of two automation platforms for different purposes.

Make and Zapier are not being used to duplicate the same workflow.

They perform separate roles within the wider business process.

### Make – Primary Workflow Automation

Make is responsible for the main workflow and AI processing.

Its responsibilities include:

- Detecting new Zendesk tickets.
- Retrieving ticket information.
- Sending ticket data to GroqCloud.
- Processing the AI response.
- Parsing structured JSON.
- Updating Zendesk with a private internal analysis note.
- Recording the results in Google Sheets.

Make is the primary workflow engine because it coordinates the main sequence of operations and handles the more detailed data-processing requirements.

### Zapier – Downstream Integration and Notification

Zapier is used for a separate downstream business action.

Its responsibilities include:

- Monitoring the Google Sheets spreadsheet for new rows.
- Detecting newly recorded Zendesk AI support reports.
- Retrieving the spreadsheet row information.
- Sending an email notification through Email by Zapier.

The Zapier workflow is configured as:

**Trigger:** Google Sheets – New Spreadsheet Row  
**Action:** Email by Zapier – Send Outbound Email

The email notification contains selected support report information, including the AI summary and recommended action.

The review status is included as a fixed notification value where the trigger does not expose a mapped field.

### Why This Architecture Makes Business Sense

Businesses often use several platforms across different departments.

One department might use a particular automation platform, while another already has workflows established in a different ecosystem.

Requiring a business to replace its existing tools simply to introduce a new workflow can create unnecessary cost, disruption and implementation work.

Using Make and Zapier together demonstrates how different automation ecosystems can work alongside each other.

This approach offers several potential benefits:

**1. Interoperability**

Different automation platforms can exchange information through shared applications such as Google Sheets.

**2. Reuse of Existing Investments**

Businesses can extend existing workflows and applications rather than rebuilding everything on one platform.

**3. Separation of Responsibilities**

Make handles the primary AI workflow, while Zapier performs a separate notification task.

**4. Flexibility**

A business can use the platform that best suits each part of its operational process.

**5. Practical Integration**

The example demonstrates how an AI-generated support report can move from a customer support platform into an external reporting register and then trigger a separate business notification.

### Why Not Do Everything in Make?

The email notification could also have been implemented directly in Make.

However, the objective of this project was also to demonstrate interoperability between automation platforms.

Using Zapier for a separate downstream action provides a practical example of connecting different automation ecosystems rather than introducing a second platform without purpose.

The architecture is therefore intentional, not a requirement that every business must use both platforms.

---

## 13. Final Workflow Architecture

The completed workflow is:

```text
NEW ZENDESK SUPPORT TICKET
          |
          v
ZENDESK – WATCH TICKETS
          |
          v
GROQCLOUD – AI CHAT COMPLETION
Model: openai/gpt-oss-20b
          |
          v
JSON – PARSE JSON
          |
          v
ZENDESK – UPDATE A TICKET
Private Internal Analysis Note
          |
          v
GOOGLE SHEETS – ADD A ROW
Zendesk AI Support Reports
          |
          v
ZAPIER – GOOGLE SHEETS TRIGGER
New Spreadsheet Row
          |
          v
EMAIL BY ZAPIER
Send Internal Email Notification
          |
          v
HUMAN REVIEW AND APPROVAL
          |
          v
CUSTOMER-FACING RESPONSE
Only After Human Review
```

### Final Make Scenario Modules

1. Zendesk – Watch Tickets.
2. GroqCloud – Create a Chat Completion.
3. JSON – Parse JSON.
4. Zendesk – Update a Ticket.
5. Google Sheets – Add a Row.

### Zapier Workflow

1. Google Sheets – New Spreadsheet Row.
2. Email by Zapier – Send Outbound Email.

### Final Make Scenario Screenshot

![Final Make Scenario - GroqCloud and Zapier](make_final_scenario_groq_zapier.png)

### Zapier Workflow Screenshot

![Zapier Workflow](zapier_workflow.png)

### Published Zap Screenshot

![Zapier Success - Live Zap](zapier_success_live_zap.png)

---

## 14. Testing and Results

The completed Make scenario was saved and manually executed using Run Once.

The workflow modules completed successfully, with successful execution indicators displayed in Make.

### Verified Results

| Component | Result |
|---|---|
| Zendesk – Watch Tickets | Successfully detected ticket |
| GroqCloud AI analysis | Successfully generated analysis |
| JSON parsing | Successfully processed structured output |
| Zendesk ticket update | Successfully updated ticket |
| Private internal note | Configured for internal-only analysis |
| Google Sheets | Successfully created a new report row |
| Zapier trigger | Successfully detected spreadsheet row |
| Zapier email action | Successfully sent email notification |

### Google Sheets Test Result

A new report was successfully created in the `Zendesk AI Support Reports` spreadsheet.

The report contained:

- **Ticket ID:** 4
- **Category:** Account access
- **Urgency:** Medium
- **AI Summary:** User was unable to log in because they forgot their password and needed guidance to reset it.
- **Recommended Action:** Send a password reset email and confirm receipt. If no response or email arrives, verify the email address or check whether the account is locked.
- **Review Status:** Pending human review.

### Zapier Email Test Result

The new spreadsheet row triggered the published Zapier workflow.

An email notification was successfully received.

This confirmed the downstream connection between Google Sheets and Zapier.

### Overall Result

The end-to-end demonstration was successfully completed.

The project moved from an unsuccessful Gemini integration to a working AI-assisted ticket analysis and reporting workflow using GroqCloud, Make, Google Sheets and Zapier.

---

## 15. Project Screenshots

The repository includes screenshots documenting both the original development attempt and the final working implementation.

### A. Original Gemini Implementation – Historical Evidence

- `zendesk.png`
- `make_1.png`
- `make_2.png`
- `make_3.png`

These screenshots document the original Zendesk and Make configuration using Gemini.

They are retained to show the initial development approach and the provider reliability issues that led to the decision to replace Gemini.

### B. Final GroqCloud, Make and Zapier Implementation

The following screenshots document the completed workflow:

| Screenshot | Description |
|---|---|
| `make_final_scenario_groq_zapier.png` | Final Make scenario using GroqCloud and Google Sheets |
| `zapier_workflow.png` | Google Sheets trigger and Email by Zapier action |
| `zapier_success_live_zap.png` | Published Zapier workflow |
| `zendesk_report_google_sheets_1.png` | First example of the Google Sheets support report |
| `zendesk_report_google_sheets_2.png` | Second example of the Google Sheets support report |
| `zendesk_email_via_zapier.png` | Email notification received through Zapier |

### Email Notification Screenshot

![Zendesk Email Notification via Zapier](zendesk_email_via_zapier.png)

---

## 16. Security and Responsible AI Considerations

This project uses external AI and automation services to process customer support information.

Several safeguards were incorporated into the design.

### Credential Security

API keys, access tokens, passwords and other private credentials must never be committed to the public repository.

Credentials must remain securely stored in the relevant application connections or private configuration.

### Human Approval

AI-generated responses are not automatically published as customer-facing replies.

The Zendesk update is configured to use a private internal note.

A human support agent remains responsible for reviewing the analysis and deciding what response or action is appropriate.

### AI Accuracy

AI-generated classifications, urgency assessments and recommendations should be treated as decision-support information.

They should not automatically be considered verified facts.

Human review remains important, particularly where customer complaints, account access or business-critical issues are involved.

### Data Privacy

Real customer information should not be exposed through public screenshots, documentation or test repositories.

Fictional demonstration data should be used for portfolio demonstrations.

---

## 17. Skills Demonstrated

This project demonstrates practical experience with:

- Customer support workflow design.
- Zendesk configuration and ticket management.
- External AI integration.
- GroqCloud configuration.
- AI prompt design.
- Structured JSON output.
- JSON parsing and field mapping.
- No-code workflow automation.
- Make scenario design.
- Google Sheets integration.
- Zapier trigger and action configuration.
- Cross-platform automation interoperability.
- Internal reporting and notifications.
- Human-in-the-loop workflow design.
- Testing and troubleshooting integrations.
- Replacing unreliable technology dependencies.
- Documenting business processes and technical decisions.

The project demonstrates how AI and automation can support an existing business process without removing human responsibility from customer-facing decisions.

---

## 18. Final Project Outcome

The original project began as an exploration of Zendesk, Make and Google Gemini.

Repeated Gemini HTTP 503 errors prevented the original AI integration from working reliably.

Rather than abandoning the project, the AI provider was replaced with GroqCloud.

The final implementation successfully demonstrates:

- Zendesk ticket detection.
- External AI ticket analysis through GroqCloud.
- Structured JSON response processing.
- Private internal Zendesk ticket updates.
- Google Sheets support reporting.
- Zapier-triggered email notifications.
- Human review before customer-facing responses.

The project also demonstrates the practical value of connecting different automation platforms rather than assuming that every business process must operate within one ecosystem.

**Final outcome: A working AI-powered customer support and workflow automation demonstration using Zendesk, GroqCloud, Make, Google Sheets and Zapier.**

---

**Developer:** Cindy Swigelaar  
**Demonstration Business:** 3Tales Solutions  
**Project:** AI-Powered Zendesk Support Assistant  
**Status:** Completed — Working Demonstration

