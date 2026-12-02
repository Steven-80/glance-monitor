# Glance Monitor — hosting bundle

`index.html` is the complete, self-contained app (no build step, no dependencies).
Everything is inline, so it can be dropped on any static host as-is.

## What changed in this version

On load the app now runs an **access handshake**:

1. It silently tries to take live access.
2. If access is available, it goes straight through — nothing is shown.
3. If access is **not** available, a blocking gate appears and no lookup can run
   until it is cleared:
   - Step 1 — *Open connectors* (connects data access)
   - Step 2 — *I've granted access* (access is taken automatically)
   - Step 3 — **"Everything is good to go"** — the user is released into the app

Anyone opening the link for the first time is walked through granting access
before they can do anything, exactly as asked.

## Deploying (pick one)

### Option A — Surge (fastest, one command)

```bash
npm i -g surge
cd glance-monitor
surge . glance-monitor.surge.sh
```

The first run asks for an email + password (creates the account). After that:

```bash
surge . glance-monitor.surge.sh
```

To re-publish after any edit, just run the same command again — the URL is
unchanged, so **everyone who has the link sees the update**.

### Option B — Netlify (drag-and-drop, no CLI)

1. Go to https://app.netlify.com/drop
2. Drag the `glance-monitor` folder onto the page.
3. You get a URL like `https://glance-monitor-xyz.netlify.app`.

To update: drag the folder again onto the same site (Deploys → drag to deploy).

### Option C — GitHub Pages (versioned, free)

```bash
cd glance-monitor
git init && git add . && git commit -m "Glance Monitor"
git branch -M main
git remote add origin https://github.com/<you>/glance-monitor.git
git push -u origin main
```

Then: repo → Settings → Pages → Source: `main` / root → Save.
URL: `https://<you>.github.io/glance-monitor/`

## Updating for everyone

All three options keep a **stable URL**. To ship a change:

- Surge → re-run `surge . glance-monitor.surge.sh`
- Netlify → drag the folder onto the same site again
- GitHub Pages → commit and push

Everyone hitting the link gets the new version on their next load.

## Two ways this app runs — read this before sharing widely

The app has two modes, and which one applies depends on **where the link is opened**:

| Opened in | Live data | Access handshake | What the user gets |
|---|---|---|---|
| Razorpay Cowork side panel | ✅ works | clears itself | Instant website + settlement results |
| Any normal browser (hosted URL) | ❌ not reachable | shows the gate | Checks are routed as requests; results come back |

A plain browser has no access to internal data, so on a hosted URL the gate
will always appear and lookups are routed as requests rather than answered
instantly. That is expected, not a bug.

**If you want everyone to get instant results**, the right distribution is the
Cowork artifact itself — each person installs it in their own Cowork, where it
runs under their own access. Ask Cowork to "push the Glance Monitor update" and
share the artifact.

## Safety properties (unchanged)

- Routed requests can only ever go to the one pinned channel (`glance-monitor`).
  The destination is frozen in code — there is no configurable destination.
- The UI never names the underlying services.
- No secrets, tokens or credentials are stored in this file.
