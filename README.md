# linkedin-assets — MUST STAY PUBLIC

**Do not set this repository to private.** This repo is the source for images
that are already published on LinkedIn, and the published-post records fetch
them over the public raw path.

## Why

The published-post records reference these files as raw URLs:

```
https://raw.githubusercontent.com/GoodCISO/linkedin-assets/main/01-GOODCISO-teal-poster-for-Posts-1-and-12.jpg
https://raw.githubusercontent.com/GoodCISO/linkedin-assets/main/02-AWARE-green-poster-for-Posts-2-to-11.jpg
```

`raw.githubusercontent.com` serves **public** repositories only. The moment
this repo is set to private, every one of those URLs returns HTTP 404 and the
LinkedIn posts lose their images.

Measured 2026-12-18: the repo was set to private, the raw URL returned 404,
and the repository was restored to public — after which the same URL returned
HTTP 200, 797,538 bytes, `image/jpeg`. It has since been set to private again
more than once, so this note is here for the next lane that runs a privacy
sweep.

## Is this safe to be public?

Yes, on the evidence:

- The contents are **published campaign material** — marketing posters for
  LinkedIn posts and talks. They are already published on LinkedIn itself.
- A full audit on 2026-12-18 found no credential, no internal architecture,
  no client name and no confidential material in this repo.

## The general rule

**A visibility flip is an external-surface change, not a local one.** Before
setting any repository private, grep the fleet for URLs pointing into it:

```bash
grep -rn "raw.githubusercontent.com/<org>/<repo>" ~/.hermes/profiles/*/state ~/.hermes/profiles/*/drafts
```

And after restoring a repo to public, verify the way the consumer actually
fetches it — the **exact URL, no query string**. A cache-buster query string
(`?cb=123`) changes the requested filename on `raw.githubusercontent` and
returns 404 while the file is served fine.

## What is private on this org, and why

| repository | visibility | why |
|---|---|---|
| `goodciso-web` | private | corporate site + AWARE product/docs/playground source, deploy pipeline |
| `aware-hosted` | private | the commercial control plane: tenancy, entitlements, signed receipts |
| `awareness-integration` | private | editions separation architecture, OSS-vs-Pro roadmap |
| `outreach.db` | private | outreach pipeline tooling and lead records |
| `compliance-agent`, `changtech-site`, `cofactor` | private | service and client sites |
| `aware` | **public** | the Apache-2.0 open-source project — public by design |
| `linkedin-assets` | **public** | published campaign posters — public by design, and required public for the raw-URL fetch path |