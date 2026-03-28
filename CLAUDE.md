# Payout Diligence — Website Repo

> This file is for the `payout-diligence` git repo. The repo powers a static website sharing Wesley's acquisition diligence on Payout with advisors and potential co-investors. It is NOT documentation for the Payout app itself or the broader research workspace — those live separately.

## What this repo is

A single-page (soon multi-page) static HTML site deployed on Vercel via GitHub (`payout-diligence`, private, under WesleyMLau). No build step — commit and deploy. The site presents Wesley's diligence analysis on Payout to people who may have never heard of the company. Tone is honest, practical, operator-to-operator. No hype.

## About Payout (context for contributors)

Payout is a subscription iOS/Android app (React Native) that helps users discover and file class action settlement claims. Users select companies they've done business with, see eligible settlements, and pay a subscription ($15/week or $40/year). They either get redirected to the settlement admin's external site or receive a pre-filled PDF for mail-in claims. Payout does NOT programmatically submit claims — it's a discovery + convenience tool.

Key facts: launched August 2025, $57K March 2026 MTD revenue (as of 3/16), 90%+ margins, two-person team (Connor — technical founder, Casper — influencer with 2-3M followers), brokered by Evernomic.

## Site structure

```
payout-diligence/
├── CLAUDE.md                                    # This file
├── index.html                                   # Homepage — hero, KPIs, exec summary, operator thesis, timeline, site map
│
├── diligence/                                   # Subpages covering the deal analysis
│   ├── competitive-landscape.html               # LIVE — PayMe, aggregators, moat analysis, bull/bear cases
│   ├── financial-customer-metrics.html          # (planned) Revenue, churn, cohort retention, subscriber economics
│   ├── gtm-channels.html                        # (planned) Influencer pipeline, paid acquisition, referral
│   ├── product-overview.html                    # (planned) How the app works, claim flow, settlement curation
│   ├── technical-overview.html                  # (planned) Stack, backend, scraper infrastructure
│   ├── about-the-team.html                      # (planned) Connor, Casper, growth team, roles
│   ├── class-actions-and-arbitration.html       # (planned) Industry mechanics, how settlements work
│   ├── transaction-overview.html                # (planned) Deal terms, structure, timeline
│   └── risks-and-requirements.html              # (planned) What needs to be true, failure modes, mitigations
│
└── improvements/                                # (planned) Subpages covering the post-acquisition thesis
    ├── ui-ux.html                               # (planned) Rebrand from influencer-coded to financial tool
    ├── gtm.html                                 # (planned) Distribution diversification — SEO, paid, referral
    ├── openclaw.html                            # (planned) Outsourced ops strategy
    ├── product-expansion.html                   # (planned) Multi-tab "free money" platform vision
    └── ads.html                                 # (planned) Ad monetization opportunities
```

All subpages are currently "Coming Soon" in the sidebar. When building them, pull content from the Diligence Memo markdown files as the canonical source.

## Content sources (Diligence Memo → Website mapping)

The `Diligence Memo/` folder is structured to match the website sitemap 1:1:

```
Diligence Memo/
├── Diligence/                              # → diligence/*.html
│   ├── Financial & Customer Metrics.md     # → financial-customer-metrics.html
│   ├── GTM Channels.md                     # → gtm-channels.html
│   ├── Product Overview.md                 # → product-overview.html
│   ├── Technical Overview.md               # → technical-overview.html
│   ├── About the Team.md                   # → about-the-team.html
│   ├── Class Actions & Individual Arbitration.md  # → class-actions-and-arbitration.html
│   ├── Transaction Overview.md             # → transaction-overview.html
│   └── What Needs to Be True & Risks.md   # → risks-and-requirements.html
├── Improvements/                           # → improvements/*.html
│   ├── UI-UX.md                            # → ui-ux.html
│   ├── GTM.md                              # → gtm.html
│   ├── OpenClaw.md                         # → openclaw.html
│   ├── Product Expansion.md               # → product-expansion.html
│   └── Ads.md                              # → ads.html
└── _archive/                               # Original numbered sections (source material)
    ├── 1 - The Business.md
    ├── 2 - Customer Reviews & Sentiment.md
    ├── 3 - The Industry.md
    ├── 4 - Competitive Landscape.md
    ├── 5 - Financial Analysis.md
    ├── 6 - What Id Change.md
    └── 7 - If This Doesnt Work.md
```

Each markdown file in `Diligence/` and `Improvements/` is the canonical content source for its corresponding `.html` subpage. The `_archive/` folder preserves the original numbered sections the content was reorganized from.

## Current homepage sections

1. **Hero** — one-paragraph description of Payout + key stats
2. **Key Metrics** — 5 KPI cards (placeholder, awaiting full data since inception Aug 2025)
3. **Executive Summary** ("The Opportunity") — what's here and why it's interesting
4. **Operator Thesis** ("What This Can Become") — long-form prose on the post-acquisition vision
5. **Timeline** — process steps from broker call through close
6. **Pages** — site map of all planned subpages with status badges

---

## Design Language

The site follows an Apple-inspired design system. Everything below is the single source of truth for visual decisions. Follow these tokens and patterns when building new pages or components.

### Color Tokens

```css
/* Backgrounds */
--bg: #fafafa;                        /* Page background */
--surface: #ffffff;                    /* Cards, panels, modals */
--surface-secondary: #f5f5f7;         /* Subtle fills, hover states, muted info cards */

/* Text */
--text-primary: #1d1d1f;              /* Headings, body text, high-emphasis content */
--text-secondary: #6e6e73;            /* Supporting text, card descriptions, paragraphs */
--text-tertiary: #86868b;             /* Labels, captions, metadata, "Coming Soon" badges */

/* Accent */
--accent: #0071e3;                    /* Links, active nav states, primary CTA, "Live" badges */
--accent-hover: #0077ed;              /* Hover state for accent elements */

/* Semantic */
--green: #30d158;                     /* Positive signals — revenue, growth, confirmation */
--green-bg: rgba(48, 209, 88, 0.08); /* Green tint background for badges/tags */
--orange: #ff9f0a;                    /* Caution, in-progress, "Active Deal" status */
--orange-bg: rgba(255, 159, 10, 0.08);
--red: #ff453a;                       /* Negative signals — risk, decline, error */

/* Borders & Shadows */
--border: rgba(0,0,0,0.06);          /* Default card/section borders */
--border-strong: rgba(0,0,0,0.1);    /* Emphasized borders, list dots */
--shadow-sm: 0 1px 2px rgba(0,0,0,0.04);
--shadow-md: 0 4px 12px rgba(0,0,0,0.06);
--shadow-lg: 0 8px 30px rgba(0,0,0,0.08);
```

### Typography

Font stack: `'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif`

| Role | Size | Weight | Tracking | Usage |
|------|------|--------|----------|-------|
| Hero heading | `clamp(40px, 6vw, 56px)` | 700 | -1.5px | Page title |
| Section title | 28px | 700 | -0.5px | "The Opportunity", "Timeline" |
| Section label | 12px uppercase | 600 | 0.8px | "EXECUTIVE SUMMARY", "PROCESS" |
| Card title | 16–17px | 600 | -0.2px | Card and page-card headings |
| Exec card title | 18px | 600 | -0.3px | Summary section headings |
| Body (exec) | 15px | 400 | — | Long-form paragraphs in exec cards |
| Body (card) | 13–14px | 400 | — | Card descriptions, page-card text |
| Stat value | 28–32px | 700 | -0.5 to -1px | KPI numbers |
| Stat label | 12px uppercase | 500 | 0.5px | KPI captions |
| Sidebar link | 13px | 500 | — | Nav items |
| Badge / tag | 8–10px uppercase | 700 | 0.3–0.5px | Status indicators ("Soon", "Live", "Active Deal") |
| Sitemap title | 14px | 600 | -0.1px | Sitemap card headings |
| Sitemap desc | 11px | 400 | — | Sitemap card descriptions |

### Spacing & Layout

| Token | Value | Usage |
|-------|-------|-------|
| `--radius` | 16px | Cards, exec cards, KPI tiles |
| `--radius-sm` | 10px | Buttons, card icons, sidebar toggle, sitemap cards |
| Container max-width | 960px | Main content column |
| Container padding | 64px horizontal, 24px on mobile | Page gutters |
| Hero padding | 80px top/bottom, 60px on mobile | Top section breathing room |
| Section padding | 60px vertical | Between major sections |
| Card padding | 28px | Standard cards |
| Exec card padding | 40px | Larger summary cards |
| Page card padding | 28px | Subpage preview cards |
| Grid gap | 12–16px | Between cards in grids |

### Component Patterns

**Cards (`.card`)** — White surface, 1px `--border`, `--radius`. On hover: `--shadow-md` + `translateY(-2px)`. Optional 36×36 icon with 10px radius, title (h3), and description.

**KPI tiles (`.kpi`)** — Same surface as cards. Centered layout. Large bold number (`--text-primary`), small uppercase label below (`--text-tertiary`), optional subtitle (`.kpi-sub`). 5-across on desktop, 2-across on mobile.

**Exec cards (`.exec-card`)** — Wider padding (40px), larger text (15px body, 18px heading), `line-height: 1.7`. No hover animation. Used for long-form prose sections. Can use `--surface-secondary` background for muted info blocks.

**Page cards (`.page-card`)** — Status badge at top ("Live" in accent blue, "Coming Soon" in tertiary), emoji icon, title, description. Optional item list below a border divider.

**Sitemap cards (`.sitemap-card`)** — Compact (18px 22px padding), 10px radius, flex row with 36×36 icon, title + description, and "Soon" badge right-aligned. Start at `opacity: 0.6`, hover to `0.8` with `--shadow-sm`.

**Sidebar (`.sidebar`)** — 280px wide, slides from left with `cubic-bezier(0.16, 1, 0.3, 1)`. Overlay uses `backdrop-filter: blur(4px)`. Nav links grouped under 10px uppercase labels. Active link: accent-blue tint background + weight 600. "Soon" badges on unreleased pages.

**Timeline (`.timeline`)** — Vertical line with dot markers. `.tl-dot.done` for completed steps, default for upcoming. Each item has a title and description.

**Status badges** — Pill-shaped (`border-radius: 100px` or `6px`). Tiny uppercase text. Orange for "Active Deal", accent blue for "Live", `--surface-secondary` + `--text-tertiary` for "Soon". Use semantic color + matching `-bg` token.

**Dividers (`.divider`)** — Horizontal rule between major sections.

### Hover & Transitions

Default: `all 0.2s` or `all 0.25s ease`. Sidebar: `0.3s` with the cubic-bezier curve. Keep everything subtle — slight lift, gentle shadow increase, minor opacity shift. No flashy animations.

### Responsive

Single breakpoint at `768px`. Below it: container padding → 24px, all grids → single column, hero stats wrap, hero padding decreases to 60px. Sitemap grid also collapses to 1-column.

### Adding New Subpages

Each new subpage should be a standalone HTML file that:
1. Imports Inter from Google Fonts
2. Copies the full `:root` token block and base styles from `index.html`
3. Includes the sidebar nav (copy from `index.html`, update the `active` class)
4. Wraps content in `.container > .section` blocks
5. Uses the component patterns above for cards, stats, and prose sections
6. References the matching Diligence Memo markdown file as the content source

---

## Writing & Tone

- Honest and practical. No hype, no marketing language.
- Write as if explaining to a smart friend evaluating whether to put money in.
- Flag what we don't know as clearly as what we do know.
- Numbers cited with dates and caveats (e.g. "as of 3/16/26", "pending validation").
- Assume the reader has never heard of Payout — no prior context.
- Analysis follows: Problem → Why it matters → How likely → How to mitigate.
- All findings dated and sourced (broker call 3/16, founder call 3/17, in-person 3/20).
