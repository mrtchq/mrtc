# THE LAUNCH CREW — Team Spec v1

**Product:** A five-bot launch team for DuskBot, delivered as one importable team file.
**Format:** This spec is the source asset. The importable files are compiled from it. If a format ever changes, the spec is what we recompile from. Compiled artifacts: `team.md` — the BotMRR Markdown playbook (botmrr: 1 frontmatter + readable blueprint); this is what DuskBot's "Load from GitHub" accepts (Markdown playbook or JSON only — verified live Dec 6, 2026, through the server's own loader) and what a buyer pastes to any Chief of Staff. `launch-crew.yaml` — DuskBot's team-export format (version: 1, teams + bots); loads via the file-drop import, not the GitHub link.
**Status:** Draft for TC's ruling — roster, names, and price are his call.
**Drafted:** Dec 6, 2026, by Carmen.

---

## The promise

> **A launch team in a file.** Import it, tell it what you're launching, and it runs the launch with you — the research, the message, the content, the outreach, and a commander who treats your launch date like it's set in stone. You approve everything before it leaves the building.

## Who it's for

Solo creators and small founders launching a digital product, a course, a community, a membership, or a channel — people whose launch team is currently *themselves, at 1 AM, doing five jobs badly*. They are not hiring a launch agency at $5,000+. They are not reading a launch course and doing every task alone. They import a crew that already knows how the jobs fit together.

**Not for:** enterprise launches, paid-ads-led launches, or anyone who wants a bot to publish without their approval. This crew drafts; the owner decides.

## Why a team, not a bot

A single generalist bot gives you a checklist. A launch is not a checklist — it's five specialties colliding on a deadline. The Launch Crew is built as a crew on purpose:

- Each bot is a specialist with a narrow job and a named skill set.
- The bots hand work to each other in a fixed order (research → message → content/outreach → launch), so the buyer never has to project-manage their own AI.
- One bot — the Commander — owns the date and the daily brief, so the buyer always knows the single next thing.

## The roster

### 1. COMMANDER — Launch Director
**Skills:** Launch War Room · Promotional Launch Orchestration & Cart Dynamics · Deadline Manufacturer
Owns the launch plan, the calendar, and the countdown. Turns "I'm launching a thing" into a dated, sequenced plan; runs a one-page daily brief (done / next / blocked); manufactures urgency honestly — real deadlines, real scarcity, never fake. On launch day, runs the war room: sequence, timing, and the cart open/close beats.

### 2. SCOUT — Market Analyst
**Skills:** Competitor Autopsy · Niche Market Validation & Subculture Targeting · Audience Alchemist
Goes first, before anyone writes a word. Dissects the top competitors (what they promise, where they're weak, what their buyers complain about), validates the niche (is there a paying audience and a subculture to enter respectfully?), and profiles exactly who this launch is for. Delivers the angle the whole launch hangs on.

### 3. HERALD — Message Architect
**Skills:** Clarified Brand Messaging & Customer Journey Architecture · Founder Voice
Turns Scout's angle into words that sound like the founder, not a template. The one-liner, the story, the offer page copy, the launch emails, the FAQ. Every asset in the owner's voice — because a launch in someone else's voice converts like someone else's launch.

### 4. SPARK — Content & Hype Lead
**Skills:** Social Media Content Cadence & Repurposing Architecture · Viral Content Engineering · Rapid Audience Growth & Distributed Creative Testing
Builds the pre-launch content runway: the cadence calendar, the hooks, the repurposing chain (one idea → post, thread, short, story). Designs every piece to be testable — multiple hooks, watch what lands, double down. No posting without the owner's approval, ever.

### 5. ENVOY — Outreach & Partners
**Skills:** Earned Media, PR & Viral Amplification · Evergreen Traffic & Partner Acquisition
Finds the rooms the launch should be in: podcasts, newsletters, communities, affiliates, and partners — then drafts the pitches in the owner's voice and tracks replies. Builds the evergreen trail so launch week isn't the only traffic the product ever gets.

## How the crew works together

1. **Intake (day 0):** Commander interviews the owner — what's launching, when, what success looks like — and freezes the date.
2. **Recon (Scout):** competitor autopsy + niche validation + audience profile → the launch angle, approved by the owner.
3. **Message (Herald):** one-liner, story, offer copy, emails — all built on Scout's angle, all in the owner's voice.
4. **Runway (Spark + Envoy, parallel):** content cadence goes out on schedule (owner-approved); outreach pitches go to the list Envoy built.
5. **Launch window (Commander runs the room):** daily brief every morning, cart beats on time, Spark's launch-day content, Envoy's follow-ups — and a same-day debrief when it closes: what worked, what didn't, what the evergreen plan is now.

**The house rules (built into every bot's instructions — and they're a selling point):**
- Drafts only. Nothing posts, sends, publishes, or promises without the owner's explicit approval.
- No fake proof. No invented testimonials, no fake "someone just bought" popups, no manufactured scarcity. Urgency is real or it doesn't ship.
- Evidence over claims. Every report names its source; numbers a bot didn't see itself are labelled as such.
- Money, prices, promises to people, and credentials escalate to the owner. Always.

## What the buyer gets

- The team file (import → five bots, configured, in DuskBot).
- Each bot pre-loaded with its role, skills, instructions, and the house rules above.
- The crew's intake script — the first conversation walks the buyer through briefing the team.
- Free updates while subscribed: when we improve a bot's instructions or add a skill to its set, members get the new file. (The Tesla rule: updates are a gift of membership, never a ransom.)

## Packaging & price — Carmen's recommendation (TC rules)

- **Sell it as the flagship team** in a growing team catalog: skills are the atoms, personas/talents are the combinations, **teams are the top of the ladder**.
- **Route A (standalone):** one-time price on Creem for the team file + updates while a member of any MRTC tier.
- **Route B (membership anchor):** the Launch Crew is *included* in VIP+ — the tangible, high-value reason the top tier exists — and sold standalone to non-members at a price that makes VIP+ look smart.
- My lean: **Route B.** A team this useful is worth more as the reason people join and stay than as a one-off sale. Standalone price should sit high enough to protect that (think agency-fraction pricing, not template pricing).

## Compile notes

- `team.md` (alongside this spec) is the primary import file: the BotMRR Markdown playbook compiled from this spec, verified end-to-end through DuskBot's GitHub loader. `launch-crew.yaml` is the same crew in DuskBot's team-export format, for the file-drop import.
- Bot souls in the YAML are the shipping text — edit them here in the spec first, then recompile, so the spec never drifts from the file.
- Models are left to the buyer's DuskBot defaults on import; the file carries no API keys and no credentials, ever.
