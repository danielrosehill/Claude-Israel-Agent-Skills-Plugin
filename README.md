# Israel-Agent-Skills

A Claude Code plugin of utilities for living in Israel: Israel- and Hebrew-specific lookups, civic and consumer workflows (including cancelling Israeli subscriptions through netek.co.il), healthcare and emergency-readiness skills.

<!-- SKILLS:START -->
## Skills

### Government & Civic

| Skill | What it does |
|---|---|
| **`jerusalem-municipality-report`** | File a "106" public-contact report with the Jerusalem Municipality (עיריית ירושלים, pniya la-106) |
| **`kol-zchut-lookup`** | Use when the user asks a question about Israeli citizen / consumer / employment / tenant / social rights or entitlements — anything of the form "what are my rights when...", "what does Israeli employment law say about...", "am I entitled to...", "what's the law on [notice period / severance / rent increases / health basket / disability benefits / maternity leave / unemployment / reserves duty / etc.]" |
| **`do-not-call-registry`** | Register an Israeli mobile or landline number on the national Do Not Call registry ("אל תתקשר אלי", dnc.fta.gov.il) to stop telemarketing calls, or remove or check a registration. Walks through the gov.il form; the user enters the SMS code |

### Consumer & Utilities

| Skill | What it does |
|---|---|
| **`netek-browser-fallback`** | Fill in the Netek cancellation form directly in Chrome instead of calling the API — the fallback for when the unofficial API changes, starts erroring, or an endpoint disappears |
| **`netek-disconnect`** | Send a service cancellation (ניתוק) request to an Israeli provider — cellular, internet, landline, TV, water bar, newspaper or credit card — via netek.co.il |
| **`netek-profile`** | Create, read or update the stored personal details used to fill Netek cancellation forms — name, Israeli ID, address, phone, email, card last-4 — including pulling them from a 1Password vault instead of a plaintext file |
| **`netek-providers`** | Look up which Israeli providers Netek can send cancellations to, which services each one covers, and resolve Hebrew city/street names to the codes and postcodes the form needs |
| **`netek-status`** | Check what happened to a Netek cancellation request using the guid returned when it was submitted, and explain the activation-email step that gates it |

### Healthcare

| Skill | What it does |
|---|---|
| **`maccabi-medicine-lookup`** | Check whether a medicine is available through Maccabi Healthcare Services (מכבי שירותי בריאות) — whether it is listed, whether it is prescription-only (POM, מרשם), whether it is included in the health basket / sal briut (סל הבריאות, subsidised), its out-of-pocket price to the patient, and a link to the patient information leaflet (עלון לצרכן) if one is published |
| **`drug-co-il-lookup`** | Look up an Israeli medication on drug.co.il (the Pharmacists Organization's public drug-info site) — Hebrew + English name, manufacturer, active ingredient, ATC, dosage form, prescription/OTC status, health-basket inclusion, approved indication, equivalent generics, and links to MOH-hosted patient leaflets in Hebrew/English/Arabic |
| **`israel-drugs-registry-lookup`** | Look up a medicine in the official Israeli Drug Registry (israeldrugs.health.gov.il, MOH מאגר התרופות) — registration number (דרגיסטר), licence holder, manufacturer(s), ATC code, full approved indication text, registration status (active / cancelled / suspended), basket inclusion record, and the official patient and physician leaflets |
| **`medicine-availability-check`** | Orchestrator for "is X available to me in Israel" questions — chains the health-fund, pharma, and regulatory lookups in the right order, climbing only as far as the question requires |

### Emergency Preparedness

| Skill | What it does |
|---|---|
| **`home-front-command-guidelines`** | Israeli civilian emergency / shelter / protection guidelines issued by Pikud HaOref (Home Front Command, פיקוד העורף) — e.g. what to do during a rocket or missile alert, how long they have to reach a protected space (mamad / miklat), what to do in a vehicle, on the road, or outdoors during a siren, hazardous-materials events, terrorist infiltration, hostile aerial vehicle (drone) infiltration, how to prepare a home protected space, emergency equipment lists, family emergency planning, and official alert channels |
| **`miklatim-lookup`** | Find a public bomb shelter (miklat tziburi, מקלט ציבורי) near a location in Israel — by address, neighbourhood, coordinates, or current position — with address, type, capacity, accessibility, and Google Maps / Waze directions |

### Finance

| Skill | What it does |
|---|---|
| **`salary-conversion`** | Convert a salary between Israeli and world conventions — Israeli salaries are stated **monthly in shekels (NIS / ILS)**, while most other countries state salaries **annually in their local currency** (USD, EUR, GBP, etc.) |

### Media & Information

| Skill | What it does |
|---|---|
| **`israel-news-rss`** | Use when the user wants the latest Israeli news headlines from major outlets via RSS, in English or Hebrew |

### Meta / Tooling

| Skill | What it does |
|---|---|
| **`list-skills`** | Categorised map of every skill in this plugin, grouped by area (Healthcare & Medication, Emergency, Travel, Government, Finance, Media, Connectivity, Meta) — read this first to find the right entry point without scanning every SKILL.md |
| **`add-skill-to-plugin`** | Add a new skill to the Israel-Agent-Skills-Plugin repo based on rough / raw notes he pastes into the chat |
| **`discover-israel-skills`** | Browse, discover, or install third-party Claude Code agent skills focused on Israel (tax/accounting, government services, healthcare pharmacies, rail, cinema, post tracking, legal research, security compliance, communication, etc.) — skills authored by people other than this plugin's author, indexed here for easy installation alongside this plugin |
| **`install-israel-plugins`** | Install the Israel- and Hebrew-specific plugins published in the `danielrosehill` marketplace (Israel Post, AliExpress Israel, IKEA Israel, Maccabi Online, Hebrew correspondence and more) — pick from a categorised list, confirm, install |
| **`update-plugin-readme`** | Refresh the README of this plugin (or any Claude Code skills plugin) so that its "Skills" section reflects the current set of skills under `skills/*/SKILL.md` |

### Other

| Skill | What it does |
|---|---|
| **`ben-gurion-flight-board`** | Check live arrivals or departures at Ben Gurion Airport (Tel Aviv, TLV, LLBG) from the official Israel Airports Authority flight board |
| **`fiber-availability-check`** | Check whether fiber-optic internet is deployed at an Israeli street address, across multiple providers (Bezeq Bfiber and HOT Fiber today) |
| **`israel-conferences`** | Find upcoming conferences, professional events, summits, expos, or industry meetups in Israel — checks a curated whitelist of Israeli event aggregators (events.co.il, conferenceindex.org, IVC, ICX, dev.events) before falling back to general web search |
| **`jerusalem-council-meetings`** | Browse, list, or download protocols (meeting minutes) from Jerusalem Municipality council committee sittings (ישיבות ועדות מועצת העיר ירושלים) |

<!-- SKILLS:END -->

## Netek cancellations (`/netek`)

The `netek-*` skills and the `/netek` command cancel Israeli service subscriptions (ניתוק) — mobile, internet, landline, TV, water bars, newspapers, credit cards — through [netek.co.il](https://www.netek.co.il/). Code, data and docs live under [`netek/`](netek/): `netek/scripts/netek.py` (CLI: lookup, validate, build, submit), `netek/scripts/refresh_providers.py`, `netek/data/providers.json` (catalogue snapshot), `netek/schema/`, `netek/examples/`.

> **Unofficial.** Not affiliated with Netek. It calls Netek's private, undocumented backend, reverse-engineered from the site's JavaScript; it can change without notice. Everything known about it, and how to re-derive it, is in [`netek/docs/api-map.md`](netek/docs/api-map.md); design rationale in [`netek/docs/design-notes.md`](netek/docs/design-notes.md). When the API breaks, `netek-browser-fallback` fills the same form in Chrome. Nothing reaches the provider until the account holder clicks Netek's activation email.

Personal details (profiles, request records) live in `~/.claude-plugins/netek/`, never in this repo — see [`netek/references/user-data-layout.md`](netek/references/user-data-layout.md). That path is unchanged from the standalone plugin, so existing profiles keep working.

## Installation

```bash
claude plugins marketplace add danielrosehill/Claude-Code-Plugins
claude plugins install israel-agent-skills@danielrosehill
```

## History

- **2026-12-06:** folded in the standalone `netek-disconnect` plugin ([danielrosehill/netek-disconnect-plugin](https://github.com/danielrosehill/netek-disconnect-plugin) at `4b725689883afe9e1bae61254665f1dee9db97ea`, v0.2.1). Its five `netek-*` skills and `/netek` command moved in unchanged except for paths; its scripts, data, docs, schema, examples and references moved to `netek/`. Its README, LICENSE, plugin.json and .gitignore are kept under [`earlier/netek-disconnect-plugin/`](earlier/netek-disconnect-plugin/) (manifest: `earlier/.manifest`).
- **2026-10-25:** `israel-post-appointment` moved to the [israel-post](https://github.com/danielrosehill/Israel-Post-Plugin) plugin.

## License

MIT

