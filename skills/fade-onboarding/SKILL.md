---
name: fade-onboarding
description: >-
  Set a person up in Fade (tryfade.ai, AI video ads) end to end: connect the Fade MCP and sign in,
  pick or make the workspace for their brand, fill its Brand folder (website read, logos, product
  photos, guidelines, old ads), label it, confirm the brand kit, pick a plan, then show how to start
  a first ad. Use when someone says "set up Fade", "onboard me", "connect my brand to Fade", "add a
  new client to Fade", or when Fade's tools answer with an empty workspace or an empty Brand folder.
kind: craft
version: 13
---

# Fade onboarding

Walk the person through setting up Fade one step at a time, as a good agency onboards a client:
ask only what you cannot find out, show what Fade found, stop when they want to.
Every step is optional after step 2; a person can make an ad with an empty Brand folder, it is
just less on-brand.

If the person picks `instant-ad` (making an ad right now from their own media and prompt without
setting up a brand kit first), follow `start.options` (`fade_upload` + `fade_chat {withoutBrand: true}`)
immediately. When running the brand-kit flow below, end by showing step 9's starter prompts rather
than launching an unasked ad.

The flow runs through the Fade MCP (the `fade_*` tools). If you are Fade's own agent in the Fade
web app, read [Inside the Fade app](#inside-the-fade-app) first.

**House rules**

- Relay Fade's words; never invent what Fade found.
- A result with `accepted: false` is Fade declining for the reason given: tell the person, follow
  its suggestion, never retry unchanged.
- State where work lands before making anything (`workspace` on every answer).
- Free steps run without asking. Steps that generate media ask for approval of the work first and run only on explicit yes.
- Never ask for, paste or pass an API key or password in chat.
- Keep each message short: one question, or one result and the next step.

## The flow

Track progress with this checklist and show it when asked:

```
- [ ] 1. Connected and signed in
- [ ] 2. Workspace for the brand
- [ ] 3. Website read into the Brand folder
- [ ] 4. Brand files added
- [ ] 5. Files labelled
- [ ] 6. Brand kit confirmed
- [ ] 7. Plan picked
- [ ] 8. Deeper brand research (optional)
- [ ] 9. Ready for a first ad
```

Before starting, inspect `currentState` on `fade_onboarding`'s answer (if present), or call
`fade_whoami`, `fade_workspace` and `fade_brand` (all free). If the person already started a
website scan (`activeSiteRun`) or kit research (`webWizard.researchSessionId`) in the web Welcome
wizard, resume those IDs (`fade_brand {siteRun}` and `fade_status {sessionId}`) instead of asking
for their URL again or starting duplicates.

**This is version 13 of this skill.** Once per conversation (skip inside the Fade app or when
`fade_onboarding` served this text directly), call `fade_list {limit: 1}` (free): if
`fade-onboarding`'s `version` is higher than 13, mention once that they can run
`npx skills update -g`, then continue.

### 1. Connect and sign in

If no `fade_*` tools are available, give the setup for their app from
[references/connect.md](references/connect.md); in a terminal agent you may run the plugin install
yourself, then they sign in in the browser.

Call `fade_whoami` and say who they are signed in as. Any Wix account can sign in. A new account
sets up its workspace (step 2) and picks a plan (step 7) before its first ad; someone invited to a
workspace works on that workspace's plan.
If a tool still answers `accepted: false` with a reason about access, relay its message as given
and stop here.

### 2. The workspace for the brand

**One brand = one workspace.** Every ad made in a workspace reads its Brand folder; agencies make
one workspace per client.

1. **A new account** (`fade_onboarding`'s `onboarding.stage` is `set-up-workspace` or
   `choose-workspace`): follow `onboarding.next`. Ask what to call them, one brand or many, their
   team size and the workspace's name, then `fade_onboarding {action: "setup", ...}`; or, when they
   were invited, `fade_onboarding {action: "join", workspaceId}` and jump to step 9 unless they
   asked to set up another brand.
2. **An account already set up:** `fade_workspace` lists their workspaces. If they are in a
   workspace that already has an approved Brand folder, switch to it (`fade_workspace
   {workspaceId}`) and jump to step 9 unless they asked to set up another brand.
3. For another brand with no workspace yet, confirm the name and call
   `fade_workspace {newWorkspace: "<brand name>"}`. A new workspace needs its own plan before its
   first ad (step 7). (Web: account menu → workspace switcher → **Create a workspace**.)
4. Teammates are invited at `https://app.tryfade.ai/<workspaceId>/members`. Offer once; do not push.

Confirm in one line: "Setting up <brand> in <workspace>."

### 3. Read the brand's website (free, ~1 minute)

If `currentState.activeSiteRun` is running, poll `fade_brand {siteRun: "<runId>"}`. If
`currentState.brandFolder.siteHost` is already present, skip to step 4. Otherwise ask for the
website, call `fade_brand {fromSite: "acme.com"}`, and poll `fade_brand {siteRun}` until `done` or
`failed`.

Fade measures palette, typefaces, name and tagline (`look` in the answer) and files the logo,
screenshot, pictures and `site.md` under `site/<host>/`. Share what was measured and filed plus
`https://app.tryfade.ai/<workspaceId>/brand` to verify visually. If `blocked: "bot-check"`, do not
retry: ask for their logo, colours and typeface instead (step 4), and offer step 8 once there is
a plan. Start step 4 without waiting.

### 4. Add the brand's own files

Declared assets outrank site measurements. Ask in order of value:

1. Logos (SVG/PNG; plus an `on-dark` variant if available)
2. Product photos, by product
3. Brand guidelines, research, briefs (PDF, MD, TXT)
4. Best-performing old ads and their metrics
5. Licensed fonts, sounds or sonic logos

How to send:

- **Local folder with shell access** → `fade_import` (`onDone: "brand"`, curated `include` with
  `role`/`product`/`note`, `exclude` with reasons). Run `shell.plan`, confirm with the user, then
  run `shell.upload`. Never upload secrets, personal-data contracts or other brands' files.
- **No shell** → share `uploadPage` or `https://app.tryfade.ai/<workspaceId>/brand` for drag-and-drop.

Readings arrive asynchronously (`reading: "pending"`). Carry on without polling in a loop.

### 5. Label what matters

Call `fade_brand`, propose key labels from paths/readings, and apply on their OK via
`fade_brand {label: [...]}`:

- primary logo (`role: "logo", use: "primary"`) and dark-ground logo (`use: "on-dark"`); if they
  uploaded their own logo, clear `use: ""` on the site-scanned logo so only theirs stays `primary`;
- product photos (`role: "product-photo", product: "<name>"`);
- top old ad (`role: "old-ad", note: "best performer, CTR 2.1%"`).

### 6. Confirm the brand kit (free)

This is the kit the Fade app shows before its plan: the name, colours, typeface and logo step 3
measured (`look`), with the logo and files from steps 4–5. Show them in one short message with
`https://app.tryfade.ai/<workspaceId>/brand` and ask: "Does this look like your brand?" Fix what
they correct: their own logo or font (step 4), labels (step 5).

Start no session here. Before a new workspace has a plan, `fade_chat` is refused with
`refused: "onboarding"`, research included; deeper research is step 8.

### 7. Pick a plan

When `fade_onboarding`'s `onboarding.stage` is `plan` or `waiting-for-payment`, call
`fade_onboarding {action: "plan"}` and give its `checkoutUrl` as a bare link: the person opens it
and pays themselves. Ask them to say when they are done, then check `fade_onboarding` again. Skip
this step when the workspace already has a plan or they joined a workspace they were invited to.
For another workspace an account made (step 2.3), pass its id: `fade_onboarding {action: "plan",
workspaceId}`.

### 8. Deeper brand research (optional, once there is a plan)

Offer Fade's `brand-research` session: it drafts canon (`BRAND.md`), look, voice, products,
sourced claims, compliance rules, audiences and market inside a capped `$0.50` research budget Fade
covers (`$0.00` from workspace usage).

If `currentState.webWizard.researchSessionId` exists, check `fade_status {sessionId}` instead of
starting another. Otherwise, on their yes:

```
fade_chat {text: "Build this workspace's brand kit from <site>", skill: "brand-research"}
```

Relay progress and questions (`fade_answer`), following with `fade_status {sessionId, after: lastSeq}`.

Its drafts carry `note: "draft (inferred)"` and are ignored by ads until approved. Ask them to
review `BRAND.md` and the drafts on **Brands** (where **Approve all** clears all draft notes) or
with you. On explicit approval, clear notes via `fade_brand {label: [{path, note: ""}]}`; send
requested edits back to `fade_chat {sessionId}`.

### 9. Ready for a first ad

Give three ready-to-send prompts filled with their brand and product:

- Remake a real ad: "Find <competitor or brand> ads on Meta and remake one for <product>".
- From their own video: "Remake this video for <product>", with the file or a link.
- From scratch: "Make a 15-second vertical ad for <product> that <goal>".

Fade asks first, draws preview stills under a small preview allowance, and quotes
the video render before any video, voice or music is spent.

### Optional: Google AI Studio key

If they ask about billing or limits, check `fade_settings` and share the settings link (never take
a key in chat).

## Inside the Fade app

In a chat on `app.tryfade.ai`, you have no `fade_*` tools and **never modify the Brand folder or
workspace yourself**:

- Call `brand_folder` (and `brand_folder {refresh: true}` after user edits) to check progress;
  steps 1–2 are already done.
- Guide in one or two lines per open step using exact UI names: **Brands** in the sidebar (page
  title **Brand kit**), **Brands → From website**, **Brands → Build the kit**, **Approve all** on
  the kit drafts banner, and **Account menu → Workspace settings** (for **Manage members** and
  Google key). Never write placeholder URLs like `<workspace id>`.
- End with step 9's prompts inside `finish`'s `summary` (or a plain reply with no tool call).

## Finishing

Close with the checklist, what is in the Brand folder, `https://app.tryfade.ai/<workspaceId>`, and
step 9's prompts (or the next open step if they paused early).
