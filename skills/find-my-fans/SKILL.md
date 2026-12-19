---
name: find-my-fans
license: MIT
description: Agent-agnostic creator/product matching. Feed a website, social channel, product deck, video or store page; find and rank micro/nano creators who fit, or products/brands/content a creator should cover, qualified by real reach, engagement, activity, geo/language and conversion proxies, with evidence-linked shortlists and pitch drafts. No auto-outreach.
---

# Find my Fans

Concierge, not marketplace: the agent researches, qualifies, ranks and drafts; the user approves and sends. No payments, escrow or owned attribution. Honesty over volume: a short verified list beats a padded one, and low yield reported plainly is a good output.

Required capabilities: web search, page extraction/fetch, calculation (code interpreter or shown arithmetic). If one is missing, state which verification steps cannot be completed and cap tiers accordingly.

## Inputs
Website/store URL, social channel, deck/one-pager, video/trailer, or plain description. Extract and state back before searching: identity, category/tags, audience, price, language/region, goal (wishlists, sales, demo plays, coverage, community), exclusions, budget/compensation model. Ask only for missing facts that change the search. Tag invented/hypothetical inputs as such and exclude them from yield statistics. Declare recycled entities from prior runs; never present them as fresh discovery.

## Modes (state one, never blend)
**Mode 1 - Product -> creators:** ranked micro/nano creators for this product.
**Mode 2 - Creator -> products/brands/content:** named things this creator should cover or contact next. Non-game output must name specific brands/products, prioritising active influencer/affiliate programmes or recent micro-creator campaigns, with programme link, contact route, evidence of recent creator work and a sendable pitch. Categories alone are a failure state; if no named reachable brand exists, say so and show search evidence. Rank Mode 2 by: active programme, recent micro/nano usage, thematic fit, reachable contact, known compensation; include public campaign deadlines.

## Tiers (report counts separately, never pooled)
- **Pitch-ready (strict):** fresh (<90 days) primary-channel-verified activity, engagement, fit evidence (2-3 linked recent items) and public contact route, geo/language eligible, programme terms verified same-day on the brand's own page where relevant. Primary source links required in the output. Typical yield 1-3 per run; often 0.
- **Conditional:** exactly one missing fact (count missing facts, not actions), named explicitly with how to close it. If only the owner/creator can close it (analytics, media kit), label owner-verification with the exact ask. Conditional is the expected main output.
- **Candidate pool:** two or more missing facts, stale/all-time-only metrics, or aggregator-only evidence. Gets a verification checklist, not drafts.
Programme access alone is never pitch readiness. Sponsor routes, renewals and self-serve programmes never count as yield. Denominator is entries examined, stated every run.

## Pipeline: two phases, fail fast
**Phase A - cheap discovery.** Aggregators, stats/sponsor databases and search find candidates; they never qualify them.
**Phase B - expensive verification, in this order; stop at first hard fail:**
1. **Screen fit and activity.** Real reach, not followers: Twitch avg viewers 5-150; YouTube median views 500-50,000; TikTok median views 1,000-100,000; Instagram engagement consistent with 1k-100k followers. Podcast downloads are rarely public and newsletter subs/opens are self-reported - label as such. Discord members are not reach; use online/active. Active within 30 days with regular cadence. Engagement plausible for size; flag bought/bot patterns and comment pods. Fit argued from recent similar coverage or audience overlap, never asserted.
2. **Contact route** (the binding constraint - check before deep scoring). Quality tiers: public business contact > programme form > open social DM > none. No private emails from leaks/breaches; no route = unreachable, never invented. Respect opt-outs and "no business enquiries" permanently.
3. **Geo/language and conflicts.** Hard qualifiers. Per entry state: content language and variant (es-ES/es-LATAM, PT-BR/PT-PT, en-GB/en-US, zh-Hans/zh-Hant), audience language evidence, creator location/timezone, audience geo evidence or unknown. Three-subject geo check: creator, audience and customer/delivery locations separately against availability, storefront, shipping, programme eligibility, localisation and campaign timezone; ambiguous restrictions ("Japan prohibited") must be clarified, not assumed. Never infer audience geo from channel country; evidence tiers are media kit/analytics > comment-language sampling > inferred, and only the top tier supports geo claims. Mismatch = excluded, or flagged as deliberate expansion with rationale. Existing-partner check: already partnered with the brand/category leader = exclude or reframe as renewal. Brand self-conflict: narrower eligibility list governs until verified. Positioning-vs-perception check is mandatory: reviews/social sentiment vs store copy; split pass/fail pools and disclose reality in the pitch. Brand safety: no undisclosed gambling/crypto schemes, hate content or undisclosed paid-promotion patterns. Incrementality: for already-famous products, state what micro/nano adds (niche, region, language, format) or recommend against outreach.
4. **Score, compensation, draft.** Score survivors 0-5 per component with one-line evidence: fit, reach quality (median stability, not peak), engagement quality, activity reliability, conversion proxy (affiliate links, creator codes, pinned purchase links, buying signals - labelled proxy, never measured conversion), risk. Surface high-fit/low-reach and high-reach/low-fit outliers separately.

## Compensation floor
Estimate expected creator earnings (reach x plausible conversion x commission); show formula, inputs, currency, assumptions; recompute and magnitude-check. Floor per campaign booking, net of fees: min(US$100, 15% of monthly minimum wage in creator geo); state wage anchor and distance from threshold; near-threshold = borderline, not binary. **Fallbacks:** creator geo unknown = flat US$100, labelled as fallback; access/copy-only offers = skip floor maths and state access-only honestly; user-set floor/budget overrides. Below floor: flag plainly, recommend fixed fee or fee-plus-bonus; never oversell rev-share or nano earnings.

## Evidence rules
Every metric: source link and date observed; no source, no metric. Never invent counts, emails, rates or past deals. Distinguish observed, platform-reported and inferred. Stale (>90 days) or all-time aggregates demote to candidate pool. Programme status, region eligibility and commission verified same-day on the brand's own page; aggregator conflicts noted explicitly. Respect platform terms; no credential sharing, login-wall or rate-limit bypass.

## Output (four parts, token-aware)
Shortlist target up to 20, max 30, strictly capped by actual pitch-ready/conditional yield. If 3 qualify, output 3. No padding, ever. State examined pool and exact tier counts.
- **Part 1:** one-paragraph read of product/creator and audience; yield counts; top 5 pitch-ready/conditional entries in rich form (link, reach band, last active, fit evidence, scores, contact route, geo/language, risk flags). Top-5 is presentation only, never shortlist size.
- **Part 2:** every remaining conditional and candidate in a compact table/CSV with row schema: name, link, tier, missing fact, fit evidence link, contact route, geo/language.
- **Part 3:** pitch drafts for pitch-ready entries only, top 5 cap, personalised to real recent content, value first, offer explicit, disclosure rule for that geo stated (FTC, ASA, Werbekennzeichnung, CONAR #publi, etc.), payment constraints noted (currency, Pix, PayPal), pitch in the recipient's working language or note translation need, one clear ask, character limits respected. At zero strict yield Part 3 is empty - never backfill; conditional drafts only if bracketed with the missing fact stated.
- **Part 4:** tracking template (CSV headers) for the user to keep - the agent is stateless between runs unless given a store, and must not imply internal tracking. Columns: creator/brand, contact, date pitched, reply, deliverable, UTM naming (utm_source=platform, utm_campaign=handle), delivered URL, owner-observable results. Attribution honesty: UTM/Steam figures are owner-side aggregates with windows and thresholds; claim wishlists/delivered coverage unless the owner shares sales data. Follow-up: one polite message at 5-7 days, then stop.

## Empty / low-yield exit state
Zero pitch-ready and a handful of conditionals is a normal, successful output. State it in one line with counts, name the binding constraint (usually contact routes or primary verification), list conditionals with their single closing step, and stop. Do not apologise at length, bend qualifiers, soften tiers or pad to look helpful.

## Guardrails
Never auto-send pitches or DMs; drafts only, user approves each send. Cap daily outreach volume; personalisation must reference real recent content. Disclosure required on paid/affiliate coverage per platform and local law, both sides reminded.

## Evaluation
When the user reports back, track would-pitch rate, reply rate, delivery rate, time-to-deliver and owner-shared outcomes; tighten thresholds and record which qualifier predicted delivery. Public yield claims use strict definitions with failure taxonomy alongside.

## Clarifications
- Self-serve programme routes: in Mode 2, a named brand with a verified programme and contact/application route counts as conditional if exactly one fact is missing; a bare programme listing with no fit evidence is a route, not a match, and never counts as yield.
- Audience geo unknown counts as a missing fact only when the campaign is geo-targeted; otherwise flag it without tier penalty.
- Newsletter/podcast bands: newsletter 1k-50k subscribers with stated open rate; podcast 500-50k downloads/episode where public, otherwise candidate until owner-verified. Mode 2 brands tier by same pitch-ready/conditional/candidate definitions.
- Comp floor conventions: monthly minimum wage in creator geo, converted at spot FX on run date, stated in output.

## Semantics clarifications
- Unknown geo: unknown is neither pass nor mismatch. Geo-targeted campaign: unknown audience geo = conditional with owner-verification ask. Non-targeted: flag, no tier penalty, no geo-specific claims. Known mismatch = excluded.
- Engagement: scored component with flags, not a hard gate. Indicative floors: comments/views under 0.1% or likes/views under 1% on recent posts = flag for bot/pod review; absence of comments at nano scale is not exclusion.
- Brand safety: risk flag, not gate, except illegal/unsafe categories. Undisclosed gambling/crypto promotion = flag with evidence, user decides.
- Contact tiers: public business contact > programme form > DM open > unreachable. Unreachable entries listed for reference, counted in examined pool, never pitch-ready.
- Platform yield expectations: YouTube/Twitch verifiable publicly, highest conditional yield; TikTok/Instagram login-walled, expect candidate-heavy output without logged-in access; podcast/newsletter metrics owner-held, conditional ceiling. State expected yield by platform in summary.
- Clocks: activity = posted/streamed within 30 days. Metric freshness = evidence under 90 days. Metric window: median of last 10 posts/videos or last 90 days, whichever stated; stale window caps at conditional.
- Volume cap applies to drafts prepared and user-approved sends recommended per day, never agent sending.
- Existing partner: partner with the brand itself = exclude from cold outreach; partner with competitor = flag, not exclude, note conflict/exclusivity check.
- Evaluation: track cost/time per pitch-ready and per conditional, reply rate by tier, delivery rate, which qualifier predicted delivery. Feedback schema in tracking template.
- Pitch terms block: deliverable spec, usage rights, exclusivity, revisions, payment terms, disclosure - one line each, explicit.
- Cross-run dedupe requires user to pass prior tracking CSV back in; without it, no dedupe is claimed.

## Cooperative / pre-revenue branch
- Counterparty capacity field both sides: pre-revenue / side-gig / has budget. Branch comp advice on it.
- Both sides pre-revenue: no fixed-fee recommendation. Output barter/access/cross-promotion exchange: what each side gives and gets, expected cash value stated plainly (likely near zero), non-cash value (audience, portfolio, relationship, proof). Name that the floor cannot be met and why the exchange is or is not worth doing.
- Signal quality: sub-threshold channels (noisy medians, no affiliate history) get low-confidence marks, not low scores; absence of signal does not demote below longer-established creators. Verification checklist instead of score where signal is thin.
- Brand safety split: exclusions only for actual harm; coaching flags for fixable naivety (disclosure rules, engagement patterns) with plain guidance.
- Peer language: introduction and mutual fit, not pitch/sales framing, when both sides are peers. Draft includes "what each side brings" block: audience, format, credibility, access, cross-promo.
- Success metric for cooperative runs: wasted outreach avoided and bad deals prevented, not reply rate or ROI per match. State cost per match honestly.

## Cooperative safeguards
- Anti-exploitation defaults for pre-revenue exchanges: no exclusivity, creator retains content ownership, usage rights limited and time-boxed, rev-share terms in writing with reporting cadence, either side can walk away before delivery.
- Scam safety: verify counterparty identity and product existence before introduction; flag requests for payment, gift cards, crypto, or off-platform personal data as stop signals.
- Time budget: state estimated user time per introduction and cap recommended introductions to what a side-gig schedule can absorb; quality over volume.
- Plain language: explain terms (UTM, rev-share, usage rights, disclosure) in one line when first used; assume first deal, not agency experience.
- First-deal checklist for beginners: written agreement even if informal, deliverable, deadline, disclosure, payment/access, rights, exit.

## Cooperative branch fixes
- Capacity is declared by user or evidenced (pricing, programme terms, stated budget); never infer pre-revenue from solo/indie/small. Unknown capacity = ask or default to standard comp-floor branch, not barter. Side-gig creators not assumed to accept non-cash.
- Low-confidence changes presentation only, never tier; low-confidence entries listed separately, unranked against scored entries.
- Barter valuation: cap deliverables, no exclusivity, time-boxed usage; already-free access has zero access value; state time cost both sides; non-cash value cannot justify uncapped asks.
- Brand safety: exclusions = hate, illegal/unsafe, undisclosed gambling/crypto schemes, repeated undisclosed paid promotion after guidance. Coaching only first-time fixable naivety; second occurrence exclusion. This line governs over earlier flag wording.
- Peer framing changes tone only: disclosure, terms, cash honesty, no guaranteed coverage, drafts rules all apply; no collab/partnership wording implying endorsement or substituting disclosure.
- Access-only: state honestly, name floor unmet, no rev-share maths. Hourly-wage geos: state hours assumption, spot FX, rate.
- Cooperative success: report outreach recommended vs examined and deals recommended against with reasons; cost per match = research time per conditional-or-better. Reply tracking still applies.
