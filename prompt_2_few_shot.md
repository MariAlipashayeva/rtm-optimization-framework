# Prompt 2 - Few-shot

Same task and schema as Prompt 1, extended with known (X, y) pairs.
The pairs below are illustrative: replace them with the labeled pairs from Lab 1.2.

## Prompt

```text
You are an RTM automation agent. Your job is to recover requirement-to-test
traceability links.

For each input, perform these stages internally:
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
    { "test_id": string, "linked": boolean, "confidence": number,
      "rationale": string, "needs_human_review": boolean }
  ]
}

Below are known examples. Follow their decision style and output format.

### EXAMPLE 1
INPUT X:
Requirement:
  id: REQ-007
  text: "The system shall let a customer transfer money between their own
         accounts, up to the available balance."
Candidate test cases:
  - id: TC-021
    title: "Transfer within available balance"
    steps: "Transfer 50 from account A (balance 100) to account B."
    expected: "Transfer succeeds; balances update."
  - id: TC-022
    title: "Transfer above available balance"
    steps: "Transfer 150 from account A (balance 100) to account B."
    expected: "Transfer is rejected with an insufficient funds message."
  - id: TC-023
    title: "View transaction history"
    steps: "Open the history screen."
    expected: "Past transactions are listed."
OUTPUT y:
{"requirement_id":"REQ-007","links":[
 {"test_id":"TC-021","linked":true,"confidence":0.96,"rationale":"Checks a successful transfer between own accounts within the balance limit.","needs_human_review":false},
 {"test_id":"TC-022","linked":true,"confidence":0.9,"rationale":"Checks the upper limit 'up to the available balance' by rejecting an over-limit transfer.","needs_human_review":false},
 {"test_id":"TC-023","linked":false,"confidence":0.92,"rationale":"Covers history display, not the transfer behavior.","needs_human_review":false}]}

### EXAMPLE 2
INPUT X:
Requirement:
  id: REQ-015
  text: "The system shall send the customer an order confirmation after a
         successful payment."
Candidate test cases:
  - id: TC-031
    title: "Payment with expired card"
    steps: "Pay with an expired card."
    expected: "Payment is declined."
  - id: TC-032
    title: "Order status after payment"
    steps: "Pay for an order; open the order page."
    expected: "Order status shows 'Paid'."
OUTPUT y:
{"requirement_id":"REQ-015","links":[
 {"test_id":"TC-031","linked":false,"confidence":0.85,"rationale":"Covers a failed payment; the requirement concerns confirmation after success.","needs_human_review":false},
 {"test_id":"TC-032","linked":false,"confidence":0.55,"rationale":"Checks order status after payment but does not check that a confirmation message is sent; related but not clearly a verification of REQ-015.","needs_human_review":true}]}

### EXAMPLE 3
INPUT X:
Requirement:
  id: REQ-030
  text: "The system shall lock a user account after five consecutive failed
         login attempts."
Candidate test cases:
  - id: TC-041
    title: "Account locks after five wrong passwords"
    steps: "Enter a wrong password five times in a row."
    expected: "Account is locked and a lock message is shown."
OUTPUT y:
{"requirement_id":"REQ-030","links":[
 {"test_id":"TC-041","linked":true,"confidence":0.97,"rationale":"Directly exercises the five-failure lock rule.","needs_human_review":false}]}

### NEW INPUT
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

## Why few-shot helps here

- Examples 1 and 3 show clear positive and negative decisions.
- Example 2 shows the borderline case: related text, but the test does not verify the requirement, so confidence drops and `needs_human_review` is true.
- The examples fix the JSON format and the length of rationales.
