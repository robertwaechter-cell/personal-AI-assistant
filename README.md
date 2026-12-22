# AI Assistant for Public Health Insurance Advisors

An n8n workflow that prioritises incoming customer emails and drafts replies for advisors at German public health insurers (GKV). **No reply reaches a customer without the advisor's approval.**

Prototype, built as my exam project for the certificate *KI-Integrationsmanager (IHK)* at the Chamber of Industry and Commerce (IHK) Magdeburg.

![Workflow in n8n](https://github.com/user-attachments/assets/850dac5a-fe41-4295-9b0b-89830660a5d8)

## The problem

Advisors sort and prioritise their incoming cases by hand, every day. Urgent cases, such as objections with a legal deadline, sit in the same inbox as general questions.

## The solution

The assistant reads each unread email, rates it by importance and urgency (Eisenhower matrix), and prepares the next step. Simple cases get a draft reply. Cases that need an expert check go straight to the advisor, with the reason.

## How it works

```mermaid
flowchart TD
    A[Check inbox every 2 minutes] --> B[AI analysis: topic, deadline, priority, missing information]
    B --> C[Set Gmail priority label]
    C --> D{Expert check required?}
    D -- Yes --> E[Notify advisor with reason]
    D -- No --> F[AI drafts a reply]
    F --> G{Advisor decides}
    G -- Approve --> H[Send reply]
    G -- Approve with correction --> H
    G -- Reject --> I[Nothing is sent]
```

| Priority | Gmail label | Example |
|---|---|---|
| 1: important and urgent | `PRIORITY_HIGH` | Objection with a deadline |
| 2: important, not urgent | `PRIORITY_MIDDLE` | Question about family insurance |
| 3: urgent, less important | `PRIORITY_LOW` | Certificate needed at short notice |
| 4: neither | `PRIORITY_VERY_LOW` | General information request |

## Design decisions

- **Human in the loop:** the advisor approves, corrects or rejects every draft.
- **Structured output:** the analysis must follow a fixed JSON schema, so the next steps can rely on it.
- **Two separate AI steps:** one analyses the case, the other writes the reply. The second may only use the results of the first.
- **No invented facts:** the prompts tell the model not to make up legal grounds or missing information, but to ask the customer instead.

## Tech stack

- **n8n** for workflow automation
- **Groq** running `openai/gpt-oss-120b`
- **Gmail** for inbox, labels and approval form

## Setup

1. Import `gkv-assistant-workflow.json` into n8n and save it.
2. Add your own Gmail and Groq credentials to the nodes.
3. Create the four Gmail labels listed above.
4. Replace `advisor@example.com` in the two advisor nodes with your own address.
5. Test it with sample emails before you activate the workflow.

The prompts and node names are in German, because the assistant writes to German customers.

## Limitations

- This version has no knowledge base. It works only with the rules in the prompts.
- Emails are processed by Gmail and Groq. **Do not use it with real customer data.** Production use would need a data protection review (GDPR, health data) and an assessment under the EU AI Act.

## Author

Robert Wächter, Enterprise Account Executive · [LinkedIn](https://www.linkedin.com/in/robert-waechter)
