# renovate-config

The shared Renovate policy for the LoopZero ecosystem. One file, extended by every repository.

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>getloopscale/renovate-config"]
}
```

## Why this repository has this exact name

Renovate auto-detects `{org}/renovate-config` with a `default.json` and treats it as the
organisation's default preset — it goes into the onboarding config of any repository Renovate
onboards from here on. Any other name works only for repositories that already name it explicitly,
which means a repository created next month silently has no policy until somebody remembers.

This preset lived in `getloopscale/.github/default.json` first. That resolves, and the eleven
repositories extending it did so by explicit reference, so nothing was broken — but the
auto-detection was lost, and the whole point of a central policy is that it reaches things nobody
remembered to wire up.

## What the policy says, and why

The rule this file exists for:

```json
{
  "matchDepTypes": ["peerDependencies"],
  "matchPackageNames": ["loopzero", "create-loopzero", "@getloopscale/loopzero-**"],
  "rangeStrategy": "replace"
}
```

**Dependabot does not look at peerDependencies for npm at all** —
[dependabot-core#1242](https://github.com/dependabot/dependabot-core/issues/1242), open since 2019.
That is not a tuning problem; there is no configuration that makes it. It is why two peer ranges in
this ecosystem sat three and four majors behind their siblings until somebody installed them by
hand and got an `ERESOLVE`, and why one of them silently installed a second copy of the runtime
instead of failing.

`replace` rather than `widen` on our own packages: we do not test a sibling's previous major, so
declaring support for it would be a claim nothing backs. Third-party peers — react, vite — get
`widen`, because dropping a major that still works narrows our consumers' options for nothing.

Renovate's `github-actions` manager is off while Dependabot still owns action SHAs. Two bots opening
the same pull request is how a real update gets closed unread. When Dependabot is retired, delete
that block rather than editing it, so the removal is a decision somebody made.

## The half this does not do

Renovate repairs a range once something notices it drifted. Noticing is a different job, and it
belongs to [`dep-check`](https://github.com/getloopscale/shared-workflows) — which blocks on what it
can prove offline, reports on what needs the registry, and never fails a build because a sibling
published a major.
