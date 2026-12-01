# Photon Customer Support Automation

Photon is a Zapier chatbot that answers routine product questions, emails order updates, and routes requests that need a person to a support team. This portfolio demo uses fictional order data.

## How it works

```mermaid
flowchart TD
    A["Customer chats with Photon"] --> B{"What does the customer need?"}
    B -->|Product question| C["Answer from the product catalog"]
    B -->|Order status| D["Click Track My Order"]
    D --> E{"Order found and cooldown passed?"}
    E -->|Yes| F["Email the address on file"]
    F --> G["Record when the update was sent"]
    E -->|No| H["Stop before sending email"]
    B -->|Complaint| I["Escalate to the team in Slack"]
    B -->|Help from a person| J["Open Contact Support form"]
    J --> K["Save the response and alert Slack"]
```

Photon's tracking reply includes a **Contact Support** link for customers who need help after requesting an update.

## Automations

| Workflow | What it does |
| --- | --- |
| Order tracking | Looks up the order number in Zapier Tables. Gmail sends the update to the email on the matching order. A cooldown limits repeat sends and the Zap records the send time after Gmail succeeds. |
| Complaint escalation | Routes qualifying chatbot conversations to human support in Slack. |
| Support form alerts | Google Forms captures the request, Google Sheets stores responses, and Slack alerts the team with the issue type and a link to the private responses sheet. |

**Stack:** Zapier Chatbots, Zapier Tables, Gmail, Google Forms, Google Sheets, and Slack.

## What we verified

| Scenario | Observed result |
| --- | --- |
| Valid demo order | The live chatbot request triggered Gmail and updated the order's last-send timestamp. |
| Repeat request inside the cooldown | The live Zap stopped before Gmail. |
| Unknown order number | The lookup returned no match and the Zap stopped before sending email or updating a record. |
| Contact Support | The chatbot link opened the form, Google Forms recorded a demo request, and a fresh live submission triggered a Slack alert. |
| Malformed support email | The form preview displayed an email-format warning. |

## Business value

Photon reduces manual order lookups and repetitive email replies. The support form gathers the issue up front, and Slack tells the team when a request needs attention.

For illustration, automating 100 weekly order-status requests at three minutes each frees up five staff hours per week. At ₦3,000 per staff hour, that represents ₦15,000 in staff time before software costs. These figures illustrate the calculation and are not measured project results.

A customer rollout would use a live order source and a Zapier plan that supports the required workflows.

## Screenshots

- [Chatbot order tracking conversation](screenshots/chatbot-order-tracking.png)
- [Zapier workflows](screenshots/zapier-workflows.png)
- [Slack escalation alerts](screenshots/slack-escalation.png)
