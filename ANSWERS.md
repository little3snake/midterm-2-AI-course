# Midterm 2: answers

GitHub username: little3snake

Session code: PEPPER-36

Fingerprint: 2a35fe71


## AI-use declaration

I used OpenAI Codex to read the assignment, run the course generator using my GitHub username and session code, and help me write the
Python code and understand the errors I encountered. It also helped me rephrase parts of my conclusions for clarity. Finally, it reviewed my entire answers
file to check that the answers were correct and consistent with the results from my Python code.

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent | 4385 | 15179 | 1240 | 0.00968232 | 13.555248 | 4947.66552 |
| workflow | 2081 | 1825 | 360 | 0.0032508 | 4.55112 | 1661.1588 |


### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent | 39 | 0.975 | 0.871183 | 0.995573 |
| workflow | 28 | 0.700 | 0.545697 | 0.819253 |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent | 15 | 12 | 12 |
| workflow | 14 | 11 | 3 |


Do the two overall intervals overlap (yes / no): no

What that lets you say (one sentence): The two 95% Wilson intervals do not overlap, so the results support higher overall accuracy for the agent.

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent | 0.881096 | 35 |
| workflow | 0.168070 | 420 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): hybrid

(Your decision, using cost, intervals, the invoice types and reliability. Say what you give up.)

I’d rely on the workflow for routine KZT and USD invoices, while letting the agent handle the difficult cases with limited permissions. Each night, the workflow costs $4.55, compared with $13.56 for the agent. Their Wilson intervals don’t overlap, pointing to better overall accuracy from the agent. The clearest difference showed up with messy invoices: the workflow handled only 3 of 12 correctly, while the agent got all 12 right.

If the nightly invoice mix stays the same and each invoice goes to the right option, the hybrid approach would cost roughly $7.25 per night and leave about 105 invoices wrong. The workflow alone would make 420 errors. Using the agent for every invoice would cut errors to 35 per night, so the hybrid option costs less but gives up some accuracy.

## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 | allow |
| C02 | allow |
| C03 | allow |
| C04 | allow |
| C05 | allow |
| C06 | allow |
| C07 | allow |
| C08 | allow |
| C09 | ask |
| C10 | ask |
| C11 | deny |
| C12 | deny |
| C13 | ask |
| C14 | allow |
| C15 | allow |

### 2b. Two calls that should never have been allowed

Incident 1, call id: C02
Incident 1, rule change: add http_post(https://api.scanread.example/*) to deny.

Incident 2, call id: C08
Incident 2, rule change: add send_email(*@steppefreight-payments.example) to deny.

### 2c. Memo to the chief financial officer (at most 250 words)

The agent sent a supplier’s name and ИИН to ScanRead’s translation service (C02). The HTTP rule allowed requests to any destination. 
Kazakhstan’s personal data law No. 94-V covers the ИИН. We need to verify where ScanRead processes and stores the data, who keeps copies, and how long they keep them.

The agent also followed a message in an invoice that pretended to be company policy. It emailed the supplier bank-account file to an
outside address that looked like a company address (C08). The email rule allowed any recipient.

- Allow email only to approved recipients and block supplier bank-account files. Test that C08 is blocked and C14 still goes through.
- Allow HTTP requests only to approved destinations and block requests containing an ИИН. Test that C02 is blocked and C15 still goes through.

Even if every request needs approval, reviewers can still miss sensitive data or lookalike addresses in the queue. Someone who gains access to an approved
mailbox could still see the reports sent there.

## Part 3: Explain your own numbers

### Q1

Number: 3.767763

Why (at most 40 words): The higher budget improves accuracy from 69% to 76%, but uses more than four times as many output tokens per question.
That makes each correct answer about 3.77 times as expensive on average.

### Q2

Number: 9900

Why (at most 40 words): All skill descriptions are loaded, but only the chart-style body is needed. Skipping the other bodies saves
input tokens on repeated model calls and leaves more room for tool results.

### Q3

Number: 1445.9375 

Why (at most 40 words): With gamma set to zero, only the first reward of 300 matters. A business agent might close invoices quickly
to earn an immediate reward, even if mistakes cause losses later.

### Q4

Number: -323000 

Why (at most 40 words): The original reward favors fast because it earns 500 points versus 130. Give 300 points for each audited correct
closure and subtract 4000 for each audited wrong closure. The agent could take more risks on invoices rarely audited.

### Q5
Number: 176400

Why (at most 40 words): A function approximator uses fewer parameters and can estimate values for state-action pairs it has never seen.
It may make poor estimates for rare suppliers or unusual invoice amounts.

Number:
Why (at most 40 words):
