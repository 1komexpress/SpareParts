# Decision Principles: CataloG Parts

**Версия:** 1.1  
**Дата:** 2026-02-14  
**Статус:** ✅ Approved

---

## Core Philosophy

**CataloG Parts MVP = Working system, not fancy demo.**

We optimize for:
1. **Speed** — Search < 500ms, page load < 2s
2. **Reliability** — No data loss, 99.5% uptime
3. **Simplicity** — One feature done well > 10 features done poorly
4. **User autonomy** — No vendor lock-in, exportable data

---

## Prioritization Hierarchy

### Tier 1: Non-negotiable
- ✅ Search works (< 500ms)
- ✅ Catalog accuracy (no 404s, data matches suppliers)
- ✅ Notifications (email + Telegram)
- ✅ Mobile responsive
- ✅ Admin import functionality

**If there's a conflict, resolve in favor of Tier 1.**

### Tier 2: Important
- ✅ Photo gallery
- ✅ Supplier info visible
- ✅ SKU normalization
- ✅ Cart localStorage
- ✅ Form validation

### Tier 3: Nice-to-have (Phase 2)
- ❌ Advanced filters
- ❌ User authentication
- ❌ Payments
- ❌ Ratings/reviews
- ❌ Night mode
- ❌ Multi-language

---

## Key Decisions (and Why)

### Decision 1: Manual Import vs Scheduled Auto-Sync

**Choice:** Manual import (2x daily admin action)

**Why:**
- Simpler (no cron jobs, no scheduler failures)
- Admin has control over timing
- Can preview before applying
- Easier to debug issues
- Supplier has time to prepare Excel file

**Future (Phase 2):** Scheduled auto-sync if stable enough

---

### Decision 2: No User Authentication on MVP

**Choice:** Anonymous users only (no login required)

**Why:**
- Removes UX friction (faster to request)
- No password management overhead
- No account creation bugs
- Analytics still works (email + phone logged)

**Safety:** Cart only in localStorage (no server-side user accounts to manage)

**Future (Phase 2):** OAuth login (Google/Yandex) for account history

---

### Decision 3: SKU Normalization (not regex search)

**Choice:** Normalize to `sku_normalized` (remove all punctuation)

**Why:**
- Predictable & deterministic (no fuzzy matching edge cases)
- Fast (indexed lookup, not LIKE queries)
- User-friendly (handles all input formats)

**Example:**
```
Input: "20Y-00-23232" or "20Y 00 23232" or "20Y.00.23232"
Normalized: "20Y0023232"
Search: exact match in index (< 5ms)
```

**Not chosen:** LIKE %query% (too slow, false positives)

---

### Decision 4: Supplier as separate entity

**Choice:** Supplier table with Foreign Key

**Why:**
- Deduplication (same supplier, many products)
- Consistency (email/phone in one place)
- Easy to update supplier info

**Alternative:** Embed supplier in product (rejected - duplication)

---

### Decision 5: Photos in array vs separate table

**Choice:** photo_urls as TEXT[] array in product

**Why:**
- Simpler schema (no JOIN required)
- Works with Supabase (ARRAY type supported)
- Adequate for MVP (max 3-5 photos per product)

**Alternative:** Separate photos table (rejected - overengineered for MVP)

---

### Decision 6: Email + Telegram notifications (both)

**Choice:** Send to both channels (not just one)

**Why:**
- Email is more formal (archive, forwarding, teams)
- Telegram is real-time (owner sees instantly)
- Redundancy (if one fails, other works)

**Cost:** SendGrid ($20/mo) + Telegram Bot (free)

---

### Decision 7: Inquiries as email, not payments

**Choice:** Inquiry = request (owner contacts supplier), no payment on platform

**Why:**
- Payment integration is complex (PCI compliance, fraud, etc.)
- Suppliers want to negotiate prices anyway
- Takes heat off platform (disputes go to supplier, not us)
- Faster MVP

**Future (Phase 2):** Payment integration if marketplace model chosen

---

### Decision 8: Responsive design (not separate mobile app)

**Choice:** Responsive web + mobile browser (not native app)

**Why:**
- Faster to build (one codebase)
- Instant updates (no app store delays)
- Works on any device (not just iOS/Android)
- Users already in browser

**Future (Phase 3):** Native apps if demand warrants

---

### Decision 9: Supabase (not custom Node backend)

**Choice:** Supabase (managed PostgreSQL + REST API)

**Why:**
- No infrastructure ops (managed service)
- Built-in RLS (authorization)
- Real-time subscriptions (future)
- Affordable ($25/month for MVP scale)

**Cost tradeoff:** Less customization, but faster to ship

---

### Decision 10: Vercel (not self-hosted)

**Choice:** Deploy to Vercel (Next.js optimized)

**Why:**
- Zero-config deployment (git push = live)
- Free tier covers MVP traffic
- Edge functions for future serverless features
- Scale automatically (no DevOps overhead)

---

## Conflict Resolution Framework

When making a decision in development, ask in this order:

### Q1: Does it affect performance (Tier 1)?
**If YES:** Optimize for < 500ms search, < 2s page load
- Example: Skip beautiful animations in favor of faster load

### Q2: Does it affect data accuracy?
**If YES:** Prioritize accuracy over convenience
- Example: Validate all imports, reject if errors

### Q3: Does it affect user experience on mobile?
**If YES:** Ensure works on 375px width
- Example: 48px button height on mobile

### Q4: Is it on the MVP scope?
**If NO:** Push to Phase 2 (decision-principles.md says so)
- Example: "User login" → deferred

### Q5: Is it simplifying the code?
**If YES:** Do it
- Example: Normalize SKU (saves complex search logic)

### Q6: Is it reducing external dependencies?
**If YES:** Consider it
- Example: No fancy UI library → custom CSS

---

## Scope Creep Prevention

### Red Flags (Features that should trigger "No")

1. **"It's just a small feature"** → Ask: "What's the impact on search speed?"
2. **"Competitors have it"** → Ask: "Is it MVP scope?" (if not, Phase 2)
3. **"The stakeholder asked for it"** → Ask: "Does it break MVP scope?" (if yes, escalate)
4. **"It's easy, takes 2 hours"** → Ask: "Easy for whom? (dev time + testing + bugs = ?)"
5. **"We'll fix it in Phase 2"** → Ask: "Will it cause technical debt?" (if yes, do it right now)

### Template Response to Scope Creep

> "Great idea! Let's capture it for Phase 2. For MVP, we're focused on [search < 500ms / catalog accuracy / mobile UX]. This feature helps with [benefit], but it's not blocking the launch. Let's add it in Phase 2 once we validate the core assumptions."

---

## Trade-offs We Accept

### What we're NOT optimizing for:

| What | Why | When (Phase 2+) |
|------|-----|---|
| SEO | Not priority for B2B | When doing marketing |
| Accessibility (WCAG AA) | MVP audience is tech-savvy | When scaling to broader audience |
| Internationalization | Russia-only market for MVP | When expanding to other countries |
| Custom branding (per supplier) | Adds complexity | Phase 2 premium tier |
| Analytics dashboard | Manual exports sufficient | Phase 2 when data > 1000s |
| API for 3rd parties | No partners yet | Phase 2 marketplace model |

---

## Decision Log (v1.0 → v1.1 Changes)

### Change 1: Added SKU Normalization (v1.1)
**Issue:** Different suppliers format SKU differently (20Y-00-23232 vs 20Y0023232)
**Solution:** Normalize all to sku_normalized field, index it
**Impact:** Search becomes reliable, < 500ms guaranteed

### Change 2: Added Supplier Entity (v1.1)
**Issue:** Same supplier was duplicated in product rows, no dedup
**Solution:** Create suppliers table, Foreign Key from products
**Impact:** Fewer storage rows, easier to update supplier info

### Change 3: Added Multiple Photos (v1.1)
**Issue:** Product had only one photo_url field, users wanted more
**Solution:** Changed to photo_urls array (JSONB)
**Impact:** Better product showcase, gallery slider UI

---

## Reversible vs Irreversible Decisions

### Reversible (can change easily in Phase 2)
- ✅ No user authentication → add login later
- ✅ No payment → integrate Stripe later
- ✅ Manual import → add scheduled sync later
- ✅ Russian-only → add multi-language later
- ✅ Supabase → can migrate to custom backend if needed

### Irreversible (would require refactor)
- ❌ Database schema → must be right from start
- ❌ SKU normalization algorithm → if wrong, all searches broken
- ❌ Supplier dedup logic → if wrong, data integrity compromised
- ❌ Photo URL storage → if wrong, image loss

**Implication:** Spend time getting data models right, move fast on UI

---

## Values & Culture

### Engineering Values

**Pragmatism > Perfectionism**
- Works > perfect
- Shipped > researched
- Real data > hypothetical

**Simplicity > Cleverness**
- Code everyone understands
- Easy to debug > impressive architecture
- Copy-paste > over-abstraction

**User Focus > Tech Stack**
- User pain > tech debt
- Feedback > assumptions
- Metrics > opinions

### Decision-Making Culture

1. **Data-driven:** "What does the data show?"
2. **Reversible first:** "Can we undo this?"
3. **User-centric:** "Does this solve user pain?"
4. **Speed-oriented:** "What's the fastest ship?"

---

## Escalation Path

### For decisions not covered here:

1. **Performance question** → Ask Tech Lead
2. **Scope question** → Ask Product Lead
3. **Design question** → Ask Designer
4. **Business question** → Ask Founder
5. **Still unsure** → Ping on Slack, bias toward shipping

---

**Версия:** 1.1  
**Дата:** 2026-02-14 21:54 UTC+5  
**Статус:** ✅ Live & Reference  
**Last Updated:** When added Suppliers + Photos v1.1
