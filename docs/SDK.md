# fit-push module SDK (version 1.5)

Everything a module may use from the core. If you need something that is not here,
do not reach into `app/` internals: propose an SDK addition as a separate core change
(see `modules/RULES.md`, rule 3). The SDK major version is `1`; modules declare it in
`module.json` as `"sdk": "1"`.

## Backend: `backend.py`

```python
from app.sdk import ModuleContext  # the only allowed import from the core


def register(ctx: ModuleContext) -> None: ...
```

`register` runs once at start-up. If it raises, the module is switched off and the
error shows on the Modules page; the core keeps running.

### `ctx` attributes

| Name | What it is |
|---|---|
| `ctx.id` | the module id (`"activity_map"`) |
| `ctx.manifest` | the parsed `module.json` |
| `ctx.dir` | `Path` of the module folder (read-only use) |
| `ctx.router` | FastAPI `APIRouter`, mounted at **`/api/m/<id>`**. Define routes with `@ctx.router.get("/x")`. |
| `ctx.core` | `CoreAPI`, see below |
| `ctx.db` | `ModuleDB`, see below |
| `ctx.on(event, handler)` | call `handler(**payload)` after a core event |
| `ctx.log` | `logging.Logger` named `fitpush.module.<id>` |
| `ctx.provide(name, fn)` | offer `fn` to other modules as a service *(1.1)*; see "Services between modules" |
| `ctx.service(module_id, name, major=None)` | another module's service, or `None` when it is not loaded or has another major *(1.1, major 1.3)* |

### `ctx.core` (CoreAPI)

| Method | Returns |
|---|---|
| `list_activities(sport=None, tag=None)` | newest first; each has `id, name, sport, start_time, filename, source_format, device, created_at, summary` (dict, SI units: `distance_m`, `moving_s`, `elapsed_s`, `avg_speed_ms`, `avg_hr`, `elev_gain_m`, `has_gps`, …), `tags` (list) |
| `activity(id)` | the same fields for one activity; raises `NotFound` |
| `points(id)` | cleaned point columns `{t, lat, lon, ele, hr, cad, power, speed, temp, dist}` (lists, `None` for gaps; `t` = UNIX seconds). Indices match all other indices in the app. |
| `analyse(cols, sport)` | the core analysis of point columns: `summary`, `series`, `splits`, `hr_zones`, `power_curve`, `best_efforts` |
| `track(id, step_m=20, max_points=600)` | GPS line `[[lat, lon], ...]`, thinned to ~`step_m` spacing |
| `sports()` | sport catalogue: `key, label, icon, family, pace, moving_ms, cadence_unit` |
| `settings()` | athlete settings `{max_hr, rest_hr, ftp}` |
| `tags()` | `[{tag, count}]` |
| `segments()` | segments (without geometry) with effort counts |
| `set_tags(id, tags)` | replace an activity's tags (normalised; emits `activity.updated`) |
| `peek_file(filename, data)` | parse a FIT/GPX/TCX file (optionally `.gz`) without storing it: `{sha256, duplicate_of, name, sport, start_time}`; `duplicate_of` is the id of an activity with the same bytes or `None`. *(1.1)* |
| `import_file(filename, data)` | import a file like an upload: `{status: "imported" \| "duplicate", id, ...}`; emits `activity.imported` for new ones. *(1.1)* |
| `update_activity(id, name=None, sport=None)` | rename and/or change the sport (summary, segment efforts refreshed; emits `activity.updated`); returns the activity like `activity()`. *(1.1)* |

Exceptions: `from app.sdk import NotFound, Invalid`. Raising them in a route gives
HTTP 404 / 422.

`peek_file` and `import_file` raise `Invalid` for files the core cannot read.

### Services between modules *(1.1; versions and `uses` 1.3)*

A **service** is a function one module offers to others. They call it in-process, through
the SDK, without touching its tables or HTTP API. Services are versioned and declared
in `module.json` on both sides, so a change on one side cannot silently break the other,
and `scripts/modules.py check` cross-checks them.

| Side | `module.json` | Backend |
|---|---|---|
| provider | `"provides": [..., "service"]`, `"services": {"ensure": "1.0"}` (name -> `MAJOR.MINOR`) | `ctx.provide("ensure", fn)` for every declared name |
| consumer | `"uses": {"gear": {"ensure": 1}}` (module -> {service: major}) | `fn = ctx.service("gear", "ensure")` when needed |

| Call | Returns |
|---|---|
| `ctx.provide(name, fn)` | offers `fn`; an undeclared name works but is logged and fails the check |
| `ctx.service(module_id, name, major=None)` | the function, or `None` when the module is not loaded, does not offer it, or offers another major than `major` / the consumer's `uses` *(major check 1.3)* |
| `ctx.service_version(module_id, name)` | `"MAJOR.MINOR"` of a loaded service (`"0.0"` if undeclared), or `None` *(1.3)* |

```python
fn = ctx.service("gear", "ensure")  # in strava_import; module.json: "uses": {"gear": {"ensure": 1}}
if fn is None:  # gear not loaded, or not a 1.x gear: degrade gracefully
    ...
```

Rules for services (kinds of modules and the change workflow: see **Module kinds** and
**Service API workflow** below):

- Look them up when you use them, not in `register`. Load order is only guaranteed for
  modules listed in `depends`. A soft dependency (works without the provider) belongs
  in `uses` only; a hard one in `depends` *and* `uses`.
- Call them where your own errors are contained (a route or an event handler). Errors
  raised by a service propagate to the caller. Providers raise `Invalid` / `NotFound`
  for bad input and failed work, never `HTTPException`.
- Arguments and results are plain JSON-like values (numbers, strings, lists, dicts), never
  database rows, numpy values or objects, so a service can later also be offered over
  HTTP unchanged.
- The provider documents each service in a `## Services` section of its README, as
  `` `name(args) -> result` `` with version, result shape, errors and what it sends or
  stores. That section is the contract. The checker requires it, and lists who uses each
  service in `modules/INDEX.md`.

### Events

| Event | Payload |
|---|---|
| `activity.imported` | `activity_id` (upload or clip) |
| `activity.updated` | `activity_id`, `fields` (list of `name`, `sport`, `tags`) |
| `activity.deleted` | `activity_id` |
| `settings.changed` | `settings` |
| `segment.changed` | `segment_id` |
| `segment.deleted` | `segment_id` |

Handlers run synchronously after the core change has been committed. Keep them quick.
A failing handler is logged and shown on the Modules page; it never breaks the core.

### `ctx.db` (ModuleDB)

SQLite in the app's database, restricted to your own tables:

```python
T = ctx.db.table("notes")  # -> "m_<id>_notes"
ctx.db.script(f"CREATE TABLE IF NOT EXISTS {T} (activity_id INTEGER PRIMARY KEY, text TEXT)")
ctx.db.execute(f"INSERT OR REPLACE INTO {T} VALUES (?, ?)", (aid, text))
rows = ctx.db.query(f"SELECT * FROM {T} WHERE activity_id = ?", (aid,))  # list of dicts
```

Writes (`INSERT/UPDATE/DELETE/CREATE/DROP/ALTER`) to anything not named
`m_<id>_*` raise `PermissionError`. Read core data through `ctx.core`, not SQL.
Clean up your rows in an `activity.deleted` handler.

## Frontend: `frontend.js` (+ optional `frontend.css`)

Plain JavaScript (no build step), loaded after the core. Wrap it in an IIFE and use
only `window.fitpush` plus the page globals `L` (Leaflet 1.9.4) and `Chart`
(Chart.js 4.4.1).

```js
// <Name> (frontend): registers ... Uses only window.fitpush.
(() => {
  "use strict";
  const sdk = window.fitpush;
  sdk.registerPage({ module: "my_mod", label: "My page", icon: "🧩", async render(el, ctx) { ... } });
})();
```

### Registration

| Call | Effect |
|---|---|
| `sdk.registerPage({module, id?, label, icon?, render(el, ctx)})` | adds a tab to the navigation bar (next to the logo) and the route `#/m/<id>` (`id` defaults to the module id) |
| `sdk.registerActivityCard({module, title, order?, placement?, render(el, ctx)})` | adds a card on every activity page (below the data streams). Return `false` from `render` to hide it for that activity. `placement: "header"` *(1.2)* renders it instead as one compact line under the activity title and tags, labelled with `title` and without card chrome: keep that content to a single line (chips, a short text, a small button). |
| `sdk.registerTour({module, title, icon?, page?, steps})` *(1.5)* | your part of the guided tour: a section the user can pick in the tour card's list or reach by clicking Next. `page` (default `#/m/<module>`) is opened when the section starts. A step is `{title, body, target, next?, done?, auto?, enter?, page?, center?}`: `target` is a CSS selector or a function returning an element, `body` HTML (escape data) or a function. With `next: "Next"` the user just reads and clicks; with `done()` (polled) the step waits until the user did the thing, and `auto()` does it for them on **Skip step**. `enter(t)` runs once when the step is shown, e.g. to create demo data. Functions get `t = {activityId, go(hash), api, click(sel)}`: `activityId` is the tutorial run, the only data you may assume (a section may be entered from the list without the others having run). Demo data you create must be removed with that run: mark it with the run's id and delete it in your `activity.deleted` handler (see **Gear**, **Adventures**). Errors in step functions are contained. |
| `sdk.registerSearch({module, label, icon?, items()})` *(1.4)* | makes your records findable in the core's Ctrl+/ search. `items()` (may be `async`, called each time the search opens) returns `[{title, sub?, extra?, hash}]`: `title` is matched fuzzily and shown, `sub` is a short muted line, `extra` is more searchable text, `hash` is where Enter goes (e.g. `#/m/gear?item=3`). `label` is the group badge. Errors are contained. |

`render` may be `async`. If it throws, the user sees an error box in your area and the
rest of the app keeps working.

**Page `ctx`:** `params` (`URLSearchParams` from the URL), `setParams(obj)` (store state
in the URL without re-rendering), `onCleanup(fn)`, `isStale()` (call after every `await`;
`true` means the user navigated away, so stop), `sdk`.

**Activity card `ctx`:** `activity` (the full analysis the page uses: `id, name, sport,
tags, summary, series` with `series.idx` absolute indices, `window`, `laps`,
`segment_efforts`), `select(start, end, label)` (highlight absolute point indices on the
charts and map, with your label in the selection bar), `onCleanup(fn)`, `sdk`.

### Helpers

| Name | Use |
|---|---|
| `sdk.api(path, opts)` | `fetch` + JSON; throws `Error(detail)` on HTTP errors. Your API is under `/api/m/<id>/`. |
| `sdk.toast(msg)` | short message at the bottom |
| `sdk.askName(title, hint, default, okLabel)` | in-page text dialog → `Promise<string or null>` (never use `prompt()`) |
| `sdk.esc(text)` | HTML-escape; **always** escape interpolated text |
| `sdk.css("--token")` | value of a design token (colours: `--m-*`, `--cat-1..8`, `--cat-other`, `--ov-1..7`, `--dv-1..7`, `--text-*`, `--surface-*`, `--accent`, `--sel-edge`) |
| `sdk.fmt.num/dist/ele/dur/pace/speed/date/day`, `sdk.fmt.units()` | formatting in the user's units (`units()` gives `distL`, `speedL`, `eleL`, …) |
| `sdk.sports.list()/get(key)/icon(key)/name(key)/isPace(key)` | sport catalogue |
| `sdk.tags()` | `[{tag, count}]` |
| `sdk.map(el, leafletOptions)` | Leaflet map with the standard tiles, removed automatically on navigation |
| `sdk.chart(canvas, config)` | Chart.js chart, destroyed automatically on navigation |
| `sdk.chartStyle.scales(xTitle)` / `.tooltip(extra)` | the core's axis and tooltip styling |
| `sdk.navigate(hash)` | go to `#/activity/12`, `#/m/other`, … |

Reuse the core's CSS classes (`card`, `page-head`, `sub`, `tiles/tile`, `btn`,
`seg`, `table-scroll`, `badge`, `muted`, `map-legend`, `lg-*`). Prefix your own
classes with a short module prefix (e.g. `am-` for activity_map) and use tokens for
every colour, so light and dark themes both work.

## Module kinds

| Kind | `provides` | Has | Example |
|---|---|---|---|
| **feature module** | `page`, `activity-card`, `api`, `events` (any) | UI and/or HTTP API for users | `gear`, `adventures` |
| **service module** | `service` (+ `events` if it reacts to core events) | no page, no card, no HTTP API; only services for other modules | none yet (e.g. a place-name lookup) |

A feature module may also offer services (`gear` offers `ensure`, `assign`,
`add_defaults` to importers), and then lists `service` and `services` too. A service
module is the place for a capability that several modules need and that should exist
**once**: anything that talks to an external service, a shared computation, or a shared
cache. It has no `frontend.js` and no routes; users see it on the **Modules** page,
where its manual says what it does and how to switch it off. Scaffold one with
`python scripts/modules.py new <id> --owner <gh> --name "..." --provides service`.

## Service API workflow

How a service is born and changed. Both sides are checked, so follow the order:

1. **Propose.** Write the provider README's `## Services` entry first: signature, result
   shape, errors, privacy (what leaves the machine, what is stored). Start at `1.0`.
2. **Declare.** Add it to the provider's `services`, implement it with `ctx.provide`, and
   test it in the provider's tests (call it via `client.app.state.module_services[id][name]`;
   fake any external service, never reach it from tests).
3. **Use.** In the consumer, declare it in `uses` with the major, call it through
   `ctx.service(...)`, and handle `None` (module missing or another major) with a clear
   message or a fallback. Test both: with the provider loaded
   (`make_client(modules="consumer,provider")`) and without it.
4. **Change, compatibly** (minor, `1.0` -> `1.1`): new optional arguments with defaults,
   new keys in a result dict, new error cases that consumers already handle as
   `Invalid`. Consumers keep working without changes.
5. **Change, breaking** (major, `1.x` -> `2.0`): renaming or removing an argument or key,
   changing a meaning or unit. Consumers that declared major 1 now get `None`. In the
   same change either update every consumer in the repository (the checker lists
   mismatches), or keep the old behaviour under a new name (`ensure_v1`, declared `1.x`)
   until they move, then remove it with a major bump.
6. **Record it.** Bump the provider's module `version`, note the change in its README and
   in `CHANGELOG.md` when users notice it, and run `python scripts/modules.py check`.

Later improvements fit this scheme without breaking modules: an HTTP view of services
(JSON in and out is already required), per-service permissions, or several majors of
one service side by side.
## Testing

`modules/<id>/tests/test_<id>.py` with the shared fixtures:

```python
from tests.helpers import upload  # upload(client, filename, bytes) -> id
from tests.samples import synthetic_track, lap_track, to_gpx, to_fit


def test_x(make_client):
    client = make_client(modules="my_mod")  # fresh database with just your module
    aid = upload(client, "run.gpx", to_gpx(synthetic_track()))
    assert client.get("/api/m/my_mod/x").status_code == 200
```

The core suite runs with all modules loaded as well as core-only, so a module that
breaks core behaviour fails CI even if its own tests pass.
