# `Project\` — The Project Layer, End to End

> Namespace `Project\` → `projects/` (`"Project\\": "projects/"`).
> Companion docs: [`PROJECT.md`](PROJECT.md) (bootstrap wiring), [`ENTITY_SUPPORT.md`](ENTITY_SUPPORT.md)
> (casting + entity internals), and the in-tree READMEs linked per section.

The project layer **knows everything and contains no business logic**. It picks
the project for a request, binds port implementations, chooses active plugins,
loads the environment, and shapes output. Business rules live in `plugins/`;
kernel internals live in `src/`.

Everything under `projects/` falls into four namespaces:

| Namespace | Directory | Role | In-tree doc |
|---|---|---|---|
| `Project\Bootstrap\` | `projects/Bootstrap/` | Entry helpers, domain resolution, env cascade, pre-kernel error net | `projects/Bootstrap/README.md` |
| `Project\Http\Controllers\` | `projects/Http/Controllers/` | `ApiController`, `ViewController`, concern traits | `projects/Http/Controllers/README.md` |
| `Project\Infrastructure\` | `projects/Infrastructure/` | Dependency-free port adapters | `projects/Infrastructure/README.md` |
| `Project\Support\` | `projects/Support/` | DI-free helpers: `Arr`, `Str`, `Collection`, `Resource`, casting, hydration, `Entity`, SEO | `projects/Support/README.md` |

Plus the registries `projects/platform.json` (subdomain → face) and
`projects/projects.json` (project → path + `domains[]`), and each registered
project's own tree (`bootstrap/`, `proj.json`, `config/`, `src/`, `app/`,
`database/`, `var/`, `userdata/`).

---

## 1. Bootstrap — before the kernel exists

Every entry point runs the same three steps, in this order:

```php
$domain  = EntryHelpers::resolveDomain($rootPath, $host);   // HTTP only; null in CLI/worker
LoadEnvironment::load($rootPath, $domain, $argv);           // 1. env FIRST
ErrorGuard::install($logRoot . '/var/logs/errors.log');     // 2. error net
$project = EntryHelpers::projectFromContext($domain);       //    context → HKM_PROJECT → 'admin'
$kernel  = require EntryHelpers::bootstrapPathForContext($domain, $rootPath, $project);   // 3. kernel
```

**`EntryHelpers`** — `resolveDomain()`, `projectFromContext()`,
`bootstrapPathFor()`, `bootstrapPathForContext()` (handles standalone projects
registered at an external absolute path), `projectRoutes()`,
`projectEssentials()`, `projectRoutePolicy()` (the three `proj.json` readers
feeding `->withRoutes()`, `->withEssentialModules()`, `->withRoutePolicy()`).
Project names are sanitised (`/^[a-zA-Z0-9_\-]+$/`) before touching the
filesystem. Malformed `proj.json` entries are dropped silently — real errors
surface later, with a descriptive message, from the manifest compilers.

**`DomainResolver::resolve(basePath, host)`** — normalise host → face from
`platform.json` → exact match against `projects.json` `domains[]` → `.domain`
suffix match → platform-only context for an admin/api subdomain → `null`. Exact
beats suffix. The result is a `final readonly DomainContext` (`name`,
`projectPath`, `type: DomainType`, `host`, `features[]`) that rides on the
immutable `Request` via `withAttribute('domain', …)` — **never** a container.

**`LoadEnvironment::load()`** — the three-tier cascade (base → domain → project),
each file optional, later keys overriding earlier ones, real process env never
clobbered. Values land in `$_ENV`/`$_SERVER` only; `putenv()` is not called, so
**`getenv()` does not see `.env` values — always use `env()`**. `useCache(true)`
/ `ENV_CACHE=1` compiles the result; `useProcessEnv(true)` mirrors to the OS env
for SDKs that need it.

**`ErrorGuard::install()`** — the outer net around the kernel's own
`ErrorStage`/`ErrorPipeline`. It catches pre-kernel throws, parse errors, fatals
and OOM; forces `display_errors=off` in production; renders the debug page only
for real browser navigations with `APP_DEBUG=true`, JSON otherwise. Both nets
write to one log, `{project}/var/logs/errors.log`.

---

## 2. Infrastructure — the port adapters

The kernel defines port interfaces; the project binds implementations in
`->withPorts([...])`. These defaults let the framework boot with **zero external
services**.

| Class | Port | Notes |
|---|---|---|
| `PdoDatabase` | `DatabasePort` | SQLite in-memory by default; `upsert()` compiles the driver-correct statement |
| `LazyDatabasePort` / `LazyMailPort` | `DatabasePort` / `MailPort` | Wrap a `Closure` factory, memoise on first call — the error notifiers never open a connection on the happy path |
| `FileCache` | `CachePort` | Cross-process, one serialized file per key under `var/cache/…`; the correct default for OTPs, reset tokens, rate limits |
| `InMemoryCache` | `CachePort` | Per-process/per-worker; tests and CLI only |
| `FileLock` | `Lock` | Cross-process via `fopen($f,'x')` (`O_CREAT\|O_EXCL`); **unreliable on NFS**; always pass a TTL |
| `ProcessLocalLock` | `Lock` | ⚠ single process only — races under FPM/Swoole; test/CLI use only |
| `FileQueue` | `QueuePort` | JSON-lines per queue under `var/queue`; full `push/later/size/pop/ack/release/fail` lifecycle |

Swap for Redis/S3/SMTP in production — a plugin binding (RedisCache, Storage,
Mail) overrides these. Adapter instances are created once per worker in
bootstrap, never as static singletons.

---

## 3. Http controllers — bases and concerns

`ApiController` and `ViewController` are **project layer**, not kernel: view
rendering, cookies and sessions are plugin concerns. The only kernel↔controller
seam is `Kernel\Http\Contracts\RequestAware` — `ExecuteStage` calls
`setRequest($request)` and then invokes the action with **route params only**.

```php
final class CartController extends ApiController
{
    public function show(string $id): Response          // no $request parameter
    {
        return $this->okOrNotFound($this->cart->find($id)?->toArray());
    }
}
```

- **`ApiController`** — `ok`, `created`, `accepted`, `noContent`, `paginated`,
  `okOrNotFound`, `notFound`, `forbidden`, `unprocessable`, `identity`. Success
  is always `{"data": …}`; failure is the kernel error envelope.
- **`ViewController`** — `view`, `viewNotFound`, `redirect`, `back`; injects
  `ViewRendererContract` and auto-supplies `$data['csrf']` + `$data['apiBase']`.
- **Concerns** — `HasRequest` (shared base), `InteractsWithSession`,
  `InteractsWithCookies`, `InteractsWithCsrf`, `InteractsWithProject`,
  `InteractsWithStorage`, `InteractsWithAuth`, `InteractsWithAuthManager`,
  `InteractsWithSeo`, `InteractsWithGraphSeo`. Both bases compose
  `InteractsWithCsrf` (which pulls in `InteractsWithCookies`) and
  `InteractsWithSession`; add the others per controller.

Read helpers degrade gracefully when the backing plugin is absent; storage WRITE
helpers throw, because a missing backing store is a real fault. A route whose
controller uses a plugin helper declares it: `"requires": ["view.rendering"]`,
`["storage.local"]`, …

---

## 4. Support — DI-free helpers

No I/O, no globals, no imports outside the namespace → safe to call from
`Domain/`, `Application/` or `Infrastructure/` in any plugin.

- **`Arr`** — dot-path `get`/`set`/`has`, `only`, `except`, `first`, `flatten`,
  `pluck`, `isAssoc`. `has()` distinguishes missing from null.
- **`Str`** — `studly`, `camel`, `snake`, `kebab`, `slug`, `startsWith`,
  `endsWith`, `contains` (all three false on an empty needle), `limit`,
  `random` (from `random_bytes`).
- **`Collection`** — fluent array wrapper; transforms return NEW instances,
  `push`/`put` mutate. `map`/`filter` receive `($value, $key)` and **preserve
  keys** — call `->values()` for a JSON list. `chunk()` returns a Collection of
  Collections.
- **`Resource` / `ResourceCollection`** — API transformers: one subclass per
  output shape, `make()` / `collection()`; the protected `get()` reads an array
  key, public property, or getter method.
- **`Hydration\DataConverter`** — row ⇄ object via `DataCaster`;
  `reconstruct()` uses a static factory (default `reconstitute`) or a closure,
  `extract()` a method (default `toRawArray`) or a closure. **No reflection
  back-door.** Casters are pooled by a `types + handlers` hash; casts are static
  and stateless (OpenSwoole-safe).
- **`Casting\`** — `DataCaster`, `TypeParser`, `CastInterface`/`BaseCast`, 11
  built-in casts. Grammar: `?` = nullable, `base[param,…]` = handler + params
  (`?json[array]`, `datetime[ms]`, `int-bool`). See [`ENTITY_SUPPORT.md`](ENTITY_SUPPORT.md).
- **`Entity\Entity`** — the enterprise entity base: attribute bag + casts,
  deny-by-default mass assignment, hidden/visible + `__debugInfo()` redaction,
  typed getters, dirty tracking, a domain-event buffer, `seal()`,
  `reconstitute()`/`toRawArray()`. **Every plugin Domain entity extends this —
  a hand-rolled attribute bag/event buffer is no longer an accepted
  alternative for a new entity.** See [`ENTITY_SUPPORT.md`](ENTITY_SUPPORT.md)
  for the full rule, the `?datetime` footgun to avoid, and the one
  pre-existing, documented exception (`hkm-plugin-tenancy`).
- **`Seo\`** — `RouteCatalog` (public static GET paths from the route manifest),
  `SitemapGenerator` (small sets), `SitemapStreamWriter` (O(1) memory, split
  files + index, gzip, `echoStream()`), `SitemapUrlProvider` + `SitemapSource`
  (dynamic routes + `uncoveredDynamicRoutes()` guard), `RichGraph` (Schema.org
  `@graph`), `SeoHead` (title/description/canonical/robots/hreflang/OG/JSON-LD),
  `IndexNowKey`. All DI-free; only ping/IndexNow need the SiteSEO plugin
  (`requires: ["seo.management"]` → `HttpClientPort`).

---

## 5. What the project layer decides

1. Which project serves a request — Host → `HKM_PROJECT` → `'admin'`.
2. Which ports back the kernel interfaces — `->withPorts([...])`.
3. Which plugins are active — `->withModules([...])`,
   `->withEssentialModules([...])` / `proj.json` `essentials[]`.
4. Which routes exist — `proj.json` `routes[]` (override) and
   `routePolicy.disable[]` (veto a plugin route without forking it).
5. What the environment is — the `.env` cascade and the pre-kernel error net.

---

## Rules

```
✓ Wiring only — every business rule belongs to a plugin; project-only logic goes in projects/<name>/src/.
✓ env → ErrorGuard → kernel, in that order, in all four entry points.
✓ DomainContext rides on the immutable Request; read it via $request->attribute('domain').
✓ env() everywhere in first-party code — putenv() is not called, so getenv() is blind to .env.
✓ RequestAware controller actions take ROUTE PARAMS only; the request is $this->request.
✓ Cross-request state needs FileCache/Redis; InMemoryCache + ProcessLocalLock are single-process.
✓ Support/ is DI-free — construct inline, never bind it into a container.
✗ Business logic anywhere under projects/ shared code, or a new local module under projects/ (use plugins/).
✗ Binding DomainContext into a container, or reading $_SERVER['HTTP_HOST'] inside a module.
✗ Routes defined in PHP — proj.json routes[] or Kernel::withRoutes().
✗ Kernel code importing Project\ — the dependency arrow only points inward.
✗ Hand-written ON DUPLICATE KEY / ON CONFLICT — call $db->upsert().
✗ Reflection-based hydration — expose reconstitute()/toRawArray() instead.
```
