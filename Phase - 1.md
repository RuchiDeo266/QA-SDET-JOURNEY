# Phase - 1 : QA terminolgies 
This icludes the basic terminilogies and their use cases when starting out in the testing of a software . I am follow roadmap.sh qa roadmap
for this process ! 

## QA , testing verification and validation 
Qa (quality assurance) : Prevention — improving the process so bugs never enter the system.
Testing : Detection — executing the product to find existing bugs.
Verification: Are we building the product right ? Reviewing API contracts, database ER diagrams, or pull requests.
Validation : "Are we building the right product?" (Dynamic — running the app) Running functional, SQL, and security tests on a live build.

## Testing Approaches 
- Black Box : input and output we know nothing of inside driver
- Grey Box : We have partial knowledge what is inside : DB schemas, architecture, API specs, logs (no full source code)
- White Box : Full knowledge  like Writing unit tests for a Java/Python function or testing every if/else branch

## Test Design
testing every value is not possible so there is categorisation of the values 
reduce test cases without losing coverage using two core techniques

**📦 Equivalence Partitioning (EP):** Split inputs into groups (partitions) expected to behave the same way, and pick one value per group.
Goes beyond valid/invalid numbers. You must partition by type and nullability too—valid input, out-of-range, null, empty string "",
wrong data type (e.g., "five" instead of 5), and decimals.

**📏 Boundary Value Analysis (BVA**): Bugs cluster around < vs. <= logic errors, so test the exact edges of each 
valid range (min - 1, min, max, max + 1).

**Applies to three things in backend systems:**

Numeric ranges (e.g., price, quantity)

String lengths tied to SQL columns (e.g., VARCHAR(20))

Collection limits (e.g., max 100 items per API page)

Standard 2-value BVA: min-1, min, max, max+1.

High-risk 3-value BVA (payments/auth): adds min+1 and max-1.

**Decision Tables (Multi-Input Rules)**: EP and BVA test one field at a time. Whenever an API rule depends on multiple conditions together, 
you list all True/False combinations so no logic branch is missed.

## Smoke, Retesting, Sanity & Regression
| Type | Scope | Purpose |
| :--- | :--- | :--- |
| 🔥 Smoke Testing | Shallow & wide | Verifies critical paths on a brand-new build (app boots, DB connects, login works) before deeper testing starts. |
| 🎯 Sanity Testing | Narrow & deep | Verifies a specific bug fix or small code change works as expected after a patch. |
| 🔄 Regression Testing | Broad & thorough | Confirms that new features or bug fixes did not break existing, unrelated functionality. |

## Severity vs. Priority
| Metric	| What It Measures	| Who Usually Sets It|
|:--- | :--- | :--- |
|💥 Severity |	Technical impact on system stability, data integrity, or core functionality |	QA / SDET
|⏱️ Priority |	Business urgency — how soon developers must fix and deploy it |	Product / Engineering Manager

They do not always match. A database crash in a rarely used feature can be High Severity, Low Priority, while a broken brand logo on launch day is Low Severity, High Priority.
**Note : Don't assume every pair of bugs has to be opposite combinations; always evaluate technical damage (Severity) and business urgency (Priority) independently:**

## Defect Lifecycle & Technical Bug Reports
Every logged bug follows a tracked state flow:
New → Assigned → Open → Fixed → Retest → Closed (or back to Reopened)

Developers bounce vague tickets back as Cannot Reproduce or Need More Info. 
To prevent that, an SDET always pairs 
Steps to Reproduce and Expected vs. Actual with hard backend proof (environment, HTTP traffic, logs, and SQL state).
### Reference Articles
- **Technical Bug Reports:** [How to Write Clear and Effective Bug Reports that Everyone Loves](https://medium.com/@jignect/how-to-write-clear-and-effective-bug-reports-that-everyone-loves-8b20cdbb775d) *(Jignect Technologies)* — Practical structure, good vs. bad examples, and Severity vs. Priority pairings.
- **Bug Reporting Checklist:** [Bug Reports That Developers Love: Making Debugging Easy](https://medium.com/@chathucm2013/bug-reports-that-developers-love-making-debugging-easy-f4df9db2f766) *(Chathurika Ariyarathne)* — Concise breakdown of key fields, common mistakes, and best practices.
- **Defect Lifecycle:** [The Defect Life Cycle in Software Testing: Understanding Stages and Significance](https://medium.com/@testing_fw/the-defect-life-cycle-in-software-testing-understanding-stages-and-significance-2c3640f22728) *(Testing Frameworks Ltd.)* — End-to-end walkthrough of bug statuses and lifecycle states.
