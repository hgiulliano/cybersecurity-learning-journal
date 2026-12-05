# 🤖 AI & LLM Security — Analysis Framework

Study notes examining security vulnerabilities in Large Language Models, tool-using agents, and automated software pipelines.

---

## 🔬 Vulnerability & Paper Review Template

Each note in this directory breaks down an attack class, standard, or research paper using five questions:

1. **Trust Boundary:** Where does trusted instruction end and untrusted external data begin (e.g., system prompt vs. repository README, issue body, or tool output)?
2. **Injection Vector:** How does the adversarial payload reach the model's context window (direct user input vs. indirect retrieval)?
3. **Agent Capabilities & Blast Radius:** What tools, APIs, or permissions does the LLM have access to (code execution, file writes, CI/CD secrets, external network calls)?
4. **Failure Mode:** What happens when the attack succeeds (data exfiltration, unauthorized PR approval, command execution, or guardrail bypass)?
5. **Defensive Controls:** What architectural mitigations reduce risk (privilege separation, deterministic validation, output sanitization, or human-in-the-loop gates)?

---

## 📚 Core References Tracked

- **OWASP Top 10 for LLM Applications** (focusing on `LLM01: Prompt Injection`, `LLM02: Insecure Output Handling`, and `LLM08: Excessive Agency`).
- **Indirect Prompt Injection (IPI)** threat models in coding assistants and CI/CD automation.
