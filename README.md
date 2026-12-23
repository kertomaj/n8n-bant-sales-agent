# BANT sales agent

[n8n portfolio](https://github.com/kertomaj) · Technical case study · 5 nodes

A sales team needs enough context to qualify an enquiry without asking the same questions twice. A chat agent gathers budget, authority, need and timeline across messages.

## Workflow overview

```mermaid
flowchart TD
  N0["Chat trigger"]
  N0 --> N1["AI agent"]
  N1 --> N2["Assess BANT details"]
  N2 --> N3["Zoho CRM lead tool"]
  style N2 fill:#373080,color:#fff,stroke:#a5b4fc
```

PostgreSQL stores conversation memory. The agent can use the Zoho tool to create a lead with contact details and qualification notes.

## Test environment

Connect OpenRouter and a dedicated PostgreSQL database. Use a Zoho sandbox and map the lead score and notes fields. Start with private test chat sessions.

## Example test

> We have €3,000 for a CRM migration in March.

Budget, need and timing are present. The agent should ask who approves the purchase. Start a second session and verify it cannot recall the first conversation.

## Before deployment

Validate required fields and check for an existing contact before allowing CRM writes. Keep each session’s memory isolated.

---

This repository documents the design. The example describes expected behavior and uses synthetic data.
