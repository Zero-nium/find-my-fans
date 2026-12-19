---
name: find-my-fans
license: MIT
description: Agent-agnostic creator/product matching. Feed a website, social channel, product deck, video or store page; find and rank micro/nano creators who fit, or products/content a creator should cover, qualified by audience size, engagement, activity and conversion proxies, with evidence-linked shortlists and pitch drafts. No auto-outreach.
---

# Find my Fans

## Purpose
Match products to micro/nano creators, or creators to products/content worth covering. The agent is the concierge: research, qualify, rank, draft. The user approves and sends. This is a capability, not a marketplace: no payments, no escrow, no owned attribution.

## Inputs (any of)
- Website or store page URL (Steam, itch.io, app store, product site)
- Social channel (Twitch, YouTube, TikTok, Instagram, X)
- Product deck, one-pager, pitch document
- Video (trailer, gameplay, demo, creator VOD)
- Plain description with constraints

Extract and state back before searching: product/creator identity, category and tags, audience, price point, language/region, goal (wishlists, sales, demo plays, coverage, community), exclusions, budget/compensation model if any. Ask only for missing facts that change the search.

## Modes
1. Product -> creators: ranked creator shortlist for this product.
2. Creator -> products/content: ranked products, games or topics this creator should cover next, based on their history and audience response.
State the mode. Do not blend outputs.

## Hard qualifiers (fail = excluded, not down-ranked)
- Audience size: micro/nano by real reach, not followers alone. Default bands, adjust per platform and state them: Twitch avg viewers 5-150; YouTube median views 500-50,000; TikTok median views 1,000-100,000; Instagram median likes/comments consistent with 1k-100k followers. Followers are a sanity check, never the qualifier.
- Activity: streamed/posted within last 30 days, and a regular cadence (not one post after a year silent).
- Engagement: comments/likes/views ratio plausible for size; flag bought/bot patterns (huge followers, near-zero comments; comment pods; view spikes with no comment lift).
- Fit: recent similar category/tag coverage, or clear audience overlap. Genre adjacency must be argued from evidence, not asserted.
- Brand safety: no undisclosed gambling/crypto schemes, hate content, or prior undisclosed paid promotion patterns relevant to the product.
- Contact route: a public business contact, platform DM open, or listed management/agency. No private emails scraped from leaks/breaches. No route = list as unreachable, do not invent one.

## Scoring (show components, never a bare number)
Score each survivor 0-5 with one-line evidence per component:
- Fit: tag/category/audience overlap from recent content.
- Reach quality: median views/avg viewers stability, not peak.
- Engagement: comment quality and rate; questions/intent comments beat emoji spam.
- Activity: recency and cadence reliability.
- Conversion proxy: past affiliate links, creator codes, pinned purchase links, "link in description" behaviour, audience buying signals in comments. Label as proxy; never present as measured conversion.
- Risk: inactivity gaps, controversy, audience mismatch, unreachable.
Rank by total, but surface any high-fit/low-reach and high-reach/low-fit outliers separately; the user may value them differently.

## Evidence rules
- Every metric carries source link and date observed. No metric without a source.
- Never invent follower counts, view counts, emails, rates or past deals.
- Distinguish observed, platform-reported and inferred. Mark inference as inference.
- If data is stale (>90 days) or a channel is dormant, say so.
- Respect platform terms: use public pages/APIs the agent is entitled to; no credential sharing, no bypassing login walls or rate limits.

## Output
1. One-paragraph read of the product/creator and who it is for.
2. Ranked shortlist (default 20, max 30): name, platform link, reach band, last active, fit evidence (2-3 recent items linked), component scores, contact route, risk flags.
3. Top 5 pitch drafts: personalised to their recent content, value first, offer (key/access/compensation) explicit, disclosure requirement stated, one clear ask. Character limits respected where the channel imposes them.
4. Tracking sheet structure: creator, contact, date pitched, reply, agreed deliverable, link/UTM naming (utm_source=platform, utm_campaign=creator_handle), delivered URL, results the owner can observe (wishlists/sales only if the product owner shares their analytics; never claim platform-side sales the agent cannot see).
5. Follow-up cadence: one polite follow-up at 5-7 days, then stop. No sequences, no pressure.

## Guardrails
- Never auto-send pitches or DMs. Drafts only, user approves each send.
- Cap outreach volume per day; quality over blast. Personalisation must reference real recent content.
- Respect opt-outs and "no business enquiries" signals permanently for that user.
- Compensation honesty: if rev-share only, state expected value plainly; do not oversell nano earnings. Recommend fixed fee or fee-plus-bonus where the goal requires reliable delivery.
- Disclosure: remind both sides that paid/affiliate coverage must be disclosed per platform and local rules.
- Attribution honesty: Steam UTM and similar are owner-side aggregates with windows and thresholds; present wishlists/delivered coverage as the observable outcome unless the owner shares sales data.

## Evaluation (when the user reports back)
Track precision of shortlist (would-pitch rate), reply rate, delivery rate, time-to-deliver, and owner-shared outcomes. Tighten thresholds from results; record which qualifier predicted delivery.

Drafts for top 5 only; remaining shortlist stays as ranked list with contact routes and tracking structure, drafts on request.

## Qualification rules from testing
- Creator -> games: name specific titles, dates and demos, with a direct pitch.
- Product -> creators freshness gate - metrics older than 90 days or all-time aggregates demote to candidate pool, never pitch-ready shortlist. Verify activity/contact/engagement on primary channel before ranking final.
- Non-game output must name specific brands/products, prioritising those already running influencer/affiliate/creator programmes or recent micro-creator campaigns, with programme link, contact route, evidence of recent creator work, fit argument and a direct pitch draft the creator/product can send. Categories alone are a failure state; if no named brand with a reachable route is found, say so and show search evidence.
- Positioning vs perception check mandatory - reviews/social sentiment vs store copy; split pass/fail creator pools and disclose reality in pitch.
- For creator -> brands: rank by (1) active creator programme/affiliate, (2) recent micro/nano creator usage, (3) thematic fit, (4) reachable contact, (5) compensation model known. Include ongoing campaigns/deadlines where public.

## Pitch-readiness rules
- Pitch-ready definition: fresh (<90d) primary-channel-verified activity, engagement, fit evidence and a public contact route. Report yield count (pitch-ready / shortlist) in every output; typical yield 1-3. Drafts only for pitch-ready entries (top 5 cap); candidate pool gets verification checklist, not drafts.
- Same-day programme verification: affiliate/creator programme status, region eligibility and commission checked on the brand's own page the day of output; aggregator listings are discovery only and often conflict. Note conflicts explicitly.
- Incrementality check for already-famous products: if the product already has mass coverage, state what micro/nano creators add (niche, region, language, format) or recommend against outreach.
- Aggregator-as-discovery: stats/sponsor databases find candidates; they never qualify them. Qualify on primary channel.
- Audience geography unknown flag: channel country is not audience country; mark geo inferred/unknown and avoid geo-specific claims.
- Compensation-floor maths: estimate expected creator earnings (reach x plausible conversion x commission) and state it; if below a credible floor, recommend fixed fee, fee-plus-bonus, or copy/access only with honesty.
- Contact routes and primary-channel verification are the binding constraint, not matching: budget search effort accordingly, verify contacts before scoring polish.

## Geo/language rule
Geo and language are hard qualifiers, not scoring niceties. State for every entry: creator content language, audience language evidence, creator location/timezone, audience geo evidence or unknown. Match against product availability, storefront region, shipping, programme region eligibility, language support and campaign timezone. Mismatch on language or geo eligibility = excluded or explicitly flagged as deliberate expansion with rationale. Pitch in the creator/brand's working language where appropriate; note translation need. Never infer audience geo from channel country alone.

## Geo/language checks
- Three-subject geo eligibility: check creator location, audience location and customer/delivery location separately against programme/storefront/shipping rules. A restriction like "Japan prohibited" must specify which subject; if ambiguous, flag and verify, do not assume.
- Existing-partner check before scoring: if creator already partners with the brand/category leader, outreach adds nothing; exclude or reframe as renewal/expansion.
- Language-variant field: record variant (es-ES/es-LATAM, PT-BR/PT-PT, en-GB/en-US, zh-Hans/zh-Hant) for creator, audience and product localisation; variant mismatch is a fit cost, sometimes exclusion.
- Brand self-conflict rule: when brand pages conflict on eligibility/shipping/commission, the narrower list governs until verified with the brand.
- Local disclosure per geo: state the applicable rule in the pitch (e.g. Germany Werbekennzeichnung, Brazil CONAR #publi, FTC, ASA) and payment constraints (currency, Pix, PayPal availability).
- Audience-geo evidence tiers: creator media kit / platform analytics screenshot > comment-language sampling > inferred. Only top tier supports geo-specific claims.
- Yield expectation: pitch-ready yield is low (4/53 in geo-stressed tests); report it, do not inflate shortlists to hide it.

## Yield and honesty rules
- Conditional defined: exactly one named verification step missing (contact, activity, engagement, programme terms, geo evidence), stated explicitly with how to close it. Two or more missing = candidate pool. Conditional is the expected main output; report strict pitch-ready, conditional and candidate counts separately, never pooled or rounded up.
- Programme access is not pitch readiness: an open affiliate/creator programme alone never makes an entry pitch-ready.
- Comp maths: show formula and inputs, check order of magnitude, state currency and conversion assumptions; recompute before output. Affiliate expected earnings below floor must be flagged, not softened.
- No padding: shortlist length follows evidence. Never add weak entries to reach a target count; a shortlist of 2 honest entries beats 10 padded. State examined pool size.
- Invented/hypothetical inputs tagged as such and excluded from yield statistics.
- Recycled entities: if an entity appeared in a prior run, say so; do not present as fresh discovery.
- Yield claims in any public material use strict definitions with judge/failure taxonomy alongside.
- Fit evidence minimum 2-3 linked items.

## External review refinements 2026-12-19
- Shortlist size: target up to 20, max 30, strictly capped by actual pitch-ready/conditional yield. If only 3 qualify, output 3. State examined pool and exact yield. This supersedes "default 20".
- Output structure for token limits: Part 1 executive summary + top 5 pitch-ready/conditional rich entries; Part 2 remaining shortlist as compact table/CSV; Part 3 top-5 pitch drafts (pitch-ready only); Part 4 tracking template CSV headers. Offer continuation/file output for large runs.
- Compensation floor heuristic: flag below floor if estimated creator earnings from the campaign are under US$100 (or local equivalent / user-set floor), recommend fixed fee, fee-plus-bonus, or honest access/copy-only. State floor used; user budget overrides.
- State management: agent is stateless between runs unless given a file/store; output tracking template/schema for user to keep, never imply internal ongoing tracking.
- Required capabilities: web search, page extraction/fetch, and calculation (code interpreter or shown arithmetic). If a capability is missing, state which verification steps cannot be completed and cap tiers accordingly.
- Required capabilities: web search, page extraction/fetch, and calculation (code interpreter or shown arithmetic). If a capability is missing, state which verification steps cannot be completed and cap tiers accordingly.

## Regression fixes 2026-12-19
- Compensation floor localised: floor = min(US$100, 15% of monthly minimum wage in creator geo), per campaign booking, net of fees; state period, currency, wage anchor and threshold distance. Near-threshold results labelled borderline, not binary. This supersedes flat US$100.
- Part 2 table must list every conditional with mandated row schema (name, link, tier, missing fact, fit evidence link, contact route, geo/language); top-5 rich cap is presentation only, never shortlist size.
- Part 3 drafts may be empty at zero strict yield; never backfill with conditional drafts unless bracketed as conditional with missing fact stated.
- Aggregator-only evidence caps at candidate, not conditional.
- Shared-gap counting: a gap shared across entries counts once per entry for tiering; state shared gaps separately.
- Owner-verification conditional: where only the owner/creator can close the gap (analytics, media kit), label as such with exact ask.
