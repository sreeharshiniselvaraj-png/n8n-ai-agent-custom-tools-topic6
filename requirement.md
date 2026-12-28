# Requirement Document: N8N AI Agent Advanced Hands-On Course

## Topic 6: Building Custom Tools via Workflow, Code, and API Nodes

### 1. Document Control

| Field | Value |
|---|---|
| Document Title | Requirement Document: Topic 6 – Building Custom Tools via Workflow, Code, and API Nodes |
| Course | N8N AI Agent Advanced Hands-On |
| Target Audience | Trainee / Employee |
| Version | 1.0 |
| Status | Implemented; testing completed with one documented limitation |
| Last Updated | 28 December 2026 |

### 2. Objective

Extend the capabilities of an n8n AI Agent by creating and connecting custom tools. The trainee will configure a JavaScript Code Tool to calculate a user's age from a birthdate and an HTTP Request Tool to retrieve mock customer profile information from a public API.

### 3. Scope

The implementation covers:

- Creating custom tool nodes and connecting them to the AI Agent's Tools input.
- Configuring a JavaScript Code Tool named `calculate_age_tool`.
- Configuring an HTTP Request Tool named `fetch_profile_tool`.
- Supplying tool parameters dynamically through AI-defined inputs.
- Writing clear tool descriptions and parameter guidance.
- Returning useful, concise tool results for the AI Agent to use.

### 4. Out of Scope

- Complex OAuth2 credential integrations.
- Deploying multi-step nested Workflow Tools.
- Production CRM integration or use of real customer records.

### 5. Functional Requirements

| ID | Requirement |
|---|---|
| REQ-001 | Multiple custom tool nodes must be attached to the same AI Agent Tools input. |
| REQ-002 | Tool inputs should use appropriate data types and required-field definitions wherever the node supports schema configuration. |
| REQ-003 | Each AI-supplied parameter must have a clear natural-language description. |
| REQ-004 | `calculate_age_tool` must accept a birthdate in `YYYY-MM-DD` format and return the calculated age. |
| REQ-005 | `fetch_profile_tool` must accept a numeric customer ID and use an HTTP GET request to retrieve a mock profile. |
| REQ-006 | Tool results should be concise and usable by the AI Agent rather than exposing unnecessary raw response data. |

### 6. Technical Requirements

- n8n instance with AI Agent and LangChain tool nodes available.
- A configured language-model credential.
- Internet access to `https://jsonplaceholder.typicode.com/users/`.
- JavaScript support in the n8n Code Tool.
- HTTP GET support in the HTTP Request Tool.

### 7. Tool Specifications

#### 7.1 `calculate_age_tool`

| Property | Specification |
|---|---|
| Node | Code Tool |
| Language | JavaScript |
| Input | `birthdate` |
| Input type | String |
| Required | Yes |
| Format | `YYYY-MM-DD` |
| Output | `Age calculated successfully: N years old.` |

The tool validates the date format and date validity, then calculates age using the current date.

#### 7.2 `fetch_profile_tool`

| Property | Specification |
|---|---|
| Node | HTTP Request Tool |
| Method | GET |
| Input | `customer_id` |
| Expected input | Numeric customer ID |
| API | JSONPlaceholder |
| URL pattern | `https://jsonplaceholder.typicode.com/users/{customer_id}` |
| Selected response fields | `name`, `email`, `company` |

The customer ID is supplied through the `$fromAI()` expression in the URL.

### 8. Constraints and Assumptions

- JSONPlaceholder is a mock API and does not represent a production customer database.
- The HTTP Request Tool configuration used in this implementation does not expose a separate JSON Schema editor for `customer_id`.
- The `$fromAI()` type hint communicates the expected number type but does not, by itself, demonstrate strict integer-only schema validation.
- The implementation uses Groq Chat Model with `openai/gpt-oss-20b` rather than the example OpenAI Chat Model.
- Simple Memory is used instead of the Window Buffer Memory mentioned in the implementation plan.

### 9. Acceptance Criteria

The implementation is considered demonstrated when:
- Both tools are connected to the same AI Agent.
- The age tool accepts a valid birthdate and returns the correct age.
- The profile tool retrieves the requested mock profile.
- The agent can use both tools to answer a combined request.
- Test evidence and any unverified requirements are documented honestly.
