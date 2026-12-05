# Oauth-path-repo
Build a working experience that gives developers and agent builders clear, actionable guidance for setting up an OAuth app and getting it approved.
OAuth Path

Look up an app, get a guide for creating and getting approved on its OAuth app, and know what an agent can do versus what you must do.

The problem

Agent builders must register an OAuth app with each provider and sometimes pass review before users can connect. Right now the answer to "is this an hour or three months?" is scattered across docs and emails.

What a provider OAuth app is

Your integration is registered as a client with the provider (client ID and secret, redirect URIs, scopes). Your end users then authorize that client, producing a per-user token. Approval gates apply to your client, not to each user, but they decide which scopes and how many users you can serve.

Layout
web/index.html          Working UI: 4 sample guides + live generator
scripts/generate.mjs    Browsing agent: web search on provider docs, cited guide, 30-day cache
scripts/console-walk.mjs  Credential-free console walk (Playwright); records the first blocker
scripts/sample-review.mjs Random sample -> human checklist
scripts/schema.mjs      Guide and claim schema
scripts/import-directory.mjs  Re-import the directory
data/directory.json     687 OAuth toolkits imported from Composio's managed OAuth directory
data/priority-100.json  the 100-app target list (50 bring-your-own + 50 managed, MCP servers excluded)
data/apps.json          run list for scripts: the 4 hand-built apps + priority-100
guides/                 Generated <slug>.json and <slug>.walk.json
review/                 SAMPLE.md and LOG.md
Setup
npm install && npx playwright install chromium
cp .env.example .env   # add ANTHROPIC_API_KEY, never commit it
node scripts/generate.mjs "Zoom"      # one app, live
npm run walk                           # console walks
npm run generate:all                   # every app in data/apps.json
npm run sample -- 10                   # build a review checklist

web/index.html is self-contained. In claude.ai it runs live generation through the artifact sample capability. Elsewhere, open it and only the library tabs work.

Key decisions
Difficulty = approval gates, not form-filling. Guides lead with gates and calendar time.
Every claim has a source or an "unverified" tag. The script, not the model, writes lastChecked, and demotes any claim without an https provider URL.
Agent/you split per step. Agents draft, configure and plan; humans hold accounts, legal acceptance, identity checks and demo videos.
Ranges with a basis, never promises. If the provider does not publish a review time, the guide says so.
Show the shortcut. Managed OAuth (e.g. Composio) can let you launch while your own approval runs.
Console walk stops at the login wall and records it. It never logs in or submits anything.
What the page does
Five researched guides (Google, Slack, GitHub, LinkedIn, Zoom). Every claim carries an evidence tag: Verified (with a source link), Knowledge, Unknown, Directory, or Typical.
Search by app name or website. Library apps open their researched guide. Other apps get a directory-based guide (managed, dynamic registration, or bring your own), then a live agent that writes a full guide. It uses the Claude artifact sample capability with two page tools: a directory lookup and a researched-guide reader. No API key is needed from the viewer, but the viewer must open the shared link inside claude.ai.
Download any guide as Markdown.
Status and limitations (read this)
Live agent cannot browse. Inside a published page it has only model knowledge and the embedded directory, so its output is tagged Knowledge/Directory/Unknown and never Verified. scripts/generate.mjs is the browsing version; it has not been run.
Verification was documentation only. See review/LOG.md. No console was driven and no approval attempted.
Time figures marked "my estimate" are unmeasured. Only 5 of 100 guides exist; the directory and the 100-app list are imported.
Outside claude.ai (an exported file), live generation is unavailable and the page falls back to the directory-based guide.
No credentials are in this repo.
Roadmap
Run generate:all on data/apps.json.
Human review of a 10% sample each cycle, logged in review/LOG.md.
Re-check guides older than 30 days; surface lastChecked in the UI.
Wire guides/*.json into the UI so library and live guides share one renderer.
Directory import

The list on docs.composio.dev/toolkits/managed-auth is rendered in the browser, so I imported the JSON it reads from the Composio docs repo (docs/public/data/toolkits.json, version tagged 20261125_00).

2,151 toolkits total. 687 support an OAuth scheme (any scheme with OAUTH in its name, which includes dynamic-client-registration MCP servers): 139 have Composio-managed OAuth, 548 need your own OAuth app.
270 of the 687 are in the "model context protocol" category. They are excluded from the priority 100 because they are not provider OAuth apps in the sense this product covers.
Priority 100 = top 50 bring-your-own and top 50 managed, each by tool count. Tool count is a rough popularity proxy, not demand data; adjust it before relying on the list.
"Managed" means Composio's app, not that the provider needs no review. A guide for a managed app should say what you skip (registration, review) and what you give up (your name on the consent screen, your own rate limits).
The imported file says who provides the OAuth app. It says nothing about approval time or gates, which still need the research step.
