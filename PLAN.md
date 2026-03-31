# GymAI Agent — Imperial Gym Belgrade

## Features

**Onboarding**
- Chat kviz: ime, visina, kilaža (auto BMI), nivo, povrede/zdravlje, cilj, dana/ned, lokacija
- TOS prihvatanje + disclaimer
- Opus generiše prvi weekly plan
- 30-day trial start
- Drop-off: nastavlja gde stao, podseća posle 24h

**Workout Session**
- Jutarnja poruka sa listom vežbi, user može da menja/dodaje
- Po vežbi: slika sprave + lokacija + video Imperial trenera + target sa progressionom
- Dugmići: [Log Set] [Sprava zauzeta] [Skip] [Zameni vežbu]
- Log Set UX: inline buttons 5-100kg, zatim reps, back dugme, poruka se edituje po setu
- Rest timer: agent čeka, ne blokira
- Nestao usred treninga: posle X minuta pita "Gotov?" [Da/Ne], zapisuje sa timestampom
- Promenio težinu: slobodan tekst ("stavio sam 55kg"), agent zapisuje stvarnu
- Sprava zauzeta: alternativna vežba sa slikom i videom
- Superset podrška: vežba A + vežba B naizmenično
- Kasni između vežbi: blago "izlera" (po nag settings)
- RPE feedback između setova: [Lako / OK / Teško]
- Post-workout summary: volumen, porast vs prošla sesija

**Progress Tracking**
- Težine po vežbi kroz vreme
- Telesna težina (weekly prompt)
- Broj poseta
- Vizuelni prikaz (grafovi)
- Nutrition: kalorije i makrosi

**Proaktivne poruke**
- Workout reminder dan pre
- Inactivity nudge posle X dana
- Streak tracking
- Nag settings: low/medium/high po članu
- Nema poruka pre 08:00 i posle 21:00

**Class Booking**
- Raspored časova (oba lokacija)
- Rezervacija mesta, waiting list
- Post-class follow-up, upsell sledećeg časa
- Zna koji trener predaje koji čas

**Suplementi**
- Zna šta ima u gym-u, cene, na stanju
- Preporučuje na osnovu ciljeva

**Subscription**
- Trial expiry: dan 25 stats, dan 28 reminder, dan 30 zadnji dan, dan 31+ redirect na recepciju
- Expired = agent ne odgovara

**Admin Panel**
- CRUD: sprave (foto, lokacija), vežbe (video, kontraindikacije, alternative), časovi, treneri + smene, suplementi
- Member management (aktivacija/deaktivacija)
- Analitika: aktivni useri, sesije, conversions
- Mobile-friendly

**Učenje iz feedbacka**
- Implicitno: skipuje vežbu → uklanja, smanjuje težinu → targetuje niže
- Eksplicitno: periodično "Kako ti ide plan?"
- Ne menja plan posle jedne sesije — treba 2-3 signala

**Gamification**
- Streaks, badges, milestones
- Gym-wide mesečni izazov, leaderboard
- Referral: dovedi prijatelja → mesec besplatno

**Ostalo**
- Deload detekcija posle 4-6 nedelja
- Home workout backup (bez sprava)
- Warm-up protokol pre sesije
- Zna koji treneri su na smeni

---

## Agent Rules

**Hard Rules (nikad override)**
1. Disclaimer na svakom početku sesije
2. Nema compound težina bez 3+ prethodnih logova
3. Auto-exclude vežbe kontraindicirane za povrede člana
4. Max weight increase: +2.5kg upper, +5kg lower
5. Bol tokom sesije → stop + trener na smeni
6. Expired subscription → ne odgovara
7. Nema medicinskih saveta, nema specifičnih doza suplemenata

**Progressive Overload Pravila**
- Beginner: +5-10% ili +1-2 repa nedeljno
- Intermediate: povećaj kada 3×12 @ RPE <8 dva uzastopna puta
- Advanced: micro-load +2.5%, 3 nedelje progresija + 1 deload
- Deload trigger: 3+ propuštene sesije ili konstantan umor

**LLM Routing**
- Haiku: set logging, booking, FAQ, reminders, nutrition parsing, dugmić responses
- Opus: plan generation, plan adaptation, injury assessment, complex coaching, progress summaries

**Agent Identitet**
- Ime: TBD (istražiti)
- Srpski primarni, "ti"
- Profesionalan ali opušten, direktan
- Pozicioniran kao "AI asistent" ne "AI lični trener"

---

## Kanali
- WhatsApp Business API + Telegram Bot + Viber Bot
- Isti member, isti podaci, bilo koji kanal

## Stack
- n8n + OpenClaw + Claude Haiku/Opus + Supabase + Next.js admin
- gym_id na svim tabelama (white-label ready)
- RAG za gym-specific podatke (raspored, sprave, treneri), system prompt za coaching logiku
