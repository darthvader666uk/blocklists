# Changelog

Dated entries for this project, newest first. Current status, install
instructions and the active list stack live in the [README](README.md).

---

## 4 December 2026

### 🚫 Blocked Confido Network redirect tracker

Twice on 4 Dec an ad on a comp page sent the whole Firefox tab to BOTB a few seconds after
load, with no click: `trk.confidonetwork.net/trk.php` to `go.botb.com` to `www.botb.com`.
Seen on `marketing.edinburghairport.com` and `comps.marieclaire.co.uk`. The AGH querylog
shows the PC resolved `trk.confidonetwork.net` through AdGuard Home unblocked.

- Added `||confidonetwork.net^` to the master list (Adgoal / SmartRedirect section). Only
  `trk.` and `send.` exist on that domain, so the whole domain goes. The corporate site is
  `confidonetwork.com` and `botb.com` both stay reachable.
- Not in HaGeZi Pro, Pro++ or TIF, OISD Big, the AdGuard DNS filter, EasyList, EasyPrivacy
  or uBO filters, so no list in the stack was catching it.

### 🔒 NordVPN analytics re-blocked

The 4 Dec review of the querylog found our own `@@||nord*.com^` allow was overriding HaGeZi
Pro's block on `applytics.nordvpn.com` (NordVPN app analytics, 19 lookups a day from the PC).
Added `||applytics.nordvpn.com^$important`, which wins over the allow. The VPN itself is not
affected.

Master list: 377 rules to 379 (148 blocks, 231 allows).

---

## 28 November 2026

### 🧹 Filter set tidy-up: 13 rules removed, master footer rewritten

A full pass over `filterlist.txt` and the 13 streaming lists. All 227 exact block hosts and
266 exact allow hosts still resolve (checked against 1.1.1.1), so nothing was dead.

- Removed `||apple-relay.akamaized.net^` from the master list. It sat under the same host's
  allow, and iCloud Private Relay must never be blocked.
- Removed 11 master-list allows already covered by a parent allow (`||x^` matches every
  subdomain): `api.posteo.de`, `play.itunes.apple.com`, `www.googletagmanager.com`,
  `clk`/`clkuk.tradedoubler.com`, `gsp-ssl.ls-apple.com.akadns.net`, and the `*.` forms of
  `gs-loc.apple.com`, `ls-apple.com.akadns.net`, `itunes.apple.com`, `applepay.apple.com`,
  `mystnodes.com`.
- Removed `@@||play.ovp.peacocktv.com^` from the Peacock list, covered by `ovp.peacocktv.com`.
- Rewrote the master list's limitations footer. It claimed 85%+ on Roku and Sky Glass and
  "verified working" for HBO Max. It now carries the same per-service figures as the README.

Master list: 389 rules to 377 (146 blocks, 231 allows). Peacock: 23 to 22.
Left alone on purpose: child rules in one streaming list covered by a parent in another
(for example `s0.2mdn.net` in Peacock, `2mdn.net` in Sky Glass). Each list is subscribed
on its own, so they are not duplicates.

---

## 22 November 2026

### 📺 HBO Max on Sky Glass: `emea-free` blocks disabled

HBO Max on Sky Glass loaded no videos. The AdGuard Home query log showed the player fetching
content from `cf.eu.prd.media.max.com`, then hitting `cf.emea-free` and `gcp.emea-free`
(both blocked by `hbo.txt`), then falling back to the `oceania-free` hosts. The three
`cf/akm/gcp.emea-free.prd.media.max.com` rules added on 28 September are now commented out.

---

## 14 November 2026

### 🐦 Tweet videos without X: `user-tweet-video.js` uBO scriptlet

Added `ublock/user-scriptlets.js` with one user scriptlet, `user-tweet-video.js`. It shows the
video or photos in Twitter/X embeds that never loaded, without loading anything from x.com.
Found on The Poke (a DigitalBox site), where the `digitalbox-social-consent` plugin holds back
`platform.x.com/widgets.js` until the cookie pop-up reports TCF consent. uBO's cookie lists mean
that never happens, so every tweet stayed a plain quote. Our `syndication.twitter.com` block was
NOT the cause.

The scriptlet takes each tweet's ID, asks FxTwitter's API (`api.fxtwitter.com`) for its media,
and adds it under the quote. Videos load only when you press play, each in its own sandboxed
frame that sends no referrer (X's `video.twimg.com` returns 403 to another site's referrer).
The first version set `no-referrer` on the whole page, which could break forms on other sites,
so it was moved into the frames before switching it on everywhere with `*##+js(user-tweet-video.js)`.

uBO's resource parser ends a scriptlet at the first blank line, so the file has none. Setup
steps are in [ublock/README.md](ublock/README.md).

## 30 October 2026

### 🎬 Paramount+ web player fixed: `cdn.privacy.paramount.com` allowed

Moved `cdn.privacy.paramount.com` from a block to an `@@` allow in
`filterlist.streaming.paramount.txt`. It was filed as low-risk analytics, but it serves the
OneTrust consent script (`optanon`) the web player depends on. With it blocked, the player
crashed on `alloy is not defined` and showed a black screen in Firefox. It is an allow rather
than a plain delete because Hagezi likely blocks it too. Rule count unchanged at 23.

## 19 October 2026

### 🎞️ streamff video CDN allowed: `cdn.hostedhost.top`

Added `@@||cdn.hostedhost.top^` to `filterlist.txt`. streamff.com loads every clip's poster and
MP4 from this host, so with it blocked the videos never played. It was caught by Dandelion
Sprout's Anti-Malware blanket `||*.top^` TLD rule, not a listing of the host itself. Only the
`cdn.` host is allowed, the rest of `.top` stays blocked.

## 14 October 2026

### 💬 Intercom live chat unblocked

Removed `||intercom.io^` and `||intercomcdn.com^` from `filterlist.txt`. They were filed under
AI chatbot tracking, but Intercom is the live chat platform itself, so the rules broke support
chat on every site that uses it. Found on Habito, where `api-iam.intercom.io` was blocked by
the master list. `intercom.chatgpt.com` stays blocked.

## 13 October 2026

### 📺 ITVX pre-roll host allowed: `toots-a.akamaihd.net`

Added `@@||toots-a.akamaihd.net^` to `filterlist.txt` and dropped it from `ukcatchup`.
Once `tom.itv.com` resolved, the player fetched the pre-roll from this host, which HaGeZi Pro
and `ukcatchup` both blocked. A failed pre-roll also shows 06-01, so fresh episodes never
started, while resuming one (no pre-roll) worked.

### 📺 ITVX unblocked: `tom.itv.com`

Added `@@||tom.itv.com^` to `filterlist.txt`. It CNAMEs to `itv-ads.aimatch.com`, which
AdGuard DNS filter blocks, and ITVX answers that with "Ad blocker detected" (error 06-01)
and no playback, with uBlock off. HaGeZi dropped it from Pro for the same reason
([hagezi/dns-blocklists#9690](https://github.com/hagezi/dns-blocklists/issues/9690)).
ITVX on-demand ads come back. The `ukcatchup` note that called this block a win is corrected.

The allow did nothing at first: AGH's upstreams included `dns.adguard-dns.com` (AdGuard's
filtering resolver) in parallel mode, so it often answered `0.0.0.0` after AGH had already
allowed the name, and the optimistic cache kept serving it. Swapped for an unfiltered upstream
in the AGH settings (not part of this repo), then cleared the AGH cache.

### 🔒 Meta Pixel blocked: `connect.facebook.net`

Added `||connect.facebook.net^` to `filterlist.txt`. None of the running lists
(HaGeZi Pro, OISD Small, AdGuard DNS filter) block it, only HaGeZi Ultimate does, so
shop sites were loading the Pixel on every device without uBlock and feeding browsing
into Instagram ad targeting.

- The Instagram and Facebook apps do not use this domain, so they are unaffected.
- Breaks "Log in with Facebook", embedded Facebook posts/comments and Messenger chat
  widgets on third-party sites.
- This cuts targeting, not the ads. Instagram ads come from the same hosts as the feed
  and cannot be blocked at DNS. Server-side Conversions API events are also out of reach.

### 🔍 AdGuard Home stack audit against the live config

Read the live `AdGuardHome.yaml` (35 lists) and measured every list against HaGeZi Pro for
the domains it adds. Full numbers in the local research notes.

- **Swapped:** Dandelion Sprout's Anti-Malware to its AdGuard Home build. The browser build
  writes its rules with `$all`/`$doc`, which AGH ignores, so about 10 of 14,058 rules ran.
- **Added:** HaGeZi TIF Mini (~236K, about 78K domains not otherwise covered).
- **Removed:** StreamNoAds (AI-generated entries, ~80 of 150 domains do not resolve, and it
  root-blocked `yospace.com`, which UK live streams use) and FTPrivacy Smart TV (no update
  since 2022).
- **Removed both DNS allowlists**, never documented here. *uBlock filters – Unbreak* is a
  browser list: 6 of its 1,281 rules work in DNS, one of them unblocking
  `ads.digital.disneyadvertising.com` against the Disney list. *Coupert Whitelist* unblocked
  data brokers and tag managers (bluekai, tealium, ensighten, tealeaf, thebrighttag) as well as
  affiliate redirects.
- **`filterlist.txt`:** 12 allow rules replace Coupert's affiliate hosts that were not already
  allowed (CJ `jdoqocy`/`qksrv`, Pepperjam, Affiliate Future, Commission Factory, AvantLink),
  so cashback keeps tracking without the brokers.
- **Skipped:** HaGeZi spam-tlds (blocks every `.shop`/`.store`/`.online`/`.site`, reversing
  the September advice), Pop-Up Ads (fully inside Pro), 1Hosts Lite (maintainer gaps).
- **README:** the stack table now records the 34 live lists instead of the 37-list target.

### 🧩 uBlock Origin desktop: 19 → 21 lists

- **Re-enabled EasyPrivacy.** It is a uBO default, and the 30 September trim switched it off.
  It is the only list in the set that blocks the Meta Pixel by path (`facebook.com/tr`,
  `fbevents.js`), which DNS cannot do.
- **Enabled** AdGuard/uBO URL Tracking Protection (`utm_` and similar link tags), Online
  Malicious URL Blocklist (URLhaus, path-level malware URLs) and Peter Lowe's list. The last
  two are uBO defaults that were also off.
- **Removed** HaGeZi PRO and HaGeZi native.amazon. AdGuard Home already blocks those domains
  before the browser sees them. Firefox DNS over HTTPS is off, so the browser does use AGH.
- **`ublock-main.txt` no longer publishes the Trusted sites list.** It named banks, accounts
  and home hostnames. Only uBlock's built-in `-scheme` defaults remain. Earlier commits still
  hold the old list.

---

## 30 September 2026

### ✂️ uBlock Origin desktop list trimmed: 65 → 19

Modelled on the Android set, which Firefox mobile forced down to a smaller size and
which turned out to block MORE visually. AdGuard Home covers DNS, so uBO is there for
cosmetic filters, scriptlets and path rules.

- **Added:** EasyList and the EasyList annoyance lists (cookie notices, social widgets,
  other annoyances, newsletters, notifications) as uBO built-ins, replacing the
  imported URLs.
- **Removed from uBO:** the master `filterlist.txt`. Its allow rules (`imasdk.googleapis.com`,
  `ad.doubleclick.net`, `googletagmanager.com`) override EasyList's blocks in uBO.
- **Removed:** every TV/device list (Roku, Samsung, LG, Huawei, Vivo, Xiaomi, TIF, TIF-IPs,
  smart-TV lists, AdGuard `filter_7`), TV streaming lists, HaGeZi DoH/VPN/Proxy Bypass
  (already gone from AGH), StreamNoAds, OISD small, yokoffing, and duplicate copies of
  uBO Badware/Privacy, Fanboy Social and AdGuard 3/14/17.
- Settings and trusted sites are unchanged. My filters gains one rule,
  `||web.whatsapp.com/wam` (WhatsApp Web's analytics beacon, from EasyPrivacy). It never
  worked before because the master list's `@@||web.whatsapp.com^` overrode it.

Android runs HaGeZi Multi NORMAL rather than PRO. PRO was too big for uBO on Firefox
Android. Desktop keeps PRO.

## 28 September 2026

### 🧹 Full filter review

Four-way review of every AdGuard file: per-service research (US, UK, devices),
every host resolved against 1.1.1.1 and 8.8.8.8, and a cross-file check.
Rules: master 474 → 369, streaming lists 290 → 164. Almost everything removed
was already doing nothing.

**Rules AdGuard Home was ignoring**
- About 50 master rules used `$third-party` or `$domain=`. AdGuard Home drops any
  rule with a modifier it doesn't support, so the whole Meta/Instagram/WhatsApp
  section (Section 5) and blocks like `t.co`, `linkedin.com`, `adjust.com` never
  ran. Removed. The Meta pixel hosts are covered by the third-party lists.
- Broken syntax: `peacock.txt` video allow was regex without slashes (fixed to
  `/.../`, so it now actually protects playback), `paramount.txt` Conviva allow
  was mangled (now `@@||cws.conviva.com^`), `paramount.txt` imasdk rule had an
  inline comment (removed), `startpage.com/sp/adsense/` was a path rule (removed).

**Behaviour changes**
- Removed 12 allows for whole domain endings (`*.online`, `*.click`, `*.shop`,
  `*.help`, `*.site`, `*.games`, `*.biz`, `*.wedding`, `*.wales`, `*.cymru`,
  `*.email`, `*.fit`). They overrode every block under those endings, TIF
  malware blocks included. Replaced with `@@||currys.biz^`, the others' known
  sites already had rules. `||urush1bar4.online^` and `||vaicore.site^` now fire.
- `peacock.txt`: dropped `||mediatailor.us-east-1.amazonaws.com^`, it blocked
  AWS MediaTailor for every customer in the region (Roku Channel, Pluto live).
- `amazon.txt`: dropped the `unagi.amazon.com` / `fls-na.amazon.com` allows,
  which cancelled HaGeZi native.amazon's Fire TV telemetry blocks.
- `roku.txt`: dropped `||captive.roku.com^` (connectivity check).

**Added**
- `hbo.txt`: `cf/akm/gcp.emea-free.prd.media.max.com`, the UK/EMEA ad hosts
  (AdguardTeam/AdguardFilters #215201). The existing amer-free ones are US only.
- `disney.txt`: `/^diproton-ads-[^.]+\.hulu\.com\.akadns\.net$/`, Disney's ad
  decision servers via CNAME (r/pihole 1k5zxxf). May cause a 10-15s skip or a
  "Commercial break in progress" screen on some devices.

**Dead weight removed**
- 104 block and 14 allow rules for hosts that no longer exist (NXDOMAIN).
- Pluto, Tubi, Hulu and Apple TV were almost entirely guessed hostnames. Kept
  as documented stubs so the AdGuard Home subscriptions stay valid.
- Roku's 28 codename hosts (all dead, the regex covers live variants) and two
  regex lines that only repeated plain rules. The German Sky/WOW section.
- Duplicates and child rules already covered by a parent, plus blocks that an
  allow elsewhere always overrode (e.g. `||googletagmanager.com^`).

**Comments corrected**
- The "AdGuard Home can't do regex" notes in `hbo.txt` and `roku.txt`.
- Effectiveness figures, "Last Updated" dates, "DAI" (Dynamic Ad Insertion),
  Hulu's ad stack (Disney's own server, not Google DAI), Apple TV (no ad tier),
  `toots-a.akamaihd.net` (ITV's own host, not shared), Sky AdSmart (blocking
  may give blank breaks), and the master's rule counts.

**Validator**
- `validate-filters.sh` now checks AdGuard files for unsupported modifiers,
  inline comments, path rules, regex syntax outside `/.../`, invalid regex and
  duplicate allows. Run against the old files it flags 56 problems.

**iCloud Private Relay unblocked**
- Private Relay should not be blocked. The 2026-08-19 change that blocked it
  (`mask`, `mask-h2`, `apple-relay.*`) was an oversight, and `@@||*.icloud.com^`
  was overriding the `mask` rules anyway. Removed the blocks and switched on
  the relay allows so no third-party list can block it either.
- Same principle for the other Apple blocks an allow was overriding
  (feedbackws, news analytics-events, bare `apple-dns.net`): the allow is the
  intent, so the blocks went.
- Trade-off: with Private Relay on, Safari on Apple devices resolves DNS
  through the relay, so AdGuard Home doesn't filter Safari browsing.

### ✅ Allowlist: firebaseremoteconfig.googleapis.com (Costco UK login)

- `@@||firebaseremoteconfig.googleapis.com^` in the master list. Firebase
  Remote Config serves feature flags, not ads. Costco UK's site fetches its
  config there, and with it blocked the login bounced to
  `/maintenance/?err=1` (a 404 page). Confirmed fixed with an AGH custom rule
  before adding it here.
- Blocked by StreamNoAds, which can't be edited, so the allow rule lives in
  the master. It's global (DNS can't scope it to one site), so any streaming
  app that toggles ads via Remote Config gets its config back too.

## 19 September 2026

### ✅ Allowlist: ad.doubleclick.net (click-through redirector)

- `@@||ad.doubleclick.net^` in the master list. This host is Google Ad
  Manager's click redirector (link -> ad.doubleclick.net -> 302 -> destination),
  so blocking it makes sponsored links and tracked buttons silently do nothing.
  Was being caught by the Peacock list's `||ad.doubleclick.net^` and by
  `||doubleclick.net^` in the master; the allow rule overrides both.
- Dropped the explicit block from the Peacock list. The ad-serving hosts
  (`googleads.g`, `pubads.g`, `securepubads.g`) stay blocked.

## 15 September 2026

### ➖ Removed HaGeZi DoH/VPN/Proxy Bypass from AdGuard Home

- It was blocking `nfct-prod-nordvpn-vernemq-*.elb.us-east-1.amazonaws.com`, the
  NordVPN browser extension's control channel (VerneMQ MQTT on an AWS load
  balancer). The list flags VPN infrastructure by design, so it will keep
  colliding with Nord.
- Removed outright rather than swapped for HaGeZi's DoH-only `doh.txt`, so the
  Roku/Fire TV hardcoded-DoH bypass protection it was added for on 19 Aug is
  **no longer covered**. `doh.txt` (3,316 rules, only touches Nord's own DNS
  resolvers) is the drop-in if that gap needs closing.
- Stack is now 37 lists target / 25 running.

### ✅ Allowlist: NordVPN AWS broker

- `@@/^nfct-prod-nordvpn-[a-z0-9-]+\.elb\.[a-z0-9-]+\.amazonaws\.com$/` in the
  master list. Regex because the hash rotates on redeploy. Kept even though the
  blocking list is gone, so the block cannot come back with it.
- Unrelated to HBO Max's "Are You Using a VPN?" banner, which appeared the same
  day: that is exit-IP reputation on Nord's own ASN (AS147049 PacketHub S.A.)
  and nothing at DNS changes it.

---

## 3 September 2026

### 📦 Gist → repository migration completed

- Moved from a flat GitHub Gist to `github.com/darthvader666uk/blocklists`, split
  into `adguard/`, `ublock/` and `plugblock/`. Filenames unchanged; every
  subscription URL changed. See [MIGRATION.md](MIGRATION.md).
- All 14 AdGuard Home subscriptions re-pointed and verified (HTTP 200, non-zero
  rule counts).
- The old gist was **tombstoned, not deleted** — README replaced with a pointer
  and a `! MOVED` header added to every list, so existing subscribers keep
  working on frozen rules rather than getting a 404.
- A GitHub PAT committed to `.env` back in February blocked the first push
  (GH013). It was already revoked, but push protection matches the token
  *pattern*, not its validity — purged from all 200 commits with
  `git filter-branch`. Tree hash verified unchanged.

### 🔧 uBlock Origin files corrected

- `ublock-main.txt`: the 14 gist subscription URLs rewritten to repo URLs across
  `externalLists`, `importedLists` and `selectedFilterLists`.
- `ublock-filters-lite.txt`: **deprecated and frozen** — moved back to full
  uBlock Origin on Firefox. Kept published so subscribers don't 404.
- Fixed a real defect in that file: its `EXTERNAL FILTER LISTS` section held **48
  bare URLs with no `!` prefix**. In ABP syntax a bare URL is a network filter
  pattern, so uBO Lite was treating them as rules blocking any request
  containing that string — including the filter feeds they documented.

### 📊 Documentation reconciled against the files

Every rule count in the README was re-derived from the actual lists. Most were
wrong. Notably **HBO was documented as "131 rules" since 17 April 2026 — that
was the file's *line* count, mislabelled.** The list has never had 131 rules; it
peaked at 31 and sits at 18. No rules were lost.

Changelog entries split out of the README into this file.

---

## 📍 LATEST UPDATE: September 2, 2026

### 🔎 **CONFIG AUDIT — README reconciled against the live AdGuard Home config**

The running `AdGuardHome.yaml` was diffed against this README for the first time. They did not
match, and the README was the wrong one:

- **Live config had 26 blocklists, not the 35 documented here.** The Aug 7 / 12 / 19 changes below
  were written up but **never applied** to AdGuard Home.
- **Still enabled despite being listed as removed:** HaGeZi TIF (full) and AdGuard DNS filter —
  the latter mislabelled "AdGuard CNAME Trackers". Since the Aug 12 note blamed the filtered-rate
  drop on its *removal*, that explanation never held: it was running the whole time. It is
  DNS-native (unlike the browser lists) and is **kept** in the target stack, just renamed.
- **Documented as added but absent:** OISD Small, all six `native.*` device lists,
  `doh-vpn-proxy-bypass`, StreamNoAds, FTPrivacy/BlocklistProject Smart TV, DynDNS, Badware Hoster,
  Mobile App Banners. The Aug 12 "coverage gap closed" work was therefore **still open** at DNS level.
- **Six of this repo's own streaming lists were missing from AdGuard Home:** `roku`, `peacock`,
  `hulu`, `pluto`, `tubi`, `ukcatchup` — including Roku, the best-performing list at 40%+. They were
  loaded only in uBlock Origin, which does nothing for TVs and streaming sticks.
- **Browser-extension lists were loaded into DNS mode** (EasyList, EasyPrivacy, Fanboy's Annoyance,
  Cookie List, Annoyances, uBlock Privacy/Badware). AdGuard Home discards their cosmetic, scriptlet
  and path rules, so they inflated the list count while contributing almost nothing.
- **Every list reported `rules_count: 0` with no `last_updated`** — a likely cause of the low
  filtered rate, ahead of the SSAI explanation given below. Verify the rule counts are non-zero on
  the Filters page.

The corrected 38-list stack is in `.vscode/docs/adguard-home-stack.md` (local, not published).
**The table further down now documents that target stack, not the old 26.**

### ➕ New whitelist: Cruise Nation

`@@||cruisenation.com^` added to `filterlist.txt`. `www.cruisenation.com` was blocked by
**Threat Intelligence Feeds - IPs** — not by domain, but because it resolves to `216.150.1.193`,
a **Vercel shared IP** in the feed. Site verified live (HTTP 200). Expect this class of false
positive to recur for any Vercel / Cloudflare / Netlify-hosted site; each needs its own
`@@||domain^` entry.

---

## 📍 LATEST UPDATE: August 19, 2026

### 🟢 **OPTIMIZATION — 52% Rule Reduction + Apple/iCloud/CarPlay Allowlist + AI Chatbot/Windows/Reddit/Discord Blocks**

- **Filter list optimized from 882 → 425 rules (52% reduction)** using wildcards — critical for AdGuard DNS cloud (1K custom rule limit)
- **Added comprehensive Apple iCloud/iMessage/CarPlay allowlist** — gateway.icloud.com, setup.icloud.com, APNs, mzstatic.com, etc. now unblocked
- **Added AI chatbot tracking blocks** — OpenAI, Perplexity, Mistral, Cohere, HuggingFace, Meta AI
- **Added Windows 11 telemetry blocks** — diagnostic data, advertising ID (core Windows still works)
- **Added Reddit/Discord tracking blocks** — analytics and ads blocked, services still work
- **Added OISD Small** to both AdGuard Home and AdGuard DNS — lightweight supplement to HaGeZi Pro

---

## 📍 LATEST UPDATE: August 12, 2026

### 🟢 **COVERAGE GAP CLOSED — Native Device Trackers + DNS Bypass Prevention**

- **Added Hagezi `native.*` OEM device lists** (additive — NOT included in Multi PRO, which is only partial 🟨 for native coverage): `native.amazon` (Fire TV/Stick ad bidding, OTT DTB), `native.roku` (ACR, ravm.tv), `native.samsung` (TV telemetry, Adobe Analytics), `native.apple` (Apple TV analytics, SKAdNetwork), `native.lgwebos`, `native.tiktok` — ~2,100 domains that were previously only in the uBlock config, not AdGuard Home
- **Added Hagezi `doh-vpn-proxy-bypass`** — stops Roku/Fire TV hardcoded DoH from bypassing AdGuard Home's DNS entirely
- **New UK catch-up list: `filterlist.streaming.ukcatchup.txt`** — Channel 4 / All4 / My5 ad & measurement hosts (23 domains), replacing the broken upstream `UK-CatchupDNS` `domains.txt` (which had the entire Hagezi Pro list accidentally appended — 324k domains)
- **Whitelists unchanged:** Coupert + uBlock Unbreak + StreamNoAds whitelist (2,639 rules ≈ 0.1% of stack — not a factor)
- **Filtered-rate note:** dashboard % dropped from ~30% → ~8% after the Aug 7 stack slim-down. Expected: the overhaul removed the highest-hit-rate lists (AdGuard DNS filter, CNAME trackers, popupads) and DAI/SSAI makes streaming ads unblockable at DNS. Native.* + DoH bypass should recover genuine coverage without Pro++-style breakage.

---

## 📍 LATEST UPDATE: August 7, 2026

### 🟢 **BLOCKLIST STACK OVERHAUL — Verified Against Hagezi's Official Docs**

- **Reverted to Hagezi Multi PRO (`pro.txt`)** — his personal recommendation (Pro++ is "experienced users only, may contain false positives")
- **Kept:** TIF + TIF-IPs, DynDNS, Badware Hoster, Native Vivo/WinOffice, Dandelion Sprout's Anti-Malware (explicitly recommended for AGH), Perflyst Smart-TV, StreamNoAds + companion whitelist
- **Removed (redundant/FP sources, already curated inside Hagezi):** StevenBlack hosts, AdGuard DNS filter, AdGuard CNAME Trackers + disguised CNAME lists, Phishing Army Extended, ShadowWhisperer, Scam Blocklist, URLHaus, NoCoin, AdGuard Popup Hosts
- **Allowlists:** uBlock Unbreak + StreamNoAds whitelist + Coupert (required for extension)
- **Result:** 37 → 27 blocklists, ~3.7M → ~2.75M rules

---

## 📍 LATEST UPDATE: August 4, 2026

### 🔴 **CRITICAL FINDINGS - April 2026 Streaming App Updates**

**What Changed:**
- **Peacock:** Android v7.4.21 (April 13, 2026) broke ad blocking; iOS broken for weeks
- **Paramount+:** Switched to Google DAI (Direct Ad Injection) — DNS blocking now **0% effective**
- **Roku:** Upgraded with comprehensive regex patterns — still working ✅

**What You Should Know:**
- **Peacock & Paramount+:** Users are disabling app auto-updates to stay on older versions
- **Current Workaround:** Disable auto-updates in app stores, stay on Peacock v7.4.20 or earlier, Paramount+ v16.8 or earlier
- **Effectiveness Reality:** SSAI (Server-Side Ad Insertion) limits DNS blocking to 5-40% effectiveness across all streaming services

**Community Research:**
- Cross-verified against ozankiratli community gist (138⭐, last updated July 10, 2025)
- Latest gist comments show April 2026 app update breakage
- Reference: https://gist.github.com/ozankiratli/801ba17705e7f2a904d2e443af5a64f8
