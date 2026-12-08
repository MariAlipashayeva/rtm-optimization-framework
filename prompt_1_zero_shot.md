# Prompt 1 - Zero-shot

## Prompt

```text
You are an RTM automation agent. Your job is to recover requirement-to-test
traceability links.

For the input below, perform these stages internally:
1. Data understanding: extract actor, action, object and acceptance condition
   from the requirement and from each candidate test case.
2. Inference: decide whether each test case verifies the requirement.
3. Reasoning: justify each decision in at most two sentences.
4. Output generation: return ONLY valid JSON, no extra text.

Rules:
- "linked" is true only if the test case checks the behavior the requirement
  describes. Shared vocabulary alone is not enough.
- "confidence" is a number between 0 and 1.
- Set "needs_human_review" to true when confidence is below 0.70.
- Do not invent facts that are not in the input.

Output schema:
{
  "requirement_id": string,
  "links": [
    {
      "test_id": string,
      "linked": boolean,
      "confidence": number,
      "rationale": string,
      "needs_human_review": boolean
    }
  ]
}

INPUT X:
Requirement:
  id: REQ-101
  text: "The system shall allow a registered user to reset their password via
         a time-limited link sent to their verified email address."

Candidate test cases:
  - id: TC-201
    title: "Password reset link is delivered by email"
    steps: "Request password reset for a registered user; open the mailbox."
    expected: "An email with a reset link arrives and the link works once."
  - id: TC-202
    title: "Login with valid credentials"
    steps: "Enter a valid username and password; press Login."
    expected: "User lands on the dashboard."
  - id: TC-203
    title: "Reset link expires"
    steps: "Request a reset; wait past the validity period; open the link."
    expected: "The system shows that the link has expired."

OUTPUT y:
```

## Expected output (reference)

```json
{
  "requirement_id": "REQ-101",
  "links": [
    {
      "test_id": "TC-201",
      "linked": true,
      "confidence": 0.95,
      "rationale": "Verifies the reset link is sent by email to a registered user, which is the core behavior of REQ-101.",
      "needs_human_review": false
    },
    {
      "test_id": "TC-202",
      "linked": false,
      "confidence": 0.93,
      "rationale": "Tests normal login; it does not exercise password reset or the email link.",
      "needs_human_review": false
    },
    {
      "test_id": "TC-203",
      "linked": true,
      "confidence": 0.9,
      "rationale": "Verifies the time-limited aspect of the reset link stated in REQ-101.",
      "needs_human_review": false
    }
  ]
}
```
