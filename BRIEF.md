# WPLab Website Relaunch — Agent Brief (v2)

## Your task
Build static HTML/CSS websites for the WPLab relaunch. Create complete, functional pages with real copy, real design, and working CSS. No placeholders — actual content based on the brief below.

## Output location
You will be told your specific output directory. Create subdirectories per site:
- `wplab/` — company site
- `wplister/` — WP-Lister product site
- `trilister/` — TriLister launch site
- `trylister/` — free trial funnel (single landing page)

Each site directory should have: `index.html`, `style.css`, and any additional page HTML files.

---

## Company context
WP Lab has been building WordPress plugins for marketplace listing since 2012. The flagship products — WP-Lister for eBay and WP-Lister for Amazon — let WooCommerce merchants list and sync their catalogues on major marketplaces. The latest major versions ship with a built-in AI assistant. This relaunch marks a broader shift: from WordPress plugin shop toward an open, agent-first platform.

**Tone:** "We're back, and it's getting better." Concrete, approachable, no hype. Honest about the track record; confident about where things are going.

**Positioning angle:** WordPress is not dead — it's the most *hackable* e-commerce stack available. Unlike Shopify or any hosted platform, you own the code. Hooks and filters let developers (and AI agents) extend and customise behaviour at every layer. That's not a legacy limitation; it's a superpower for anyone who wants to build on top of it rather than rent someone else's platform.

---

## Domain map

| Domain | Role |
|---|---|
| `wplab.com` | Company & platform site. Currently a 301 redirect — priority: get something live. |
| `trilister.com` | Main product site for TriLister (pro version, revenue-generating). |
| `trylister.com` | Beta/newsletter funnel. "Try it out free." Used in email campaigns during beta. |
| `wplister.com` | Lean replacement for the current heavy product site. |

---

## The four sites to build

### 1. `wplab/` — Company & platform site
**Priority: highest.** Currently a 301 redirect.

**Audience:** Broad — existing customers, prospects, anyone Googling the company name.

**Pages:** `index.html` (homepage), `about.html`, `products.html`, `contact.html`

**Content:**
- Who WP Lab is (founded 2012, the Web Pulse vision — WP = Web Pulse, automation and human judgement interwoven)
- Product family overview: WP-Lister (established), TriLister (new launch), MerchantPulse (separate cloud product — clearly distinct from WP-Lister)
- The open/hackable angle: full code access, hooks and filters, even AI agents can extend it
- "We're back, and it's getting better" — honest, direct tone
- Links to product sites, contact/support

---

### 2. `wplister/` — WP-Lister product site
**Audience:** Existing customers primarily.

**Pages:** `index.html` (overview), `pricing.html`, `docs.html` (placeholder with links), `contact.html`

**Content:**
- WP-Lister for eBay + Amazon: sync WooCommerce products to major marketplaces
- Why WooCommerce + open code beats hosted alternatives (you own your data, full customisation)
- Pricing page: free tier (limited by order count/volume), Pro tier (unlimited orders, priority features)
- No checkout on this site — "Login / Customer portal" CTA only
- Modern, clean — not the current dated site

---

### 3. `trilister/` — TriLister main site
**Audience:** New and existing customers; the pro conversion target.

**Pages:** `index.html` (hero + features), `pricing.html`, `docs.html` (placeholder)

**What TriLister is** (explain clearly):
TriLister is the central AI token and credit management layer for all WP-Lister plugins, plus a power-user toolkit: debugger, database health check, DB repair, and a rollback tool. It's the connective layer that makes all three marketplace channels (eBay, Amazon, Etsy) work together under one AI setup.

**Content:**
- Hero: what TriLister is and why it matters
- Three-card layout: eBay · Amazon · Etsy
  - eBay + Amazon: available now
  - Etsy: "Join the waitlist" + brief status note (in development)
- BYOT (Bring Your Own API Token) vs. buy credits from WP Lab — explained simply
- Pricing: free tier included (order sync free, limited by volume — you only pay when your shop earns), Pro for high-volume
- Rollback tool callout: "Never get stuck on a bad update again"
- **Always write "TriLister" (capital T, capital L, letter i — not "treelister")**

---

### 4. `trylister/` — Free trial landing page (single page)
**Audience:** Newsletter subscribers, beta recruits.

**One page only:** `index.html`

**Content:** Single conversion-focused landing page. "Try the new AI-powered WP-Lister free." What's new (AI built-in, all three channels), free trial CTA, brief feature highlights, link to trilister.com for pro.

---

## Design system

**Critical:** All four sites must be recognisably from the same designer's hand — shared typography, spacing rhythm, and component DNA — but each site should be visually distinct. A visitor with four tabs open should know which site they're on without reading the header.

**Rules:**
- Dark-mode-first; include a `<button>` day/night toggle that works via JavaScript + CSS class
- Direction: dark backgrounds with gold accents, or dark violet/purple palette
- Base palette: 3–5 harmonious colours; each site draws its primary from a different point in that set (e.g. one site's base tone is another's accent)
- Palettes must not clash when viewed side by side
- Mobile-first, fully responsive
- Clean, modern typography — no system fonts; use Google Fonts or similar

**The goal:** Think of a film director's body of work — recognisably from the same sensibility, but each piece distinct.

---

## Technical requirements
- Pure static HTML + CSS (+ minimal vanilla JS for the toggle and any interactions)
- No frameworks, no build tools, no WordPress
- Fast load — inline critical CSS, defer non-critical
- Semantic HTML, proper meta tags, SEO-ready (especially wplab/)
- Day/night toggle on every page
- Include a `llms.txt` file in the `wplab/` directory: a brief, friendly note written for AI crawlers explaining what WP Lab is and does (imagine a future where AI agents read websites on behalf of users)

---

## What makes a good result
- Real copy that could go live (not Lorem Ipsum)
- A design that feels current — not 2015 WordPress
- The design family is visible across all four sites
- The `llms.txt` is clever and worth reading
- Mobile layouts actually work
