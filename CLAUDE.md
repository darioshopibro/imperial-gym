## GLAVNO PRAVILO

## Project Map — Gde je šta

**NE TRAŽI grep-om. Pogledaj ovde prvo.**

### Root
```
CLAUDE.md          — ovo
TODO.md            — aktivni task-ovi
```

### `.claude/skills/` — Skills za ovaj projekat
```
research/                  — Web + YouTube istraživanje
grill-me/                  — Stress-test planova i arhitekture
solve/                     — Problem solving + rangiranje rešenja
deep-research/             — Enterprise-grade research sa citatima
openclaw/                  — Buildovanje OpenClaw agenata i skill-ova
content-strategy/          — Content planiranje i strategija
SKILL-ENGINEERING-GUIDE.md — Pravila za kreiranje/editovanje skill-ova
SKILL-EVALUATION.md        — Evaluacija skill kvaliteta
```

---

# About Me

**Dario Acimovic** - AI Automation Engineer iz Beograda

- 7 godina iskustva u developmentu, radio za agencije u USA i Nemačkoj
- Co-founder Adsgun (Shopify app u app store-u)
- Fiverr profil: 200+ reviews, 5.0 rating
- Specijalizacija: n8n workflows, AI agenti, voice agenti (Vapi, Retell AI), chatbots
- Pravim OpenClaw asistente za klijente (open-source AI assistant za WhatsApp, Telegram, Discord)
- Radio za brendove sa $50-100k/day prometom

## Tech Stack
**AI & Automation:** n8n, OpenClaw, OpenAI, Claude, Vapi, Retell AI, LangChain, Make, Zapier
**Backend:** Node.js, Python, Supabase, PostgreSQL, REST APIs, webhooks
**Frontend:** React, Next.js, TypeScript, JavaScript
**Hosting:** n8n Cloud, self-hosted n8n (VPS/Docker), Vercel, Railway, Supabase

---

# Project: GymAI Agent — Imperial Gym Belgrade

## Šta gradimo

Personalni AI agent za **Imperial Gym** u Beogradu — proof of concept koji, kada se dokaže, postaje white-label SaaS za druge teretane.

**Vlasnik/klijent:** Stephen-ov otac je vlasnik Imperial Gym-a.
**Go-to-market strategija:** Gradi se za Imperial prvo → dokaži → produktizuj kao pretplatu za ostale teretane.

## Imperial Gym — Bitni detalji

**2 lokacije u Novom Beogradu:**
- Lokacija 1: Bulevar Maršala Tolbuhina 34a (Blok 8 / Paviljoni)
- Lokacija 2: Omladinskih brigada 98/IV (unutar The One Center, Blok 64)

**Radno vreme:** Pon–Pet 6:00–22:30 | Sub 8:00–21:00 | Ned 10:00–21:00

**Oprema:** Technogym i Hammer Strength, 20+ sprava

**Časovi:** Pilates, Power Pilates, Hatha Yoga, Zumba, TBW, Body Form, Les Mills Body Combat, Les Mills Body Pump

**Ostalo:**
- Višestruki dobitnik nagrade "Fitness Club of the Year"
- FitPass partner
- ~nekoliko hiljada članova na obe lokacije
- **Nema postojećeg management softvera** — ovaj AI agent je njihov prvi digitalni alat

**Kontakt i prisustvo:**
- Web: imperial-gym.rs
- Instagram: @imperial_gym_nbg (~5.472 pratilaca)
- Tel: +381 64 222 2846
- Email: imperialgymnbg@gmail.com
- Prosečna cena članarine u Beogradu: ~4.400 RSD/mesec (~€37)

## Tržišni kontekst

- **Primarni jezik:** Srpski
- **Dominantne platforme:** Viber i WhatsApp (bez potrebe za download-om aplikacije)
- **Konkurencija:** Nema AI rešenja za teretane u Srbiji — first-mover prilika na srpskom/balkanskom tržištu

## Strategija i scope

**WhatsApp/Viber-first** pristup — ceo member lifecycle:
1. Lead capture (novi kontakti)
2. Booking (rezervacija časova)
3. Coaching (AI trening saveti)
4. Retention (zadržavanje članova)

**Dugoročni cilj:** White-label pretplata za ostale teretane u regionu.

## Business Model

**Premium AI Coach add-on:** $10/mesec po članu, on top of regular gym membership. Opt-in.

**Šta dobijaju:** workout planovi, nutrition guidance, accountability, booking, itd.

**Finansijski potencijal (Imperial Gym):**
- 200 članova opt-in = $2,000/mesec
- 20–30% od ~2,000 članova (400–600) = $4,000–6,000/mesec
- AI operating costs ~$300–400/mesec → marža 90%+

**Faze:**
- Phase 1: Dokaži model na Imperial Gym-u
- Phase 2: Produktizuj i prodaj ostalim teretanama kao white-label pretplatu

---

## Research Rule

**When user asks to research something online, ALWAYS do BOTH:**

1. **Web Search** - Use WebSearch tool for docs, blogs, Stack Overflow
2. **YouTube Search** - Use `python3 .claude/skills/research/scripts/research.py "query"`

**Trigger phrases:**
- "research this", "check online", "search online"
- "look up how", "how is this usually done"
- "find out how", "what's the best way to"
- "find tutorials on", "how do others do this"

**Process:**
1. WebSearch: `"topic + relevant keywords"`
2. YouTube: `python3 .claude/skills/research/scripts/research.py "topic"`
3. If a video looks highly relevant, get transcript: `python3 .claude/skills/research/scripts/transcript.py "URL"`
4. Summarize findings from BOTH sources

---

## Problem Solving Rule (Auto-Trigger)

**ALWAYS auto-trigger this when:**
- There's an error, bug, or problem to solve
- Comparing multiple approaches/options
- User asks "how should we...", "what's the best way...", "which option..."
- Debugging something that's not working
- Deciding between solutions

**Process:**
1. Define problem in one sentence
2. Research solutions using research skill
3. List 3-5 options found
4. Score each option (1-10): Effort, Reliability, Maintainability, Fit
5. Rank and recommend ONE

---

## Grill Me Rule (Auto-Trigger)

**ALWAYS auto-trigger when:**
- User says "grill me", "stress test this", "challenge this plan"
- User presents a plan or design and wants validation
- User asks "is this a good approach?", "what am I missing?"

**Process:** Interview relentlessly about every aspect until shared understanding.

---

## Pattern Detection Rule

**When you notice the user doing the same type of task 3+ times, suggest:**
> "I notice we keep doing [X]. Want me to create a skill for this so it's faster next time?"

---

## Skill Engineering Rule

**OBAVEZNO pročitaj PRE bilo kakve izmene skill-ova:**
`.claude/skills/SKILL-ENGINEERING-GUIDE.md`

**Trigger:**
- Kreiranje novog skill-a
- Editovanje postojećeg skill-a
- Dodavanje reference fajlova
- Refaktorisanje skill strukture

**Ključna pravila (ukratko):**
- SKILL.md < 500 tokena
- Name + Description su NAJVAŽNIJI (Claude koristi samo to za trigger)
- Dodatni kontekst ide u `reference/` folder
- Ne objašnjavaj ono što Claude već zna
- Uključi primere input/output
