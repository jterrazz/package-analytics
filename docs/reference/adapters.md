# Adapters

Every option of the two adapters and of the browser entry, and exactly what each call sends. The values come from `src/adapters/` and `src/index.browser.ts`.

| You are in                 | Use                         | It sends to                                              |
| -------------------------- | --------------------------- | -------------------------------------------------------- |
| A server, in production    | `OpenPanelAnalyticsAdapter` | [OpenPanel](https://openpanel.dev), cloud or self-hosted |
| A test, or your own laptop | `NoopAnalyticsAdapter`      | Nowhere                                                  |
| A web page                 | `installBrowserAnalytics`   | OpenPanel                                                |

## `NoopAnalyticsAdapter`

`new NoopAnalyticsAdapter()` takes no option. Every method does nothing, and `child()` returns the same adapter, since there is nothing to scope.

## `OpenPanelAnalyticsAdapter`

| Option             | What it holds                                                                      |
| ------------------ | ---------------------------------------------------------------------------------- |
| `clientId`         | Required. The OpenPanel project, sent as the `openpanel-client-id` header          |
| `apiUrl`           | The address of a self-hosted instance. Leave it out for OpenPanel cloud            |
| `clientSecret`     | Needed for server-side tracking and `revenue()`. Sent as `openpanel-client-secret` |
| `globalProperties` | Properties sent with every event, as `setGlobalProperties` would                   |

Keep `clientSecret` out of a browser bundle: anyone can read one.

### What each call sends

Every call is one `POST <apiUrl>/track`.

| Call                          | Event or update sent                                                  |
| ----------------------------- | --------------------------------------------------------------------- |
| `track(event, options)`       | The event, its `properties` over the global ones, and its `profileId` |
| `page(page, options)`         | `screen_view`, with `__path`, `__referrer` and `__title`              |
| `revenue(amount, options)`    | `revenue`, with `__revenue`, `currency` and your properties           |
| `identify(profile)`           | `identify`, see [below](#identify-sticks-to-the-adapter)              |
| `increment(name, options)`    | `increment`, with `profileId`, `property` and `value`                 |
| `decrement(name, options)`    | `decrement`, with the same fields                                     |
| `setGlobalProperties(values)` | Nothing now. The values join every later event                        |

- A field you leave out is not sent.
- `page` takes the full URL. OpenPanel reads the path, the query and the UTM attribution from it.
- `revenue` is in `EUR` unless you name a `currency`.
- `increment` and `decrement` move by OpenPanel's own default, 1, when you give no `value`.
- A `profileId` given to `track`, `page` or `revenue` wins over the scope's.

If OpenPanel cannot be reached, an awaited call does not reject. The SDK retries, logs the failure and gives up: about 3.5 seconds with `@openpanel/sdk` 1.4.0. Do not make a visitor wait for an event you can afford to lose.

### `identify` sticks to the adapter

After `identify`, every later event of that adapter that names no profile is sent under this one.

> [!WARNING]
> On a server, call `identify` on a request's `child`, never on the adapter all requests share. Otherwise every anonymous event, from every visitor, is recorded under the last person identified.

| Field of the profile                                        | Where it goes                                   |
| ----------------------------------------------------------- | ----------------------------------------------- |
| `profileId`, `avatar`, `email`, `firstName`, `lastName`     | At the top of the profile                       |
| `name`, `phone`, `plan`, `username`, `website`, `createdAt` | Into `properties`, `createdAt` as an ISO string |
| `properties`                                                | Sent as given. A named field above wins over it |

`profileId` is your own user id, never the email.

### `child(context)`

A child sends its events with one visitor's context:

| Field       | Sent as                                                             |
| ----------- | ------------------------------------------------------------------- |
| `ip`        | The `openpanel-client-ip` header, for the country                   |
| `userAgent` | The `user-agent` header, for the device, the browser and the system |
| `profileId` | The profile of every event that names none                          |
| `deviceId`  | The `__deviceId` property                                           |
| `locale`    | The `locale` property                                               |

```ts
const visitor = analytics.child({ ip: '203.0.113.7', profileId: 'user-42' });
await visitor.track('article_read'); // for user-42, from that address
await analytics.track('job_done'); // the parent carries none of it
```

- A missing or empty field is not sent.
- A child starts with a copy of its parent's global properties. One added to the parent later does not reach it.
- A child of a child keeps its parent's context and replaces only the fields it states.
- A profile bound by `identify` is not context, so no child inherits it.

## The tracking plan

Give an adapter your events as a type, and `track` refuses an unknown event or a wrong property when you compile.

```ts
type ShopEvents = {
    app_link_opened: { platform: 'android' | 'ios'; slug: string };
    user_signed_up: { plan: string };
};

const analytics: AnalyticsPort<ShopEvents> = new OpenPanelAnalyticsAdapter<ShopEvents>({
    clientId: 'shop',
});

analytics.track('user_deleted'); // does not compile
```

| You write                                                                | What happens                                              |
| ------------------------------------------------------------------------ | --------------------------------------------------------- |
| `type ShopEvents = { ... }`                                              | Names and properties are checked                          |
| `AnalyticsEvents & { ... }`, or an interface extending `AnalyticsEvents` | Every name compiles: `AnalyticsEvents` accepts any string |
| `interface ShopEvents { ... }`                                           | Does not compile: an interface has no implicit index      |

`NoopAnalyticsAdapter<ShopEvents>` and `installBrowserAnalytics<ShopEvents>` take the same type.

## The browser entry

`installBrowserAnalytics(config)` comes from `@jterrazz/analytics/browser`. Every option is required.

| Option        | What it holds                                                                  |
| ------------- | ------------------------------------------------------------------------------ |
| `apiUrl`      | The address events are sent to                                                 |
| `clientId`    | The OpenPanel project                                                          |
| `app`         | A name sent with every event as the `app` property                             |
| `development` | Your bundler's flag, such as `import.meta.env.DEV`. When true, nothing is sent |
| `siteUrl`     | The production address. A page on any other hostname sends nothing             |

Once installed, it sends one page view with the URL minus its `#hash`, watches outgoing links, and adds `environment: 'production'` to every event.

It returns `{ track }`, or `undefined` when it refused: a development build, another hostname, or a page that already has one. Here `track(event, properties)` takes the properties directly. It returns nothing and never throws, even when the collector is down.
