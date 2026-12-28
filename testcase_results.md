# Test Case Results: Topic 6 – Building Custom Tools via Workflow, Code, and API Nodes

## 1. Test Summary

| Item | Result |
|---|---|
| Course | N8N AI Agent Advanced Hands-On |
| Topic | Topic 6 – Building Custom Tools via Workflow, Code, and API Nodes |
| Official test cases | 5 |
| PASS | 4 |
| BLOCKED — NOT VERIFIED | 1 |
| Overall result | 4 of 5 passed |

Only the five official test cases from the Topic 6 Test Plan are included in this report.

## 2. Test Environment

- n8n version: 2.40.7
- AI Agent connected to Groq Chat Model (`openai/gpt-oss-20b`)
- Temperature: 0
- Memory node: Simple Memory
- Custom tools: `calculate_age_tool` and `fetch_profile_tool`
- Profile API: JSONPlaceholder

## 3. Detailed Test Results

### TC-001 – Multiple Connected Tools

**Objective:** Verify that both custom tools are connected to the same parent AI Agent.

**Verification:** The exported workflow JSON showed:
- `calculate_age_tool` connected to the AI Agent through `ai_tool`.
- `fetch_profile_tool` connected to the AI Agent through `ai_tool`.

**Expected Result:** Both tool nodes are linked to one parent AI Agent.

**Actual Result:** Both tools are connected to the same AI Agent Tools input.

**Status: PASS**

### TC-002 – JSON Schema Property Types

**Objective:** Verify that `fetch_profile_tool` has a required Integer `customer_id` input and rejects a string value such as `"abc"` through schema validation before the HTTP request.

**Expected Result:** The tool schema rejects the invalid string or reports a type mismatch before making the HTTP request.

**Observed limitation:** The configured HTTP Request Tool interface did not expose a separate Input Schema / JSON Schema editor for `customer_id`. The URL uses `$fromAI()` with a `number` type hint and a natural-language description. This does not independently demonstrate strict integer-only schema validation.

A previous invalid-input attempt was refused by the agent before the HTTP tool executed. That result does not prove that the tool's own schema validation intercepted the value.

**Status: BLOCKED — NOT VERIFIED**

**Conclusion:** This test is intentionally left unresolved. No claim is made that strict integer validation passed.

### TC-003 – JavaScript Code Tool Execution

**Objective:** Verify that the AI Agent invokes `calculate_age_tool` for a birthdate and returns the correct age.

**Test prompt:**

```text
My birthdate is 2000-01-01. Calculate my age.
```

**Observed tool input:**

```json
{
  "birthdate": "2000-01-01"
}
```

**Observed tool output:**

```text
Age calculated successfully: 26 years old.
```

**Expected Result:** Correct age is 26 years as of 28 December 2026.

**Actual Result:** The tool received the expected birthdate and returned 26 years.

**Status: PASS**

### TC-004 – HTTP API Request Tool Handshake

**Objective:** Verify that the HTTP Request Tool calls the mock API and returns the requested customer profile.

**Test prompt:**

```text
Find the name of customer ID 1.
```

**Expected Result:**

```text
Profile found: Name: Leanne Graham, Email: Sincere@april.biz, Company: Romaguera-Crona
```

**Observed result:** The API lookup returned the requested profile details:
- Name: Leanne Graham
- Email: Sincere@april.biz
- Company: Romaguera-Crona

The HTTP tool is configured to return optimized JSON fields (`name`, `email`, `company`), and the AI Agent summarized those fields. The retrieval was verified; the exact formatted sentence was not demonstrated as the HTTP tool's own raw observation.

**Status: PASS**

**Note:** The data retrieval handshake passed, with the response-format distinction documented.

### TC-005 – Multi-Tool Sequence Reasoning

**Objective:** Verify that the AI Agent uses both tools for a combined profile and age request.

**Test prompt:**

```text
Find my profile for customer ID 3, and calculate my age if my birthdate is 1980-05-15.
```

**Expected profile:**
- Name: Clementine Bauch
- Email: Nathan@yesenia.net
- Company: Romaguera-Jacobson

**Observed profile tool output:**

```json
{
  "name": "Clementine Bauch",
  "email": "Nathan@yesenia.net",
  "company": {
    "name": "Romaguera-Jacobson"
  }
}
```

**Observed age tool input:**

```json
{
  "birthdate": "1980-05-15"
}
```

**Observed age tool output:**

```text
Age calculated successfully: 46 years old.
```

**Expected Result:** The agent uses the profile tool and age tool and combines their results.

**Actual Result:** The profile lookup returned the expected customer details. The age tool received the correct birthdate and returned 46 years. Both tool executions were verified.

**Status: PASS**

## 4. Final Result

| Test Case | Description | Status |
|---|---|---|
| TC-001 | Multiple Connected Tools | PASS |
| TC-002 | JSON Schema Property Types | BLOCKED — NOT VERIFIED |
| TC-003 | JavaScript Code Tool Execution | PASS |
| TC-004 | HTTP API Request Tool Handshake | PASS |
| TC-005 | Multi-Tool Sequence Reasoning | PASS |

**Final count:** 4 PASS, 1 BLOCKED — NOT VERIFIED.

## 5. Deviations and Limitations

1. Groq Chat Model (`openai/gpt-oss-20b`) was used instead of the example OpenAI Chat Model.
2. Simple Memory was used instead of Window Buffer Memory.
3. The HTTP Request Tool configuration did not expose a separate JSON Schema editor for the `customer_id` parameter; TC-002 remains blocked and unverified.
4. The HTTP tool returns optimized JSON fields and the AI Agent summarizes them; the exact formatted observation string from the implementation example was not verified as the tool's raw output.

## 6. Sign-off Note

This report records only the evidence observed during the Topic 6 implementation and tests. TC-002 is not marked as passed and remains an explicitly documented limitation.
