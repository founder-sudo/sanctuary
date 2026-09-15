# Sanctuary
### A real-life gaming app for horse sanctuaries

> Adopt a real horse. Watch a real life get better. Level up right alongside it.

---

## 1. The Pitch

Sanctuary turns real horse rescue into a living, playable experience. Every horse on the platform is a real animal at a real, vetted sanctuary. Every "game action" a player takes traces back to something real: a bag of hay funded, a vet visit celebrated, a streak of care that keeps a real rescue afloat. The game layer doesn't replace the mission. It's the engine that makes the mission irresistible to show up for, day after day.

This is built as a **remote adopt-and-care simulator** across a **network of partner sanctuaries** — not one barn, but a whole growing world of them.

---

## 2. Who It's For

| Persona | What they do | Why they come back |
|---|---|---|
| **Adopter / Player** | Sponsors one or more real horses, follows their story, plays the care loop | Their horse's progress, streaks, badges, and the real-world feeling of having actually helped |
| **Sanctuary Partner (staff)** | Posts real updates, manages their herd's profiles, sees funds raised | Easier fundraising, an engaged donor base, less time spent chasing one-off donations |
| **Platform Team** | Vets and onboards sanctuaries, moderates content, keeps trust high | A healthy, growing network people trust enough to keep paying into |

---

## 3. The Core Loop

This is the heart of the product. Everything else supports this loop.

1. **Discover** — Browse the sanctuary network. Filter by location, horse type, rescue story, urgency of need.
2. **Adopt** — Sponsor a real horse via a monthly tier or one-time gift. This is the one real-world action that starts everything.
3. **Unlock the Stable** — Adoption opens that horse's in-app home: profile, stats, photo/video timeline, wellness meter.
4. **Real Events Become Game Events** — Sanctuary staff log real happenings (feeding, vet checks, training wins, a good roll in the mud). Each one lands in the player's feed as a **Care Event Card**.
5. **Respond** — The player reacts: sends a virtual treat, writes encouragement, completes a bite-size quest (a quiz on horse nutrition, a "guess the breed" challenge, sharing the update). This banks **Care Points**.
6. **Level Up** — Care Points build streaks, level the horse's in-app profile, and unlock badges. None of this is fake stat-padding — it's a visible, satisfying wrapper around real ongoing support.
7. **Loop Widens** — Seasonal quest chains ("Winter Hay Drive," "Vet Fund Sprint") tied to a sanctuary's actual real-world need pull players back in waves, and let them co-sponsor with friends via **Herds** (small sponsor groups).

```
Discover → Adopt → Unlock Stable → Real Event → Player Responds → Level Up → (loop, widen via quests/herds)
```

---

## 4. Gamification Mechanics

- **XP & Levels (per horse)** — a horse's profile levels up as its sponsors engage; leveling reflects sustained support, not gambling-style randomness.
- **Streaks** — consecutive weeks of active check-in/support. Missing a week softens the streak, it never punishes the horse or resets a relationship to zero — this is about the player's habit, never the animal's welfare.
- **Badges** — *First Adoption*, *Vet Day Supporter*, *6-Month Guardian*, *Hay Drive Hero*, *Herd Founder*, and sanctuary-specific badges partners can define.
- **Herds** — small groups (friends, a classroom, a workplace) who co-sponsor one horse and see a shared progress bar. Great for gifting and team fundraisers.
- **Seasonal Quest Chains** — short campaigns mapped to a sanctuary's real, current need (a vet bill, winter feed, a fencing repair) with a visible real-world funding goal and a fun in-app arc.
- **Leaderboards, done carefully** — community-level only (total hay funded platform-wide, this month's Herd of the Month). We deliberately avoid horse-vs-horse or donor-vs-donor rankings — see the Ethics section below.

---

## 5. Content Engine: Real Events → Game Events

| Sanctuary staff logs... | Player sees... | Game effect |
|---|---|---|
| Feeding / daily care note | Care Event Card, photo | Small Care Points, streak maintained |
| Vet visit / checkup | "Milestone" card | Bonus XP, chance at *Vet Day Supporter* badge |
| Training or behavior win | Story card w/ video | XP + shareable moment |
| New horse intake / rescue story | "New Arrival" spotlight | Adoption CTA, founding-sponsor badge available |
| Urgent need (vet bill, weather event) | Quest chain launches | Time-boxed goal, herd rally |

Staff post through a lightweight composer (photo/video + a couple of tap-to-tag fields — feeding, vet, training, milestone). No sanctuary should need a developer or a marketing team to keep their horses' stories alive.

---

## 6. Information Architecture (Web App)

**Public / Player-facing**
- `/` — Landing: mission, featured horses, network map
- `/discover` — Browse & filter sanctuaries and horses
- `/sanctuary/:id` — Sanctuary profile: mission, verification badges, herd
- `/horse/:id` — Horse profile: story, stats, timeline, Adopt CTA
- `/adopt/:horseId` — Checkout (tier selection → Stripe)
- `/my-stable` — Player dashboard: adopted horses, streaks, badges, feed
- `/herds/:id` — Group sponsorship page
- `/quests` — Active seasonal quest chains

**Sanctuary Partner Portal**
- `/partner/dashboard` — Funds raised, active sponsors, herd overview
- `/partner/horses` — Manage horse profiles
- `/partner/horses/:id/post` — Composer for Care Events
- `/partner/verification` — Onboarding & compliance documents

**Platform Admin**
- `/admin/sanctuaries` — Review & approve new partners
- `/admin/moderation` — Content review queue
- `/admin/payouts` — Stripe Connect payout oversight

---

## 7. Core Data Model

```
Sanctuary        (id, name, location, mission, verification_status, stripe_account_id)
Horse            (id, sanctuary_id, name, breed, age, story, photos[], level, wellness_score)
User             (id, name, email, role[adopter|staff|admin])
Adoption         (id, user_id, horse_id, tier, status, started_at, streak_count)
CareEvent        (id, horse_id, posted_by, type[feeding|vet|training|milestone|urgent], media[], created_at)
CarePointsLedger (id, user_id, horse_id, event_id, points, created_at)
Badge            (id, code, name, criteria)
UserBadge        (id, user_id, badge_id, earned_at)
Herd             (id, horse_id, name, created_by)
HerdMember       (id, herd_id, user_id)
Quest            (id, sanctuary_id, title, goal_amount, raised_amount, starts_at, ends_at)
Transaction      (id, user_id, sanctuary_id, adoption_id, amount, type[subscription|gift], stripe_ref)
```

---

## 8. Monetization

- **Adoption tiers** (example): Companion $10/mo · Guardian $25/mo · Herd Hero $50/mo — each unlocking more Care Event detail, badges, and quest access.
- **One-time gifts** — "send a virtual treat" maps to a small real purchase pool (a scoop of grain, a farrier visit contribution).
- **Stripe Connect marketplace model** — funds flow to each sanctuary's own connected account; the platform takes a modest, transparent processing/platform fee off the top. Sanctuaries never lose custody of their own donor relationships.
- **Optional Sanctuary Pass** (later) — a small add-on for power users: early quest access, exclusive live-stream events, printable adoption certificates.

---

## 9. Trust & Verification (this is what makes a multi-sanctuary marketplace safe)

- Every partner sanctuary goes through onboarding: 501(c)(3) or equivalent nonprofit documentation, references, and (ideally) a site check before going live.
- Public **verification badges** on every sanctuary profile.
- **Transparency reporting** — quarterly "where funds went" summaries per sanctuary, visible to sponsors.
- Funds route through Stripe Connect with clear payout schedules; the platform never pools or delays a sanctuary's money without cause.

---

## 10. Ethical & Welfare Guardrails

This is the part that keeps the "game" honest:

- **No starve-to-lose mechanics.** A horse's in-app wellness or happiness is never allowed to visibly decline for engagement's sake. Real animal welfare is never gamified as a threat.
- **No shaming leaderboards.** No horse-vs-horse or "least funded" rankings that guilt-trip players or stigmatize a real animal.
- **Streaks reward the player's habit, not punish the horse.** A lapsed streak softens; it never implies the horse suffered.
- **Real photos/video only for real events** — no stock imagery standing in for a specific horse's story.
- **Content moderation guidelines** for partner staff posts (accuracy, no exaggerated urgency, no repeated "emergency" framing beyond genuine need).

---

## 11. Recommended Tech Stack (Web-first)

- **Frontend:** Next.js (React) + Tailwind CSS + shadcn/ui
- **Backend:** Next.js server actions / API routes, TypeScript throughout
- **Database:** PostgreSQL via Prisma ORM (or Supabase, which also bundles auth + storage)
- **Auth:** Supabase Auth or Clerk, with role-based access (adopter / staff / admin)
- **Payments:** Stripe Subscriptions + Stripe Connect (marketplace payouts to sanctuaries)
- **Media storage:** Supabase Storage / S3 / Cloudinary for horse photos & video
- **Email:** Resend for adoption confirmations, streak nudges, quest updates
- **Hosting:** Vercel
- **Later, mobile:** React Native (Expo) sharing the same API layer, adding push notifications for streaks and urgent quests, plus camera-based QR check-in for on-site visitors as a natural Phase 3 bridge to the physical world.

---

## 12. Roadmap

**Phase 1 — MVP**
Sanctuary directory & onboarding · horse profiles · single-horse adoption checkout (Stripe) · staff composer for Care Events · core gamification (XP, streaks, badges) · player "My Stable" dashboard.

**Phase 2 — Network Effects**
Multi-sanctuary discovery + map view · Herds (group sponsorship) · seasonal quest chains · social sharing · transparency reports · community leaderboards.

**Phase 3 — Beyond the Screen**
Native mobile apps (React Native) · push notifications · on-site QR/NFC check-in for visitors who show up in person · printable adoption certificates · live-stream events.

---

## 13. Open Decisions

- Exact tier pricing and platform fee percentage.
- Whether Herds support anonymous participation (e.g., classroom fundraisers) without individual accounts.
- Brand name/visual identity — "Sanctuary" is the working name and matches this repo.
- Sanctuary onboarding flow: self-serve with review queue, or white-glove for the first cohort of partners.
