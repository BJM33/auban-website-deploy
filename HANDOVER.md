# AUBAN WEBSITE — HANDOVER TO ANTIGRAVITY AI

**Date:** 8 December 2026
**From:** Codex agent
**To:** Antigravity AI
**Status:** Live in production on two domains

---

## 1. WHAT THIS PROJECT IS

The Auban group website: a static, dependency-free, three-language HTML site
(FR / EN / NL) presenting the group's **three engineering forces**:

| Force | Entity | Scope |
|---|---|---|
| **IS** | Auban Technologies | Cyber Defence · Cloud · Data & AI · Ops & Resilience |
| **ADV** | Auban Advisory | M&A · Transactions · Corporate Finance · Diligence & Compliance |
| **COMPUTE** | Chimanimani Technologies | Sovereign AI · Quant · Robotics compute |

Chimanimani Technologies is presented as the sovereign compute pillar.
**Never mention Zimbabwe** in site copy (owner's explicit instruction).

## 2. DOMAINS & DEPLOYMENT

### auban.fr — Git auto-deploy (primary pipeline)
- Repo: `github.com/BJM33/auban-website-deploy` (branch `main`)
- OVH hosting has Git deployment configured: **every `git push origin main`
  deploys automatically within ~30 seconds**. No manual step needed.
- Hosting plan: paid OVH web hosting (managed by the main Auban OVH account).

### www.auban.eu — SFTP manual deploy
- OVH hosting: `aubanee.cluster129.hosting.ovh.net` (free 100 MB plan,
  separate OVH account `vd412966-ovh`)
- **Git deployment is NOT available** on this plan (`allowedVcsWebsites: 0`).
- Deploy by SFTP: host `ssh.cluster129.hosting.ovh.net`, port 22, user `aubanee`.
- Python `paramiko` is installed and works for this.
- Webroot: `www/`
- English edition is served at the site root via `.htaccess` host-based rewrite.

### Domain routing (in `.htaccess`)
- `auban.eu` / `www.auban.eu` root → `en.html` (English)
- `auban.fr` root → `index.html` (French)
- `/en`, `/nl`, `/fr` clean routes also work
- HTTPS forced on both domains; SSL is Let's Encrypt, already issued

## 3. FILE STRUCTURE

```
website-deploy/            (git repo — source of truth for auban.fr)
  index.html               French edition
  en.html                  English edition (served at auban.eu root)
  nl.html                  Dutch edition
  .htaccess                Domain routing, HTTPS, security headers, caching
  olive-theme.css          Shared theme overrides
  assets/*.webp            14 editorial images (all face-free)
  favicon.svg, apple-touch-icon.png, og-*.png
  robots.txt, sitemap.xml, site.webmanifest

C:\Users\johns\Desktop\1\Auban\   (working copies + build scripts)
  index.html / en.html / nl.html   mirrored source files (keep in sync!)
  .htaccess                         mirrored
  many apply_*.py / build_*.py     historical build scripts (mostly one-shot,
                                   do not rerun blindly — they patch HTML)
```

**Rule:** always edit `website-deploy/*`, then copy to the parent folder
(or vice versa) to keep the mirror in sync. The parent folder is NOT a git repo.

## 4. KEY CONTENT STRUCTURE (all three pages)

- **Top command ribbon:** 3 forces + hubs
- **Sticky header:** nav (Auban Technologies / Auban Advisory / Chimanimani
  Technologies / Operational Bridge / Careers / Partnerships / Contact) +
  3 CTA buttons (Tech Squads / Compute Engagement / Advisory Mandate)
- **Hero:** 3 pills, headline, 3 sub-cards (one per force)
- **Three-forces strip** (`.chimanimani-strip`): 3 equal cards, each with its
  own concept panel (`.force-note`), equal heights, badges IS/ADV/COMPUTE
- **Divisions section** (`#divisions`): 3 full-width stacked cards, each with
  service pillars, a blueprint diagram and a CTA. Anchors:
  `#div-technologies`, `#div-advisory`, `#div-compute` (nav links target these)
- **Auban Edge section** (`#edge-platform`): still present but UNLINKED from
  nav (nav link replaced by Chimanimani). Owner has not decided whether to
  keep, remove or merge it. ASK BEFORE CHANGING.
- **Operational Bridge** (`#bridge`): 3 pipeline columns (one per force)
- **Regulatory / industries / packages** (3 tabs incl. compute, 4 offers each)
- **Aude product section** (product, NOT one of the three forces)
- **Scoper** (`#cadrage`): division options incl. `compute`; JS maps in
  `divisionMap` (careful: this object was corrupted once by a bad insertion —
  verify with `node --check` after editing scripts)
- **Careers:** 5 roles incl. Principal Engineer — Sovereign Compute
- **Contact:** subjects incl. 3 compute options; channel `compute@auban.fr`
- **Outlook popout modal:** 3 branches (advisory / technology / compute)

## 5. EMAIL DOMAIN SWITCH (important JS)

A script near `</body>` rewrites every `@auban.fr` address to `@auban.eu`
**only when the page is served from auban.eu** (checks `location.hostname`).
It uses a MutationObserver to catch dynamically generated Outlook modal links.
Do not remove this; auban.fr must keep `@auban.fr` and auban.eu must show
`@auban.eu`.

**The `@auban.eu` mailboxes do NOT exist yet** (owner explicitly said do not
create emails). If asked to create them, they belong in the auban.eu OVH
account (5 GB / 1 mailbox included on the free plan).

## 6. CREDENTIALS & SECRETS

**Never commit secrets to this repo — it is PUBLIC.**

Credentials live in a local-only file outside the repo:
`C:\Users\johns\Desktop\1\Auban\ANTIGRAVITY-CREDENTIALS.md`
(SFTP password for auban.eu hosting; OVH API token details.)
Get the OVH API token revoked/rotated from the owner when done.

## 7. VERIFICATION CHECKLIST (run after any change)

1. `node --check` each extracted `<script>` block (a malformed `divisionMap`
   once silently killed all JS on the page).
2. Render each file headless (Playwright, installed) and assert:
   - 3 division cards, equal-height three-forces cards, 15 images
   - `setScoperDivision` and `openOutlookPopout` are `typeof function`
   - zero `pageerror`
   - no horizontal overflow at 1440px AND 390px
3. Live checks: `https://auban.fr/` (French), `https://www.auban.eu/`
   (English), emails show correct domain per host, Chimanimani present.
4. HTML balance: parse with Python `html.parser`, no unclosed tags.

## 8. DEPLOY PROCEDURE (auban.eu, no git)

```python
import paramiko
t = paramiko.Transport(("ssh.cluster129.hosting.ovh.net", 22))
t.connect(username="aubanee", password=SEE_LOCAL_CREDENTIALS)
sftp = paramiko.SFTPClient.from_transport(t)
for f in ["index.html", "en.html", "nl.html", ".htaccess"]:
    sftp.put(f, "www/" + f)
```

FTP port 21 is blocked from this network; use SFTP port 22.

## 9. OPEN ITEMS / OWNER DECISIONS PENDING

1. **Auban Edge section**: keep, remove, or fold into Chimanimani? (unlinked now)
2. **@auban.eu mailboxes**: not created (owner: "do not create emails").
3. **OVH API token**: still active with hosting write rights; owner should
   decide whether to revoke.
4. **`nl.html` is only partially translated** (build era); FR/EN are complete.
5. **sitemap.xml / robots.txt** still reference only `auban.fr`; consider
   adding the auban.eu English root.

## 10. HOUSE RULES FROM THE OWNER

- Three forces are co-equal: never relegate Chimanimani (or the others).
- Never mention Zimbabwe.
- Do not claim operational data centres; frame compute as being built.
- Do not remove or reduce images.
- Confidence in storytelling; avoid disclaimers like "no capacity today".
- Ask before restructuring the Auban Edge section.

---
Generated by the Codex agent at handover. Verify current state before edits.
