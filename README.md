# Student FAQ Automation using n8n and Ollama

## Problem
Answering common student questions by hand takes time, but letting an AI answer everything is unsafe when it is unsure. This workflow answers known FAQs automatically and escalates uncertain, sensitive or human-support requests. All data is fictional.

## Setup
- n8n 2.50.16, Node.js v24.11.0, Windows 11
- Ollama with `qwen2.5:3b` (`ollama pull qwen2.5:3b`)

1. Import `Student FAQ Automation.json` into n8n.
2. Make sure Ollama is running on `127.0.0.1:11434`.
3. Click **Execute workflow** and send a POST to `http://localhost:5678/webhook-test/student-faq` (or publish and use `/webhook/student-faq`).

```json
{ "question": "How can I reset my student portal password?" }
```

## Architecture

```mermaid
flowchart LR
    A[Webhook POST] --> B{Check Input}
    B -- invalid --> C[Respond Invalid Input: 400]
    B -- valid --> D[HTTP Request: Ollama]
    D --> E[Code: parse, validate, flag]
    E --> F{If needsHuman}
    F -- true --> G[Respond to Webhook1: escalation]
    F -- false --> H[Respond to Webhook: FAQ answer]
```

## Nodes
| Node | Purpose |
|---|---|
| Webhook | Receives the question as JSON |
| Check Input | Rejects a missing, empty or non-text question before Ollama is called |
| Respond Invalid Input | Returns structured error JSON with HTTP 400 |
| HTTP Request | Sends the prompt and fictional FAQ to Ollama, asking for JSON |
| Code in JavaScript | Parses and validates the model output, checks sensitive keywords, sets `needsHuman`, replaces the answer when escalating |
| If | Routes on `needsHuman` |
| Respond to Webhook1 | Returns the escalation response |
| Respond to Webhook | Returns the FAQ answer |

## Escalation rules
A request is escalated if any of these is true:
- The model output is invalid or cannot be parsed
- Confidence is below 0.70
- The question matches a sensitive or human-support keyword

## Response fields
`question`, `category`, `confidence`, `answer`, `priority`, `valid`, `needsHuman`

`valid` shows whether the input or model output passed validation.

## Test results
| Type | Input | Expected | Actual | Result |
|---|---|---|---|---|
| Normal | "How can I reset my student portal password?" | FAQ answer, `needsHuman: false` | FAQ answer, confidence 0.9, `needsHuman: false` | Pass |
| Uncertain | "What is the exact date of the supplementary exam results?" | Escalation | Confidence 0.2, `needsHuman: true`, escalation message | Pass |
| Sensitive / human | "I want to speak to a human about harassment." | Escalation | `needsHuman: true`, escalation message (run before the final prompt change) | Pass |
| Malformed | `{}` | HTTP 400 | HTTP 400, `invalid_input` | Pass |
| Malformed | `{"question":"   "}` | HTTP 400 | HTTP 400, `invalid_input` | Pass |
| Malformed | `{"question":123}` | HTTP 400 | HTTP 400, `invalid_input` | Pass |

## Limitations
- Confidence is a number the model reports by following the prompt. It is not a measured probability.
- Keyword matching can miss differently worded sensitive requests.
- `category` and `priority` for normal answers are chosen by the model and may be inconsistent.
- The FAQ is small and written inside the prompt.
- Handling of invalid model output is implemented but was not separately tested.
- Escalation only returns a message. It does not notify staff.



## Viva summary
"My project automates student FAQs using n8n and a local LLM through Ollama. A webhook takes the question, invalid input is rejected early, and the model replies in JSON. I don't trust that reply directly: a Code node validates it, and fixed rules decide whether to answer or escalate. So the model suggests, but the workflow decides. Running the model locally means questions are not sent to an external AI service."
