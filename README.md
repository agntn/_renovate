# agntn Renovate preset

Shared Renovate config for agntn packages. Other repos inherit it. They do not copy it.

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["local>agntn/_renovate"]
}
```

`local>` is the form that belongs here. This repo is private, so the Renovate app has to be able to read it. `github>agntn/_renovate` loads the same `default.json`.

## What you get

Pins everything except peer ranges. Waits 3 days after an npm release before it opens a PR. That delay is boring and I want it.

Patches and minors wait for Monday morning, Warsaw time, one PR each. A lone patch on a Thursday used to cost a full docs build, and nobody visits a docs site for its lockfile. The patch PR still automerges after CI. Security fixes skip the line. Majors sit on the Dependency Dashboard until somebody checks the box.

A major for a patch? Docus 5.15.1 needed `nuxt-og-image` 7. Docus, `nuxt-og-image`, `@nuxt/content`, `@nuxt/ui`, `@nuxtjs/mcp-toolkit` and `shiki` now share one PR. A major holds the whole group on the dashboard. Build the docs before merging. This one never automerges.

`@oh-my-pi/*` and `@earendil-works/*` stay in their own PRs. Same for icon sets (`@iconify-json/*`), oxlint, Vitest, GitHub Actions, and the `packageManager` field. One PR per host SDK, not twenty.

Do not run Dependabot version updates next to this. Alerts for vulnerabilities can stay.

## Files

- `default.json` is the preset other repos extend
- `renovate.json` is this repo extending itself

## License

[MIT](./LICENSE)
