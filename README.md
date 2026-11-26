# 🧠 Life-OS

**Build your own AI coach with Claude and Notion: a "second brain" that remembers your goals, briefs you every morning, reviews your week and keeps you on track — for years.**

This is the template of the system I use to steer a 10-year plan (career change into IT and cybersecurity, finances, projects). Everything personal has been removed; what remains is the structure, the prompts and the lessons learned.

> 🇫🇷 Construisez votre propre coach IA avec Claude et Notion. Les guides sont en français.

```mermaid
flowchart LR
    U((You, by voice)) <--> C[Claude app]
    C <--> N[(Notion: the memory)]
    C <--> G[Google Calendar / Gmail / Drive]
    S[Scheduled tasks] --> C
    S -->|push notifications| U
    N --- M[Agent manual: who you are, rules, tone]
```

## The idea in one paragraph

An AI assistant forgets everything between conversations. Life-OS gives it a **permanent memory in Notion** (your profile, vision, roadmap, journal, projects) and an **agent manual** it reads first, so every session continues the same relationship. **Scheduled tasks** make it come to you: morning briefing, weekly review, news watch, job radar. **You talk by voice**; it files everything.

## What's inside

| Folder | Content |
|---|---|
| [`docs/01-principes.md`](docs/01-principes.md) | The rules that make it work and keep it safe |
| [`docs/02-mise-en-place.md`](docs/02-mise-en-place.md) | Step-by-step setup (about 1 hour) |
| [`docs/03-lecons.md`](docs/03-lecons.md) | What I learned building and using it |
| [`notion/structure.md`](notion/structure.md) | The pages and databases to create, with their properties |
| [`prompts/`](prompts/) | The intake questionnaire, the agent manual template, and the prompts of every scheduled task |

## What it is not

- Not magic: it only knows what is in Notion, and the scheduled tasks need the right connectors.
- Not autonomous with your money or your reputation: it drafts, you send. It never pays, never posts, never deletes without an explicit yes.
- Not a therapist or a financial adviser. It can point to professionals and to support lines.

---

**Author:** Antoine Ricci — Systems & Network Technician in training · AI × cybersecurity · [GitHub](https://github.com/t800lostinhumanity-svg) · [LinkedIn](https://www.linkedin.com/in/antoine-ricci-389471452/) · Content under CC BY 4.0
