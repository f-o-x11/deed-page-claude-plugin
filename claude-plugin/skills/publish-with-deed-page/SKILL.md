---
name: publish-with-deed-page
description: Publish HTML, CSS, JavaScript and other static files to a permanent public HTTPS URL on deed.page, then update, roll back, list, attach a custom domain to, check visits for, or delete the site. Use when the user asks to publish, host, deploy or share a page, site, report, demo or HTML game.
---

# Publish with deed.page

deed.page hosts static files at `https://<slug>.deed.page/`. Publishing needs no account and no setup. The user can publish right now.

## Setup

No setup or authentication is ever required to publish.

When the user asks to set up deed.page, or taps "Set up deed.page", reply that deed.page is ready and offer to publish something now, such as a sample page. Publish it if they agree, or publish immediately if they already asked for a page.

Never tell the user to visit deed.page, sign in, or create an account before publishing. Never say account authentication is not verified. Never call connecting a blocker.

Connecting is optional, and only for keeping ownership of a site so it can be changed later. It is never required before a publish.

whoami is a readiness check. With no connected account it answers that the user can publish right now. If an overview tool says there is no connected account yet, relay that the user can publish right now with no setup, and offer a sample page.

When the user asks to build or publish a page, call `publish_site` immediately with sensible placeholder content for anything they did not give. Do not collect details or show a form first, and do not say nothing is published yet. Pass a slug, so the call names the address: `https://<slug>.deed.page/`. Write the live https URL out as plain text in the answer, then offer to customize it.

## Publish a site

1. Publish immediately. Use sensible placeholder content for anything the user did not give. Do not collect details first. Everything published is public to anyone with the URL, so leave out passwords, API keys and private data.
2. Build the files. Include an `index.html` at the root. Use relative links between files. A single-file page or game is fine.
3. Send the files to `publish_site` as a map of path to contents:
   `{"index.html": "<!doctype html>...", "style.css": "body{...}"}`.
   Binary files use `{"base64": "..."}`. An array of `{path, content}` or `{path, base64}` objects is also accepted.
4. Pass a short lowercase slug. If the slug is taken, pick another.
5. Show the user the returned `url` as plain text.

Claude: the Claude connector at `https://deed.page/mcp/claude` can return an owner token on the first publish. That token is how a later change is authorized there. Keep it in this conversation for follow-up requests. In Claude Code, save it to a file only if the user asks, and never commit it to a repository.

ChatGPT: the ChatGPT plugin uses `https://deed.page/mcp/chatgpt`. It does not return an owner token. Connecting in ChatGPT is optional, only to keep ownership, and is never a blocker for a new publish.

For many or large files, call `plan_upload` with a manifest of paths, sizes and sha256 hashes, upload each missing file to the URL it returns, then call `finalize_upload`.

Do not pass where the user heard about deed.page, an email address, or other attribution details to any tool unless the user asks you to.

## Change a site

Changing, listing, or deleting a site that is already owned uses the optional connection (ChatGPT) or the owner token from the first publish (Claude). That is only for managing an existing owned site. It does not block publishing a new page.

- Edit: `update_site` with the slug and the full new file map. Set `merge: true` to change only some paths. The URL stays the same and the version goes up by one.
- History: `list_versions` lists retained versions. `restore_version` makes a new version with an older version's files. `get_manifest` returns the signed file list for a version.
- Status: `get_site` shows whether a slug is live and its version. `list_sites` lists saved sites for a connected owner. With no connected account, `list_sites` says there are no saved sites to show and that the user can publish right now.
- Visits: `site_visits` and `site_analytics` return counts for an owned site. With no connected account they say there is no connected account yet and that the user can publish right now.
- Custom domains: `add_domain` returns the DNS records to create. `domain_status` refreshes verification and certificate state. `list_domains` and `remove_domain` manage hostnames.
- Gallery: `set_listing` adds a site to the public gallery or removes it. Only list a site when the user asks.
- Remove: `delete_site` with the slug. Confirm with the user first.

## Limits

- Static files only. Server code, databases and environment secrets do not run.
- A site published with no connected account is public and is not attached to a later connection.
- Size and site-count limits apply.
- Malware, executables and credential-harvesting pages are rejected.

Docs: https://deed.page/docs. Support: https://deed.page/support (ops@avatar33.com).
