---
name: tout
description: Design chef d'orchestre — reads the situation, then picks and runs the best design/animation skills for it (idea → direction → build → break → review → learn), with Impeccable choosing the visual world and apple-design setting the finish bar (never an AI look, never an Apple clone). Use only when the user types /tout or asks to use all the skills at once.
argument-hint: "[ce que tu veux construire ou améliorer]"
---

# Tout — les meilleurs skills pour la situation

The user wants: **$ARGUMENTS**

`/tout` does **not** run every skill blindly. It diagnoses the situation, picks the skills that are the best fit for it, runs them in the right order, and skips the rest. More skills is not better: every skill used must earn its place.

## Where the skills are
- **Local skills**: `.claude/skills/<name>/SKILL.md` at the root of the current project if it exists, otherwise `~/.claude/skills/<name>/SKILL.md`. Below, `<skills>` means whichever exists. **Read their SKILL.md directly with Read** (faster than invoking them), plus companion files only when a step needs them (RECIPES.md, CATALOG.md, STANDARDS.md, AUDIT.md, PLAN-TEMPLATE.md, PICKER.md, API.md, Impeccable's `reference/*.md`).
- **Plugin skills**: invoke with the Skill tool, exact names: `design-taste-frontend:design-taste-frontend`, `design:design-critique`, `design:accessibility-review`, `design:ux-copy`, `design:design-handoff`, `design:design-system`, `design:user-research`, `design:research-synthesis`, `dataviz`, `widgetkit:widgetkit`. Use one only if it is listed in this session; otherwise skip it silently.

## Who leads what (when skills disagree)
- **The user's brief** beats everything.
- **Impeccable chooses the world**: direction, typography, color, layout, the anti-generic rules, critique and audit. For any new surface or new look, its new-work flow runs in full: product questions → `concept-seed` → `serve-question` decision page → direction contract. Never skip the seed: it is what keeps the result from looking AI-made. Its committed world and craft floor win over other skills' taste.
- **`apple-design` sets the finish bar**, not the world: §15 typography technique (tracking per size, hierarchy by weight + size + leading), §1 immediate response, §12 functional materials only, §16 principles (restraint, every spacing defensible). A reference product sets the craft bar, never the look: no Apple clone.
- **Apple vs Impeccable conflicts** (same rules as `/chaine`, section « Le duo de tête »):

  | Topic | Rule |
  | --- | --- |
  | Font | Impeccable picks it; Apple tunes tracking, leading, hierarchy. System font only in Operate mode or native iOS. |
  | Glass / blur | Only on a bar or panel over scrolling content, never decorative. |
  | Color | Impeccable commits; Apple checks the hierarchy reads at a glance. |
  | Motion | Springs for anything answering a tap or gesture; one authored page entrance with exponential ease-out. |

- **UI/UX Pro Max is the reference library, used after the world is chosen**: its data (styles, palettes, font pairings, UX guidelines, stack rules) completes Impeccable's chosen direction, filtered through Impeccable's craft floor and "Refuse" list; it never anchors the direction first. Search tool: `python3 <skills>/ui-ux-pro-max/scripts/search.py` (not the `${CLAUDE_PLUGIN_ROOT}` path), following its Query Contract.
- **Emil Kowalski's skills + `apple-design` lead motion and interaction feel**: easing, springs, gestures, choreography, interruptibility. Impeccable's own `animate` defers to them.
- **`copywriting` decides the words** on any Persuade page (headline, promise, sections, CTAs), fed by `.agents/product-marketing.md`; Impeccable keeps the layout and type. **`humanizer` makes the last pass** on every visible text, whatever the mode.
- **`grilling` settles a vague brief** before any direction: rounds of numbered questions with a recommended answer each, facts looked up yourself, decisions left to the user.
- **`design-taste-frontend`** is a second opinion on marketing/company sites (Persuade mode) only, never the lead.

## 1. Diagnose (always, first — fast)
Look at the request and the code, then decide:
1. **Situation** — pick one or more rows in the table below.
2. **Surface mode** (Impeccable): Persuade / Operate / Read / Experience.
3. **Platform**: web (React, Tailwind/shadcn?), React Native/Expo, native iOS (SwiftUI/WidgetKit).
4. **State**: new surface, redesign, or refinement of something that exists.

If the work touches the visual design, run Impeccable's setup once: `<skills>/impeccable/scripts/impeccable context` (cwd = the user's project). If it fails, follow Impeccable's "Launcher unavailable" rule and continue.

Then **show the plan in one short table before acting**: skill → why it's the best fit here. Also one line with what you skip and why. Don't ask for approval unless the situation is genuinely ambiguous.

## 2. Situation → best skills

| Situation | Lead | Support (only if relevant) | Check before done |
| --- | --- | --- | --- |
| **New site / landing / marketing page** | Impeccable new-work → `concept-seed` → decision page (+ `init` if no PRODUCT.md) + `copywriting` for the words | `apple-design` finish bar on each direction; `product-marketing` (context doc first); `site-architecture` if several pages; UI/UX Pro Max `--design-system` after the world is picked; `marketing-psychology`; `design-taste-frontend`; `brand` if identity is undefined; `prototype` if the look is undecided | Impeccable `audit` + `polish` + finish review, Apple bar test, `cro`, `humanizer`, `seo-audit` + `schema`, `break-ui`, `mobile-native` |
| **New app screen / dashboard / tool** (Operate) | Impeccable new-work in Operate mode (`concept-seed` too) | `apple-design` finish bar (§1, §15, §16); UI/UX Pro Max `--domain ux`; `pick-ui-library`; `ui-styling` if shadcn/Tailwind; `dataviz` for any chart or KPI | `break-ui`, Impeccable `harden` + `audit`, Apple bar test, `design:accessibility-review` |
| **Redesign / new look** | Impeccable new-work + `new-work-world.md` → `concept-seed` → decision page | Impeccable `critique` on the old version first; `apple-design` finish bar on each direction; `prototype` for 2–3 directions; `design-system` for tokens | Impeccable `audit` + `polish` + finish review, Apple bar test |
| **"Ça fait générique / IA / fade"** | Impeccable `critique` then `bolder` or `colorize` / `typeset` | UI/UX Pro Max candidates; `design-taste-frontend` for a marketing page | second `critique` |
| **"Trop chargé / trop bruyant / pas assez Apple"** | Impeccable `quieter` or `distill` | `apple-design` §16 (restraint) and §12 (glass only where it has a job); `remove-animations` if motion is part of it | `critique` |
| **Typography / color / spacing only** | Impeccable `typeset` / `colorize` / `layout` | `apple-design` §15 for type technique; UI/UX Pro Max `--domain typography` or `color` | `polish` |
| **Design system / tokens / components** | `design-system` (3-layer tokens) + Impeccable `extract` / `document` | `ui-styling`; `design:design-system` for an audit of an existing one | — |
| **Choose look between options** | `prototype` (or Impeccable `generate` / `live`) | — | promote the chosen one, then the matching row |
| **Add one animation** | `animate` + `apple-design` (springs, interruptibility) | `animation-vocabulary` if the effect has no name; `emil-design-eng` | `review-animations` |
| **Several elements move together** (stagger, hero entrance, view swap) | `choreograph` | `animate` | `review-animations`, `animation-performance` |
| **Drag / swipe / sheet / finger-driven** | `gestures` | `apple-design` | `review-animations`, `mobile-native` |
| **React Native / Expo** | `animate-expo` | `gestures` principles, `apple-design` | `review-animations` |
| **Native iOS (Swift / SwiftUI)** | `write-swift` + `apple-design` | Impeccable `reference/ios.md`; `widgetkit` for widgets / controls | Impeccable `audit.native.md` |
| **Toasts** | `ask-sonner` | `pick-ui-library` | — |
| **Needs a dependency** (dialog, dropdown, drawer, command menu, DnD, charts) | `pick-ui-library` first | `ui-styling` | — |
| **Charts / data / KPIs** | `dataviz` | Impeccable `reference/visualize.md` | `break-ui` (huge / zero values) |
| **Existing app "feels off"** | Impeccable `critique` + `audit` + Apple bar review | `improve-animations` (audit of all existing motion), `find-animation-opportunities` (missing motion), `remove-animations` (too much motion) | — |
| **Janky / drops frames** | `animation-performance` | Impeccable `optimize` | re-measure |
| **Bad on phone** | `mobile-native` + Impeccable `adapt` | — | check at phone width |
| **Copy, labels, errors, empty states, first run** | Impeccable `clarify` / `onboard` (app) · `copywriting` (page that must convince) · `copy-editing` (tighten existing copy) | `design:ux-copy`; `onboarding` for activation; `signup` for sign-up flows | `humanizer` |
| **"Ça sonne IA" / texte trop lisse** | `humanizer` | `copy-editing` | — |
| **Page that doesn't convert** | `cro` | `marketing-psychology`; `copywriting`; Impeccable `critique` | `humanizer` |
| **SEO / visible in Google or ChatGPT** | `seo-audit` | `schema` (JSON-LD), `ai-seo` (AI answers), `site-architecture` | — |
| **Going live / launch** | `launch` | `seo-audit`, `cro` | Impeccable `polish` |
| **Video / animated film / explainer** | `lemo-opuscar` (film made in code, pick a style) | Impeccable for the matching site visuals | — |
| **Brief flou / gros projet / "je sais pas trop"** | `grilling` | `product-marketing` (Persuade) | — |
| **Accessibility** | Impeccable `audit` | `design:accessibility-review` | — |
| **Ready to hand off to dev** | `design:design-handoff` | — | — |
| **User research / feedback to synthesize** | `design:user-research` / `design:research-synthesis` | — | — |
| **"Fais tout" on a whole product** | the full pipeline below | — | — |

Always add, regardless of the row:
- **Before any UI edit**: read Impeccable `reference/craft-floor.md` (web) and `emil-design-eng` when interactions are involved.
- **Building web UI**: apply `mobile-native`'s Baseline as you go (`dvh` heights, inputs ≥ 16px, `touch-action`, hover only on devices that hover, no tap flash).
- **Before calling it done** on anything visual: look at the rendered result at desktop and phone width, and run the **Apple bar test**: every press answers immediately; motion can be caught mid-flight; tracking changes with size; hierarchy reads at a glance; glass only where it has a job; every spacing and duration is defensible. Also ask: does it fall into a known AI look (Impeccable calibration, `new-work.md` §4)?
- **Global fixes go through Impeccable's commands**, not random tweaks: AI-looking or bland → `bolder`; too busy, not Apple enough → `quieter` / `distill`; weak type → `typeset`; rhythm → `layout`; timid color → `colorize`.
- **At the end of the session**: `learn-taste` if the user corrected anything; a "more Apple" or "less AI" correction also goes on the « Barre de finition » line of PRODUCT.md.

## 3. Full pipeline (only for "fais tout" or a whole new product)
1. **Diagnose** existing UI — Impeccable `critique` + `audit`; `grilling` if the brief is vague; `product-marketing` + `site-architecture` for a Persuade site.
2. **Direction** — Impeccable `init` (PRODUCT.md gets « Barre de finition : Apple. Monde visuel : libre, choisi par Impeccable ; jamais un clone d'Apple. ») → new-work → `concept-seed` → decision page with an Apple-bar line per card → direction contract. Then UI/UX Pro Max `--design-system` completes it; `brand` and `design-system` tokens; `prototype` if still undecided.
3. **Build** — the direction contract, not a softened version; `craft-floor.md`; Apple bar while building; `mobile-native` Baseline; `pick-ui-library`; `ui-styling`; UI/UX Pro Max `--stack`; Impeccable `typeset` / `colorize` / `layout`; motion with `animate` / `choreograph` / `gestures` / `animate-expo` + `apple-design` physics (springs, interruptible, reduced motion §14).
4. **Upkeep** (existing code) — `improve-animations` (audit first, then apply its plans), `find-animation-opportunities`, `remove-animations`.
5. **Refine** — `copywriting` (Persuade) then `humanizer` on all copy; Impeccable `clarify`, `onboard`, `delight`, `bolder` / `quieter` / `distill`.
6. **Break & review** — Apple bar reviewer (§1, §3, §7, §12, §14, §15, §16) + anti-generic reviewer (`frontend-design` + Impeccable calibration); `cro` + `seo-audit` / `schema` / `ai-seo` for a public site; `break-ui`, `review-animations`, `mobile-native`, `animation-performance`, Impeccable `adapt` / `harden` / `optimize` / second `audit`, UI/UX Pro Max `references/pro-rules.md`.
7. **Polish** — Impeccable `polish`, checked at real sizes; Apple bar test; `mobile-native` Never Ship; Impeccable finish review (`new-work.md` §7, `comp-diff` if comp-led), verdict reported unsoftened.
8. **Ship & learn** — `launch` if it goes live; `learn-taste`; `handoff` (read its SKILL.md) if another session continues.

## Execution rules
- Read all chosen SKILL.md / reference files in parallel before writing code.
- Independent read-only audits (Impeccable critique/audit, improve-animations, find-animation-opportunities, review-animations, animation-performance, break-ui report) may run in parallel subagents; give each its SKILL.md path and have it report back. Apply edits yourself, one at a time.
- If a chosen skill turns out not to fit once you read it, drop it and say so in one line.

## 4. Report
End with a short table: skill / command → what it did or found → status (applied, proposed, skipped).
