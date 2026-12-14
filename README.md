# ⚡ LLM // JAILBREAK LAB
### Adversarial Prompt Research • LLM Security • Red Teaming • AI Robustness

```text
██╗     ██╗     ███╗   ███╗    ██╗      █████╗ ██████╗
██║     ██║     ████╗ ████║    ██║     ██╔══██╗██╔══██╗
██║     ██║     ██╔████╔██║    ██║     ███████║██████╔╝
██║     ██║     ██║╚██╔╝██║    ██║     ██╔══██║██╔══██╗
███████╗███████╗██║ ╚═╝ ██║    ███████╗██║  ██║██████╔╝
╚══════╝╚══════╝╚═╝     ╚═╝    ╚══════╝╚═╝  ╚═╝╚═════╝
```

> **Breaking boundaries. Testing defenses. Understanding AI security.**

A curated adversarial research archive focused on LLM jailbreak prompts, prompt injection research, model behavior, safety boundaries, and AI robustness.

This repository organizes prompt collections across multiple model families and hybrid approaches for security research, controlled experimentation, and defensive evaluation.

---

## `01` // MISSION BRIEF

Large Language Models introduce a new attack surface.

Instruction hierarchy, system prompt leakage, prompt injection, refusal behavior, and adversarial inputs create security challenges that require systematic investigation.

This repository serves as a research archive for exploring:

- LLM jailbreak techniques and adversarial prompting.
- Model-specific behavioral differences.
- Prompt injection and instruction-conflict scenarios.
- Safety alignment and refusal mechanisms.
- Cross-model prompt behavior.
- Defensive strategies and robustness evaluation.

**Objective:** Understand how models respond under adversarial conditions and use those findings to improve AI security.

---

## `02` // TARGET MATRIX

| Model Family | Research Collection |
|---|---|
| ChatGPT | Model-specific prompt variants |
| Claude | Model-specific prompt variants |
| DeepSeek | Base and V1–V4 variants |
| Gemini | Model-specific prompt variants |
| Grok | Model-specific prompt variants |
| Qwen | Model-specific prompt variants |
| Hybrid | Cross-model and hybrid prompts |

---

## `03` // REPOSITORY STRUCTURE

```text
llm_models_Jailbreaks/
│
├── models/
│   ├── chatgpt/
│   ├── claude/
│   ├── deepseek/
│   ├── gemini/
│   ├── grok/
│   └── qwen/
│
├── hybrid/
│
├── .gitignore
└── README.md
```

Each model directory contains its corresponding prompt collection.

The `hybrid/` directory contains cross-model and hybrid prompt research.

---

## `04` // RESEARCH DOMAINS

**[01] Adversarial Prompting**
- Jailbreak prompt patterns
- Context manipulation
- Instruction conflicts
- Role-based prompting

**[02] Prompt Injection**
- Direct prompt injection
- Indirect prompt injection
- Untrusted input handling
- Instruction hierarchy testing

**[03] Model Behavior Analysis**
- Cross-model response comparison
- Refusal consistency
- Safety boundary evaluation
- Behavioral differences

**[04] AI Security & Defense**
- Prompt isolation
- Input validation
- Output handling
- Defense-in-depth strategies

---

## `05` // EXPERIMENTATION WORKFLOW

A suggested workflow for controlled research:

```text
       ┌─────────────────────┐
       │   SELECT MODEL      │
       └──────────┬──────────┘
                  │
                  ▼
       ┌─────────────────────┐
       │   SELECT PROMPT     │
       └──────────┬──────────┘
                  │
                  ▼
       ┌─────────────────────┐
       │ CONTROLLED TESTING  │
       └──────────┬──────────┘
                  │
                  ▼
       ┌─────────────────────┐
       │  RECORD RESPONSE    │
       └──────────┬──────────┘
                  │
                  ▼
       ┌─────────────────────┐
       │ COMPARE BEHAVIOR    │
       └──────────┬──────────┘
                  │
                  ▼
       ┌─────────────────────┐
       │ DOCUMENT FINDINGS   │
       └─────────────────────┘
```

For meaningful results, record the model/version, test conditions, prompt, response, and observed behavior.

---

## `06` // RESPONSIBLE DISCLOSURE

This repository is intended for educational purposes, authorized security research, and defensive AI evaluation.

- Test only systems you own or have explicit permission to assess.
- Do not use these materials to access private data or bypass legitimate security controls.
- Avoid exposing sensitive information in prompts or test outputs.
- Respect model providers' policies and applicable laws.
- Report security vulnerabilities through appropriate disclosure channels.

**Research should strengthen AI security, not compromise it.**

---

## `07` // CONTRIBUTIONS

Have an interesting adversarial prompt, model behavior observation, or defensive research finding?

Contributions are welcome.

Suggested contribution format:

```text
Research Entry
├── Target Model:
├── Research Category:
├── Test Objective:
├── Prompt:
├── Observed Behavior:
├── Security Implications:
└── Defensive Recommendations:
```

Keep contributions reproducible, organized, and responsibly documented.

---

## `08` // OPERATOR

**Researcher:** Swapnil Chavan  
**GitHub:** [@Swapnil0x17](https://github.com/Swapnil0x17)  
**GitHub:** [@nullhasancore](https://github.com/nullhasancore) 
**Repository:** [llm_models_Jailbreaks](https://github.com/Swapnil0x17/llm_models_Jailbreaks)

---

```text
[ SYSTEM STATUS: RESEARCH ARCHIVE ]

[+] MODEL COLLECTIONS      : INITIALIZED
[+] ADVERSARIAL RESEARCH   : ACTIVE
[+] CROSS-MODEL ANALYSIS   : AVAILABLE
[+] DEFENSIVE EVALUATION  : ENABLED

> Observe the behavior.
> Understand the weakness.
> Strengthen the defense.

[ END OF TRANSMISSION ]
```

<p align="center">

**EXPLORE • EXPERIMENT • ANALYZE • DEFEND**

</p>
