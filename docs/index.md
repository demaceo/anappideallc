# An App Idea LLC -- documentation

Marketing site and contact backend for An App Idea LLC, a Denver studio building websites, apps and AI for small businesses.

This directory is a wiki maintained by an LLM: linked markdown pages, nothing outside the
repository. The rules are in [`CLAUDE.md`](CLAUDE.md).

## Start here

1. [[contact-form-api]] -- the only server code; how inquiries reach the inbox
2. [[contact-form-ui]] -- the /contact form: quick message first, guided questions as the alternative

(Grows as work touches new areas.)

---

## concepts

<!-- TODO: pages under Domain and product concepts. Mostly survive code changes. `- [[page-name]] -- one line` -->

## architecture

<!-- TODO: pages under System structure, data model, main flows. `- [[page-name]] -- one line` -->

## subsystems

- [[adding-a-page]] -- the four edits a new route needs (routes, prerender list, meta, footer)
- [[contact-form-api]] -- `/api/contact`: bot screening, validation, Resend inquiry + confirmation emails
- [[contact-form-ui]] -- `/contact`: quick form, services picker, guided questions and the draft handoff
- [[prerender-hydration]] -- build-time prerender vs. browser hydration; why `/x` and `/x/` must render the same (React #418)
- [[yap-legal-pages]] -- `/legal/yap/privacy`: hand-written, duplicated in the app repo, claims depend on app code

## decisions

<!-- TODO: pages under Why it was decided that way (ADRs, known defects). `- [[page-name]] -- one line` -->

## reference

<!-- TODO: pages under Schemas, APIs, env vars -- documents you look values up in. `- [[page-name]] -- one line` -->

## operations

<!-- TODO: pages under Install, deploy, checks, incident response. `- [[page-name]] -- one line` -->

## history

<!-- TODO: pages under Development history, lessons, migrated records. `- [[page-name]] -- one line` -->

---

## Using this wiki

```
/docs-sync     right after a deploy or release -- reads only what changed since verified_at
/docs-lint     integrity check (orphans, broken links, broken sources, stale, unverified)
/docs-query    ask the docs. If it is not there, the answer says so
/docs-status   commits not yet reflected, stale pages, recent work
```

Every page carries `verified_at`, the commit it was checked against. Change code, run
`/docs-sync`.
