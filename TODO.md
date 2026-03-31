# TODO — GymAI Agent

## Sesija 2 — Foundation

- [ ] Supabase schema — sve tabele (members, workout_plans, sessions, set_logs, equipment, exercises, classes, trainers, supplements...)
- [ ] `.env` kompletirati (Supabase ključevi dodati ✅, Anthropic ✅, Telegram ✅)
- [ ] Telegram bot echo test — prima poruku, odgovara
- [ ] Python/Node.js projekat setup (package.json ili requirements.txt)
- [ ] Anthropic SDK + Supabase SDK instalirati
- [ ] Webhook server (FastAPI ili Express) — prima Telegram webhooks

## Sesija 3 — Onboarding Flow

- [ ] Onboarding state machine — pamti gde je user stao
- [ ] Kviz flow (8 pitanja kroz Telegram buttons)
- [ ] Member profil kreiranje u Supabase
- [ ] TOS prihvatanje + disclaimer
- [ ] Trial start (30 dana)
- [ ] Opus generiše prvi workout plan

## Sesija 4 — Workout Session Flow

- [ ] Jutarnja poruka sa listom vežbi
- [ ] Per-vežba poruka (slika + lokacija + video + target)
- [ ] Log Set UX (inline buttons 5-100kg → reps → edituje poruku)
- [ ] Progressive overload logika (prošli put vs danas)
- [ ] Sprava zauzeta → alternativa
- [ ] Skip / Zameni vežbu
- [ ] Nestao usred treninga → "Gotov?" flow
- [ ] Post-workout summary

## Sesija 5 — Agent Intelligence

- [ ] System prompt (coaching pravila, progressive overload sa brojevima, program templates)
- [ ] RAG knowledge fajlovi (gym-info, equipment, classes, trainers, supplements, faq)
- [ ] Haiku/Sonnet/Opus routing logika
- [ ] Učenje iz feedbacka (implicitno + eksplicitno)

## Sesija 6 — Proaktivne Poruke

- [ ] Workout reminder (dan pre)
- [ ] Inactivity nudge (X dana bez sesije)
- [ ] Trial expiry flow (dan 25, 28, 30, 31+)
- [ ] Nag settings po useru (low/medium/high)
- [ ] Smart timing (ne pre 08:00, ne posle 21:00)

## Sesija 7 — Class Booking + Suplementi

- [ ] Raspored časova u bazi
- [ ] Rezervacija mesta, waiting list
- [ ] Post-class follow-up
- [ ] Supplement preporuke

## Sesija 8 — Progress + Gamification

- [ ] Visual progress (grafovi)
- [ ] Nutrition tracking
- [ ] Streaks, badges, milestones
- [ ] Referral sistem

## Sesija 9 — Admin Panel

- [ ] Next.js admin panel
- [ ] CRUD sprave, vežbe, časovi, treneri, suplementi
- [ ] Member management
- [ ] Analitika

## Sesija 10 — Polish + Deploy

- [ ] WhatsApp Business API integracija
- [ ] Viber Bot integracija
- [ ] Error handling, edge cases
- [ ] Deploy na Railway/VPS
- [ ] Test sa prvim korisnicima
