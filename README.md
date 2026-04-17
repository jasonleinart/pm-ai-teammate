# PM AI Teammate — Starter Kit

**From the talk:** *I Know Kung Fu: A Practitioner's Guide to AI That Actually Works*
PMI Great Lakes Spring Symposium 2026 | Jason Leinart

---

## What This Is

A starter kit for building an AI thinking partner for project management. Not a list of prompts. A system that loads your project context and enforces cognitive collaboration in every interaction.

Three tiers. Start with Tier 1 on Monday. Upgrade when you're ready.

| Tier | What It Is | Setup Time | IT Approval |
|------|-----------|------------|-------------|
| **Tier 1** | Three text files you paste into any AI tool | 10 min | None |
| **Tier 2** | Custom GPT or Gemini Gem with persistent instructions | 30-60 min | Depends on org |
| **Tier 3** | Claude Code with structured skills and local file access | 1-2 hours | Minimal |

---

## The Three Modes

Every AI interaction falls into one of three modes. Two create dependency. One builds capability.

**Oracle** — Ask, get answer, paste. No learning. No judgment development. Research shows default chatbot behavior produces confirmatory evidence with discovery rates 5x lower than unbiased sampling.

**Offload** — Hand it off entirely. Output looks professional but you can't defend it. AI-generated expert work loses 95% of head-to-head matchups against human expert work.

**Cognitive Collaboration** — Think together. You bring context and judgment. AI brings breadth and challenge. Professionals using this mode achieved 85% accuracy vs 75% without AI. Same technology, different workflow.

---

## Quick Start (Tier 1)

1. Open `tier-1/behavioral.md` and paste it at the start of any AI conversation
2. Open `tier-1/project-context-template.md`, fill in your project details, paste it after the behavioral instructions
3. Pick one prompt from `tier-1/prompts/` that matches what you're working on
4. Run it. Notice how different it feels from "just asking ChatGPT"

That's it. Do this for two weeks before upgrading.

---

## Folder Structure

```
pm-ai-teammate/
├── README.md                          # You are here
├── research/                          # Papers cited in the talk (PDFs)
├── tier-1/                            # Copy-paste into any AI tool
│   ├── behavioral.md                  # Paste first — sets collaboration mode
│   ├── project-context-template.md    # Fill in your project details
│   └── prompts/                       # Five PM scenario prompts
│       ├── risk.md
│       ├── status.md
│       ├── stakeholder.md
│       ├── change.md
│       └── retro.md
├── tier-2/                            # Custom GPT / Gemini Gem setup
│   └── instructions.md               # Full instructions for GPT or Gem config
└── tier-3/                            # Claude Code (local, full implementation)
    └── .claude/
        ├── CLAUDE.md                  # Behavioral layer
        └── skills/                    # Five PM skills
            ├── risk/SKILL.md
            ├── status/SKILL.md
            ├── stakeholder/SKILL.md
            ├── change/SKILL.md
            └── retro/SKILL.md
```

---

## Research

Six studies inform the Three Modes framework. PDFs are in the `research/` folder.

| Paper | Authors | Finding | PDF |
|-------|---------|---------|-----|
| From Tool to Teammate | Dell'Acqua et al. | Teammate framing: 85% accuracy vs 75% control | [PDF](research/from-tool-to-teammate-dellacqua-2025.pdf) |
| How AI Impacts Skill Formation | Shen & Tamkin (Anthropic) | 6 interaction patterns; 3 preserve learning (65-86%), 3 destroy it (24-39%) | [PDF](research/how-ai-impacts-skill-formation-shen-tamkin-2026.pdf) |
| Sycophantic AI and Belief Distortion | Batista & Griffiths | Default chatbot: discovery rates 5x lower than unbiased sampling | [PDF](research/sycophantic-ai-belief-distortion-batista-griffiths-2026.pdf) |
| Project APE: AI vs Expert Work | Social Catalyst Lab | AI win rate: 4.7% against peer-reviewed human work | [PDF](research/towards-science-ai-agent-reliability-rabanser-2026.pdf) |
| Reliability of LLMs as Medical Assistants | Bean et al. (Nature Medicine) | LLM accuracy 94.9% standalone, drops below 34.5% with real users | [PDF](research/reliability-of-llms-medical-assistants-bean-2026.pdf) |
| Your Brain on ChatGPT | Kosmyna et al. | LLM offload reduces neural connectivity during cognitive tasks | [PDF](research/your-brain-on-chatgpt-kosmyna-2025.pdf) |
| Towards a Science of AI Agent Reliability | Rabanser et al. | Reliability gains lag behind capability gains across 14 frontier models | [PDF](research/towards-science-ai-agent-reliability-rabanser-2026.pdf) |

---

## The Self-Diagnostic

After every AI interaction, ask yourself:

> Is AI clearing space for me to think harder?
> Or filling the space where my thinking should be?

---

## License

The starter kit materials (behavioral instructions, prompts, skills) are free to use and adapt. Research papers are subject to their respective publishers' terms.

---

Jason Leinart | [jasonleinart.com](https://jasonleinart.com) | Three Horizons LLC
