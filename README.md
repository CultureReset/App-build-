# App-build-  (the "Modular" app store)

**What it is.** A Next.js 16 + Supabase web app, internally named `modular-app-ecosystem` and titled "Modular": an app store where every app is a **declaration (a manifest), not code**. **What it does.** A user signs up, installs apps (Listings, Link Hub, QR Menu, Song Requests and others), edits them in a generated admin screen, designs a public page at `/u/<handle>`, builds new apps by form or by describing or speaking them to an AI, and has a "My Ghost" panel that talks to a Ghost box through the `gcr-api-clean` relay. **Status: partial, not deployed.** 47 unit tests pass locally; the earlier README states there is no Vercel project and that it needs its own Supabase project, and nothing in the repo contradicts that.

## Where it fits

It is the "VAPPS Store / Studio" idea built as a stand-alone web product (the repo is the earlier of two app-store attempts). It overlaps with the Store that now lives in `gcr-api-clean` (`store_items`); the two are not connected: apps here are `module_listings` rows in this app's own Supabase project. The only live link to the rest of the stack is the My Ghost page (`/dashboard/ghost`, `src/components/ghost/GhostPanel.tsx`): it calls `gcr-api-clean` `/api/nodes`, `/api/nodes/<id>/requests` and polls for the answer, using the signed-in Supabase session as a Bearer token. The box pulls the queued command over its own outbound link and posts the answer back; this app never reaches the box directly. For this to work the app and `gcr-api-clean` must share one Supabase project (one login), and the account must own a business there.

![Where this repo sits in the whole system](docs/images/where-it-fits.png)

*The diagram draws the Modular app in the cloud next to the API. In fact it is not deployed, reads and writes its own Supabase project directly (`src/lib/supabase/`), and calls `gcr-api-clean` only for My Ghost.*

## How it works

1. **Manifest contract.** `src/lib/modules/spec.ts` (zod) defines what an app may declare: collections and fields (13 field types), admin screens, public templates (10 templates), settings. Permissions and public read/write flags are derived from what the app does, never declared by the author (`src/lib/modules/derive.ts`).
2. **Apps are data.** Built-in apps live in `src/modules/<id>/manifest.ts` (action-buttons, faq, gallery, lead-capture, link-hub, listings, qr-menu, social-links, song-request, video) and are turned into SQL seed rows by `scripts/generate-module-seed.ts` (migration `0005`); layouts likewise (`0006`). A user-built app is a `module_listings` row validated by the same `validateDraft` gate.
3. **Install.** `installs` rows pin the manifest at install time, so later edits or deletion by the author never change a running copy. The store page (`/dashboard/store`) shows a permission prompt before install.
4. **Runtime.** `src/components/runtime/` builds the owner's admin UI (list, add, edit, reorder, delete, settings) from the manifest; `src/lib/runtime/values.ts` validates every write on the server. Data goes in one generic `records` table.
5. **Public layer.** `/u/[handle]` stacks the public blocks the owner switched on; `/u/[handle]/[slug]` is a single-block page; templates are in `src/components/public/templates/`. Visitor submissions go through the database function `submit_public_record()` with a salted-hash rate limit (no IP stored).
6. **Design.** `src/lib/theme/spec.ts` and `src/components/design/` provide a validated theme (6 presets, colours, corners, fonts, etc.), compiled to CSS custom properties. Six layouts ship (Real Estate Agent, Restaurant, DJ and Nightlife, Creator, Trades and Services, Dark Hub) and users can publish their own (`page_templates`).
7. **Describe it / speak it.** `/dashboard/build/describe` uses the Vercel AI SDK (`src/lib/ai/generate.ts`, `providers.ts`, `resolve-model.ts`) to turn text into an `AiDraft`, then maps it to the normal builder draft (`map-draft.ts`). Voice input uses the browser Web Speech API (`VoiceInput.tsx`). A personal key (Settings, AI) takes priority over a platform env key (`resolve-config.ts`). Generation is limited to 20 per hour per account in the database (`0008`).
8. **Auth and gating.** `src/proxy.ts` (Next middleware) refreshes the Supabase session and sends logged-out visitors from `/dashboard` to `/login`. No service-role client is used in the code.

## What's inside

| Path | Contents |
|---|---|
| `src/app/` | Next.js routes: `/`, `/login`, `/signup`, `/preview` (live demo of the public renderer with sample data), `/dashboard` (+ `build`, `build/describe`, `build/[listingId]`, `design`, `store`, `settings/ai`, `apps/[installId]`, `ghost`), `/u/[handle]`, `/u/[handle]/[slug]`, with server actions in `actions.ts` files |
| `src/components/` | `runtime/` (admin UI from manifests), `public/` (page shell, 10 templates), `design/` (page studio), `build/` (manual builder, describe chat, voice), `settings/` (AI provider form), `ghost/` (My Ghost panel), auth forms, `InstallButton` |
| `src/lib/modules/` | manifest spec, derive, catalogue (DB reads), templates registry, builtins, field-key |
| `src/lib/ai/` | provider registry, model resolver, config resolver, draft schema, generate, map-draft |
| `src/lib/runtime/`, `src/lib/theme/`, `src/lib/demo/`, `src/lib/supabase/` | value validation, embed allowlist (YouTube and Vimeo only), format helpers; theme spec and layouts; sample content; browser/server Supabase clients (anon key) |
| `src/modules/<id>/manifest.ts` | the 10 built-in apps, declarations only |
| `supabase/migrations/0001` to `0009` | tables `profiles`, `installs`, `records`, `module_listings`, `public_submission_log`, `page_templates`, `ai_generation_log`, `ai_credentials`; RLS policies; functions `submit_public_record`, `handle_new_user`, `increment_module_installs`, `increment_template_use`, `check_and_log_ai_generation`; seeds for built-in apps and layouts |
| `supabase/tests/` | `security.sql`, `stub-supabase.sql` (RLS tests as anon and as another user) |
| `tests/` | 6 test files (ai, builder, design, providers, runtime, plus alias loader helpers) run with Node's built-in test runner |
| `scripts/` | `generate-module-seed.ts`, `generate-layout-seed.ts`, `db-test.sh` (throwaway Postgres 16 cluster) |
| `docs/images/where-it-fits.png` | the system diagram |
| Config | `next.config.mjs`, `tailwind.config.ts`, `postcss.config.mjs`, `tsconfig.json`, `package.json`, `.env.example` |

## Run / deploy

```bash
npm install
cp .env.example .env.local          # fill in Supabase values
# apply supabase/migrations/0001 .. 0009 in order (SQL editor or CLI)
npm run dev                         # Next dev server, default port 3000
npm test                            # 47 tests
npm run typecheck && npm run build
npm run db:test                     # needs local Postgres 16 under /usr/lib/postgresql/16/bin
npm run seed                        # regenerate seed SQL from manifests
```
Env var names: `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `NEXT_PUBLIC_GCR_API_BASE` (the relay, My Ghost only), `NEXT_PUBLIC_SITE_URL` (share and QR links); optional platform AI default: `ANTHROPIC_API_KEY`/`ANTHROPIC_MODEL`, `OPENAI_API_KEY`/`OPENAI_MODEL`, `GOOGLE_GENERATIVE_AI_API_KEY`/`GOOGLE_MODEL`, `OPENROUTER_API_KEY`/`OPENROUTER_MODEL`, `CUSTOM_AI_BASE_URL`/`CUSTOM_AI_API_KEY`/`CUSTOM_AI_MODEL`. No Dockerfile or deploy config; it is a plain Next.js app (Vercel would fit but none is configured). I ran `npm ci && npm test`: 47 of 47 pass. I did not run `db:test` or `build`.

## Last month

Only one thing landed on the default branch since 2026-11-07: **2026-11-28, merge of PR #2** (`claude/repo-code-analysis-y4n1k7`), which added the My Ghost page and panel (`GhostPanel.tsx`, `dashboard/ghost/page.tsx`, a nav link in `dashboard/layout.tsx`), the `NEXT_PUBLIC_GCR_API_BASE` entry in `.env.example`, the diagram `docs/images/where-it-fits.png`, and the README rewrite. The same day a `docs/product-readme` branch got two README-only commits. Before that the app code had been unchanged since 2026-09-27 (My Ghost commits) and 2026-08-30 (the foundation, modules as data, designable front end, describe-it builder, modular AI layer). A separate branch `claude/agent-ecosystem-architecture-nzexu1` (last commit 2026-10-05) contains an "Engine" line of work (adapters to `gcr-api-clean`, an `uploadImage` call, a `tags` field type, single-record contracts for the business profile); it is not on `main`.

## Gaps and risks

- Not deployed; needs its own Supabase project, with no screenshot of a live instance.
- Overlaps with the Store in `gcr-api-clean`; the two are not connected.
- Published app versions are not actually frozen: `saveModule` (`src/app/dashboard/build/actions.ts`) lets an author edit a published version, so new installs get the edited manifest (the update policy in `0004` only checks the author).
- Personal AI provider keys are stored as plain text in `public.ai_credentials.api_key` (protected only by row-level security and never sent back to the browser).
- QR images come from the third-party `api.qrserver.com`, which receives the page URL.
- Payments, teams, cross-app events and custom-code modules are not built.
- No committed secrets found (`.env.example` has empty values).

## The idea in one paragraph

Most "AI builds your app" products generate a codebase per project. That makes
every app an island: they can't safely share a page, they can't interoperate,
their security can't be centrally guaranteed, and the output walks off the
platform. This project takes the opposite approach. **An app is a declaration —
a manifest — and one shared runtime renders every manifest.** A module says what
data it stores, what screens its owner gets, and what (if anything) visitors
see. It never ships executable code. That single decision is what makes the rest
possible: apps can't break each other, security is enforced once for all of
them, and an app is a small, diffable, versionable, sellable artifact.

## Nothing is hardwired

Everything the platform offers is data that users create, not code that ships:

| | Where it lives | Who can add one |
| --- | --- | --- |
| **Apps** | `module_listings` rows | anyone, from the app builder |
| **Layouts** | `page_templates` rows | anyone, from the page studio |
| **Page designs** | a theme on the profile | every owner, fully |
| **Installed apps** | `installs` rows with a pinned manifest | every owner |

The apps and layouts that ship with the platform are **seeded as ordinary
rows**. They hold no privileges: the store, the runtime and the installer treat
them exactly like something a user built, and `npm test` proves it by
round-tripping every built-in app through the builder's own data shape. If a
built-in could express something the builder cannot, that test fails.

The one thing that is code is the set of rendering primitives — thirteen field
types and ten public templates. Adding a template means writing the component
and adding it in four places: the `publicTemplateSchema` enum and
`TEMPLATE_VARIANTS` in `src/lib/modules/spec.ts`, `TEMPLATE_INFO` and
`TEMPLATE_ORDER` in `src/lib/modules/templates.ts` (which the builder reads), and
the `TEMPLATES` map in `src/components/public/PublicSurface.tsx`. The three maps
are typed as complete records, so a missing entry fails `npm run typecheck`, and
`tests/builder.test.ts` checks `TEMPLATE_ORDER`.

## Describe it, or speak it

`/dashboard/build/describe`. Type what you need, or tap the microphone and say
it — voice is transcribed entirely in the browser (the Web Speech API), so no
audio is ever sent anywhere, including to the AI provider; only the resulting
text leaves the device, exactly as if it had been typed.

The model never writes code or markup. It fills in the same handful of choices
the manual builder asks a person to make — name, fields, whether there's a
public face — returned as one structured object. That gets checked twice
before anything is saved:

1. **Schema check.** The response is required to match `AiDraft`, whose field
   types and templates *are* the platform's own `fieldTypeSchema` and
   `publicTemplateSchema` — not a hand-copied list, so they cannot drift apart.
2. **Manifest validation.** The result is converted into the same `ModuleDraft`
   the manual builder edits and run through the identical `validateDraft` gate
   every module passes through. The AI has no shortcut around it.

Accepting a proposal drops the user into the same manual builder from a normal
click-through creation, fully editable, so a bad guess by the model is never a
dead end. Refining is conversational: each follow-up sends the current draft
back to the model with the new instruction and gets a patched proposal.

### Any AI, not one AI

Generation goes through the [Vercel AI SDK](https://github.com/vercel/ai)
rather than a provider's own SDK, which is what makes the rest of this
possible with one code path instead of five. `resolveModel()`
(`src/lib/ai/resolve-model.ts`) turns a provider choice into the SDK's
one uniform `LanguageModel` type; everything past that point — the prompt, the
schema, the validation, the rate limiting — has no idea which provider it's
talking to.

The provider list itself is data (`src/lib/ai/providers.ts`), not a hardwired
switch: Anthropic, OpenAI and Google natively, plus OpenRouter and a fully
custom OpenAI-compatible endpoint — which covers self-hosted models (Ollama,
LM Studio, vLLM), Azure OpenAI, and effectively anything else, since the
OpenAI wire format is what most of the industry has converged on. Adding a
provider means a registry entry and, for a native one, an SDK package — never
a rewrite of how generation works.

Every account configures this for themselves in **Settings → AI**
(`/dashboard/settings/ai`): pick a provider, paste a key, done. A personal
credential always takes priority over the deployment's own platform-wide
default (set via environment variables), so nobody's account depends on
anyone else's configuration, including the platform operator's. The stored
key is never sent back to the browser — the settings screen only ever knows
whether one is set, never what it is.

Generation is rate-limited per account in the database (20/hour), the same way
public form submissions are — an unmetered call to a paid API is a real cost
and abuse surface, not just a UX nicety. Without any provider configured —
personal or platform — the "Describe it" entry point simply does not appear;
manual building is unaffected either way.

## The app builder

`/dashboard/build`. Name your app, declare the fields it stores, choose whether
the public sees it and how, and it works: a full admin screen, real validation,
a public block, its own URL and QR code (the QR image is made by linking to
`api.qrserver.com`, a third-party service that receives the page URL). No code is written, generated or
deployed — which is exactly why installing an app a stranger built is safe.

- **Permissions are derived, never declared.** What an app can do is worked out
  from what it actually does, so an author cannot understate their app's access.
- **Public read/write flags are derived too**, so nobody exposes a collection by
  accident.
- **Published versions are meant to be frozen.** The builder offers "Start a new
  version" for a published app (`createVersion`), and installs are never affected
  by later edits because they run on their pinned manifest. The code does not,
  however, stop an author saving edits to the published version itself
  (`saveModule` in `src/app/dashboard/build/actions.ts`; the update policy in
  `0004_modules_as_data.sql` only checks the author), so new installs of that
  version get the edited manifest.
- **Every install pins its manifest.** An author editing or deleting their app
  cannot change or break a copy already running on someone else's account.

Modules can be private, shared by link, or listed in the store.

## One login, one dashboard

Everything a user builds lives behind a single account. Apps they install, the
content inside them, the design of their page and the layouts they publish are
all reached from one dashboard — a SaaS platform where the features are things
you choose rather than things you are given.

## The three faces of an app

An app declares up to three surfaces, and many have only one or two:

| Surface | Audience | Example |
| --- | --- | --- |
| **Admin** | the owner, in their dashboard | edit menu items, work the request queue |
| **Public** | anyone with the link or QR code | the menu itself, the request form |
| **Headless** | nobody — runs behind the scenes | a back-office tool with nothing to publish |

Every account also gets one public profile page at `/u/<handle>` that stacks the
public surfaces of whatever the owner switched on — a Linktree-style listing
built from real, live apps rather than static links.

## Reusable layouts

A **layout** is the second reusable artifact in the ecosystem, alongside apps:
a theme plus an ordered plan of blocks. Publish the design you built and anyone
can apply it — they get the same look and the same blocks in the same order,
filled with their own content. Applying a layout is additive: missing blocks are
installed, existing ones are repositioned, and nothing you already have is
deleted. Only the shape travels; no records, settings or submissions ever do.

Six layouts ship with the platform (Real Estate Agent, Restaurant, DJ &
Nightlife, Creator, Trades & Services, Dark Hub). A user-published layout goes
through the exact same validation as a built-in one.

## Designing the page

Owners restyle their whole public page from the dashboard: six starting presets,
then colour, block style, corners, typeface, button shape, spacing, page width,
header layout and heading treatment — with a live preview built from the real
components. Each block also picks its own display variant (a listing block can
be a grid, cards or a list; links can be buttons or a grid) without touching the
module itself, so the same app looks different on two different pages.

This is a wide set of **validated** options rather than free-form CSS. That is a
deliberate trade: arbitrary styling from thousands of accounts would be an
injection surface and would make every third-party block unsafe to render on a
shared page. The theme compiles to CSS custom properties, and the runtime is the
only thing that ever writes markup.

## What is here today

- **Auth** — email/password sign-up, with a profile row created automatically.
- **The module spec** (`src/lib/modules/spec.ts`) — the contract every app is
  validated against, ours and third parties' alike.
- **The runtime** — generates a complete admin UI (list, add, edit, reorder,
  delete) and a settings form from a manifest, and renders ten public templates
  across their display variants.
- **Dashboard** — installed apps, the store with an install-time permission
  prompt, per-app admin, and a page studio (details, blocks, design, layouts).
- **Public layer** — a themed profile page at `/u/<handle>` stacking the blocks
  an owner switched on, plus a standalone page and QR link per block.
- **Ten working apps** — Listings, Action Buttons, Social Links, Enquiry Form,
  Gallery, Video, FAQ, Link Hub, QR Menu, Song Requests.
- **A live example** at `/preview` — the real public renderer with sample
  content and a theme switcher, so the front end can be judged before any
  database exists.
- **Security** — see below.
- **Marketplace schema** — `module_listings` carries author, version, price and
  status from day one, so publishing and selling never need a schema retrofit.

## Security model

The platform owns security so that app builders never have to. That promise is
kept in the database, not in application code:

- **Row Level Security on every table**, denying by default. A bug in a page or
  an action cannot leak another tenant's data.
- **Two flags, both required, for anything public.** A visitor sees an app only
  when the owner published their page *and* switched that specific app on.
- **No service-role client anywhere in the codebase.** Every query, including
  those on public pages, runs as the signed-in user or as `anon`.
- **One guarded door for anonymous writes.** Visitors have no `INSERT` on any
  table. Submissions go through `submit_public_record()`, which re-checks that
  the app is live and accepting, that the collection is explicitly
  public-writable, that the payload is a flat object within size limits, and
  that the client is inside its rate-limit window.
- **Owner-only fields are stripped from public forms** and re-applied from their
  declared defaults server-side, so a visitor cannot set a status, a flag or a
  price no matter what they post.
- **Undeclared keys are dropped, never stored.** A modified client cannot write
  a field the module did not declare.
- **URLs are restricted to http(s)**, so a link block can never carry
  `javascript:` or `data:`.
- **Only YouTube and Vimeo can be embedded**, and only after the URL is reduced
  to an id the platform builds the iframe `src` from itself. No owner can point
  a frame at an arbitrary origin.
- **Themes are named options, not CSS.** Every value is schema-checked before it
  reaches a stylesheet, and an invalid stored theme falls back to the default
  rather than breaking a page.
- **IP addresses are never stored** — rate limiting uses a per-app salted hash.
