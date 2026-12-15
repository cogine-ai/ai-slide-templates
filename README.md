# AI Slide Templates

Self-contained HTML slide templates for AI-assisted deck generation.

Each template is a folder under `templates/` with a runnable HTML deck and a JSON metadata file. Agents select templates by scanning `templates/*/template.json`, then clone and adapt the chosen `template.html` for the user's real deck.

## Recommended: Use The Skill

Install this repository's skill into a Skills-compatible agent:

```bash
npx skills add https://github.com/cogine-ai/ai-slide-templates --skill ai-slide-templates
```

Then ask your agent to use it:

```txt
Use $ai-slide-templates to turn my content into a finished browser-openable HTML slide deck.
```

The skill guides the agent to clone this repository, read `AGENTS.md`, use `INPUT_GUIDE.md` when the source material needs shaping, choose a template from `templates/*/template.json`, adapt the chosen `template.html`, and verify the finished deck.

If your team already installs the Cogine development skill collection, the same skill is also available there:

```bash
npx skills add https://github.com/cogine-ai/cogine-dev-skillset --skill ai-slide-templates
```

## Template Gallery

Browse 93 browser-openable HTML slide templates with 1,424 demo pages across business, research, training, creative, education, nonprofit, real estate, travel, brand, and executive presentation styles.

![AI Slide Templates gallery 1](docs/assets/readme/template-gallery-01.png)

![AI Slide Templates gallery 2](docs/assets/readme/template-gallery-02.png)

![AI Slide Templates gallery 3](docs/assets/readme/template-gallery-03.png)

![AI Slide Templates gallery 4](docs/assets/readme/template-gallery-04.png)

![AI Slide Templates gallery 5](docs/assets/readme/template-gallery-05.png)

![AI Slide Templates gallery 6](docs/assets/readme/template-gallery-06.png)

![AI Slide Templates gallery 7](docs/assets/readme/template-gallery-07.png)

![AI Slide Templates gallery 8](docs/assets/readme/template-gallery-08.png)

![AI Slide Templates gallery 9](docs/assets/readme/template-gallery-09.png)

![November 7 display templates](docs/assets/readme/template-gallery-10.png)

![Chrome Trend Report historical completion](docs/assets/readme/template-gallery-11.png)

![November 17 complete templates](docs/assets/readme/template-gallery-12.png)

![December 15 complete templates](docs/assets/readme/template-gallery-13.png)

The [December 15 implementation notes](docs/template-implementation-2026-12-15.md) cover all 90 pages of Transit Map, Oriental, Kiln, Live Model, Risograph and Design Pitch Deck. Each HTML file works offline. The four Chinese templates include a local presenter window, slide-specific interactions and extra glyphs for replacement text. See the [page and font review](docs/template-review-2026-12-15.md) for the checks and limits. Check the source notices before redistributing any third-party material.

The [November 17 implementation notes](docs/template-implementation-2026-11-17.md) cover six complete templates (151 pages): Lattice, Billiard, Andrea Jelić’s Brand Style Guide, Bakken & Bæck’s Case Study, Lumenfield and Plotwise. All source pages and distinct font systems are preserved in standalone HTML, bringing the library to 87 templates and 1,334 demo pages. Fonts, images and original video posters are embedded. Billiard and Case Study link to online video playback; Lattice links to its source page because its video stream requires a current source signature. Source/font provenance records remain separate from clearance manifests.

The [historical count repair](docs/template-count-repair-2026-11-07.md) adds the full 18-page Chrome Trend Report to complete the October 28 batch, bringing the library to 81 templates. Structural validation now rejects actual library counts that are not multiples of three. Empty folders and local research drafts do not count.

The [November 7 implementation notes](docs/template-implementation-2026-11-07.md) cover six complete display templates (186 pages), retaining their distinct page compositions and font systems. Sports uses the user-approved OFL DM Sans substitute for General Sans, including genuine italic headings; its Geist Mono labels are preserved. Fonts and images are embedded; two video layouts link to online playback. Each template has separate source/font notices and a provenance register. Third-party designs and media are not relicensed under MIT or represented as fully cleared. No General Sans font file is bundled. The [final branch review](docs/template-review-and-ship-2026-11-07.md) records preview/navigation fixes and fresh verification.

See the [November 1 implementation notes](docs/template-implementation-2026-11-01.md) for the six new templates (154 demo slides): four original compositions and two attributed Figma Community adaptations. The [source and asset notices](docs/template-source-notices-2026-11-01.md) document the CC BY 4.0 layouts, individually sourced Pexels photography, original vector artwork and actual font licenses. Each new template carries a hash-based asset register. Third-party licenses remain applicable; the repository MIT license does not relicense those materials.

See the [October 28 implementation notes](docs/template-implementation-2026-10-28.md) for the five-template batch, source reconstruction details, and verification scope.
Third-party fonts, media, and source designs retain their original rights; see the [batch source and asset notices](docs/template-source-notices-2026-10-28.md) for attribution and open provenance items.

## Manual Agent Prompt

If your agent does not support Skills yet, copy this prompt into your AI coding agent:

```txt
Clone https://github.com/cogine-ai/ai-slide-templates and read AGENTS.md before you start. This repo is a library of self-contained HTML slide templates for AI-assisted deck generation. Treat AGENTS.md as the authoritative workflow: use it to select a template, preview options, preserve the chosen template's design system, and produce a finished browser-openable HTML deck from my content.
```

For better results, read [INPUT_GUIDE.md](INPUT_GUIDE.md) before asking an agent to build a deck. It explains what content to provide, how to brief audience and tone, and when the agent should synthesize an outline first.

## Examples

See [`examples/`](examples/) for end-to-end workflow examples that show the input, metadata-based template selection, derived deck outline, generated output structure, and common failure modes.

- [`structured-outline-to-output.md`](examples/structured-outline-to-output.md): a structured outline turned into a metric-led business review deck.
- [`raw-notes-to-output.md`](examples/raw-notes-to-output.md): long script/raw notes compressed into a clear product research deck.

## Structure

```txt
skills/
  ai-slide-templates/
    SKILL.md
templates/
  <slug>/
    template.html
    template.json
schema/
  template.schema.json
```

The folder name must match `template.json.slug`.

## Current Templates

| Template | Tone | Best For |
|---|---|---|
| `5s-training` | Soft, procedural, practical | 5S training, operations workshops, process improvement, team enablement |
| `abstract-3d-maximalist-pitch` | Chunky, kinetic, playful | App pitch decks, motion-graphics concepts, creator product stories, and bold feature launches |
| `abstract-art-showcase` | Editorial, curatorial, expressive | Art showcases, gallery reports, cultural programming, creative brand concepts, abstract visual narratives |
| `airy-modern` | Minimal, friendly, optimistic | Product strategy, customer research, startup updates, planning workshops |
| `architecture-portfolio` | Architectural, clean, structured | Architecture portfolios, design studio credentials, floor-plan narratives, and built-environment project reviews |
| `b2b-sales-pitch` | Sharp, fresh, corporate | B2B sales pitches, SaaS proposals, enterprise partnership decks, GTM stories |
| `bakken-case-study` | Structured, clear, design-led | Complete project case studies, brief, scope, process, design explorations, technology and outcomes |
| `basel-swiss-report` | Swiss, typographic, precise | Studio reports, annual summaries, executive updates, quantitative reviews, and team presentations |
| `bauhaus-form-function` | Clear, geometric, confident | Design workshops, creative education, process explanations, comparisons, and concise case studies |
| `billiard-editorial` | Editorial, documentary, restrained | Photographic essays, cultural research, community stories and contemporary brand narratives |
| `bilingual-editorial` | Bold, literary, bilingual | Chinese-English editorial presentations and cross-cultural communication |
| `brand-style-guide-editorial` | Editorial, refined, instructive | Visual identity guidelines, type specimens, palettes, marks, photography and grids |
| `brand-voice-guidelines` | Editorial, confident, instructive | Brand voice, writing principles, tone examples, communication guidelines |
| `bright-organized` | Warm, structured, practical | Business reviews, operating plans, team kickoffs, client proposals |
| `chrome-trend-report` | Analytical, bold, futuristic | Trend reports, survey findings, market signals, research implications and recommendations |
| `classy-agency` | Elegant, restrained, geometric | Agency proposals, brand strategy, consulting-lite service pitches |
| `clinical-infographic` | Clinical, clear, diagrammatic | Medical reports, research explainers, clinical training, science briefs |
| `colorful-keynote-system` | Bright, modular, punchy | Colorful pitch decks, keynote systems, modular startup stories, and visual strategy recaps |
| `construction-project-proposal` | Formal, precise, structured | Construction proposals, engineering plans, architecture delivery, site reviews, built-environment procurement |
| `circuit-tech-dark` | Technical, sharp, engineering-led | Architecture reviews, platform pitches, AI product strategy, developer launches |
| `customer-journey-map` | Diagrammatic, direct, structured | Customer journey maps, service-design workshops, lifecycle strategy, product discovery |
| `dark-minimal-ui` | Digital, precise, interface-led | Startup pitches, UI product demos, technology concepts |
| `design-review-grid` | Structured, precise, collaborative | Design critiques, product walkthroughs, review questions, feedback grids, and decision summaries |
| `earthy-handmade` | Handmade, approachable, story-led | Brand manifestos, community workshops, classroom kickoffs, nonprofit stories |
| `editorial-luxury` | Luxury, minimal, art-directed | Premium brand strategy, portfolio presentations, creative direction, launch narratives |
| `elegant-product-launch` | Refined, editorial, premium | Product launches, campaign plans, premium retail stories, and art-directed launch narratives |
| `fashion-editorial-lookbook` | Fashion, photographic, art-directed | Lookbooks, campaign concepts, creative portfolios, and image-led editorial stories |
| `finance-startup-statements` | Practical, numeric, hand-drawn | Startup financial statements, funding asks, budget briefs, and simple financial education decks |
| `financial-ledger` | Bold, precise, editorial | Annual financial reviews, executive scorecards, profitability and forecasts |
| `forest-editorial` | Literary, calm, photographic | Editorial narratives, research stories, team introductions, timelines, and data-led arguments |
| `glass-ux-studio` | Sleek, digital, experiential | UX case studies, product walkthroughs, app concepts, innovation pitches |
| `gold-line-proposal` | Premium, dark, authoritative | Project proposals, executive concepts, premium service pitches |
| `graffiti-art` | Loud, rough, graphic | Youth culture pitches, graffiti-inspired campaigns, art workshops, community event decks |
| `grant-proposal` | Formal, institutional, evidence-led | Grant proposals, nonprofit funding requests, foundation applications, program plans |
| `green-halftone-retro` | Energetic, diagrammatic, classroom-ready | Middle-school science lessons, STEM workshops, experiment explainers, classroom agendas, quiz boards, and playful technical training |
| `grunge-marketing` | Gritty, collaged, bold | Marketing campaigns, music brand pitches, launch concepts, streetwear decks |
| `hr-orientation` | Bright, playful, supportive | HR orientation, new-hire onboarding, culture introductions, internal training |
| `identity-brand-guidelines` | Polished, documented, restrained | Brand guidelines, identity systems, logo usage, palette documentation, creative governance |
| `incident-review` | Technical, precise, accountable | Incident postmortems, timelines, recovery and preventive actions |
| `indie-publishing-editorial` | Editorial, restrained, cultural | Publishing, creative studio stories, photographic research, editorial narratives |
| `interactive-portfolio` | Visual, playful, curated | Portfolio reviews, agency credentials, creative case studies |
| `interior-design-editorial` | Architectural, refined, photographic | Interior proposals, studio credentials, project concepts, schedules, and fee breakdowns |
| `kiln-developer-launch` | Technical, direct, playful | Developer talks, highlighted code, build comparisons, changelogs and performance metrics |
| `lattice-tech` | Technical, restrained, precise | Technical products, data platforms, engineering narratives, quantitative updates and milestones |
| `law-justice` | Measured, legal, traditional | Legal briefings, justice policy updates, public institution presentations, and law education decks |
| `linear-qbr` | Restrained, linear, formal | Quarterly business reviews, board updates, operating cadence, portfolio reviews |
| `live-investment-model` | Analytical, precise, interactive | Investment reviews, linked scenarios, payback sensitivity, store rollout and funding |
| `lumen-keynote` | Minimal, bold, restrained | Product launches, software keynotes, leadership talks, founder narratives, metrics, and roadmaps |
| `lumenfield-festival` | Bold, cultural, energetic | Festivals, exhibitions, visitor routes, programmes and cultural partners |
| `matisse-collage` | Artistic, soft, gallery-like | Creative workshops, art education, museum talks, community programs |
| `mental-health-workshop` | Warm, safe, friendly | Mental health workshops, HR wellbeing training, support briefings, and campus awareness sessions |
| `metalab-concept-testing` | Research-led, warm, precise | Product concept-testing reports, prototype findings, user quotations, design recommendations, and sprint next steps |
| `midnight-executive` | Executive, polished, dramatic | Board updates, investor briefings, leadership reviews, strategic reviews |
| `minimalist-grayscale-pitch` | Clean, quiet, precise | Startup pitch decks, founder narratives, investor updates, restrained business plans |
| `modern-wave` | Playful, clean, high-contrast | Simple modern keynotes, introductions, creative overviews, quotes, and lightweight visual storytelling |
| `modern-business-proposal` | Bold, techno, sales-led | Modern business proposals, client pitches, service offers, project plans |
| `neon-grid-agency` | Neon, graphic, energetic | Creative agency pitches, talent decks, youth brand campaigns |
| `neon-night-pitch` | Expressive, loud, pop | Event pitches, creator decks, nightlife and culture proposals |
| `newspaper-editorial` | Editorial, printed, archival | Newspaper-style reports, classroom publishing, editorial summaries, and issue-style narratives |
| `newsroom-broadcast` | Urgent, broadcast, high-contrast | Breaking-news briefings, live updates, crisis rooms, and fast executive bulletins |
| `newsroom-evidence` | Journalistic, measured, documentary | Evidence-led reports, methods, data interpretation and limitations |
| `nineties-memphis-pitch` | Retro, handmade, playful | 90s-style pitch decks, youth campaigns, music or culture concepts, and casual creative proposals |
| `nonprofit-sponsorship` | Inviting, clear, mission-led | Nonprofit event sponsorship decks, community partnership proposals, fundraising packages, and sponsor benefit explainers |
| `oriental-scroll-exhibition` | Literary, traditional, contemplative | Exhibition proposals, vertical Chinese text, handscrolls, gallery routes and cultural programmes |
| `outcome-case-study` | Confident, human, evidence-led | Customer outcome stories, interventions and before/after proof |
| `pastel-research` | Scholarly, gentle, polished | Academic talks, medical science updates, conference presentations |
| `personal-branding-playful` | Expressive, quirky, personable | Personal brand introductions, creative services, testimonials, and independent portfolios |
| `photo-mosaic` | Gallery-like, polished, image-led | Photo-heavy case studies, visual portfolios, travel stories, project galleries, and product moodboards |
| `plotwise-startup` | Warm, confident, community-led | Consumer startups, community services, marketplaces and complete seed narratives |
| `press-kit-editorial` | Confident, minimal, editorial | Press kits, brand introductions, facts, product stories, leadership, and media contacts |
| `product-roadmap-infographics` | Clean, directional, infographic | Product roadmaps, release plans, milestone reviews, and roadmap workshops |
| `product-strategy-roadmap` | Calm, executive, organic | Product vision, now-next-later plans, milestones and prioritization |
| `programming-workshop-3d` | Hands-on, digital, energetic | Developer training, coding bootcamps, technical onboarding, and beginner programming lessons |
| `psychedelic-art` | Maximal, fluid, retro | Music events, creative concepts, brand activations, culture decks |
| `quarterly-review-infographics` | Direct, metric-led, practical | Quarterly business reviews, performance reports, sales updates, executive dashboards |
| `quarterly-review-meeting` | Clear, measured, professional | QBR meetings, operating updates, project reviews, status and RAID reports |
| `real-estate-listing` | Sales-led, direct, polished | Property listing decks, real-estate agency profiles, service/product pages, and neighborhood market summaries |
| `research-readout-pastel` | Warm, systematic, evidence-led | Research readouts, participant findings, opportunity maps, recommendations, and alignment sessions |
| `retro-analog-brutalist` | Brutalist, high-contrast, experimental | Creative tech launches, digital marketing pitches, bold product stories |
| `risograph-book-fair` | Tactile, expressive, playful | Book fairs, halftone illustrations, exhibition zones, event timetables and ticket options |
| `sage-creative-agency` | Airy, refined, expressive | Creative agency credentials, brand proposals, team profiles, services, and project pricing |
| `smart-business-report` | Friendly, clear, businesslike | Marketing status reports, SaaS reviews, quarterly business updates |
| `software-launch-blue` | Clear, confident, product-led | Software launches, device demos, feature mosaics, pricing |
| `sports-partnership-proposal` | Energetic, bold, competitive | Sports partnerships, sponsorship proposals, audience and reach, collaboration plans |
| `survey-results-infographics` | Clear, statistical, infographic | Survey results, research summaries, customer feedback reports, and workshop readouts |
| `sustainability-report` | Clear, operational, report-like | Sustainability strategies, ESG reports, operating plans, impact reviews |
| `syne-design-pitch` | Bold, polished, photographic | Brand audits, art direction, project timelines, budgets and agency case studies |
| `transit-product-roadmap` | Strategic, bilingual, structured | Multi-team roadmaps, release timetables, milestone dependencies and delivery risk |
| `traveling-keynote-modern` | Modern, cinematic, warm | Travel keynotes, destination stories, tour concepts, wellness travel presentations |
| `ux-strategy-workshop` | Human, precise, collaborative | UX strategy, research, roadmaps, evidence tables, workshops |
| `vacanza-postcard` | Nostalgic, editorial, warm | Cultural and travel stories, city guides, lifestyle presentations |
| `wide-design-portfolio` | Bold, graphic, typographic | Design portfolios, project case studies, creative experience, and professional credentials |
| `wonderland-concept-proposal` | Expressive, polished, design-led | Design proposals, client briefs, competitor analysis, information architecture, creative concepts, and delivery timelines |

## Template Rules

- `template.html` should be a single-file HTML document that can open directly in a browser.
- Inline CSS is preferred so templates remain portable when cloned.
- Small inline JavaScript is allowed for navigation, progress, or demo behavior.
- `template.json` is the only metadata source of truth.
- Do not add a hand-maintained central index. If a catalog is needed later, generate it from `templates/*/template.json`.
- Do not standardize fonts across templates. Typography is part of each template's identity and should follow the source-inspired style as closely as practical.
- Sample content should be realistic presentation content, not lorem ipsum.

## Copyright & Takedown

The repository's MIT license covers only the original code and content authored by Cogine AI. Third-party designs, fonts, and media retain their own rights; see each template's `SOURCE-NOTICES.md`. To report infringement, follow the [Copyright & Takedown Policy](TAKEDOWN.md) or email contactus@cogine.ai — valid notices are actioned within 5 days.

## Validation

Run:

```sh
node scripts/validate.mjs
```

The validator checks that every template folder has `template.html` and `template.json`, the folder name matches `slug`, required metadata fields exist, `.deck` is present, and `slide_count` matches the HTML slide count.
It also checks common metadata drift: enum values, feature object shape, source attribution shape, and whether declared palette colors and font families are present in the template HTML.

For templates with an asset register, verify embedded image coverage and required provenance fields:

```sh
node scripts/validate-assets.mjs
node scripts/validate-assets.mjs --template press-kit-editorial
```

This command checks actual image payload hashes, including CSS backgrounds and images nested in SVGs, against `ASSET-LICENSES/manifest.json`. It also checks recorded creators, license/source URLs, positive review status and Pexels photo/download ID consistency. It validates record coverage, not legal ownership. A template declaring `features.asset_license_manifest` must have its register; explicitly selected templates must also have one. By default, legacy templates without a register are reported as unassessed. The November 1 batch accounts for the six assessed templates. The other 87 are outside this asset review. The November 7, November 17 and December 15 batches have separate source registers that document provenance only.

Optional heavier visual/runtime validation is separate so the structural validator stays fast:

```sh
node scripts/validate-visual.mjs
node scripts/validate-visual.mjs --template airy-modern
```

The visual validator launches a local Chrome/Chromium-compatible browser at a 16:9 `1280x720` viewport. It checks browser console errors, uncaught runtime exceptions, visible text/content overflow on active slides, and basic navigation behavior when a template declares navigation features. Set `CHROME_BIN=/path/to/chrome` or pass `--browser /path/to/chrome` if Chrome is not in a standard location.
It requires Node.js 22 or newer and Chrome/Chromium 112 or newer.

## Preview And Screenshot Tools

Use previews when visual taste is uncertain, multiple templates are plausible, or the deck choice is high-stakes.

Generate first-slide preview HTML for one or more candidates:

```sh
node scripts/preview.mjs --title "AI Platform Review" --subtitle "Candidate cover directions" airy-modern,circuit-tech-dark
```

By default, previews are written to `previews/<slug>-preview.html`. The `previews/` directory is ignored because these are temporary comparison artifacts.

Template authors can mark the innermost cover text elements with `data-preview-title="0"`, `data-preview-subtitle`, and `data-preview-kicker` to select the correct replacement targets. Covers with separate title frames can number them `0`, `1`, `2`: the preview tool distributes the title across those frames in that order, respecting explicit line breaks. Once a cover uses explicit targets, absent subtitle or kicker slots are left unchanged rather than replacing another label or the title. Vacanza and UX Strategy have title-only covers; their previews omit optional subtitle/kicker text. Unmarked templates retain the first `h1`, first `p`, and cover-label fallbacks.

Render a PNG screenshot for a template slug or preview HTML file:

```sh
node scripts/screenshot.mjs previews/airy-modern-preview.html
node scripts/screenshot.mjs airy-modern
```

Screenshots are written to `previews/screenshots/<name>.png` by default. The screenshot command uses Playwright, so first-time setup is:

```sh
npm install
npx playwright install chromium
```

Command help:

```sh
node scripts/preview.mjs --help
node scripts/screenshot.mjs --help
```
