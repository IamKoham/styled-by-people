# Styled by People: technical design

*Version 1, 30 November 2026. Built from the decisions in `decisions.md` (referenced as D1–D35). "Styled by People" is a working name.*

**Scope:** the full system, with a build plan for the Phase 2 prototype (200 players, mobile web) and what follows. Cost figures are estimates, not quotes.

---

## 1. Design principles

1. **Products first, game on top (D1, D2).** Every item is a real product record. The game reads from the catalog. It never owns the items.
2. **Log everything from day one (D1).** Every try-on, swap, vote, save and Buy click is an event. That data is the long-term business.
3. **The server is the source of truth (D31).** Coins, Tags, closets, looks and votes live on the server, guests included. The app only displays them and asks the server to act.
4. **One codebase, one backend, few moving parts (D34).** It's built by one person with AI tools. Choose managed services, Postgres functions and scheduled jobs over custom servers.
5. **Every number is a live setting (D22, D27).** Prizes, Tag rules, star bands and pack sizes are stored in the database, not hard-coded.
6. **The hidden score never leaves the server (D22).** The app only ever receives stars.

---

## 2. System overview

```mermaid
flowchart LR
  subgraph Client["Expo app (web in Phase 2, iOS + Android in Phase 3)"]
    UI[Challenges · Vote · My looks · Today's Rack · Store]
    ADM[Hidden admin pages]
  end

  subgraph CF["Cloudflare"]
    PAGES[Pages: web hosting]
    R2[(R2: images)]
    W[Worker: Buy-link redirect + weekly link check]
    TS[Turnstile: bot check]
  end

  subgraph SB["Supabase"]
    AUTH[Auth: anonymous → Apple / Google / email link]
    DB[(Postgres + row-level security)]
    RPC[Postgres functions: economy, entry, voting, scoring]
    CRON[pg_cron: challenge timing, daily jobs]
    EF[Edge functions: payment webhooks, signed upload URLs]
  end

  ART[Art pipeline script<br/>run weekly by the founder]
  AI[AI image API<br/>e.g. Gemini]
  STRIPE[Stripe Checkout<br/>Phase 2]
  RC[RevenueCat<br/>Phase 3]
  PH[PostHog: analytics]
  SEN[Sentry: errors]
  BRAND[Brand / retailer site]

  PAGES --> Client
  UI --> AUTH
  UI --> RPC
  UI --> R2
  UI -->|Buy| W --> BRAND
  W --> DB
  TS --> AUTH
  ADM --> RPC
  ART --> AI
  ART --> R2
  ART --> DB
  CRON --> RPC
  RPC --> DB
  UI --> STRIPE --> EF --> RPC
  RC --> EF
  UI --> PH
  UI --> SEN
```

| Component | Role |
|---|---|
| **Expo app** | The only client. Mobile web in Phase 2 (hosted on Cloudflare Pages), App Store and Google Play in Phase 3, from the same code. Includes hidden admin pages (D28) |
| **Supabase Auth** | Anonymous accounts on first launch, upgraded later by linking Apple, Google or an email link (D31) |
| **Supabase Postgres** | All data. Row-level security on every table. The app reads through restricted views and writes only through Postgres functions |
| **Postgres functions** | All game rules that change state: enter a challenge, cast a vote, claim the daily gift, buy an item, tally results. Each runs as one transaction |
| **pg_cron** | Moves challenges through their states, tallies results, expires loans, runs daily jobs |
| **Supabase edge functions** | Payment webhooks (Stripe now, RevenueCat later) and signed R2 upload URLs for the admin pages |
| **Cloudflare R2** | Every image: product photos, avatar layers, body layers, share cards. No download fees (D35) |
| **Cloudflare Worker** | The Buy-link redirect (D29) and the weekly dead-link check (D4) |
| **Cloudflare Turnstile** | Invisible bot check on guest account creation for web (D31) |
| **Art pipeline script** | A local script the founder runs weekly: generate the art, run automatic checks, upload for review (D6) |
| **PostHog / Sentry** | Product analytics and error tracking |

---

## 3. Data model

Postgres tables, grouped by module. Only the key columns are listed. Every table also has `id`, `created_at` and `updated_at`.

### 3.1 Catalog (D2–D5, D8–D10)

| Table | Key columns | Notes |
|---|---|---|
| `brands` | `name`, `affiliate_program`, `affiliate_params`, `art_opt_in`, `status` | `art_opt_in` records brand permission for AI-generated art (P1) |
| `items` | `brand_id`, `name`, `slot` (top, bottom, shoes, outerwear, accessory), `buy_url`, `price_at_listing_cents`, `coin_cost`, `wears` (basics 12, trend 5), `item_class` (basic or trend), `sizes_sold` (e.g. `XS–XL`), `link_status` (ok or dead), `status` (draft, in_review, published, retired) | `coin_cost` is locked at listing (D4). A real product with a game layer (D2) |
| `item_tags` | `item_id`, `tag` | Category, style, colour, theme (e.g. `workwear`). The tags feed the data business (D2) |
| `bodies` | `code` (petite, mid, plus), `size_range_covered`, `pose_template_key` | 3 at launch (D8) |
| `body_looks` | `body_id`, `skin_tone`, `hair`, `face`, `layer_keys` | Free variations that are layers on the body (D8) |
| `item_art` | `item_id`, `body_id`, `variant` (default, tucked), `r2_key`, `status` (generated, auto_failed, in_review, approved, rejected), `check_results` | One row per item × body × variant. Only `approved` art is visible to players |

**Visibility rule (D10):** an item appears on a body only if `item_art` is approved for that body **and** the body's size range falls within `sizes_sold`.

### 3.2 Players (D31–D33)

| Table | Key columns | Notes |
|---|---|---|
| `profiles` | `user_id` (Supabase Auth), `is_guest`, `dob_ok_at`, `stylist_name`, `stylist_name_status`, `preferred_body_id` | The age gate is recorded before any play (D31). Default name "Stylist 4821" (D33) |
| `name_reports` | `reported_user_id`, `reporter_id`, `reason`, `status` | Report button (D33) |
| `stylist_stats` | `user_id`, per brief type / body / budget band: `entries`, `matchups`, `wins` | Permanent reputation, never reset (D1). Server-only |
| `season_stats` | `user_id`, `season_id`, `total_stars` | Season leaderboard. Resets each season (D1) |

### 3.3 Economy (D21, D26, D27)

| Table | Key columns | Notes |
|---|---|---|
| `wallets` | `user_id`, `coins`, `tags`, `pending_tags` | Current balances. Only changed by economy functions, in the same transaction as a ledger row |
| `ledger` | `user_id`, `currency` (coins, tags), `amount` (+/–), `reason` (daily_gift, vote_reward, prize, series_bonus, purchase, entry, item_buy, tag_buy, refund, admin), `ref_type`, `ref_id`, `idempotency_key` (unique) | An append-only record of every movement. Balances can be rebuilt from it |
| `closet` | `user_id`, `item_id`, `kind` (owned, loan), `wears_left`, `loan_challenge_id`, `expires_at` | Loans are tied to one challenge (D30) |
| `settings` | `key`, `value` (JSON), `version` | Every economy and scoring number (D27, D22). The app fetches them at launch |
| `store_products` | `sku`, `price_cents`, `grants` (JSON: coins, tags, card days), `active_season` | Coin packs, Tag packs, monthly card |
| `purchases` | `user_id`, `provider` (stripe, apple, google), `provider_txn_id` (unique), `sku`, `status`, `raw_receipt` | Stored for guests too, for support recovery (D32) |
| `card_subscriptions` | `user_id`, `sku`, `starts_at`, `ends_at`, `last_claimed_on` | Monthly card daily grants |

**Tag cap rule (D21):** free Tags (daily gift, voting) only fill `tags` up to the cap (20). Any overflow goes to `pending_tags` and moves in automatically as room frees up. Bought Tags ignore the cap.

### 3.4 Challenges and looks (D11–D15, D30)

| Table | Key columns | Notes |
|---|---|---|
| `series` | `title`, `slot` (daily or weekly), `bonus_coins`, `bonus_item_id`, `rules` (JSON) | D13, D14 |
| `challenges` | `series_id`, `episode_no`, `type` (daily, weekly, event), `brief` (client, occasion, goal text), `body_id`, `budget_coins` (nullable: not every challenge has a cap), `theme_tag`, `min_theme_items`, `sponsor_brand_id`, `entry_tags` (5), `prize_table` (JSON), `submit_opens_at`, `submit_closes_at`, `vote_closes_at`, `state` | See the state machine in section 4 |
| `challenge_theme_items` | `challenge_id`, `item_id`, `loanable` | Sponsored items are `loanable` (D30) |
| `looks` | `user_id`, `challenge_id` (null for Today's Rack), `body_id`, `body_look_id`, `total_coin_cost`, `status` (draft, submitted, scored, no_votes, saved), `share_r2_key` | One look per player per challenge |
| `look_items` | `look_id`, `item_id`, `variant`, `closet_id` | Records which closet item (owned or loan) was used |
| `look_scores` | `look_id`, `matchups`, `wins`, `score` (wins ÷ matchups), `stars`, `rank` | **Server-only.** The app sees stars through a view (D22) |
| `rack_likes` | `look_id`, `user_id` | Light feedback on Today's Rack (no ranked votes) |

### 3.5 Voting (D16–D20, D23–D25)

| Table | Key columns | Notes |
|---|---|---|
| `matchups` | `challenge_id`, `voter_id`, `look_a_id`, `look_b_id`, `served_at`, `voted_at`, `winner_look_id`, `side_picked` (left, right), `ms_to_vote`, `weight` (1 or 0) | A row is created when a pair is **served**. A vote is only accepted for a served row, so votes can't be forged |
| `vote_counters` | `user_id`, `date`, `votes`, `tags_earned` | Every-3-votes reward and the daily cap of 10 Tags |

### 3.6 Commerce (D28–D30)

| Table | Key columns | Notes |
|---|---|---|
| `buy_clicks` | `user_id`, `item_id`, `look_id`, `challenge_id`, `surface` (styling, results, rack, my_looks), `clicked_at` | Written by the Worker (D29). Clicks are never rewarded |
| `loan_outcomes` | `challenge_id`, `item_id`, `user_id`, `kept` (bool), `kept_at` | Keep rate and most-borrowed items for brand reports (D30) |

---

## 4. Challenge lifecycle

```mermaid
stateDiagram-v2
  [*] --> scheduled: admin creates challenge
  scheduled --> submissions_open: submit_opens_at
  submissions_open --> voting: submit_closes_at<br/>(loans expire, entries frozen)
  voting --> tallying: vote_closes_at
  tallying --> results: scores, stars, payouts, series check
  results --> [*]
```

- **Timing:** a `pg_cron` job runs every minute. It moves any challenge whose time has passed to the next state by calling one Postgres function per step. Each step can safely run twice.
- **Calendar (D12):** daily challenges run 24h of submissions followed by 24h of voting, starting a new one every day, so on any day one is open, one is in voting and one has results. Weekly: Mon–Fri submissions, Sat–Sun voting, results Monday. Events have their own dates. Every challenge is created ahead of time in the admin pages.

### 4.1 Entering a challenge: `enter_challenge(challenge_id, look)`

One transaction:
1. The challenge must be `submissions_open`, and this is the player's first entry to it.
2. Every item in the look is in the player's closet with `wears_left > 0`, or is their single loan for this challenge (D30).
3. The look meets `min_theme_items` with items tagged `theme_tag`.
4. Total coin cost is within `budget_coins`, if the challenge has one.
5. Items are visible on the challenge's body (D10).
6. Deduct `entry_tags` from the wallet and write a ledger row. If the player can't afford it, the app offers the natural-moment options (vote, buy Tags) (D26).
7. Decrement `wears_left` on each owned item.
8. Save the look as `submitted`.

The **guided first challenge** has `entry_tags = 0`.

### 4.2 Tallying: `tally_challenge(challenge_id)`

1. For each look: `score = sum(winner = look, weight 1) ÷ matchups (weight 1)` (D23).
2. Stars from the bands in `settings` (D22): 80%+ = 5, 60–79% = 4, 40–59% = 3, 20–39% = 2, under 20% = 1.
3. Looks with zero matchups get status `no_votes`, a refund of their entry Tags, and still count for the series (D25).
4. Pay prizes from `prize_table` × stars through the ledger, with idempotency key `prize:{look_id}`.
5. Rank within the challenge by stars, ties broken by score (D33).
6. Update `stylist_stats` and `season_stats`.
7. For series episodes: if this was the last episode and the player entered every episode, pay the series bonus (D14).
8. Create `loan_outcomes` rows. The results screen offers "Keep it for N coins" (D30).
9. Send a "Results are in" notification (push in Phase 3, email or in-app on web).

---

## 5. Voting

### 5.1 Serving a pair: `next_pair()`

1. **Pick the challenge** (D17). Among challenges in `voting`, choose the one whose looks currently have the **lowest average matchups**, with the nearest `vote_closes_at` breaking ties. The voter can't browse.
2. **Pick look A.** The look in that challenge with the **fewest matchups**, excluding the voter's own look (D19), with random tie-breaks.
3. **Pick look B.** The next-fewest, excluding the voter's own look and any pair this voter has already seen.
4. **Randomise left and right**, then insert a `matchups` row with `served_at`.
5. Return both looks' **stars-so-far** (not scores), the brief, the body and each look's total price.

This keeps head-to-heads roughly even and avoids zero-vote looks (D24). Entrants vote in their own challenge too (D20).

### 5.2 Casting a vote: `cast_vote(matchup_id, winner)`

1. The matchup must belong to this voter, be unvoted and still in `voting`. There's no Skip (D16).
2. Record `winner_look_id`, `side_picked` and `ms_to_vote`.
3. **Mechanical abuse checks only (D18):** set `weight = 0` if the vote took under 1 second, or the voter has picked the same side in a long run of votes, or the account is flagged as a bot. Taste is never judged.
4. Every 3rd vote today, credit 2 Tags (cap logic in section 3.3), up to 10 Tags a day. Voting continues past the cap with no reward (D21).
5. Return the next pair.

**Measurement only (D20):** a weekly query compares how entrants and non-entrants vote in the same challenge. There's no automatic action.

---

## 6. Economy

- **All balance changes go through Postgres functions** that update `wallets` and append to `ledger` in one transaction, with a unique `idempotency_key`. The app can never write balances directly.
- **Daily gift:** `claim_daily_gift()` credits 4 Tags (capped at 20) once per calendar day in the player's time zone.
- **Buying items:** `buy_item(item_id)` deducts `coin_cost` coins and adds a closet row with full wears. Rebuying a used-up item creates a new row.
- **Buying Tags with coins:** `buy_tags(qty)` uses the live rate (25 coins = 5 Tags). Bought Tags ignore the cap.
- **Starter kit:** on account creation, credit 150 coins and about 8 basic items (D27, D26 rule 5).
- **Monthly card:** a daily `pg_cron` job (or a claim on login) grants 50 coins + 3 Tags for each active card.

### 6.1 Payments

| Phase | Flow |
|---|---|
| **Phase 2 (web)** | The app requests a Stripe Checkout session from an edge function → the player pays on Stripe → a **Stripe webhook** reaches the edge function → it verifies the signature → `grant_purchase(provider_txn_id)` credits the wallet. `provider_txn_id` is unique, so a webhook that arrives twice credits once |
| **Phase 3 (native)** | Apple and Google in-app purchases through RevenueCat → the RevenueCat webhook goes to the same edge function and the same `grant_purchase`. Inside iOS and Android apps, digital goods must use the stores' own purchase systems. Check current Apple and Google rules on linking out to web payments before Phase 3 |

**Guest purchases (D32):** the app shows the "Log in to keep your purchases safe" prompt, and the guest can continue anyway. The receipt is stored in `purchases` against the anonymous account so support can reconnect it.

---

## 7. Art pipeline (D6–D10)

```mermaid
flowchart LR
  A[Admin adds item<br/>+ product photos] --> B[Photos to R2]
  B --> C[Script: generate<br/>item × body × variant]
  C --> D{Automatic checks}
  D -->|fail| C
  D -->|pass| E[Review queue<br/>in admin pages]
  E -->|regenerate| C
  E -->|approve| F[Brand approval<br/>sponsored items]
  F --> G[Published]
  E -->|approve, non-sponsored| G
```

- **Input:** product photos (where they come from is still open, P1) plus each body's pose template, a transparent image at a fixed size and position.
- **Generation:** for each `item × body × variant`, the script asks the AI image API to draw the garment fitted to that base body (D9), in the fixed pose, on a transparent background.
- **Automatic checks**, saved to `item_art.check_results`:
  - correct size and transparent background
  - the garment sits inside the expected area for its slot on the pose template
  - colour is close to the product photo
  - no stray body parts or faces in the image
- **Human review:** the admin pages show the product photo next to each generated image on its body, with Approve, Regenerate and Reject buttons.
- **Storage keys in R2:** `art/{item_id}/{body_code}/{variant}.webp`. Images are WebP, served from R2 through Cloudflare's cache.
- **Volume:** Boutique size is ~30 items × 3 bodies (+ tucked variants) ≈ 90–120 images a week. Store size is about 10× that, with no change to the pipeline (D5).

### 7.1 Rendering a look in the app (D7)

- Every layer image has the same canvas size. The app stacks absolutely positioned images in the fixed order:
  `body → base → bottoms → tops (tucked/untucked) → outerwear → shoes → accessories → hair`.
- A tucked top uses its `tucked` variant and sits below the bottoms' waistband layer. The variant rules are stored with the slot, not hard-coded.
- **Share cards and results images** are made in the app by capturing the stacked view as one image, then uploaded to R2 (`share/{look_id}.webp`). There's no server-side rendering.
- Every look shows the label "Styling preview. Check the brand's size guide." (D10).

---

## 8. Buy links (D4, D29)

- Every Buy button links to `https://go.<domain>/b/{item_id}?l={look_id}&c={challenge_id}&s={surface}`.
- **The Cloudflare Worker:**
  1. Looks up the item's `buy_url` and the brand's affiliate parameters (kept in a cached copy in the Worker's key-value store, refreshed when items change).
  2. Responds with an immediate 302 redirect to the brand, with the affiliate tag added where one exists.
  3. Writes the `buy_clicks` row to Supabase **after** responding, so the redirect is never slowed down.
- **Weekly dead-link check:** a Worker scheduled job requests every published item's `buy_url`. If a link stays broken on two runs in a row, it sets `link_status = dead`, and the app then hides the Buy button. The item stays playable (D4).
- The Buy button text is "See current price" (D4).

---

## 9. Identity and safety (D31–D33)

- **First launch:** date-of-birth gate (D31). Under-18s can't continue. Passing creates a **Supabase anonymous session**, protected by Turnstile on web. A profile is created with `is_guest = true`, a default stylist name and the starter kit.
- **Upgrading:** "Log in" links an Apple, Google or email-link identity to the **same user**. The user ID doesn't change, so nothing needs migrating.
- **Login required for:** borrowing from friends (V2) and connecting social accounts. Real-money purchases show the login prompt but allow continuing as a guest (D32).
- **Guest limits:** cap anonymous sign-ups per IP and device fingerprint on web. In Phase 3, add Apple App Attest and Google Play Integrity checks.
- **Stylist names:** filtered against an offensive-word list when set. Reported names go into the admin queue, and an admin can reset a name to the default.
- **Data access:** row-level security everywhere. Players read only their own wallet, closet and looks, plus public views (leaderboards by stylist name, stars). `look_scores.score`, `matchups` and `stylist_stats` are never readable by the app.
- **Teen mode (later):** a separate audience with its own data, never mixed with adult data.

---

## 10. Analytics (P3 parked)

- PostHog in the app, using the Supabase user ID, so guests and accounts are the same person in the data.
- **Events to log from day one** (D1), even before the dashboard is designed:
  `app_open`, `dob_gate_passed`, `guest_created`, `account_linked`, `daily_gift_claimed`, `rack_item_tried`, `rack_look_saved`, `look_item_added`, `look_item_removed`, `look_abandoned`, `challenge_entered`, `entry_blocked` (reason), `pair_served`, `vote_cast`, `vote_tags_earned`, `results_viewed`, `stars_received`, `item_bought`, `tags_bought`, `store_opened`, `purchase_started`, `purchase_completed`, `buy_clicked`, `loan_taken`, `loan_kept`, `share_card_created`.
- Game-critical counts (matchups, entries, ledger) already live in Postgres. PostHog is for funnels, retention and behaviour.

---

## 11. Phase plan

### Phase 1 (weeks 1–8): no build
TikTok and Instagram challenge account, a creator wave and brand outreach, as planned in `context.md`. Use this time for the legal review (P2) and the image-rights answer (P1).

### Phase 2 (weeks 8–16): mobile web prototype for 200 players

| Milestone | Delivers | Decisions |
|---|---|---|
| **M1. Foundations** | Expo web app on Cloudflare Pages, Supabase project, age gate, anonymous accounts, profiles and default names, settings table, Sentry, PostHog | D31, D34, D35 |
| **M2. Catalog and art** | Admin pages: brands, items, tags, sizes. Art pipeline script, automatic checks, review queue, R2 storage | D2–D10, D28 |
| **M3. Styling and closet** | Layered avatar renderer, closet, buying items, wears, starter kit, Today's Rack (try anything, save, like) | D7, D8, D26, D27 |
| **M4. Challenges** | Challenge and series admin, calendar, state machine on pg_cron, `enter_challenge`, theme-item and budget rules, guided first challenge | D11–D14 |
| **M5. Voting and results** | `next_pair`, `cast_vote`, mechanical checks, Tag rewards and caps, tally, stars, prizes, zero-vote refunds, leaderboards, results screen | D16–D25, D33 |
| **M6. Economy and store** | Wallets and ledger, daily gift, pending Tags, Stripe Checkout and webhook, coin and Tag packs, monthly card, guest purchase warning | D21, D27, D32 |
| **M7. Commerce and launch polish** | Buy-link Worker, dead-link check, share cards, sponsored loans and keep flow, notifications | D29, D30 |

**Left out of Phase 2 on purpose:** native apps, RevenueCat, brand portal, friends and borrowing, public profiles, teen mode, photoreal renders, more bodies or poses, the trend-data product.

### Phase 3: native app and growth
- Ship the same Expo code to the App Store and Google Play.
- Add RevenueCat, push notifications, and App Attest and Play Integrity checks.
- Then, as the numbers justify it: the brand portal (D28), Store-size art volume (D5), public profiles (D33), more bodies (D8).

---

## 12. Running costs (estimates)

| Item | Phase 2 (200 players) | ~10,000 players | Notes |
|---|---|---|---|
| Supabase | $25 (Pro) | ~$25–110 (Pro + a larger compute add-on) | The free tier pauses inactive projects, so Pro is needed with real players |
| Cloudflare (Pages, R2, Workers, Turnstile, DNS) | ~$0 | ~$5–20 | R2 has no download fees. Workers free tier covers 100,000 requests a day |
| AI image generation | ~$15–40 | ~$150–400 at Store size | Depends on the model's price per image and the retry rate |
| PostHog, Sentry | $0 | $0–50 | Free tiers, until event volume grows |
| Domain | ~$2 | ~$2 | |
| **Total** | **~$45–70 a month** | **~$200–600 a month** | Stripe (~3% + 30¢ per payment) and, later, the app stores (15–30%) take a share of revenue rather than a monthly fee |

---

## 13. Risks and open items

| Item | Risk | Mitigation |
|---|---|---|
| **P1. Image rights** | AI art made from brand photos may need permission | Resolve before M2 ships to players. `brands.art_opt_in` is already in the data model |
| **P2. Legal review** | Contests, age gate, image rights, affiliate disclosures | Schedule it before Phase 2 opens to players |
| **P3. Dashboard** | Phase 2 go/no-go needs agreed metrics | Events are logged from M1, and the dashboard can be built later from them |
| **D12 assumption** | A daily challenge every day needs about 8 briefs a week | Briefs come from a template in the admin pages, and AI drafts them later |
| **Vote supply** | 200 players may not produce enough votes for daily + weekly | Pairing favours under-voted looks (D24), and Tags reward voting (D21). Watch average matchups per look |
| **AI art consistency** | Drift in colour, fit or pose across items | Automatic checks plus human review. Pose templates are fixed |
| **pg_cron reliability** | A missed transition delays results | Every step can safely run twice, and each run catches up on anything overdue. Sentry alerts if a challenge is overdue |
| **App store rules** | Digital goods and web payment links inside native apps | Check the current rules before Phase 3 |
