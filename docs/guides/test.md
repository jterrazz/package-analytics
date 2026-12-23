# Test

Prove a change on the package a user really installs. Each spec packs the tarball npm would publish, drops it into a small project, runs it with `node`, and reads what an OpenPanel server receives.

```sh
make test
```

It builds, then runs the specs your change reaches. If nothing changed since they last passed, it runs none.

> [!IMPORTANT]
> The specs read `dist/`, not `src/`. If you run `npx vitest` yourself after an edit, run `make build` first, or you test the previous version.

## Why the tarball

A test that imports `src/` passes even when the published package is broken: a file missing from the tarball, or a dependency nobody declared. Here the project gets the tarball and its declared dependencies, never this repository's own `node_modules`. What would fail for a user fails for you.

## What each spec proves

They live in `specs/cli/node/`, and share the project in `__fixtures__/consumer/`.

| Spec                   | Proves                                                                                                                                      |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| `subpaths.spec.ts`     | ESM and CommonJS expose the same two adapters                                                                                               |
| `declarations.spec.ts` | A tracking plan compiles under strict flags, and an unknown event or property does not                                                      |
| `events.spec.ts`       | What `track`, `page` and `revenue` send, with global properties and credentials                                                             |
| `profiles.spec.ts`     | What `increment`, `decrement` and `identify` send, and that `identify` binds later events                                                   |
| `scopes.spec.ts`       | A child sends its visitor's context, a nested child keeps it, the parent is untouched                                                       |
| `browser.spec.ts`      | One page view without its hash, one install per page, nothing from a development build or another host, no crash when the collector is down |
| `noop.spec.ts`         | The no-op adapter attempts no request, whichever method you call                                                                            |

`cli.specification.ts` runs them in UTC and clears `OPENPANEL_API_URL`, so your own shell cannot change a result.

## The pretend OpenPanel

`events`, `profiles`, `scopes` and `browser` start a small server on a free local port (`__setup__/ingest.ts`). It keeps one line per request: method, path, the headers OpenPanel reads, and the body. The spec compares those lines whole, so an extra field fails as surely as a missing one. Here is one line, folded to fit:

```text
POST /api/track
  [openpanel-client-id=browser-client
   user-agent=node]
  {"type":"track","payload":{
    "name":"cart_opened",
    "properties":{}}}
```

## When the expected output changes

If you meant to change what is sent, rewrite the expected values:

```sh
make build
TEST_UPDATE=1 npx vitest run specs/cli/node/events.spec.ts
```

Then read the diff. Each changed line is a behaviour your users will see change.

## Would a test notice?

`make mutation` answers that. Stryker breaks the lines you changed, one at a time, rebuilds, and runs the specs. If a broken line passes every spec that runs it, the check fails: that line could break tomorrow in silence.

| To measure     | Run                                        |
| -------------- | ------------------------------------------ |
| Your change    | `make mutation`                            |
| A whole branch | `npx typescript mutation --since <commit>` |
| Every source   | The command below                          |

```sh
npx typescript mutation --mutate "$(ls src/*.ts src/*/*.ts | sed 's/$/:1-400/' | paste -sd, -)"
```

## What earns a test

A behaviour an app relies on gets a spec here. A test of one module is kept only for a pure algorithm with many edge cases, or a failure no real run can cause honestly. Neither adapter has either, so there is no module test today.

## Next

- [Adapters](../reference/adapters.md) explains each request the specs compare.
- [Release](release.md) shows how a proven change reaches npm.
