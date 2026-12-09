# AUBAN WEBSITE — HANDOVER

**Date:** 9 December 2026
**Status:** Live in production on two domains

---

## 1. WHAT THIS PROJECT IS

The Auban group website: a static, dependency-free, two-language HTML site
(FR / EN) presenting the group's **three engineering forces**:

| Force | Entity | Scope |
|---|---|---|
| **IS** | Auban Technologies | Cyber Defence · Cloud · Data & AI · Ops & Resilience |
| **ADV** | Auban Advisory | M&A · Transactions · Corporate Finance · Diligence & Compliance |
| **COMPUTE** | Chimanimani Technologies | Sovereign AI · Quant · Robotics compute |

Chimanimani Technologies is presented as the sovereign compute pillar.
**Never mention Zimbabwe** in site copy (owner's explicit instruction).

### The co-equal rule is machine-readable too

The three forces are co-equal. This is enforced in **every** machine-readable
surface, not only the visible copy:

- `<html>` carries **no** `data-hierarchy` attribute. It used to say
  `data-hierarchy="technology-primary"`, which asserted a hierarchy the owner
  had explicitly rejected. Do not bring it back.
- The `<h1>` is `Auban` followed by a monospace line naming all three forces
  (`.hero-force-names`), then the tagline.
- `<title>`, `og:title`, `twitter:title`, `og:site_name` and the meta
  description name all three forces on both editions.
- The JSON-LD is a `@graph` whose root node is the **group** (`Auban`,
  `@id: https://auban.fr/#group`) with the three forces as `subOrganization`.
  The old model made `Auban Technologies` the root and the others
  `department` entries described as "division of Auban Technologies" — that
  framing is gone and must not return.

---

## 2. DOMAINS & DEPLOYMENT

### Canonical URLs (one per edition)

| Edition | Canonical URL | Served from |
|---|---|---|
| French | `https://auban.fr/` | `index.html` |
| English | `https://www.auban.eu/` | `en.html` |

Everything else is a **301 redirect** to one of those two:

| From | To |
|---|---|
| `https://www.auban.fr/…` | `https://auban.fr/…` |
| `https://auban.eu/…` | `https://www.auban.eu/…` |
| `https://auban.fr/en`, `/en/`, `/en.html` | `https://www.auban.eu/` |
| `https://www.auban.eu/en`, `/en/` | `https://www.auban.eu/` |
| `https://www.auban.eu/fr`, `https://auban.eu/fr` | `https://auban.fr/` |

`https://www.auban.eu/en.html` and `https://www.auban.eu/en` are the English
file and are served with a 200; the `<link rel="canonical">` points at
`https://www.auban.eu/`, which is how Google consolidates them. They cannot be
redirected, and two Apache behaviours make any attempt dangerous:

- **A redirect whose target is the request's own host and scheme is
  internalised.** Apache does not send a 301 to the browser; it re-enters the
  rewrite ruleset on the target path instead. A rule like
  `RewriteRule ^en/?$ https://www.auban.eu/ [L,R=301]` therefore silently
  becomes "rewrite /en to / and carry on", which is not what it looks like.
- **An internal rewrite re-runs the ruleset.** The root dispatch rewrites the
  root to `en.html` (on .eu) or `index.html` (on .fr); a rule that matches
  those file names sends the request straight back to the root, and the
  browser loops.

So: **never redirect a URL to its own host, and never add a rule that matches
the file the root dispatch rewrites to.** Redirect across hosts freely — that
is what actually reaches the browser.

The rules live in `.htaccess`. **The same `.htaccess` file is deployed to both
hosts**, so it must stay host-aware. `www.auban.fr` and `www.auban.eu` already
resolve to the same webroot (51.91.236.255) — verify with `Resolve-DnsName`
before changing any host rule.

### auban.fr — Git auto-deploy (primary pipeline)
- Repo: `github.com/BJM33/auban-website-deploy` (branch `main`)
- OVH hosting has Git deployment configured: **every `git push origin main`
  deploys automatically within ~30 seconds**. A push is a production deploy.

### www.auban.eu — SFTP manual deploy
- OVH hosting: `aubanee.cluster129.hosting.ovh.net` (free 100 MB plan,
  separate OVH account `vd412966-ovh`)
- **Git deployment is NOT available on this plan** (`allowedVcsWebsites: 0`).
- Deploy by SFTP: host `ssh.cluster129.hosting.ovh.net`, port 22, user `aubanee`.
- Python `paramiko` is installed and works for this.
- Webroot: `www/`
- **After pushing to `main`, the `.eu` host still needs its own SFTP deploy**,
  otherwise `www.auban.eu` keeps serving the old English page. This is the one
  step the git pipeline does not cover.

---

## 3. FILE STRUCTURE

```
website-deploy/            (git repo — source of truth for auban.fr)
  index.html               French edition
  en.html                  English edition (English canonical home is www.auban.eu)
  .htaccess                Host routing, HTTPS, canonical hosts, security headers
  olive-theme.css          Shared theme: palette overrides, SELF-HOSTED @font-face
                           rules, reduced-motion block
  assets/*.webp            Editorial images — face-free
  assets/*-640w.webp       Responsive variants (640w / 1080w / original)
  assets/fonts/*.woff2     DM Sans, JetBrains Mono, Manrope (self-hosted)
  assets/fonts/*-OFL.txt   SIL Open Font License texts
  favicon.svg, apple-touch-icon.png, og-*.png
  robots.txt, sitemap.xml, site.webmanifest
```

- `nl.html` (Dutch) was **removed** in `7a3c94f`. Do not reintroduce it.
- `sovereign-datacenter-vault.webp` is present but currently referenced by no
  `<img>`. It is kept deliberately (the owner's rule: do not remove images).

---

## 4. KEY CONTENT STRUCTURE

- **Top command ribbon:** 3 forces + hubs
- **Sticky header:** nav (Auban Technologies / Auban Advisory / Chimanimani
  Technologies / Pont Opérationnel / Carrières / Partenariats / Contact) +
  3 CTA buttons + a language switcher that links straight to the two canonical
  URLs (`https://auban.fr/` and `https://www.auban.eu/`).
- **Hero:** 3 pills, headline, 3 sub-cards (one per force)
- **Three-forces strip** (`.chimanimani-strip`): 3 equal cards, each with its
  own concept panel (`.force-note`), equal heights, badges IS/ADV/COMPUTE
- **Divisions section** (`#divisions`): 3 full-width stacked cards, each with
  service pillars, a blueprint diagram and a CTA. Anchors:
  `#div-technologies`, `#div-advisory`, `#div-compute` (nav links target these)
- **Auban Edge section** (`#edge-platform`): still present but UNLINKED from
  nav (nav link replaced by Chimanimani). Owner has not decided whether to
  keep, remove or merge it. **ASK BEFORE CHANGING.**
- **Operational Bridge** (`#bridge`): 3 pipeline columns (one per force)
- **Regulatory / industries / packages** (3 tabs incl. compute, 4 offers each)
- **Aude product section** (product, NOT one of the three forces)
- **Scoper** (`#cadrage`): division options incl. `compute`; JS maps in
  `divisionMap` (careful: this object was corrupted once by a bad insertion —
  verify with `node --check` after editing scripts)
- **Careers:** 5 roles incl. Principal Engineer — Sovereign Compute
- **Contact:** subject options incl. 3 compute options; channel `info@auban.fr`
- **Outlook popout modal:** 3 branches (advisory / technology / compute)

---

## 5. EMAIL DOMAIN SWITCH (important JS)

A script near `</body>` rewrites every `@auban.fr` address to `@auban.eu`
**only when the page is served from auban.eu** (checks `location.hostname`,
matching both `auban.eu` and `www.auban.eu`). It uses a MutationObserver to
catch dynamically generated Outlook modal links. Do not remove it.

> **The `@auban.eu` mailboxes do NOT exist yet** (owner explicitly said not to
> create emails). Since `www.auban.eu` is now the **canonical English home**,
> every contact link there currently points at an address that does not exist.
> Either create the mailboxes, or make the rewrite fall back to `@auban.fr`
> — a one-line change in the guard at the top of that IIFE.

---

## 6. CREDENTIALS & SECRETS

**Never commit secrets to this repo — it is PUBLIC.**

Credentials live in a local-only file outside the repo:
`C:\dev\web\ANTIGRAVITY-CREDENTIALS.md`
(SFTP password for auban.eu hosting; OVH API token details.)
Get the OVH API token revoked/rotated from the owner when done.

---

## 7. FONTS, IMAGES & MOTION

- **Fonts are self-hosted** in `assets/fonts/` and declared at the top of
  `olive-theme.css` with `font-display: swap`. Do **not** reintroduce a Google
  Fonts `<link>`: it leaks visitor IPs to a third party, adds a DNS + TLS hop,
  and blocks the first paint. The OFL licence texts ship alongside the files.
- **Every `<img>` has `srcset` + `sizes`.** 640w / 1080w / original variants are
  generated per image. The first image in the document is `loading="eager"`
  with `fetchpriority="high"`. This cuts the mobile image payload by ~80%.
- `prefers-reduced-motion` is honoured in `olive-theme.css`: the two looping
  animations (`.pulse-dot`, `.nexus-hub-coin`) are switched off and every
  transition collapses. Keep it that way when adding motion.

---

## 8. COOKIE CONSENT

- The banner appears on a first visit and stores the choice under
  `auban_eu_cookie_consent` in `localStorage`.
- The record carries a **`policyVersion`** and a **timestamp**; consent expires
  after **13 months** and is re-opened whenever the policy version changes.
- The preferences modal lists **no optional trackers**: there is no audience
  measurement, no advertising, no pixel, no social network, and fonts are
  self-hosted. The old "Sovereign Performance Telemetry" checkbox described a
  tracker that did not exist and was removed.
- `COOKIE_POLICY_VERSION` must be bumped when the policy text changes, so the
  banner re-opens for returning visitors.

---

## 9. VERIFICATION CHECKLIST (run after any change)

1. `node --check` each extracted `<script>` block (a malformed `divisionMap`
   once silently killed all JS on the page).
2. Render each file headless (Playwright, installed) and assert:
   - 3 division cards, equal-height three-forces cards
   - `setScoperDivision` and `openOutlookPopout` are `typeof function`
   - zero `pageerror`, zero console errors, zero horizontal overflow at
     1440px AND 390px
   - zero broken images
3. Check that `canonical`, `og:url` and `hreflang` on each edition match the
   canonical URLs in §2 — this is what keeps the two domains from competing.
4. HTML balance: parse with Python `html.parser`, no unclosed tags.
5. Live checks: `https://auban.fr/` (French), `https://www.auban.eu/`
   (English), emails show the correct domain per host, Chimanimani present.

---

## 10. DEPLOY PROCEDURE (auban.eu, no git)

```python
import paramiko
t = paramiko.Transport(("ssh.cluster129.hosting.ovh.net", 22))
t.connect(username="aubanee", password=SEE_LOCAL_CREDENTIALS)
sftp = paramiko.SFTPClient.from_transport(t)
for f in ["index.html", "en.html", ".htaccess", "olive-theme.css", "robots.txt", "sitemap.xml"]:
    sftp.put(f, "www/" + f)
# plus assets/ if images or fonts changed
```

FTP port 21 is blocked from this network; use SFTP port 22.

---

## 11. OPEN ITEMS / OWNER DECISIONS PENDING

1. **Auban Edge section**: keep, remove, or fold into Chimanimani? (unlinked now)
2. **@auban.eu mailboxes**: not created — and the English home is now on that
   domain, so this needs resolving (see §5).
3. **OVH API token**: still active with hosting write rights; owner should
   decide whether to revoke.
4. **Analytics**: the site has no audience measurement at all. For two B2B
   sites whose whole purpose is being found by a small number of named
   decision-makers, that is a real blind spot. A cookieless, self-hosted
   analytics tool on the OVH account would fill it without reintroducing a
   cookie banner or a third-party transfer.

---

## 12. HOUSE RULES FROM THE OWNER

- Three forces are co-equal: never relegate Chimanimani (or the others) — in
  the copy, in the markup, or in the structured data.
- Never mention Zimbabwe.
- Do not claim operational data centres; frame compute as being built.
- Do not remove or reduce images.
- Confidence in storytelling; avoid disclaimers like "no capacity today".
- Ask before restructuring the Auban Edge section.
