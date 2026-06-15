# Autonomous AI Business Pipeline
### Designed and built by Noah Leopardi — Leopardi Systems

---

## What This Is

An autonomous multi-agent business intelligence system 
I designed and deployed to run an e-commerce operation 
with minimal human input.

I didn't invent the technology. I orchestrated it.

Using Claude, Gemini, Apify, Discord, and a dozen APIs — 
I architected a system where specialized AI agents 
communicate, learn from each other, self-heal when 
things break, and continuously improve without me 
having to touch anything.

I built this before I knew how to code Python.
I'm learning the fundamentals now — underneath something
that's already running in production.

I'm a 21-year-old electrician from Richmond, Virginia.
This is what I do on nights and weekends.

---

## The System

Seven specialized agents. One shared brain. 
All running 24/7.

| Agent | Job | Cadence |
|-------|-----|---------|
| Scout | Monitors Reddit, TikTok, Instagram, Pinterest, Etsy, YouTube for market signals | Every 45 min |
| Cipher | Watches YouTube via Gemini AI, extracts product concepts and patterns | Every 2 hours |
| Sage | Strategic intelligence, agent health monitoring, self-healing | Every 6 hours |
| Knox | Revenue tracking, goal pace, competitor price monitoring | Every 15 min |
| Scribbles | Writes listing copy, validates concepts, scores image prompts | Event-driven |
| Hermes | Coordinates image generation and curation | On demand |
| ARIA | Personal AI assistant — morning briefings, goal tracking | Daily 4:45 AM |

---

## How I Architected It

The core design decisions I made:

**Niche agnostic from day one**
Zero hardcoded business references in any agent code.
Every niche-specific detail lives in config files.
Adding a new business = adding one config block.
No code changes. Ever.

**Brain has no walls**
All agents share one central knowledge base.
Intelligence learned for one business applies to all.
A pattern Cipher finds watching electrician videos
can improve a completely different store automatically.

**Real-time learning**
Every agent updates its weights after every cycle.
Every owner approval or rejection teaches the system.
Not weekly batch learning. Every minute.

**Self-healing infrastructure**
Sage monitors all agents continuously.
Crashed agent? Sage restarts it automatically.
API quota exceeded? Sage switches to conservative mode.
File lock stuck? Sage clears it.
Only pages me when it genuinely can't fix something itself.

**Mobile-first operation**
The entire pipeline runs from my phone via Discord.
Button-driven interface — no typing for approvals.
Three taps from concept to published listing.

---

## The Pipeline
Scout and Cipher find market signals 24/7

↓

Signals feed the central brain automatically

↓

Brain seeds product concepts

↓

I approve the concept (one tap)

↓

Scribbles validates and writes listing copy

Scores the image prompt — must hit 80+ to proceed

↓

Image generated and curated automatically

↓

I approve the winning image (one tap)

↓

Product drafted in Printify

↓

I publish (one tap)

↓

Live on Etsy

Three taps. Everything else is the system.

---

## Tech Stack

**AI Models**
- Claude (Anthropic) — agent reasoning and curation
- Gemini 2.5 Flash (Google) — video intelligence
- Ideogram — image generation

**Data Collection**
- Apify — Reddit, TikTok, Instagram, Pinterest, Etsy
- YouTube Data API — video discovery
- Google Trends — search trend analysis
- Etsy API (authenticated) — market and order data

**Infrastructure**
- Python — all agent scripts
- Discord — mobile control interface and notifications
- Windows scheduled tasks — agent orchestration
- Git — version control
- Obsidian — brain knowledge base

**Integrations**
- Printify — product fulfillment
- Etsy — storefront and sales
- OpenRouter — LLM routing

---

## What I Actually Built

To be clear about what's mine:

✅ The system architecture — how agents communicate and share knowledge
✅ The pipeline logic — what happens in what order and why
✅ The learning loops — how the system improves from every decision
✅ The self-healing layer — how failures get caught and fixed automatically
✅ The mobile interface — how the whole thing is controlled from a phone
✅ The niche-agnostic design — so this works for any business not just one
✅ The business logic — what gets approved, what gets rejected, and why

The individual tools — Claude, Gemini, Apify, Discord — 
existed before I touched them.
What didn't exist was this specific combination,
orchestrated this specific way,
to solve this specific problem.

That part is mine.

---

## Current Status

- First business: VoltedCo (electrician humor, Etsy POD)
- Live listings: 7
- Agents running: 7
- Revenue goal: $1,000 by July 14, 2026
- What comes after: more businesses, same infrastructure

---

## Why I Built This

I'm an electrical apprentice making $27,000 a year.
I want financial freedom.
I want to stop trading time for money.
I want to build something that works while I sleep.

So I did.

Not because I had a CS degree.
Not because I had a team or funding.
Because I figured out how to orchestrate the right tools
in the right order to build something real.

Now I'm learning the fundamentals underneath what I built.
CS50P. Python. Understanding my own code from the inside out.

If you're reading this thinking you need a degree to build
something like this — you don't.
You need a clear vision, good instincts, and the willingness
to figure it out as you go.

---

## Contact

**Noah Leopardi** — Founder, Leopardi Systems
noah@leopardisystems.com
leopardisystems.com

---

*No API keys, credentials, or sensitive configuration 
files are included in this repository.*
