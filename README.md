# @jterrazz/analytics

Track what people do in your product, from a Node.js server or a web page,
without tying your code to one analytics vendor.

## Why it exists

Say your server records `article_shared` for a reader in Lyon. The event leaves
from your server, so the analytics tool sees one visitor: a machine in a data
centre. The country, the phone and the reader are lost.

The second problem comes later. The vendor's SDK is called from fifty files, so
changing vendor means editing fifty files, and your tests send real events
unless someone remembers to stop them.

This package answers both. Your code calls one small interface, and each request
gets its own scope that carries the reader's address and browser.

## How it works

Your code depends on `AnalyticsPort`, an interface with no vendor in it. Where
the app starts, you choose the adapter that does the work: OpenPanel in
production, or one that sends nothing in tests.

```text
your code
    │  track('article_shared')
    ▼
AnalyticsPort
    │
    ├─▶ OpenPanelAnalyticsAdapter
    │     sends it to OpenPanel
    │
    └─▶ NoopAnalyticsAdapter
          sends nothing (tests)
```

A web page has its own small entry, `@jterrazz/analytics/browser`.

## Try it

You need Node.js 24 or later, and no account: this script plays both the app and
the analytics server.

```sh
npm install @jterrazz/analytics
```

Save this as `try.mjs`:

```js
import { OpenPanelAnalyticsAdapter } from '@jterrazz/analytics';
import { createServer } from 'node:http';

const server = createServer(async (request, response) => {
    for await (const body of request) console.log(String(body));
    response.end('{}');
});
await new Promise((ready) => server.listen(4100, ready));

const analytics = new OpenPanelAnalyticsAdapter({
    apiUrl: 'http://localhost:4100',
    clientId: 'shop',
});
await analytics.track('article_shared', {
    profileId: 'user-1',
    properties: { channel: 'x' },
});
server.close();
```

`node try.mjs` prints the event as OpenPanel would receive it, on one line:

```text
{"type":"track","payload":{
  "name":"article_shared",
  "profileId":"user-1",
  "properties":{"channel":"x"}}}
```

## Use it on a server

Create one adapter when the app starts, then one child per request. The child
carries the visitor's address and browser, so the event belongs to them.

```ts
import { OpenPanelAnalyticsAdapter } from '@jterrazz/analytics';

const analytics = new OpenPanelAnalyticsAdapter({
    apiUrl: 'https://analytics.example.com/api', // leave out for OpenPanel cloud
    clientId: process.env.OPENPANEL_CLIENT_ID!,
    clientSecret: process.env.OPENPANEL_CLIENT_SECRET, // never in a browser
});

const visitor = analytics.child({
    ip: clientIp,
    userAgent: request.headers['user-agent'],
    profileId: session?.userId,
});
await visitor.track('subscription_started', { properties: { plan: 'pro' } });
```

## Use it in a web page

```ts
import { installBrowserAnalytics } from '@jterrazz/analytics/browser';

const analytics = installBrowserAnalytics({
    apiUrl: 'https://analytics.example.com/api',
    app: 'my-site',
    clientId: 'public-client-id',
    development: import.meta.env.DEV,
    siteUrl: 'https://my-site.example',
});

analytics?.track('install_command_copied');
```

It reports only from a production build on the site's own host, so your laptop
and your previews never pollute the numbers. `track` never throws: a blocked
collector must not break a click.

## Find your way

| You want to                              | Read                                                              |
| ---------------------------------------- | ----------------------------------------------------------------- |
| Understand the port and what it omits    | [Architecture](docs/concepts/architecture.md)                     |
| Look up an option or what a call sends   | [Adapters](docs/reference/adapters.md)                            |
| Have the compiler check your event names | [The tracking plan](docs/reference/adapters.md#the-tracking-plan) |
| Change this package                      | [Develop](docs/guides/develop.md)                                 |
| See every page                           | [The map](docs/README.md)                                         |

A coding agent can start from the
[`studio-analytics` skill](skills/studio-analytics/SKILL.md).

## License

MIT
