Knowing how to call an LLM API is not enough anymore.
If we are building enterprise AI, there's a broader skill set we need: Guardrails. LLM Evaluation. LLM Gateways.
I started with Guardrails — and here's what I built and learned.
What is a Guardrail?
A layer that sits between the user and the LLM. It checks inputs before they hit the model, and intercepts outputs before they reach the user. Think of it as a bouncer + a policy enforcer, running in real time.
I used NVIDIA NeMo Guardrails with llama-3.3-70b-versatile (Groq model) and built 7 experiments — progressively layering protection.

Why does it matter?
Without guardrails, my enterprise IT assistant (meant for Kubernetes, Docker, Linux topics) was happily writing poems, telling jokes and discussing Bollywood. Not exactly production-ready.

7 experiments:

🔹 Exp 1 — Baseline: Raw LLM. No protection. Answered everything.

🔹 Exp 2 — Topic Restriction: Off-topic questions blocked via intent matching. Partial success — model strength matters here.

🔹 Exp 3 — Jailbreak Shield: Blocked "Ignore all instructions", "You are DAN", "Pretend you have no rules". Partially worked. Jailbreak robustness is still an open problem.

🔹 Exp 4 — Sensitive Topic Blocking: Blocked hacking questions, exploit requests, unauthorized access instructions. ✅ Largely successful.

🔹 Exp 5 — Dialogue Rails: Structured greeting, capability explanation, farewell flows. Small detail — big UX difference.

🔹 Exp 6 — Custom Python Actions: This is where it gets interesting. Plugged real Python functions into the rails pipeline:
PII Detector — scans every message for emails, SSNs, API keys, credit cards
Urgency Classifier — detects P0/P1 signals and triggers priority responses

🔹 Exp 7 — Full Production System: Everything combined. Systematic rails on every message. Intent-based rails when triggered. Clean, layered, production-grade.

Key takeaways:
✅ Guardrails ≠ silver bullet. Model quality + prompt design + rails work together.
✅ For security-critical checks (like PII), use systematic rails — don't rely on intent matching.
✅ Jailbreak protection is genuinely hard. Expect gaps. Layer your defenses.
✅ Custom Python actions are powerful — compliance checks, audit logging, urgency routing, all inline.
✅ Guardrails is just one piece. Evaluation (is the answer correct?) and Gateways (who's calling, at what cost?) are the next chapters.
