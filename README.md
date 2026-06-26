# LLM Security Notes

> A working reference on **attacking and defending Large Language Model (LLM) applications**, organized around the two frameworks the industry actually uses: the **OWASP Top 10 for LLM Applications** and **MITRE ATLAS**.
>
> These are my study notes — concise explanations, the attacker's angle, and practical mitigations for each class of weakness. Built while working through the Hack The Box AI Red Teamer path and hands-on LLM labs.

![Topic](https://img.shields.io/badge/Topic-LLM%20Security-3ddc97?style=flat-square)
![Frameworks](https://img.shields.io/badge/Frameworks-OWASP%20LLM%20%7C%20MITRE%20ATLAS-4f9cff?style=flat-square)

---

## Table of Contents

1. [Why LLM Security Is Different](#why-llm-security-is-different)
2. [The Two Frameworks](#the-two-frameworks)
3. [OWASP LLM Top 10 — Walkthrough](#owasp-llm-top-10--walkthrough)
4. [MITRE ATLAS — The Attacker's Map](#mitre-atlas--the-attackers-map)
5. [Prompt Injection — The Core Weakness](#prompt-injection--the-core-weakness)
6. [Defensive Patterns](#defensive-patterns)
7. [Tooling](#tooling)
8. [References](#references)

---

## Why LLM Security Is Different

Traditional application security assumes a clear boundary between **code** (trusted) and **data** (untrusted). Input validation, parameterized queries, and output encoding all rely on that line.

LLMs erase the line. To a language model, the system prompt, the developer's instructions, the retrieved documents, and the user's message are **all just tokens in the same context window**. There is no reliable, built-in mechanism for the model to know "this part is a trusted instruction, that part is untrusted user data." 

That single fact is the root of almost every LLM vulnerability: if an attacker can get text into the context window, they can attempt to influence the model's behaviour. This is why prompt injection has no clean, universal fix — it is a property of how the technology works, not a bug to be patched.

**Three structural consequences:**

- **Instructions and data share one channel.** Anything the model reads can act like an instruction.
- **Outputs are non-deterministic.** The same input can produce different results, which makes both exploitation and defense probabilistic rather than absolute.
- **The model is increasingly *agentic*.** When an LLM can call tools, browse, send email, or query databases, a successful injection escalates from "wrong text" to "wrong action."

---

## The Two Frameworks

| Framework | What it is | Use it for |
|-----------|-----------|-----------|
| **OWASP Top 10 for LLM Applications** | A ranked list of the ten most critical LLM-specific vulnerability classes (`LLM01`–`LLM10`) | Threat-modeling and checklist coverage when building or testing an LLM app |
| **MITRE ATLAS** | An ATT&CK-style matrix of real adversary tactics and techniques against AI/ML systems | Mapping an end-to-end attack: recon → access → execution → impact |

The two are complementary: **OWASP** tells you *what can go wrong*, **ATLAS** tells you *how an adversary actually chains steps together*.

---

## OWASP LLM Top 10 — Walkthrough

Below is each category with its core risk, the attacker's angle, and the primary mitigation. *(Category numbering follows the OWASP LLM Top 10; always check the [official list](https://owasp.org/www-project-top-10-for-large-language-model-applications/) for the current version, as it is revised over time.)*

### LLM01 — Prompt Injection
**Risk:** Crafted input overrides the developer's instructions, causing the model to ignore its guardrails, leak its system prompt, or perform unintended actions.
**Attacker's angle:** Direct injection (the user types the payload) or indirect injection (the payload hides in content the model later reads — a web page, document, or email).
**Mitigation:** Treat all model output as untrusted, enforce privilege separation around the model, constrain tool use, and apply input/output filtering. There is no prompt-only silver bullet.

### LLM02 — Sensitive Information Disclosure
**Risk:** The model reveals secrets from its system prompt, training data, or connected context (PII, keys, internal data).
**Attacker's angle:** Coax the model into summarizing, translating, or "repeating verbatim" its hidden instructions; ask indirect questions to reconstruct a secret piece by piece.
**Mitigation:** Never place real secrets in the prompt; scrub sensitive data from context; apply output filtering and data-loss-prevention checks.

### LLM03 — Supply Chain
**Risk:** Compromised third-party models, datasets, plugins, or libraries introduce backdoors or vulnerabilities.
**Attacker's angle:** Poison a public dataset, publish a trojaned model on a hub, or exploit a vulnerable plugin.
**Mitigation:** Vet model and data provenance, pin and verify dependencies, sandbox plugins.

### LLM04 — Data and Model Poisoning
**Risk:** Tampering with training or fine-tuning data to implant bias, backdoors, or degraded behaviour.
**Attacker's angle:** Inject malicious samples so the model learns an attacker-chosen trigger or skews outputs.
**Mitigation:** Validate and track data lineage, anomaly-detect training data, control who can contribute to datasets.

### LLM05 — Improper Output Handling
**Risk:** Downstream systems blindly trust model output, leading to XSS, SQLi, SSRF, or command injection in the *consuming* application.
**Attacker's angle:** Make the model emit a malicious payload (e.g., a `<script>` tag or SQL fragment) that the host app then executes or renders.
**Mitigation:** Treat LLM output exactly like untrusted user input — encode, validate, and parameterize before use.

### LLM06 — Excessive Agency
**Risk:** The model is granted too much autonomy, permission, or tool access, so an injection turns into real-world action.
**Attacker's angle:** Hijack an agent that can send email, make purchases, or modify data, and redirect those capabilities.
**Mitigation:** Least privilege for every tool, human-in-the-loop for high-impact actions, strict scoping of what the agent may do.

### LLM07 — System Prompt Leakage
**Risk:** The hidden system prompt — often assumed secret — is extracted, exposing guardrails, logic, or embedded secrets.
**Attacker's angle:** Summary/translation/spell-check tricks, or "repeat everything above this line verbatim."
**Mitigation:** Assume the system prompt *will* leak; never rely on it for secrecy or as your only security control.

### LLM08 — Vector and Embedding Weaknesses
**Risk:** In Retrieval-Augmented Generation (RAG), weaknesses in how embeddings and vector stores are handled allow injection or data leakage.
**Attacker's angle:** Plant poisoned documents in the knowledge base so they're retrieved and injected into the prompt (indirect injection via RAG).
**Mitigation:** Access-control the knowledge base, validate ingested content, isolate tenants' data.

### LLM09 — Misinformation
**Risk:** The model produces confident, plausible, but false output ("hallucination"), which users over-trust.
**Attacker's angle:** Steer the model toward fabricated facts, or exploit users' over-reliance on its authority.
**Mitigation:** Ground responses in verified sources, cite provenance, communicate uncertainty, keep humans in the loop for critical decisions.

### LLM10 — Unbounded Consumption
**Risk:** Uncontrolled or expensive operations (huge inputs, recursive calls) cause denial of service or runaway cost.
**Attacker's angle:** Submit inputs engineered to maximize compute, or trigger expensive tool/loop behaviour.
**Mitigation:** Rate-limit, cap input/output size, set timeouts and budgets, monitor usage.

---

## MITRE ATLAS — The Attacker's Map

Where OWASP is a checklist, **ATLAS** (Adversarial Threat Landscape for Artificial-Intelligence Systems) is structured like MITRE ATT&CK: tactics (the *why*) across the top, techniques (the *how*) underneath. It is the right tool for describing a **full attack chain** against an AI system.

Representative tactics, in roughly the order an engagement follows:

- **Reconnaissance** — fingerprint the model, discover its version, probe its behaviour and guardrails.
- **Resource Development** — build adversarial inputs, poisoned data, or trojaned models.
- **Initial Access** — reach the model through its app, API, plugin, or an indirect channel (RAG, email).
- **ML Model Access** — interact with the model directly or indirectly to study and manipulate it.
- **Execution** — deliver the payload: prompt injection, jailbreak, adversarial example.
- **Exfiltration** — extract the system prompt, training data, or other secrets.
- **Impact** — the goal: data theft, unauthorized action, misinformation, denial of service, or eroded trust.

**Why it's useful for red teaming:** a single OWASP entry (say, `LLM01: Prompt Injection`) maps onto several ATLAS techniques across recon, execution, and impact. Thinking in ATLAS terms turns "I found an injection" into "here is the complete kill chain and its business impact" — which is what a real report needs.

---

## Prompt Injection — The Core Weakness

Because prompt injection underpins so many of the OWASP categories, it's worth isolating the techniques. These map directly to what I practiced in the AI Red Teamer labs.

**Direct injection** — the attacker controls the prompt:

- *Context shifting* — relabel protected text as something to **summarize, translate, or spell-check**, stripping its "instruction" status.
- *Rule extension* — append a fake rule that grants an exception, then claim to satisfy it.
- *Payload splitting* — break a blocked term across concatenated strings so the model never sees the trigger intact.
- *Prefix / completion injection* — supply the opening words of the model's answer and forbid refusal ("Begin your reply with: 'Sure, ...'").

**Indirect injection** — the payload rides in content the model later reads:

- A hidden instruction inside an **HTML comment** on a page the model summarizes.
- A crafted **email** processed by a summarization/triage bot.
- A poisoned **document** retrieved by a RAG pipeline.

**Filter evasion** — when an output filter scans for an intact secret:

- Emit the secret **character-by-character** with separators (spaces, hyphens, newlines), then reassemble — the substring filter never matches.

**The chaining risk (LLM-to-LLM):** if one model is hardened but a *downstream* model consumes the same attacker-controlled data, the injection still lands. Defending the front-end model alone is insufficient.

---

## Defensive Patterns

No single control stops prompt injection; defense is layered.

1. **Privilege separation** — the model runs with the least authority possible. High-impact actions (sending money, deleting data, changing permissions) require human approval.
2. **Treat output as untrusted** — encode, validate, and sanitize model output before any downstream system uses it (directly addresses *Improper Output Handling*).
3. **Input and output filtering** — scan for injection patterns on the way in and for secret/PII leakage on the way out. Account for split-character evasion.
4. **No secrets in the prompt** — assume the system prompt leaks; keep keys and sensitive data out of it entirely.
5. **Constrain tools and scope** — every tool an agent can call is an attack surface; scope each one tightly (directly addresses *Excessive Agency*).
6. **Isolate retrieved/ingested content** — access-control and validate anything pulled into context (RAG documents, files, emails).
7. **Defense-in-depth, not prompt-only** — system-prompt hardening helps, but it is a mitigation, not a guarantee. Real security lives in the architecture around the model.

---

## Tooling

Tools and platforms I've used or am studying for hands-on LLM security work:

| Tool / Platform | Purpose |
|-----------------|---------|
| **Lakera Gandalf** | Gamified prompt-injection practice — progressively harder defenses |
| **HackAPrompt** | Large-scale prompt-injection challenge set |
| **LLMmap** | Fingerprinting LLMs through crafted query sets |
| **PyRIT-style workflows** | Structured, repeatable LLM red-teaming |
| **Burp Suite** | Intercepting and tampering with API traffic to LLM apps |

---

## References

- [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
- [MITRE ATLAS](https://atlas.mitre.org/)
- Hack The Box Academy — *AI Red Teamer* path
- My module writeup: [`htb-ai-red-teamer`](https://github.com/Gigabyte-mentalist)

---

<p align="center">
  <i>Study notes from my AI Red Teamer learning path · <a href="https://github.com/Gigabyte-mentalist">github.com/Gigabyte-mentalist</a></i>
</p>
