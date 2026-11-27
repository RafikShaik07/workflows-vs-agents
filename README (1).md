# Quest 3: Workflows vs Agents

**Author:** Shaik Rafik
**Topic:** When should a fixed pipeline beat a free-running AI agent?

---

## 1. Summary

A **fixed workflow** runs the same steps in the same order every time. An LLM may be used inside a step (for example, to extract text), but the code decides what happens next. An **AI agent** decides its own next step at runtime. It picks tools, loops, and changes plan based on what it sees.

**Rule of thumb:** if you can write the steps on a whiteboard before the task starts, build a workflow. If the steps depend on what you discover along the way, consider an agent.

## 2. Comparison

| Factor | Fixed workflow | Free-running agent |
|---|---|---|
| Predictability | High: same input gives the same path | Lower: path varies per run |
| Cost per run | Low and easy to estimate | Higher, and varies with loops |
| Speed | Fast (fewer LLM calls) | Slower (reasoning and retries) |
| Debugging | Easy: each step can be tested alone | Harder: need to trace decisions |
| Auditability | Strong: fits compliance needs | Weaker unless heavily logged |
| Handles novel situations | Poorly | Well |
| Risk of wrong actions | Low (limited actions) | Higher (needs guardrails) |

## 3. Decision checklist

Choose a **workflow** when:
- Steps are known and repeatable
- Mistakes are costly (money, legal, customer data)
- Volume is high and cost per run matters
- Auditors need a clear trail

Choose an **agent** when:
- The number and order of steps can't be known in advance
- The task needs exploration, such as searching and comparing sources
- A wrong answer is cheap to fix, or a human reviews the result

## 4. Business examples

### Example 1: Invoice processing (Finance)

**Task:** Receive a PDF invoice, extract vendor, amount and date, match it to a purchase order, then queue it for payment.

**Why a workflow fits:** The steps never change: extract, validate, match, approve, pay. Money is involved, so every action must be predictable and logged. An agent that "decides" to skip a check or call the wrong tool is a real financial risk.

**Recommendation: Fixed workflow.**
Use an LLM only for the extraction step, with strict output validation. Route mismatches to a human instead of letting an agent improvise.

### Example 2: Employee onboarding (HR / IT)

**Task:** When a new hire is added in the HR system, create their email account, add them to Slack channels, assign laptop and software licenses, and send a welcome email.

**Why a workflow fits:** This is a checklist. Every new hire gets the same sequence, and the process must be consistent and repeatable. Free-running reasoning adds cost and inconsistency while giving no extra value.

**Recommendation: Fixed workflow.**
Trigger it from the HR event, run each step in order with retries, and alert IT only on failure. Optionally use an LLM to personalize the welcome email text.

### Example 3: Competitor and market research (Strategy / Sales)

**Task:** "Find out how our top 5 competitors changed pricing this quarter and summarize what it means for us."

**Why an agent fits:** The steps can't be listed up front. The system must search the web, open different pages, notice which sources are useful, follow leads, and decide when it has enough. Each competitor may need a different path.

**Recommendation: AI agent, with guardrails.**
Give it read-only tools (search, page fetch), a step and cost limit, and require citations. A human reviews the final report before it is used, which keeps the risk of errors low.

## 5. Quick reference

| Example | Recommendation | Main reason |
|---|---|---|
| Invoice processing | Workflow | Money and compliance need predictability |
| Employee onboarding | Workflow | Fixed checklist, same every time |
| Competitor research | Agent (read-only, human reviewed) | Open-ended, steps unknown in advance |

## 6. Conclusion

Start with a workflow. It is cheaper, faster and easier to trust. Add agent behaviour only to the specific steps that truly need flexible decision-making. In practice, the best systems are often **workflows with a small agent inside**, not a fully free-running agent.
