# Your code never names the vendor

Your app calls one interface, `AnalyticsPort`, and an adapter turns each call into what a vendor expects. Knowing where that line sits tells you what to pass, what to leave out, and which file to open.

## One event, from the click to the vendor

A reader shares an article. Your server handles the request:

1. **The app already holds one adapter**, an `OpenPanelAnalyticsAdapter` created when it started.
2. **The request takes a child of it**: `analytics.child({ ip, userAgent, profileId })`. The child carries this reader's context. The parent is untouched, so two requests never mix.
3. **Your code calls** `track('article_shared', { properties: { channel: 'x' } })`. It only knows the port.
4. **The adapter sends** one `POST <apiUrl>/track`, with the reader's address and browser as headers.
5. **OpenPanel works out the rest**: the country from the address, the device from the browser.

```text
one adapter for the app
      │
      │  child({ ip, userAgent })
      ▼
one scope for the request
      │
      │  track('article_shared')
      ▼
POST <apiUrl>/track
      │
      ▼
OpenPanel derives country, device
```

## The port asks only for what you know

`AnalyticsPort` lives in `src/ports/analytics.ts` and has eight members: `track`, `page`, `revenue`, `identify`, `increment`, `decrement`, `setGlobalProperties` and `child`.

Sessions, bounce rate, page duration, geolocation, device, browser, system and UTM attribution are missing on purpose. A backend derives them from the `ip` and `userAgent` you give `child`, and from the full URL you give `page`. If each app computed them too, two apps would count the same visit differently.

Every optional input reads `undefined` as absent. You can pass `process.env.X` or `session?.userId` as it comes, even under TypeScript's `exactOptionalPropertyTypes`.

## The compiler knows your events

You describe your events as a plain object type, the tracking plan. `track('user_signd_up')` then fails when you compile, instead of creating a second event nobody notices in a dashboard. [The tracking plan](../reference/adapters.md#the-tracking-plan) shows how to write one, and the one form that silently checks nothing.

## A new vendor is one new file

`src/adapters/` holds one class per file:

- `noop.adapter.ts` is `NoopAnalyticsAdapter`: every method does nothing, which is what your tests need.
- `open-panel.adapter.ts` is `OpenPanelAnalyticsAdapter`, built on `@openpanel/sdk`.

An adapter imports the port, and the port never imports an adapter. A third vendor is therefore a new file here, with no change to the port or to the apps. There is no shared base class, because the port is all two adapters have in common.

The package never picks an adapter for you. Your app creates the one it wants where it starts.

## A web page is a different case

A page has one visitor, no request to scope and no revenue to record. So `@jterrazz/analytics/browser` is not an adapter of the port. It exports one function, `installBrowserAnalytics`, from `src/index.browser.ts`, built on `@openpanel/web`.

It answers with a `track` that never throws, or with `undefined` when it refused to install: in a development build, on another host than the site's, or when the page already has one. [The browser entry](../reference/adapters.md#the-browser-entry) lists its options.

## Two entries are published

| You import                    | Built from             | Formats          |
| ----------------------------- | ---------------------- | ---------------- |
| `@jterrazz/analytics`         | `src/index.ts`         | ESM and CommonJS |
| `@jterrazz/analytics/browser` | `src/index.browser.ts` | ESM only         |

The first carries the port's types and both adapters. Nothing else can be imported, so any other file is free to move.

## Next

- [Adapters](../reference/adapters.md) lists each option and the exact request each call sends.
- [Develop](../guides/develop.md) shows where your own adapter goes.
