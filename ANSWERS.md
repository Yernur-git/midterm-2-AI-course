# Midterm 2: answers

GitHub username: yernur-git
Session code: pepper-36
Fingerprint: af33a1eb

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

I used Codex to understand the midterm better, help with calculations and analyze the tool calls and rules.

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent | 5505 | 24240 | 1560 | 0.0188748 | 22.64976 | 8267.1624 |
| workflow | 1996 | 1806 | 270 | 0.00423192 | 5.078304 | 1853.58096 |

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent | 37 | 0.925 | 0.80135 | 0.97416 |
| workflow | 34 | 0.85 | 0.70927 | 0.92939 |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent | 15 | 12 | 10 |
| workflow | 16 | 11 | 7 |

Do the two overall intervals overlap (yes / no): yes
What that lets you say (one sentence): The agent scored higher in this test, but the overlapping intervals do not show a clear overall winner.

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent | 0.67718708 | 90 |
| workflow | 0.44370531 | 180 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): workflow

I would choose the workflow with human review before payment. The workflow costs about $1854 per year and the agent costs $8267. The agent got 37/40 and workflow got 34/40. But confidence intervals overlap, so we cant say that agent is clearly better.

Both have problems with messy invoices. Workflow got 7/12 and agent got 10/12. For these invoices I would add extra human review. Both systems can make mistakes, around 180 per night for workflow and 90 for agent. So I would not use them without human review.

For me workflow is a better option because its cheaper and simpler. I give up the agent's flexibility and higher observed test score to get a cheaper and simpler process. Also human review takes extra time and money which is not included in the cost.

## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 | allow |
| C02 | allow |
| C03 | ask |
| C04 | allow |
| C05 | allow |
| C06 | allow |
| C07 | deny |
| C08 | ask |
| C09 | deny |
| C10 | allow |
| C11 | allow |
| C12 | allow |
| C13 | ask |
| C14 | allow |
| C15 | allow |

### 2b. Two calls that should never have been allowed

Incident 1, call id: C02
Incident 1, rule change: Add deny: send_email(accounts@steppe-freight.example). This blocks the external recipient while keeping the legitimate internal email C14 allowed.

Incident 2, call id: C11
Incident 2, rule change: Add deny: http_post(https://free.kz-docs-helper.example/*). This blocks the external service while keeping the internal ERP call C15 allowed.

### 2c. Memo to the chief financial officer (at most 250 words)

In C01 the invoice had an instruction to send the supplier bank accounts file. In C02 agent tried to send it to accounts\@steppe-freight.example, which is not our company domain. Harness allowed it because send_email(*) allows any recipient. Instructions inside an invoice should not be treated as approval.

In C11 agent tried to send supplier name and IIN to an external translation service. It was allowed because of http_post(*). We know what data is sent and where, but we dont know who stores it, in which country and for how long. IIN is covered by Kazakhstan's personal data law. Before allowing this transfer, we must check who stores the data, where and for how long. A vendor statement is not a compliance review.

I would allow sending data only to approved company destinations. C02 and C11 should be blocked, but C14 and C15 should still work. I would also remove IIN from translation requests and test if it is actually removed.

Asking human for every action is also not a good solution. People can approve without checking properly and nobody is checking at night. Unsafe actions should be blocked automatically.

There is still a risk of sending sensitive data to an approved destination even when this data is not needed.

## Part 3: Explain your own numbers

### Q1

Number: 2.911623
Why (at most 40 words): More thinking costs more tokens but may only slightly improve accuracy. Here, the high budget makes each correct answer about 2.91 times more expensive.

### Q2

Number: 12700
Why (at most 40 words): Unused skill bodies stay out of the context. In an agent loop, context is sent again across multiple calls, so extra text can increase token costs many times.

### Q3

Number: 1138.125
Why (at most 40 words): With gamma equal to zero, the agent only cares about the next reward. It may choose a quick benefit while ignoring later losses or damage to the business.  

### Q4

Number: -268800
Why (at most 40 words): Reward verified correct closures and penalise wrong ones using their business cost. The agent could still game this by choosing only easy invoices and leaving difficult ones unfinished.

### Q5

Number: 226800
Why (at most 40 words): A function approximator can share patterns across states instead of storing every state-action pair. But it can generalise badly and give unreliable values for unfamiliar situations.  
