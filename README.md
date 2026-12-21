# Student FAQ Automation using n8n and Ollama

## Overview

Student FAQ Automation is an AI-assisted workflow built using **n8n** and **Ollama** to automate responses to common student queries.

Educational institutions receive repetitive questions regarding student accounts, academic procedures and general support. Handling these questions manually can be time-consuming. At the same time, automatically responding to every query without checking the reliability of the answer can lead to incorrect or inappropriate responses.

This workflow uses a locally running language model to generate structured answers, validates the response, and applies deterministic routing rules to decide whether a query can be answered automatically or should be escalated for human assistance.

## Selected Use Case

**Student FAQ Automation**

This project implements exactly one of the approved use cases from the assignment.

## Technologies Used

- **n8n** – Workflow automation and orchestration.
- **Ollama** – Local LLM inference.
- **Qwen 2.5 3B** – Language model used to generate FAQ responses.
- **JavaScript** – Response parsing, validation and routing logic.
- **Webhook** – Receives student questions through HTTP POST requests.

## Workflow Architecture

The workflow follows this sequence:

1. **Webhook:** Receives a student question in structured JSON format.
2. **Input Validation:** Checks whether the incoming question exists and is a non-empty string. Invalid requests are returned as structured errors.
3. **HTTP Request:** Sends the question to the locally running Ollama API.
4. **LLM Response:** Ollama generates a structured JSON response containing the category, confidence, answer and priority.
5. **Code Node:** Parses the model response and validates the required fields and their data types.
6. **IF Node:** Applies deterministic routing rules based on confidence and human-support or sensitive-request indicators.
7. **Respond to Webhook:** Returns either an automated FAQ response or an escalation response in JSON format.

### Workflow Diagram

Webhook  
↓  
Input Validation  
↓  
HTTP Request – Ollama API  
↓  
Code – Parse and Validate Response  
↓  
IF – Human Assistance Required?  
↙　　　　　　　　　↘  
Yes　　　　　　　　　No  
↓　　　　　　　　　 ↓  
Escalation Response　Automated FAQ Response

## API Configuration

The workflow accepts HTTP POST requests at:

`/webhook-test/student-faq`

Example request:

```json
{
  "question": "How can I reset my student portal password?"
}
```

Ollama API endpoint:

`http://127.0.0.1:11434/api/generate`

The model is configured to return JSON containing:

```json
{
  "category": "Student Account Management",
  "confidence": 0.85,
  "answer": "A response to the student's question.",
  "priority": "medium"
}
```

## Response Validation and Routing

The Code node validates the following:

- Category must be a string.
- Confidence must be a number between 0 and 1.
- Answer must be a string.
- Priority must be low, medium or high.

The workflow uses a confidence threshold of **0.70**.

A request is escalated when:

- Model confidence is below 0.70.
- The question contains sensitive subject matter or indicates a need for human support.
- The model response is missing or invalid.

The IF node checks the `needsHuman` field and routes the request accordingly.

## Expected Responses

### 1. Automated FAQ Response

For a valid question that meets the routing conditions:

```json
{
  "status": "answered",
  "category": "Student Account Management",
  "confidence": 0.85,
  "answer": "A response to the student's question.",
  "priority": "medium"
}
```

### 2. Escalation Response

For uncertain, sensitive or human-support requests:

```json
{
  "status": "escalated",
  "category": "Human Support",
  "confidence": 0.45,
  "priority": "high",
  "message": "Your request needs human assistance."
}
```

### 3. Invalid Input Response

For malformed requests, such as a missing or empty question:

```json
{
  "status": "error",
  "error": "question must be a non-empty string"
}
```

## Testing

The workflow should be tested with the following cases:

| Test Case | Input | Expected Result |
|---|---|---|
| Normal FAQ | Common student question | Automated response |
| Low confidence | Question the model cannot answer reliably | Escalation |
| Sensitive request | Question involving harassment or a request for human assistance | Escalation |
| Malformed input | Missing or empty question | Structured validation error |

## Safety and Reliability

- Uses a locally running language model through Ollama.
- Validates model-generated JSON before using it.
- Applies deterministic routing rather than relying entirely on the model's decision.
- Escalates uncertain and sensitive requests for human assistance.
- Uses fictional or anonymized student information for testing.

## Conclusion

This project demonstrates how AI and workflow automation can be combined to handle repetitive student FAQ requests while retaining a human-support pathway for situations where automated responses may not be appropriate.
