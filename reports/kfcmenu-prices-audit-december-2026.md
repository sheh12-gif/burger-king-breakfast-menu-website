# KFCMenu-Prices.com — Deep Content & Technical Audit + Christmas 2026 Research Report

**Site audited:** https://kfcmenu-prices.com/ (WordPress · "KFC Menu Prices")
**Report date:** December 11, 2026
**Scope:** Every URL on the site (20 URLs: homepage, 9 posts, 10 pages), site-wide technical health, schema setup, and external research on KFC US official sources, newsrooms, official social handles, and authentic food-news sites.
**Method:** Full homepage read (all 7 content chunks), full reads of the deals / hours / discount-codes / bucket / breakfast / day-specials / about / legal pages, WordPress REST API inspection (pages, posts, plugin fingerprint), sitemap + robots.txt analysis, SERP (indexation) checks, and December 2026 research against KFC's official newsroom, PRNewswire, USA Today, Food Network, Allrecipes, Brand Eating, Southern Living, EatDrinkDeals, The Takeout, and holiday-hours trackers.

---

# PART 0 — EXECUTIVE SUMMARY

**Overall grade: Good foundation, but the site is carrying expired deals and hard data contradictions into its biggest traffic season of the year.**

| Area | Grade | One-line verdict |
|---|---|---|
| Content freshness (Dec 2026) | **D+** | Multiple pages still present **October-era, already-expired offers** as "current" |
| Data accuracy (prices/calories) | **C-** | At least **16 internal contradictions** (same item, two different prices on your own pages) |
| Christmas/holiday readiness | **F → fixable fast** | No Christmas page at all while competitors already rank; hours page is decent but buried |
| New menu coverage | **C-** | Missing **Go Buckets** (launched Oct 5), **Dune 12th Spice Meal** (Nov 30), Smash'd Potato Bowls, $5 Bowls |
| Technical health / schema | **B-** | Healthy stack (Rank Math + LiteSpeed + Cloudflare), fresh sitemaps — but FAQ schema and consistency work needed |
| Trust / E-E-A-T | **C** | Disclaimer and privacy are solid; raw AI-editor text **rendering publicly** on the discount page is a serious trust hit |

### Top 10 actions (do these first — full detail in Part D)

1. **P0 — Remove the raw editing note rendering publicly** on `/kfc-discount-codes/` ("Here is the updated code with both headings explicitly styled in pure white (`color: #fff;`)…" + stray "KFC savings").
2. **P0 — Kill expired offers presented as live:** the **KFSPEED free-bucket code (ended Oct 11, 2026)** is still advertised as current on `/kfc-deals/`, `/kfc-monday-specials/`, and `/kfc-friday-special/`.
3. **P0 — Fix the broken tenders prices:** "12 Pc Tenders Only $21.99 / 16 Pc Tenders Only $21.99" (Family Meals section of the homepage) contradicts "12 Pc $28.99 / 16 Pc $34.99" (Tenders section of the same homepage).
4. **P0 — Fix truncated/corrupted headings:** "**## Conc**" on `/kfc-monday-specials/` and `/kfc-saturday-special/`, and the Saturday "Conclusion" which duplicates a FAQ answer instead of concluding.
5. **P0 — Delete AI-agent reasoning text** from `/kfc-saturday-special/` ("The supplied Facebook link is an answers page, and I could not verify the Instagram reel from its public preview").
6. **P1 — Publish Christmas content this week** (Dec 12–15): a dedicated **"Is KFC Open on Christmas Day & Eve 2026?"** page + a **"KFC Christmas Menu & Holiday Deals 2026"** page + an internal link from the homepage. Competitors already have these live.
7. **P1 — Add the Dune: Part Three "12th Spice Meal"** (live now through "while supplies last", movie opens Dec 18) with Treats of Arrakis and Fremen Blue Lemonade — this is KFC's actual holiday-season menu news.
8. **P1 — Add missing evergreen menu items:** Go Buckets ($3.49+), Smash'd Potato Bowls ($3.49), Mac & Cheese Bowl, Cheesy Nuggy Gravy Bowl ($5 bowls), Nashville Hot flavor, new sauces and lemonades.
9. **P1 — Rebuild `/kfc-discount-codes/` around reality:** KFC issues **no standard public promo codes** (verified via SimplyCodes tracking); savings come from Rewards, app deals and mailers. The current "8 verified vouchers" widget is a trust liability.
10. **P2 — One price source of truth:** build a single canonical price table and pull every page from it; verify Bucket-of-the-Day lineup weekly in the KFC app and stamp "Verified on [date]".

---

# PART A — EXTERNAL RESEARCH: WHAT'S NEW AT KFC (US), CHRISTMAS 2026

## A1. New & limited-time menu items — 2026 timeline (US)

| When | Item | Details | Status (Dec 11, 2026) | Source |
|---|---|---|---|---|
| Jan 14, 2026 | **"Sundays by KFC"** | Rotating member-only digital deal every Sunday (launched after NYC pop-up) | **Live weekly** | Your Sunday page + KFC app |
| Feb 2026 | **$5 Bowls line + Matty's Cheesy Nuggy Gravy Bowl** | Famous Bowl, Mac & Cheese Bowl, Cheesy Nuggy Gravy Bowl (Matty Matheson collab — fries, nuggets, white cheddar cheese curds, gravy) | **Live** | [The Takeout](https://www.thetakeout.com/2106377/big-changes-kfc-2026/) |
| Feb 2026 | **Dunked Range** (Fiery Texas BBQ pre-sauced chunks), **Zinger return** (select stores), **Naked Chicken** test (select Southern states) | LTO / test items | Test / select markets | The Takeout |
| May 2026 | **"Saucy Season": Boneless Bucket For One** (3 tenders + 5 nuggets + fries + medium drink + sauce, ~$13–16), **Honey Chili Crisp** & **Jalapeño Ranch** dipping sauces, **Prickly Pear Lemonade** | International favorite (Boneless Bucket) finally landed in the US | Boneless Bucket is on menus; sauces/lemonade LTO | [Allrecipes](https://www.allrecipes.com/kfc-boneless-bucket-for-one-11965580) |
| May 4, 2026 | **$10 Bucket of the Day expanded to Mon–Fri** | Weekday rotating bucket (see A4 for lineup caution) | **Live weekdays** | Your Tuesday page + eatdrinkdeals |
| Oct 5, 2026 | **Go Buckets** — $3.49+ | Snack-size bucket (cupholder-friendly): 4 nuggets / 2 Double Crispy Hot Wings / popcorn chicken / 1 tender + fries or wedges + sauce; 16–18 g protein | **Live** | [USA Today](https://www.usatoday.com/story/money/food/2026/10/06/kfc-launches-new-go-buckets-meal-deal/92118856007/), [Food Network](https://www.foodnetwork.com/fn-dish/news/kfc-introduces-go-bucket) |
| Oct 5, 2026 | **Sour Cherry Lemonade** | New sweet-tart lemonade | LTO | Southern Living |
| Nov 30, 2026 | **Dune: Part Three x KFC "12th Spice Meal"** ⭐ | 3 or 4 Original Recipe Tenders + Secret Recipe Fries + **12th Spice packet** (cinnamon-chili seasoning you shake on) + 2 **Treats of Arrakis** (fried cinnamon pastry bites, $1.99 à la carte) + **Fremen Blue Lemonade** (blue-raspberry lemonade in a collectible cup, $3.29; half-gallon $3.99). **From $10.99** (3-pc; 4-pc ≈ +$2). Collectible giveaways (Cryspork, Spice Thumper) via KFC social channels | **LIVE NOW — the current holiday LTO** | KFC Newsroom (Nov 30), [Brand Eating](https://www.brandeating.com/2026/12/kfc-new-12th-spice-inspired-by-dune.html), [kf-menu.com](https://kf-menu.com/kfc-dune-12th-spice-meal/) |
| Dec 2026 | **Rewards BOGO Smash'd Potato Bowls** intro offer (per EatDrinkDeals) | Smash'd Potato Bowls ($3.49; +$2 for 5 nuggets) have been national since Jan 2024 | **Live item** (offer rotates) | [PRNewswire 2024](https://www.prnewswire.com/news-releases/kfc-introduces-new-smashd-potato-bowls--a-next-level-twist-on-the-fan-favorite-famous-bowls-302046281.html) |

**On your site today:** only Snackers + Box Feasts are in "KFC Latest Menu Prices", and the homepage FAQ says "As of October 2026… Snackers and Box Feast" — i.e., **your "new items" answer is two major launches out of date (Go Buckets, Dune 12th Spice Meal)** and omits the $5 Bowls line entirely.

## A2. Christmas & holiday hours, KFC US 2026 (verified across multiple trackers)

**Bottom line: there is no nationwide KFC US holiday schedule — hours are set by each franchise.** KFC's official locator/app is the only authoritative source. This is the safe, accurate framing for your site:

| Date (2026) | Day | What to expect at most US KFCs |
|---|---|---|
| Dec 23 | Wed | Normal hours |
| **Dec 24 (Christmas Eve)** | **Thu** | **Open at most stores, closing early** (reports vary from mid-afternoon to early evening; typical pattern: close 2–4 hours early) |
| **Dec 25 (Christmas Day)** | **Fri** | **Closed at most locations.** A few franchise/travel-hub locations may open with limited hours (e.g., 11am–7pm style) |
| Dec 26 | Sat | Normal hours at most locations |
| Dec 31 (New Year's Eve) | Thu | Open, sometimes closing a little early |
| Jan 1 (New Year's Day) | Fri | Open at most, sometimes opening later |

- Sources disagree on exact Christmas Eve closing times — always present it as a *typical pattern*, not a guarantee [FindHoursToday](https://findhourstoday.com/kfc-holiday-hours/), [FoodHoursToday](https://foodhourstoday.com/kfc-holiday-hours/), [OpenHoursToday](https://openhourstoday.com/kfc-holiday-hours/), [KFC Menu Hub](http://kfcmenuhub.com/is-kfc-open-on-christmas-day-2026/).
- Verified location examples (official KFC pages, Sept 2026): regular hours already vary from 10:00–11:00 AM openings to 10:00 PM–midnight closings — good evidence to quote for the "it varies by franchise" point.
- Delivery on Christmas Day: only if the local store is open and the platform is accepting orders.
- **Your `/kfc-hours/` page already hedges correctly** ("Most locations closed" on Christmas Day) — it just needs the explicit 2026 dates, an FAQ block, and a dedicated Christmas page (Part C/D).

## A3. Christmas menu items & holiday bundles

**United States (what your audience can actually buy):**
1. **Dune 12th Spice Meal (Nov 30 – while supplies last)** — this IS the US Christmas-season menu moment (film opens Dec 18). Include the collectible-cup angle and the Cryspork/Spice Thumper giveaways (entry via KFC's social channels).
2. **$25 Extra Crispy Festive Feast — 2026 status UNCONFIRMED.** In 2025 KFC ran it nationwide (Nov 17, 2025): 8-piece Extra Crispy (4 drums + 4 thighs), 2 large mashed potatoes, 4 biscuits, and a first-ever **Gravy Flight** (Signature Brown, White Peppercorn, Southwest Cheddar) — plus "Cluck Turkey" campaign, Cajun deep-fried turkey pre-orders (CA/CO/UT/WA), $4.99 Personal Pot Pie ("Pie-Solation"), holiday gift cards and KFCShop holiday merch ([PRNewswire, Nov 17 2025](https://www.prnewswire.com/news-releases/kfc-says-cluck-turkey-and-get-a-better-bird-this-holiday-season-with-a-25-extra-crispy-festive-feast-and-brand-new-gravy-flight-302617399.html), [People](https://people.com/kfc-reveals-thanksgiving-feast-with-fried-chicken-and-gravy-flight-11851076)). As of **Nov 24, 2026** KFC Menu Hub reported **no 2026 repeat had been announced** — but a Charlotte holiday-dinner roundup **updated Dec 9, 2026** lists the $25 Extra Crispy Festive Feast as orderable this season ([Charlotte On The Cheap](https://www.charlotteonthecheap.com/christmas-dinner-to-go/)). → **Action: check kfc.com/deals + the app this week. If it's live, publish immediately (it's a top Christmas keyword); if not, publish "what to order instead" (below).**
3. **DIY holiday spread** (good evergreen fallback content): 8/12/16-pc buckets + mashed potatoes & gravy, mac & cheese, corn, biscuits, Pot Pie; "Fill Up Family Meal" ≈ $23 (feeds 4) per KFC Menu Hub's Thanksgiving guide.
4. **Friendsgiving Feast ($20, Rewards — ended Nov 29)** and **Finger Lickin' Fan Fest 2× points (ended Nov 30)** — expired; remove any mention or label as ended.
5. **KFCShop.com** holiday gift cards / merch (stocking stuffers) — worth a link in Christmas content.

**Japan only (do NOT present as US):** KFC Japan's Christmas is its biggest event — the new **"Flying Christmas"** early sets (Dec 2–18: from ¥1,370 set to ¥4,380 12-pc barrels) plus the classic reservation Christmas menu (pickup Dec 19–25) ([SoraNews24](https://soranews24.com/2026/12/06/kfc-japan-starts-christmas-early-with-new-flying-christmas-menu-but-is-it-really-a-great-deal/)). Nice "Did you know?" sidebar for a Christmas article — clearly labeled **Japan only**.

**Global Marvel "Doomified" menu (NOT US):** KFC's Avengers: Doomsday collab (Doom Burger, Doom Bucket etc.) runs in 100+ countries **but explicitly not in the United States, India or China** ([KFC Global, Nov 4](https://global.kfc.com/press-releases/kfc-brings-the-doom-new-marvel-inspired-menu-lands-ahead-of-marvel-studios-avengers-doomsday)). If you cover it, label it "International only — not available at US KFCs".

## A4. Christmas promo codes & deals — the honest picture

- **KFC has not released a standard public promo code in over 2 years** (SimplyCodes tracking, Dec 2026). Most "KFC promo code" lists on coupon sites (KFC50, KFSPEED-generic, ZINEB30, ESQUENTA70…) are unverified coupon-farm junk ([SimplyCodes](https://simplycodes.com/store/kfc.com)).
- **Real savings channels** (this is what your discount-codes page should teach):
  1. **KFC Rewards** — free; 10 points per $1 on digital orders; redeem via the rotating **Secret Recipe Vault** (free sandwich, nuggets, sides); points expire after 12 months of inactivity; max 10,000 pts/day redemption ([Groupon](https://www.groupon.com/coupons/kfc)).
  2. **App/website Deals** — e.g., free KFC Snacker with $10+ purchase, 25% off chicken sandwich, 30% off 8-pc meal (app-only), BOGO fries with $5 digital purchase (offers rotate; vary by account/store).
  3. **Sundays by KFC** — a fresh member-only digital drop every Sunday (redeem same day, cutoff ~4 a.m. ET Monday).
  4. **$10 Bucket of the Day (Mon–Fri)** + **Box Feasts $7/$9/$11** + **Taste of KFC** value meals + **$5 bowls** + **$20 Build a Bucket / family meals**.
  5. **Paper/direct-mail coupons** (regional mailers) — real, but regional.
  6. **Occasional real social codes** — e.g., **KFSPEED** (free 8-pc dark meat bucket / 8 tenders / 10 wings / 24 nuggets with $15+ online order) was official via **@kfc on X** but ran **through Oct 11, 2026 only** — it is now **expired** (your site still advertises it!).
- **Christmas promo codes specifically:** there is no official KFC "Christmas code". The Christmas savings story is: holiday bundles (Dune meal / possible Festive Feast), app deals, and Rewards. Saying this plainly will *increase* reader trust versus listing fake codes.

**⚠ Bucket-of-the-Day lineup conflict (verify weekly!):** Your site says Mon = 24 nuggets, Tue = 8 drums & thighs, Wed = 10 wings, Thu = 8 tenders, Fri = 24 nuggets (consistent on 6 of your pages, matches Allrecipes' May 2026 report). **But** your `/kfc-discount-codes/` page says Mon = "Ten piece double crispy wings" (matching EatDrinkDeals' Dec 1, 2026 roundup, which also lists Thu = 10 hot wings). Groupon (Nov 19) adds a Wednesday **Country Fried Steak Meal $4.99** (select stores, in-store) as a separate deal. → **Do not publish a single static lineup as fact**: verify each week in the app, stamp "Verified on [date]", and keep ONE canonical table reused across all pages.

## A5. Official sources & social handles to monitor (US)

| Channel | Handle / URL | What to watch |
|---|---|---|
| X (Twitter) | [@kfc](https://twitter.com/kfc) — 1.5M followers; bio links **kfc.com/menu#deals** | Promo codes (KFSPEED dropped here), giveaways (Cryspork/Spice Thumper), LTO announcements |
| Facebook | [facebook.com/KFC](https://www.facebook.com/KFC/) — 61M followers | Same campaigns (Dune posts live Dec 4, 2026), local franchise promos |
| Instagram | instagram.com/kfc | Visual LTO launches, Stories-only drops |
| TikTok | @kfc (US; note @kfc_es is Spain) | Viral promos, app-only codes |
| YouTube | youtube.com/@KFC | Campaign ads (Dune "Colonel goes to Arrakis" spot) |
| **Newsroom** | **[kfc.com/newsroom](https://www.kfc.com/newsroom/)** + [global.kfc.com/press-releases](https://global.kfc.com/press-releases/) + PRNewswire "Kentucky Fried Chicken" feed | The single most authoritative source for new items & holiday bundles (e.g., Dune PR Nov 30, 2025 Festive Feast PR) |
| App / Deals | **kfc.com/menu#deals** (the link in @kfc's bio) | Ground truth for current deals & prices-by-store |
| Store locator | kfc.com/store-locator | Ground truth for holiday hours |
| Merch | KFCShop.com | Holiday gift cards, seasonal merch |

**Rival content already ranking (act before Dec 15):** kf-menu.com has a dedicated "KFC Dune Meal (2026)" price page; kfcmenuhub.com has "Is KFC Open on Christmas Day 2026?" and "KFC Thanksgiving Dinner" pages. These are exactly the pages you're missing.

---

# PART B — SITE-WIDE TECHNICAL AUDIT

## B1. Stack & infrastructure (verified via WP REST API + robots.txt)

- **WordPress** (front page id 477), theme/blocks: **Kadence** (kb-* namespaces), SEO: **Rank Math** (`rankmath/v1` incl. an "ai-visibility" module) — note: **Yoast is NOT installed** (no `yoast_head` in REST output), cache: **LiteSpeed Cache**, CDN/security: **Cloudflare** (robots.txt is Cloudflare-managed), monetization: **Google AdSense**.
- **Sitemaps:** `sitemap_index.xml` → post / page / category sitemaps, all dated **Dec 2, 2026** (fresh ✓), referenced from robots.txt ✓. Images are `.webp` ✓ (good for speed).
- **robots.txt:** well-configured — `search=yes, ai-train=no, use=reference`; blocks training crawlers (GPTBot, ClaudeBot, Google-Extended, etc.), allows search engines ✓. (Content-Signal directives present — fine.)
- **Indexation:** site: searches show pages indexed with proper titles ✓. Title strategy is good overall (month-stamped: "…(December 2026)").

## B2. Schema / structured data — what to fix

Rank Math is present, so baseline schema (WebSite, Organization, Article with dateModified, likely BreadcrumbList) is *probably* emitted — **verify in Google Search Console → Enhancements / Rich Results Test** (external tools can't read your head markup from outside; run these 5 checks yourself in 15 minutes):

1. **FAQPage schema is the big missing win.** Your homepage, /kfc-deals/, /kfc-breakfast-menu/, /kfc-bucket/, and the day pages all carry big FAQ blocks — if those FAQs are plain text (likely), they earn no FAQ rich results. **Convert FAQ blocks to Rank Math's FAQ block** (or add FAQPage JSON-LD manually) on at least: homepage, deals, hours, breakfast, bucket, Christmas page (new). FAQ rich results = higher SERP CTR on exactly the queries that spike Dec 20–25 ("Is KFC open on Christmas Day", "What is KFC's $10 bucket", etc.).
2. **BreadcrumbList** — enable Rank Math breadcrumbs schema sitewide.
3. **ItemList schema** for the price-table sections (optional but helps Google understand the menu lists).
4. **Organization schema** — set logo + `name: "KFC Menu Prices"`, and **do NOT** add anything implying official affiliation (no `Restaurant` schema, no KFC sameAs). Your disclaimer is good; keep schema equally careful.
5. **dateModified freshness** — Rank Math auto-stamps Article schema; make sure it reflects the real content update (today it says Dec 2 on pages whose content is still October — that mismatch is a trust problem with Google's helpful-content systems too).

## B3. Content-integrity faults (site-wide)

1. **Raw editorial/AI text rendering publicly** on `/kfc-discount-codes/`: *"Here is the updated code with both headings explicitly styled in pure white (`color: #fff;`):“`html"* plus a stray "KFC savings" fragment. This is a live, indexed page — highest-severity content bug on the site.
2. **AI-agent reasoning left in copy** on `/kfc-saturday-special/`: *"The supplied Facebook link is an answers page, and I could not verify the Instagram reel from its public preview."* First-person verification narration ("I could not verify…", "I could not confirm one standard $8 box…") also appears in FAQs on /kfc-deals/ and /kfc-thursday-deals/. Rewrite in a consistent editorial voice.
3. **Truncated headings:** "**## Conc**" instead of "Conclusion" on /kfc-monday-specials/ and /kfc-saturday-special/; on Saturday the "Conclusion" text is a **duplicated FAQ answer**.
4. **Phantom internal references:** "the KFC specials today page" is mentioned on the homepage and /kfc-breakfast-menu/ but **no such page exists**. The homepage also promises a "full catering guide" with no such page. Either create /kfc-specials-today/ (→ or point to /kfc-deals/) and a /kfc-catering/ page, or remove the promises.
5. **Author slug "themcdmenu"** shows publicly ("By themcdmenu") on every post — looks like a leftover from another one of your sites. Rename the display profile (e.g., "KFC Menu Prices Editorial Team") and add a real author bio page for E-E-A-T.
6. **Freshness theater:** badges say "Updated = December 2026 / Verified Prices / Accuracy: Verified", and the Bottom Line says "We update this page at least once to make sure everything stays accurate", yet pages carry **October offers and January/February examples**. Either actually re-verify monthly or soften the claims — the current gap is the worst case for trust (readers and Google both).
7. **"Official sources" claim vs reality:** KFC's national menu publishes **no dollar prices** (franchise-set). Your FAQ wisely says "national averages" — apply that language to the hero badges too ("Prices are typical US averages compiled from [method] — confirm in the app").
8. **Empty/incomplete content:** the breakfast page's "United Kingdom" section trails off into a stray "KFC Breakfast Menu" heading with no content. The homepage "Best Sellers" cards show "—" instead of calories; "20 Dollar Chicken and Nuggets Meal" shows "Cal:" with nothing after it.
9. **Taxonomy:** every post sits in "Uncategorized" (category sitemap lists one category). Create real categories (Deals, Day Specials, Buckets, Hours, Guides).
10. **Content-type mix:** /kfc-tuesday-special/ is a **Page** while all other day specials are **Posts**. Works fine, but keep one convention going forward.

## B4. Cross-page contradiction matrix (same item, different data on YOUR site)

| Item | Version A | Version B | Fix |
|---|---|---|---|
| 12 Pc Tenders Only | Homepage Family Meals: **$21.99** (cal 2340–2850) | Homepage Tenders: **$28.99** (cal 2430–2850) | A is a copy-paste error → use B |
| 16 Pc Tenders Only | Homepage Family Meals: **$21.99** | Homepage Tenders: **$34.99** | A is a copy-paste error → use B |
| 8 Pc Chicken Only | Homepage: **$21.99** | /kfc-bucket/: **$19.99** | Verify in app; pick one (avg ≈ $19.99–21.99) |
| 12 Pc Chicken Only | Homepage: **$28.99** | /kfc-bucket/: **$27.99** | Same — one canonical table |
| Chicken Breast | Fried Chicken section: **$4.49** | Sides & Sweets: **$4.99** | Unify |
| Biscuit | Homepage: **$1.29** | Breakfast page: **$1.50** | Unify |
| Chicken Little | Homepage: **$2.79 / 350 cal** | Breakfast page: **$2.99 / 300 cal** | Unify both fields |
| Classic Chicken Sandwich | Homepage: **$5.49 / 590–670** | Breakfast page: **$4.99 / 650** | Unify |
| Secret Recipe Fries | Homepage: **$3.79** | Breakfast page: **$3.49** | Unify |
| Taste of KFC 2-Pc meal | Homepage: **$5** ("starts at $5") | Deals/discount/Saturday pages: **$4.99** (external sources also show **$5.99**) | Verify current; one number sitewide |
| "2 Pc Chicken" deal | Deals cards: **$2.95** (2 Tenders $2.95) | "2 Pc Drumstick & Thigh" card: **$2.99** | Likely two builds — label them distinctly |
| 2/3/4-Pc Chicken Combo calories | All three show **480–1490** | — | Data error: give each its own range |
| 4 Pc Chicken Combo | **$8.89** (same as 2-Pc!) | 3-Pc is $11.79 | Sanity-check: 4-Pc can't cost less than 3-Pc |
| 4-Pc vs 5-Pc Tenders Combo | Combos section: both **$11.19**, both cal **820–1440** | Tenders section: 5-Pc **$12.39 / 1200–1910** | Combos section is stale copy-paste |
| Spicy Chicken Sandwich Combo | Sandwiches section: **660–1240** | Combos section: **720–1260** | Unify (classic combo is 660–1240) |
| 50 Pc Nuggets calories | Nuggets section: **2120–2970** | Deals section: **1710–2890** | Unify |
| Bucket-of-the-Day Monday | 6 pages: **24 nuggets** | Discount page: **10 double crispy wings** | Verify in app weekly (external sources also disagree) |
| $11 Box Feast contents | All pages: sandwich + **5 nuggets** + fries + drink | EatDrinkDeals (Dec 1): sandwich + **2 tenders** + fries + drink | Verify in app; update |
| Item naming | "Hot Chicken ThighBucket" (= Chicken Thigh), "Mashed Pota. & Gravy", "Mike's Hot Chick. Combo", "Secret Fries" vs "Secret Recipe Fries", "Spicy KFC Snackers **$2.9**" (typo → $2.99), "Cal:540" (missing space) | — | Copy-edit pass |

---

# PART C — PAGE-BY-PAGE AUDIT & REQUIRED CHANGES

## C1. HOMEPAGE (`/`) — deepest review
**Role:** money page (targets "KFC menu with prices"). Title tag is strong: "KFC Menu With Prices, Calories & Deals - December 2026" ✓. Structure (explore cards → Latest → Best Sellers → Deals → Combos → Family → Fried Chicken → Nuggets → Tenders → Sandwiches → Pot Pies & Bowls → Sides & Sweets → Sauces → Drinks → Breakfast → Kids → Catering → Nutrition → Customize → Secret Menu → Order → Value → History → FAQ → Bottom Line) is genuinely comprehensive.

**What must change (in order):**
1. **"KFC Latest Menu Prices" section is out of date.** It currently features Snackers + Box Feasts only. Replace/extend with (ready-to-paste):

   > **New & Limited-Time at KFC (December 2026)**
   > - **Dune: Part Three x KFC 12th Spice Meal — from $10.99**: 3 or 4 Original Recipe Tenders, Secret Recipe Fries, a shake-on "12th Spice" packet (warm cinnamon + chili), 2 Treats of Arrakis ($1.99 à la carte) and a Fremen Blue Lemonade in a collectible cup ($3.29). Nationwide, while supplies last; movie in theaters Dec 18.
   > - **Go Buckets — from $3.49**: 4 nuggets, 2 Double Crispy Hot Wings, popcorn chicken or 1 tender + fries or wedges + sauce (snack size, fits a cupholder).
   > - **Box Feasts — $7 / $9 / $11** (Snacker-based value meals) and the **$10 Bucket of the Day** weekdays.
   > - **$5 Bowls**: Famous Bowl, Mac & Cheese Bowl, Matty's Cheesy Nuggy Gravy Bowl.
   > - **Boneless Bucket For One**, Honey Chili Crisp & Jalapeño Ranch sauces, Sour Cherry + Prickly Pear Lemonade (LTO — may vary).

2. **Fix the price data bugs** in C0-P0 list: tenders $21.99 copy-paste block, 4-Pc combo $8.89, repeated 480–1490 calorie ranges, tenders-combo stale block, Chicken Breast $4.49/$4.99, empty "Cal:" on the $20 Chicken & Nuggets Meal, "—" calories in Best Sellers, "25% off 12 Pc Meal $29.24" card (remove — it's a promo, not a menu item, and the math doesn't follow 25% off $39.99).
3. **Add missing items to the right sections:** Bowls → Smash'd Potato Bowls ($3.49; +$2 with 5 nuggets), Mac & Cheese Bowl, Cheesy Nuggy Gravy Bowl; Sauces → Honey Chili Crisp, Jalapeño Ranch; Drinks → Sour Cherry Lemonade, Fremen Blue Lemonade (LTO flag), half-gallon lemonade jugs; Fried Chicken flavor line → add **Nashville Hot** / **Double Crispy Hot** (and see C6 re: Kentucky Grilled).
4. **Fix the FAQ block:** "What is KFC's new menu items in 2026?" → rewrite with Go Buckets + Dune 12th Spice Meal + $5 Bowls; "Does KFC have a value menu?" and "What is the cheapest meal?" → one consistent price ($4.99 vs $5 vs $2.95 conflicts); add 2 new FAQs: "**Is KFC open on Christmas Day 2026?**" (Most locations closed; Christmas Eve open with reduced hours; check the app — link your new Christmas page) and "**Does KFC have any Christmas deals or promo codes?**" (link your new Christmas deals page).
5. **Fix factual drift:** "over 18,000 restaurants across 118 countries" → **~30,000 restaurants in 150+ countries (3,700+ in the US)** (USA Today, Oct 2026). (The history facts — 1930 Corbin, 1952 first franchise near Salt Lake City, 1957 bucket, 1964 sale, PepsiCo 1986, China 1987, rebrand 1991 — check out ✓.)
6. **Fix internal references:** "KFC specials today page" → link /kfc-deals/ (or create the page); "full catering guide" → create /kfc-catering/ or delete the sentence.
7. **Copy-edit naming bugs** ("Hot Chicken ThighBucket" → "Chicken Thigh", "Mashed Pota." → "Mashed Potatoes & Gravy", "Mike's Hot Chick. Combo" → "Mike's Hot Honey Chicken Combo", "Secret Fries" → "Secret Recipe Fries", "$2.9" → "$2.99", "Cal:540" → "Cal: 540"). Disambiguate identically-named combos ("2 Pc Chicken Combo — Classic" vs "— Honey BBQ" with their different prices/calories).
8. **Hero badges:** replace "Verified Prices / gathered from official sources" with "Typical US average prices, compiled & verified in December 2026 — confirm your store's price in the KFC app" (accuracy + E-E-A-T).
9. **Secret Menu section:** claims like "long press the main menu to unlock" / Triple Down / Poutine are unverified folklore — soften ("reported by fans; participation varies, many are regional or DIY builds") to protect trust.

## C2. `/kfc-deals/` — CRITICAL
- **P0:** Header says "**As of October 4, 2026**" and the KFSPEED free-bucket offer ("through October 11") is presented as a current option in the table, the "Which Offer Fits" text and two FAQs. **It expired ~2 months ago.** Remove or move to an "Expired offers" note.
- Title tag "…& Free Bucket" advertises the expired freebie in Google's SERPs — update title after cleanup.
- Update the whole page to December 2026: add **Dune 12th Spice Meal (from $10.99)**, **Go Buckets ($3.49+)**, **Box Feasts ($7/$9/$11)** (currently only mentioned in passing), free Snacker w/ $10 purchase, 25% off chicken sandwich, Sundays by KFC, BOGO Smash'd Potato Bowls (if still live), and note the Wednesday **Country Fried Steak Meal $4.99** (select stores).
- Re-date everything ("Offers verified December 11, 2026") and fix "$4.99 vs $5.99" Taste of KFC 2-Pc discrepancy.
- FAQ voice: "I could not verify a nationwide 50 percent offer…" → "There is no nationwide 50% offer — KFC does not publish public 50%-off codes; treat third-party codes as unverified."

## C3. `/kfc-discount-codes/` — CRITICAL (worst page on the site)
- **P0:** Delete the rendering raw note ("Here is the updated code with both headings explicitly styled in pure white… `html") and stray "KFC savings" fragment.
- **P0:** The "**Top Verified KFC Vouchers and Codes – December 2026 · 08 offers**" reveal/copy-code widget implies working official codes. Reality: KFC has issued **no standard public codes in 2+ years**; the "expired codes" list (2FOR6, KFCDLVR10, ESQUENTA70, KansasFC, ZINEB30) reads like coupon-farm junk. **Rewrite the page around the real system:**
  1. "Does KFC have promo codes? Rarely — here's what actually works" (Rewards 10pts/$1 + Secret Recipe Vault; app deals; Sundays by KFC; mailer coupons; occasional @kfc social codes like KFSPEED was).
  2. Keep a small "**Codes we've confirmed**" box only for codes you've personally tested at checkout, each with source + expiry (e.g., KFSPEED — official via @kfc X post — expired Oct 11, 2026 → move to "Expired").
  3. Christmas angle: "**KFC Christmas promo codes 2026** — the honest answer" (no official Christmas code exists; here are the real holiday savings).
- Fix internal contradiction: its Bucket-of-the-Day list (Mon = wings) disagrees with every other page (Mon = 24 nuggets) — unify after verifying in-app.
- Title tag casing: "Active **Kfc** Discount Codes" → "KFC".
- FAQ "250 bonus points on birthdays" — verify current Rewards terms before publishing.

## C4. `/kfc-hours/` — mostly good; Christmas-ready upgrades
- Holiday table is **accurate and well-hedged** (Christmas Day: "Most locations closed"; Christmas Eve: "Open, reduced hours") ✓ — matches all external trackers.
- **Changes:** (1) add explicit 2026 dates ("Christmas Eve — Thursday, December 24, 2026… Christmas Day — Friday, December 25, 2026"); (2) add FAQ "**Is KFC open on Christmas Day 2026?**" and "**Is KFC open on Christmas Eve 2026?**" (use A2 table + locator/app advice) with FAQPage schema; (3) add a line linking your new dedicated Christmas page; (4) weekly-hours table says "10:30 AM open" as *the* typical time — note real variation (10:00/10:30/11:00 AM openings; 10 PM–midnight closings per official location pages); (5) fix stray lowercase "kfc opening hours" in the delivery section.

## C5. `/kfc-bucket/`
- **P0:** Table heading "**Per 6 Piece Order**" sits above an 8/12/16-piece table — wrong label (leftover).
- **P0:** Bucket price table ($19.99/$27.99/$34.99 chicken-only) **conflicts with homepage** ($21.99/$28.99/$34.99) — unify.
- **Kentucky Grilled Chicken** is listed as a bucket flavor "at select locations" — it is **not on the US national menu** (current flavors: Original Recipe, Extra Crispy, Double Crispy Hot / Hot & Spicy, Nashville Hot at many stores; wings can be Original Honey BBQ or Nashville Hot per Oct 2026 store menus). Replace or move Kentucky Grilled to a "discontinued/seasonal — rarely found" note. **This is exactly the "outdated item → what replaced it" fix you asked for.**
- Add a "Bucket of the Day $10 (Mon–Fri)" pointer with the *verified* weekly lineup, and a Go Buckets mini-section (the new snack bucket) — internal links.
- Piece-nutrition table is plausible (OR values) — label it "Original Recipe"; ranges on homepage use OR+Extra Crispy mixes — label that too.
- "Add sauces… usually free, 1 to 2 per order" — sauces are $0.25–$0.39 each per your own homepage; align.

## C6. `/kfc-breakfast-menu/`
- Framing is honest and good ("most US locations don't serve breakfast") ✓ — matches reality.
- Fixes: typo "**eamrly**" → "early"; the **United Kingdom section trails off** into a stray "KFC Breakfast Menu" heading with no content (finish or delete); prices conflict with homepage (Biscuit $1.50 vs $1.29; Chicken Little $2.99/300cal vs $2.79/350cal; Classic Sandwich $4.99 vs $5.49; Fries $3.49 vs $3.79) — unify with the canonical table; "Mac & Cheese Bowl $5.00" should appear on the homepage Bowls section too (cross-consistency); "KFC specials today page" phantom link → /kfc-deals/.

## C7. Day-special pages (Mon/Tue/Wed/Thu/Fri/Sat/Sun) — shared issues
**All pages:** reuse ONE canonical, dated Bucket-of-the-Day table (see A4 caution); every occurrence of the **expired KFSPEED code** (Monday "current app promo, a free bucket with a $15 online purchase", Friday "KFSPEED code" table row + FAQ) must go; the line "trackers list the current run closing around mid October 2026" (Monday) is stale — reframe as ongoing weekday offer with weekly verification.

- **`/kfc-monday-specials/`:** fix "**## Conc**" → "Conclusion"; remove/replace KFSPEED reference; "Monday Madness… KFC Ghana" FAQ is a nice touch (keep). Best page of the set otherwise.
- **`/kfc-tuesday-special/`:** Title tag still says "**(October 2026)**" → "(December 2026)". Content (history of $10 Tuesday → May 4 expansion) is good ✓. Price sanity: "regular 8-pc dark meat $18.99–22.79" vs bucket page $19.99 — harmonize ranges.
- **`/kfc-wednesday-special/`:** good dual coverage (wings + Country Fried Steak $4.99 select stores) ✓ — matches Groupon. Keep; refresh date stamps; note steak deal is **in-store, select stores, while supplies last**.
- **`/kfc-thursday-deals/`:** solid ✓. Update "One current local listing gives October 15, 2026 as an end date" (stale); FAQ "What is in the $8 box" first-person "I could not confirm" → neutral voice.
- **`/kfc-friday-special/`:** remove **KFSPEED** from the "Other Deals" table and FAQ ("What KFC deals are on right now?" still advertises it); Black Friday FAQ is now past — replace with a **Christmas-week deals** note (Dune meal, holiday bundles). Claims "24 nuggets… 21%–39% below regular price" ✓ fine.
- **`/kfc-saturday-special/`:** **P0** fix "## Conc" + wrong Conclusion text (currently a copy-pasted FAQ answer) + **delete the AI-artifact sentence** ("The supplied Facebook link is an answers page, and I could not verify the Instagram reel…"). The honest "there is no Saturday deal" angle is good — keep it, and pitch Saturday as "normal menu + Rewards + Dune meal" instead.
- **`/kfc-sunday-specials/`:** "Sundays by KFC" explainer is genuinely useful ✓. But the examples table stops at **February 2026** — add "Recent Sundays (December 2026)" examples or a "check your Deals tab this Sunday" banner so it doesn't read as abandoned. Value table ($5 bowls incl. Cheesy Nuggy Gravy Bowl) is good — those bowls belong on the homepage too.

## C8. Legal & trust pages (About / Contact / Disclaimer / Privacy / Terms / Cookie)
- Solid overall: clear "**not affiliated with KFC**" disclaimers on About/Disclaimer/Contact ✓, AdSense disclosure ✓, CCPA/GDPR/COPPA mentions ✓.
- Improvements: About Us's "Our Expert Team" is generic ("passion for pop culture") with no named authors → add 1–2 named author bios (matching the renamed "themcdmenu" profile) + a "How we verify prices" methodology block (sources, verification cadence) — cheap, big E-E-A-T lift. Terms' "Governing Law" says only "applicable laws" — specify a jurisdiction. Contact uses a personal Gmail — fine, but a `contact@kfcmenu-prices.com` forwarder looks more credible. "The best way to [know us] and get in touch" — awkward anchor text.

---

# PART D — PRIORITIZED ACTION PLAN

## 🔴 P0 — Critical (do TODAY; these are live errors/trust breaks)
| # | Task | Page(s) | Time |
|---|---|---|---|
| 1 | Delete raw editing note + "KFC savings" fragment rendering publicly | /kfc-discount-codes/ | 5 min |
| 2 | Remove expired **KFSPEED** offer everywhere (or mark EXPIRED with end date Oct 11, 2026) | /kfc-deals/, /kfc-monday-specials/, /kfc-friday-special/ | 20 min |
| 3 | Fix tenders prices ($21.99 → $28.99/$34.99 copy-paste block) | Homepage Family Meals | 10 min |
| 4 | Fix "## Conc" headings + Saturday's wrong Conclusion | /kfc-monday-specials/, /kfc-saturday-special/ | 10 min |
| 5 | Delete AI-agent narration ("The supplied Facebook link…") | /kfc-saturday-special/ | 5 min |
| 6 | Re-date /kfc-deals/ header ("As of October 4, 2026" → December) and scrub "through October 11/15" references | /kfc-deals/, /kfc-thursday-deals/, /kfc-monday-specials/ | 30 min |
| 7 | Fix "$2.9" → $2.99, "Hot Chicken ThighBucket" → "Chicken Thigh", "Mashed Pota.", "Mike's Hot Chick. Combo", "Per 6 Piece Order" heading | Homepage, /kfc-bucket/ | 30 min |

## 🟠 P1 — Top priority (this week, Dec 12–15 — Christmas traffic window)
| # | Task | Page(s) | Why now |
|---|---|---|---|
| 8 | **Create "Is KFC Open on Christmas Day & Eve 2026?"** page (use A2 table; FAQ schema) | NEW page | Competitors already rank; searches peak Dec 20–25 |
| 9 | **Create "KFC Christmas Menu & Holiday Deals 2026"** page (Dune meal, Festive Feast status-check box, DIY bucket spread, Japan sidebar, gift cards) | NEW page | Same |
| 10 | Link both new pages from the homepage hero/FAQ + /kfc-hours/ + /kfc-deals/ | Homepage, hours, deals | Fast indexing + PageRank |
| 11 | Add **Dune 12th Spice Meal** + Treats of Arrakis + Fremen Blue Lemonade everywhere relevant (Latest section, deals, drinks, FAQ) | Homepage + deals | It's the live holiday LTO until supplies last |
| 12 | Add **Go Buckets** (and Sour Cherry Lemonade) | Homepage Latest/Deals | Missing since Oct 5 — "new items" queries |
| 13 | Verify in the KFC app **today**: Bucket-of-the-Day lineup, $11 Box Feast contents, Festive Feast availability, Taste of KFC 2-Pc price → update the canonical table + stamp "Verified on [date]" | All deals pages | One source of truth |
| 14 | Rewrite /kfc-discount-codes/ per C3 (Rewards-first, honest code policy, "Christmas codes" section) | /kfc-discount-codes/ | Top-of-funnel keyword, currently broken |
| 15 | FAQ refresh: "New menu items in 2026" answer + add Christmas FAQs | Homepage | Captures FAQ snippets |

## 🟡 P2 — Medium (within 2 weeks)
| # | Task | Page(s) |
|---|---|---|
| 16 | Add missing items: Smash'd Potato Bowls, Mac & Cheese Bowl, Cheesy Nuggy Gravy Bowl, Nashville Hot, Honey Chili Crisp + Jalapeño Ranch sauces | Homepage sections |
| 17 | Resolve cross-page price matrix (B4) with one canonical price table | Site-wide |
| 18 | Schema pass in Rank Math: FAQPage on all FAQ blocks (homepage, deals, hours, breakfast, bucket, day pages, Christmas pages), BreadcrumbList, ItemList for price tables; validate in GSC/Rich Results Test | Site-wide |
| 19 | Replace Kentucky Grilled Chicken on bucket page (discontinued in US) with Nashville Hot / Double Crispy Hot; add "Discontinued & where they went" mini-guide (great topical authority content) | /kfc-bucket/, new section |
| 20 | Finish/remove the empty UK breakfast section; fix "eamrly"; unify breakfast-vs-homepage prices | /kfc-breakfast-menu/ |
| 21 | Fix "18,000 restaurants/118 countries" → ~30,000/150+ countries | Homepage |
| 22 | Refresh /kfc-sunday-specials/ with Dec 2026 Sunday examples; remove "mid October 2026" tracker language on Monday page | Sunday, Monday |
| 23 | Kill phantom references ("KFC specials today page", "full catering guide") — link or create | Homepage, breakfast |

## 🟢 P3 — Low / quick wins (ongoing)
| # | Task |
|---|---|
| 24 | Rename author "themcdmenu" + add author bios (About page "Our Expert Team") |
| 25 | Post taxonomy: move off "Uncategorized" into Deals/Day Specials/Buckets/Hours/Guides |
| 26 | Title polish ("Active **Kfc**…" casing; Tuesday "(October 2026)" tag) |
| 27 | Soften "Verified Prices/official sources" badges to average-price language; add "last checked" stamps per table |
| 28 | Soften Secret Menu claims; specify Governing Law jurisdiction; branded contact email |
| 29 | Calendarize: re-verify all deal pages every Monday; plan "KFC New Year's Hours 2027" + "KFC Super Bowl 2027 deals" pages for January |

---

# APPENDIX

## A. Suggested Christmas sprint (Dec 12–15 publishing plan)
- **Dec 12 (Sat):** all P0 fixes live.
- **Dec 12:** publish "Is KFC Open on Christmas Day & Eve 2026?" (with FAQPage schema) + "KFC Christmas Menu & Holiday Deals 2026" (with Festive Feast verify-box).
- **Dec 13:** homepage hero: "🎄 KFC Christmas 2026 — hours, holiday menu & real deals" linking both; update Latest section (Dune + Go Buckets).
- **Dec 14:** discount-codes rewrite live; request indexing in Search Console for the 2 new pages + homepage.
- **Dec 15–24:** monitor @kfc X + kfc.com/newsroom for surprise Christmas drops (historically: app freebies, gift-card promos); update the Christmas page's "Last checked" line every 3–4 days.

## B. Verification checklist (15 minutes in the KFC app, Dec 12)
- [ ] Bucket of the Day: what is Monday vs Wednesday right now? (24 nuggets vs 10 wings dispute)
- [ ] $11 Box Feast: 5 nuggets or 2 tenders?
- [ ] Taste of KFC 2-Pc meal: $4.99, $5, or $5.99?
- [ ] Is the $25 Extra Crispy Festive Feast orderable? (Search "Festive" in Deals)
- [ ] Are Mike's Hot Honey items on your sample store? (they're regional in places)
- [ ] 8-Pc Chicken Only price at 2 sample stores (resolves $19.99 vs $21.99)
- [ ] Does the menu show Nashville Hot / Double Crispy Hot? (replace Kentucky Grilled)
- [ ] Any "12th Spice" add-ons priced? (meal from $10.99; Treats $1.99; Fremen Blue Lemonade $3.29 / half-gallon $3.99)

## C. Reference list (key sources)
1. KFC Newsroom — "KFC Adds a 12th Spice… Dune: Part Three" (Nov 30, 2026): kfc.com/newsroom
2. KFC Global press release — Marvel "Doomified" menu (Nov 4, 2026; NOT available in US): global.kfc.com/press-releases
3. PRNewswire — "$25 Extra Crispy Festive Feast & Gravy Flight" (Nov 17, 2025): prnewswire.com
4. PRNewswire — Smash'd Potato Bowls launch (Jan 29, 2024): prnewswire.com
5. USA Today — "KFC launches new Go Buckets… under $4" (Oct 6, 2026)
6. Food Network — "KFC Introduces Go Buckets" (Oct 7, 2026)
7. Allrecipes — "Boneless Bucket For One + Saucy Season" (May 5, 2026)
8. The Takeout — "7 Big Changes Coming To KFC In 2026" (Feb 24, 2026)
9. Brand Eating — "KFC Introduces New 12th Spice Inspired by Dune" (Dec 1, 2026)
10. EatDrinkDeals — "KFC Deals: Dune 12th Spice Meal, $3.49 Go Buckets, $10 Weekday Buckets" (Dec 1, 2026)
11. Groupon — "KFC Coupons & Deals" (Nov 19, 2026) — Rewards mechanics
12. SimplyCodes — "KFC Promo Codes & Coupons December 2026" — "no verified public codes; none released in 2+ years"
13. SoraNews24 / News Minimalist / Mynavi — KFC Japan "Flying Christmas" (Dec 2–18, 2026)
14. KFC Menu Hub — "Is KFC Open on Christmas Day 2026?" + "KFC Thanksgiving Dinner" (Nov 2026) — competitor + holiday-arrangement intel
15. FindHoursToday / FoodHoursToday / OpenHoursToday — KFC holiday hours 2026 (Sept–Nov 2026)
16. Charlotte On The Cheap — "Christmas dinner to go 2026" (updated Dec 9, 2026) — lists $25 Festive Feast this season (verify!)
17. kf-menu.com — "KFC Dune Meal (2026): 12th Spice, $10.99 Price" (Dec 2, 2026) — competitor structure to beat
18. Official social: @kfc on X (1.5M), facebook.com/KFC (61M), instagram.com/kfc, @kfc on TikTok, youtube.com/@KFC

## D. Method notes & limitations
- Prices on kfc.com's national menu are **not published** (franchise-set); all prices above are typical US averages and must be spot-checked in the app (see B).
- JSON-LD schema output couldn't be inspected headlessly; findings in B2 are based on the plugin fingerprint (Rank Math present, Yoast absent) and page structure — confirm via Search Console + Rich Results Test.
- "Last modified" dates from the WP REST API (Dec 2 / Nov 6 / Aug 20) were used as freshness evidence; several pages were modified in December while their content still describes October — update content, not just timestamps.

---
*Report prepared December 11, 2026 for kfcmenu-prices.com. Delivered in the burger-king-breakfast-menu-website workspace at the client's request.*
