# TaskPilot — initial product scope

## Problem

Work instructions arrive through different channels. Important requests can be buried among routine notifications, and deadlines or follow-up steps are easy to miss.

## Intended user

An individual who receives work requests through email or messaging apps and needs help tracking tasks and planning time.

## Demo flow

1. The user provides a fictional email or chat message.
2. TaskPilot identifies the sender, request, deadline, urgency, and any missing details.
3. It marks spam and OTP examples as ignored without exposing OTP values.
4. It checks a sample schedule and reports conflicts.
5. It proposes a prioritized plan and asks for review before a write or reply.

## Boundaries

- The competition demo uses fictional data only.
- TaskPilot must not invent a deadline when the message does not provide one; it should ask or clearly label a fallback.
- It must not silently send messages, change calendar events, or write task records.
- Public agent instructions and network files must contain no credentials or private user data.

## Open Agentic Web work still required

- A conforming public `agent-manifest.json` and resolved agent-network JSON.
- A browser runtime that validates and executes the declared network.
- A user interface for chatting and configuring a supported model/router, unless a working default is provided.
- Grounded website actions with input schemas and effect classifications.
- Visible consent and confirmation before external contacts or writes.
- Public HTTPS hosting with the required CORS behavior and interoperability checks.
