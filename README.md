# Recomp Watch

A daily, evidence-linked tracker for Nakagawa Recomp: PSP emulation, static recompilation, decompilation tools, porting techniques, dependencies and community discussion. The application is plain HTML, CSS and JavaScript. It needs no build step, package installation or application server.

Licence labels and descriptions are unverified summaries; each project’s own licence file is the authority. This page is an independent personal reading list and is not affiliated with any listed project.

## Open or publish

For GitHub Pages:

1. Upload `index.html` and `projects.json` together to the root of a GitHub repository. Include this README if useful.
2. Open the repository’s **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**, your branch and **/(root)**, then **Save**.
4. Open the published URL shown by GitHub. See the [official publishing instructions](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site) if deployment is delayed.

You can also double-click `index.html`. It contains an embedded verified catalogue, so it opens immediately. Browsers generally prevent `file://` pages from fetching neighboring JSON files: after editing `projects.json`, choose **Settings → Import projects.json**. Hosted pages load the neighboring file automatically. An imported catalogue takes precedence until you select **Use hosted catalogue**.

## Daily use

Start with **New since your last visit**, then **Techniques worth studying**. The previous visit is remembered in this browser; **Mark as read** resets the briefing baseline. On your first visit, the briefing shows collected changes from the previous seven days.

Use the search box and **Platform**, **Section** and **Window** filters. The theme button switches light/dark mode. **Wider field** starts collapsed; **Project directory** contains the complete verified list. Expand **Licence, AI policy & evidence** for supporting sources.

## Edit one project file

All catalogue configuration lives in `projects.json`. Keep `schemaVersion: 1` and valid JSON, including commas between array entries.

To add a project, first check its public repository. Add an object to `projects`, replacing the placeholders below:

```json
{
  "repo": "OWNER/REPOSITORY",
  "name": "Project name",
  "kind": "tool",
  "platforms": ["PSP"],
  "hostPlatforms": [],
  "group": "field",
  "priority": 70,
  "why": "Explain its relevance to a PSP static recompiler.",
  "license": {"label": "Unverified", "status": "unknown"},
  "aiPolicy": null,
  "relationships": [],
  "watch": {"releases": true, "merged": true}
}
```

Leave verification timestamps and star metadata absent until checked; never copy another project’s evidence. **Refresh** verifies new configured repositories through the public GitHub API before displaying them. Add accurate licence evidence after inspecting the project’s files.

`priority` ranges from 0–100; values below 50 belong in **Wider field**. Groups are `mine`, `downstream`, `field` or `dependency`. Dependency watches show releases only. The SDL3 and devkitARM watches filter their specific release streams; FFmpeg and Vulkan SDK use official announcements.

To remove a project permanently, delete its object and add its lowercase `owner/repository` to the top-level `excludedRepos` array. This prevents cached discovery results or later searches from restoring it. Remove associated curated techniques from `techniques` too. Reload the hosted page or re-import the local JSON.

## Evidence, policies and licences

Set `aiPolicy` only when the project explicitly states a policy. Use `{"quote":"exact words","url":"https://…"}`; an optional `context` must also quote the source. Quote and context together must contain **fewer than 15 words**. Otherwise keep `null`. Blank means no verified statement recorded, not a position on AI.

Every relationship needs `label`, `status` and an exact `evidenceUrl`. Use `candidate` and “candidate, relationship unconfirmed” until reviewed evidence establishes the claim. Component reuse does not automatically establish adoption of an entire compiler. Put confirmed Nakagawa consumers and relevant candidates in `downstream`.

Licence flags screen for GPL-3.0-or-later reuse: `compatible`, `review`, `restricted` or `unknown`. Inspect the linked grant and relevant files. Generic GPL identifiers, mixed components and missing notices need review; a repository-level label does not settle every component’s terms.

Curated techniques require a specific commit, pull request or document. Automatic title matches are labelled **Technique candidate** and need inspection.

## Refreshes and visible gaps

Opening the page refreshes stale sources unless disabled in Settings. **Refresh** requests fresh checks; it becomes **Stop** while running. Responses are cached locally, conditional requests reuse ETags, and request budgets, rate-limit headers and retry delays are respected. Searches and release pages have explicit coverage limits. A full tokenless refresh can take several minutes; high-priority metadata, merged work and releases start first, and deferred releases rotate across visits.

**Source health** separates the last successful update from the latest attempt and reports failures, partial coverage, throttling and deferred work. Browser cross-origin restrictions (CORS) can block public Reddit, Lobsters or RSS sources. A failed check retains previous successful data and exposes the gap; it never creates replacement entries.

Refresh updates collected events and repository metadata. Licence assessments, AI-policy quotations, relationship confirmations and curated techniques remain manually reviewed evidence; a fresh API timestamp does not mean those judgments were reviewed again. `evidenceReviewedAt` records that manual review. A detected change in the API licence classification triggers a review flag. Discussion defaults to five or more comments, a signal rather than a quality guarantee.

## Stars, storage and the optional token

Net 7/30-day star changes compare observed totals near each cutoff. They remain **—** until suitable history exists; hover a delta for its actual observation dates. Visits accumulate daily snapshots. The page cannot poll while closed. Optional star-addition history uses extra requests and is labelled separately: additions are not net changes.

**Export observations** and **Import observations** carry cached changes, history and reading state between browsers. Clearing browser data loses local history unless exported.

No token is required. In Settings, an optional GitHub token increases available request limits and enables public code search. It stays in this browser’s `localStorage`, is sent only to `api.github.com`, and is excluded from exports. Never put it in `projects.json` or commit it. **Remove token** returns to public-source mode.

Only public APIs and feeds are read. Links lead to project and evidence pages; the site does not download, mirror or link game files, ROMs, ISOs, keys or firmware.
