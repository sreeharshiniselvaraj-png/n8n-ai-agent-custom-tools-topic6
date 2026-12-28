# Topic 6 – Building Custom Tools via Workflow, Code, and API Nodes

## Project Overview

This n8n project demonstrates how an AI Agent can use custom tools to perform tasks beyond ordinary chat responses.

The workflow contains two tools:

- **`calculate_age_tool`** – calculates a user's age from a birthdate in `YYYY-MM-DD` format.
- **`fetch_profile_tool`** – retrieves a mock customer profile from JSONPlaceholder using a customer ID.

## Workflow Components

| Component | Purpose |
|---|---|
| When chat message received | Receives the user's chat message |
| AI Agent | Interprets the request and selects tools |
| Groq Chat Model | Provides the language model |
| Simple Memory | Connects memory to the AI Agent |
| calculate_age_tool | Calculates age using JavaScript |
| fetch_profile_tool | Retrieves profile data using HTTP GET |

Both custom tools are connected to the same AI Agent Tools input.

## Technologies

- n8n
- AI Agent and LangChain tool nodes
- Groq Chat Model (`openai/gpt-oss-20b`)
- JavaScript
- HTTP GET
- JSONPlaceholder mock API

## Example Requests

### Calculate age

```text
My birthdate is 2000-01-01. Calculate my current age.
```

Expected result on 28 December 2026:

```text
Age calculated successfully: 26 years old.
```

### Retrieve a profile

```text
Find the name of customer ID 1.
```

Expected profile:
- Name: Leanne Graham
- Email: Sincere@april.biz
- Company: Romaguera-Crona

### Use both tools

```text
Find my profile for customer ID 3, and calculate my age if my birthdate is 1980-05-15.
```

Expected profile:
- Name: Clementine Bauch
- Email: Nathan@yesenia.net
- Company: Romaguera-Jacobson

Expected age: 46 years.

## Configuration Notes

- The workflow uses Groq Chat Model with temperature set to `0`.
- Simple Memory is used in place of Window Buffer Memory from the supplied implementation plan.
- The profile tool calls `https://jsonplaceholder.typicode.com/users/{customer_id}`.
- The profile tool selects `name`, `email`, and `company` from the response.
- The age tool uses a manual JSON input schema requiring the `birthdate` string.

## Test Summary

| Test Case | Result |
|---|---|
| TC-001 – Multiple Connected Tools | PASS |
| TC-002 – JSON Schema Property Types | BLOCKED — NOT VERIFIED |
| TC-003 – JavaScript Code Tool Execution | PASS |
| TC-004 – HTTP API Request Tool Handshake | PASS |
| TC-005 – Multi-Tool Sequence Reasoning | PASS |

**Overall:** 4 of 5 official test cases passed. TC-002 is documented as unresolved because strict integer-only validation of the HTTP tool's `customer_id` input was not verified.

See [`testcase_results.md`](testcase_results.md) for the test evidence and detailed status.
