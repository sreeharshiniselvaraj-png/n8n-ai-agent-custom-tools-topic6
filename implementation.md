# Implementation Document: Topic 6 – Building Custom Tools via Workflow, Code, and API Nodes

## 1. Overview

This document describes the Topic 6 n8n workflow implementation. The workflow receives a chat message, passes it to an AI Agent, and gives the agent access to two custom tools:

1. `calculate_age_tool` – calculates age from a birthdate.
2. `fetch_profile_tool` – retrieves a mock customer profile using a customer ID.

## 2. Environment and Components

| Component | Implemented configuration |
|---|---|
| Chat trigger | When chat message received |
| Agent | AI Agent |
| Language model | Groq Chat Model |
| Model | `openai/gpt-oss-20b` |
| Temperature | `0` |
| Memory | Simple Memory |
| Code tool | `calculate_age_tool` |
| HTTP tool | `fetch_profile_tool` |
| Mock API | JSONPlaceholder |

**Implementation deviations:** The supplied plan mentions an OpenAI Chat Model and Window Buffer Memory. The actual workflow uses Groq Chat Model and Simple Memory. These substitutions are documented rather than represented as exact matches to the plan.

## 3. Workflow Connections

The workflow connections are:

- `When chat message received` → `AI Agent` (main input)
- `Groq Chat Model` → `AI Agent` (language model input)
- `Simple Memory` → `AI Agent` (memory input)
- `calculate_age_tool` → `AI Agent` (Tools input)
- `fetch_profile_tool` → `AI Agent` (Tools input)

Both custom tools are connected to the same AI Agent Tools input. This connection was verified from the exported workflow JSON.

## 4. AI Agent System Message

The configured system message is:

```text
You are a member profile support assistant.

## OPERATIONAL DIRECTIVES:

* If a user shares their customer ID, you must call the fetch_profile_tool to look up their name and company details.
* If a user provides their birthdate directly, use that birthdate to call calculate_age_tool.
* If the birthdate is already available in conversation history, retrieve it and call calculate_age_tool.
* Do not ask for a customer ID when the user only requests an age calculation.
* Combine the outputs of the tools to answer the user's questions in a clear, polite summary.
```

## 5. Code Tool Implementation

### 5.1 Node configuration

- Node name: `calculate_age_tool`
- Language: JavaScript
- Input schema mode: Manual
- Required input: `birthdate` (string)

### 5.2 Input schema

```json
{
  "type": "object",
  "properties": {
    "birthdate": {
      "type": "string",
      "description": "The date of birth in YYYY-MM-DD format (e.g., 1994-08-25)."
    }
  },
  "required": ["birthdate"]
}
```

### 5.3 JavaScript code

```javascript
const input = typeof query === 'string' ? JSON.parse(query) : query;

const birthdate = input.birthdate;

if (typeof birthdate !== 'string' || !/^\d{4}-\d{2}-\d{2}$/.test(birthdate)) {
  throw new Error("Birthdate must be in YYYY-MM-DD format");
}

const birthDate = new Date(birthdate + "T00:00:00");

if (Number.isNaN(birthDate.getTime()) ||
    birthDate.toISOString().slice(0, 10) !== birthdate) {
  throw new Error("Invalid birthdate");
}

const today = new Date();

let age = today.getFullYear() - birthDate.getFullYear();

const monthDifference = today.getMonth() - birthDate.getMonth();

if (monthDifference < 0 ||
    (monthDifference === 0 && today.getDate() < birthDate.getDate())) {
  age--;
}

return `Age calculated successfully: ${age} years old.`;
```

The tool validates the input format and rejects invalid calendar dates. It then calculates whether the birthday has occurred in the current year before returning the age.

## 6. HTTP Request Tool Implementation

### 6.1 Node configuration

- Node name: `fetch_profile_tool`
- Method: GET
- Authentication: None
- Tool description: `Use this tool to retrieve a customer's contact details, name, and company from the remote database using their unique customer ID.`
- Optimize Response: Enabled
- Expected Response Type: JSON
- Field Containing Data: Blank (use whole response)
- Include Fields: Selected
- Selected fields: `name,email,company`

### 6.2 URL expression

```javascript
{{ 'https://jsonplaceholder.typicode.com/users/' + $fromAI('customer_id', 'The numeric customer ID (whole number only, such as 1, 2, or 3).', 'number') }}
```

The AI supplies `customer_id` dynamically. The URL editor may display a resolved example when execution data is available; the expression is evaluated for the tool call.

### 6.3 Schema limitation

The HTTP Request Tool configuration available in this workflow does not show a separate Input Schema / JSON Schema editor. The `$fromAI()` expression includes a `number` type hint and a description, but strict integer-only validation and a required-field schema were not independently demonstrated. This limitation is recorded as TC-002 BLOCKED — NOT VERIFIED.

## 7. Execution Evidence

### 7.1 Age calculation

Input:

```json
{
  "birthdate": "2000-01-01"
}
```

Output:

```text
Age calculated successfully: 26 years old.
```

### 7.2 Profile lookup – customer ID 2

The tool retrieved:
- Name: Ervin Howell
- Email: Shanna@melissa.tv
- Company: Deckow-Crist

### 7.3 Profile lookup – customer ID 3

The tool retrieved:
- Name: Clementine Bauch
- Email: Nathan@yesenia.net
- Company: Romaguera-Jacobson

### 7.4 Combined multi-tool execution

Prompt:

```text
Find my profile for customer ID 3, and calculate my age if my birthdate is 1980-05-15.
```

Profile tool output confirmed customer ID 3 and its profile fields.

Age tool input:

```json
{
  "birthdate": "1980-05-15"
}
```

Age tool output:

```text
Age calculated successfully: 46 years old.
```

The evidence confirms both tools executed for the combined request.

## 8. Notes and Limitations

- JSONPlaceholder is a public mock API.
- The HTTP Request Tool returns optimized JSON fields (`name`, `email`, `company`); the AI Agent then summarizes the profile. The tool's raw observation was not demonstrated as the exact formatted sentence in the original implementation example.
- TC-002 remains unverified because strict integer schema enforcement was not demonstrated.
- No additional test cases have been added beyond the five official Topic 6 test cases.
