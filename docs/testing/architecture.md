---
title: Architecture Testing
description: Check layering, dependency direction, cycles, injections, routes and package conventions of an Asena application in a bun test, with presets, custom rules, baselines and package rule packs
outline: deep
---

# Architecture Testing

`@asenajs/asena/arch` loads your application into a model of its components, routes, files and methods, and checks rules against it inside an ordinary `bun test`. A controller that injects a repository, a dependency cycle, an `@Inject` that resolves to nothing or two routes that collide fail the test before anything is deployed.

```typescript
import { test } from 'bun:test';
import { loadArchProject, presets } from '@asenajs/asena/arch';

test('architecture', async () => {
  const app = await loadArchProject();

  app.verify(presets.recommended(app));
});
```

::: info Requirements
`@asenajs/asena` 0.13.2 or newer and Bun's test runner. The project's `tsconfig.json` must enable `experimentalDecorators`, as it does for running the application. Nothing else to install: the module ships with core.
:::

## A First Test

Put the test anywhere: `*.test.*` and `*.spec.*` files are not scanned by default. Load the project once and share it between tests:

```typescript
import { beforeAll, describe, test } from 'bun:test';
import { loadArchProject, presets, type ArchProject } from '@asenajs/asena/arch';

let app: ArchProject;

beforeAll(async () => {
  app = await loadArchProject();
});

describe('architecture', () => {
  test('recommended rules', () => {
    app.verify(presets.recommended(app));
  });

  test('controllers do not depend on repositories', () => {
    app
      .controllers()
      .shouldNot()
      .dependOn(app.repositories())
      .because('data access goes through a service')
      .allowEmpty()
      .verify();
  });
});
```

`allowEmpty()` keeps the second rule passing in an application without controllers or repositories: a rule fails on an empty selection or target by default (see [Rule Options](#rule-options)).

`loadArchProject()` reads `sourceFolder` and `rootFile` from `asena-config.ts` in the current directory, which is the project root when you run `bun test` there.

`rule.verify()` throws an `ArchRuleError` when the rule has violations. `app.verify(rules)` checks every rule and throws one error that lists all failing rules. `rule.check()` returns the violations instead of throwing, for assertions of your own.

### Reading a Failure

```text
Architecture rule violated: controllers should not depend on repositories
  because data access goes through a service

  UserController injects UserRepository (field userRepository)
    src/controllers/UserController.ts:10
    help: UserService already injects UserRepository; inject UserService instead

1 violation
```

Each violation names the subject, the file and line, and a `help` line when the graph suggests a fix. The output is sorted and identical between runs. `ArchRuleError.violations` holds the same data as objects (`rule`, `subject`, `message`, `file`, `line`, `key`, `help`).

## How the Project Is Loaded

```typescript
const app = await loadArchProject({
  root: process.cwd(),
  sourceFolder: 'src',
  rootFile: 'src/index.ts',
  exclude: ['**/*.test.*', '**/*.spec.*', '**/*.d.ts'],
  include: [],
  tags: {},
  importTimeout: 10_000,
  ignoreEntryComponents: false,
  baselineDir: 'arch-baseline',
});
```

Every option is optional; the values above are the defaults (`sourceFolder` and `rootFile` default to the values in `asena-config.ts`).

| Option | Meaning |
|---|---|
| `root` | Project root. Every path in the model and in the options is relative to it |
| `sourceFolder` | Folder to scan. Every `.ts`, `.js`, `.tsx` and `.jsx` file below it is read and imported, `node_modules` and dot-folders excluded |
| `rootFile` | The entry file. The loader **reads it as text and never imports it**; a scanned file that imports it fails the load (one exception: an [indirect import](#known-limits)) |
| `exclude` | Globs relative to `root` that are not scanned. Replaces the default list, so keep the test patterns when you add your own |
| `include` | Components that come from packages and that the entry file registers through `imports` |
| `components` | An explicit list of classes. When given, no file is scanned |
| `tags` | Custom tags, see [Tags](#tags) |
| `importTimeout` | Milliseconds each file import may take. `0` waits forever |
| `ignoreEntryComponents` | Allows components declared in the entry file |
| `baselineDir` | Where [`freeze`](#baselines-freeze) stores its files |

### Source Files and the Entry File

Every scanned file is imported, one after another in sorted order, so the model holds the real decorator metadata your application runs with. Code at the top level of a module runs during loading. A `process.exit()` call during an import is intercepted and reported, and an import that does not settle within `importTimeout` fails the load.

The entry file is only read: its imports become part of the file model, and `app.files()` includes it. Because it is never imported, a component declared in it would be invisible, so loading fails on one unless `ignoreEntryComponents: true`. A scanned file that imports the entry file fails the load too, since importing it would start the application; an import through a file outside the scan is not caught (see [Known Limits](#known-limits)).

### Components From Packages: `include`

The scan never walks `node_modules`. Components that the entry file hands to the server through `imports` are added with `include`, so injections into them resolve and rules can see them:

```typescript
import { authComponents } from '@asenajs/asena-auth';

const app = await loadArchProject({ include: [...authComponents] });
```

Included components have `external: true` and `file: null`.

### Explicit Components

`components` builds the model from the classes you pass and scans no file. File-based selections are empty and file rules have nothing to check, but component, route and method rules work. It suits a small fixture in a package's own tests:

```typescript
const app = await loadArchProject({ components: [UserController, UserService, UserRepository] });
```

### Tags

Every component carries tags, and `app.components().tagged(tag)` selects by them:

- its kind: `component`, `service`, `controller`, `frontend-controller`, `schedule`, `middleware`, `websocket`, `config`, `event`, `post-processor`, `message-controller`, `exception-handler`;
- `entrypoint` for controllers, frontend controllers, WebSocket namespaces, message controllers, schedules and event services;
- `validator` for validator middlewares;
- `repository` for classes extending drizzle's `BaseRepository`;
- your own tags from the `tags` option.

A custom tag matches every component that meets all keys of its selector:

```typescript
import { AuditedBase } from '../src/audit/AuditedBase';

const app = await loadArchProject({
  tags: {
    admin: { path: 'src/admin/**' },
    gateway: { name: '*Gateway' },
    audited: { extends: AuditedBase },
  },
});

app.components().tagged('gateway').should().resideIn('src/gateways/**').verify();
```

| Key | Matches |
|---|---|
| `path` | Glob on the component's file path |
| `name` | Glob or `RegExp` on the registered name or the class name |
| `extends` | The class itself or a subclass of it |
| `metadata` | A metadata symbol present on the class or its prototype chain |

`tagged()` with a tag nobody defined throws and lists the known tags, so a typo cannot select nothing.

### What Makes Loading Fail

Loading is loud: a rule that passes because half the project was not seen is the worst outcome. `loadArchProject` throws one `ArchLoadError` that lists every problem with its file (`error.issues`):

- a file that fails to import, calls `process.exit()` while being imported or does not settle within `importTimeout`;
- a class decorated with a component decorator that carries no component metadata at runtime (missing `experimentalDecorators`, or two copies of `@asenajs/asena`);
- a component declared in the entry file, unless `ignoreEntryComponents`;
- a scanned file that imports the entry file;
- a relative import that does not resolve;
- a `rootFile` or `sourceFolder` that does not exist, or no `sourceFolder` configured at all;
- two components registered under the same name;
- an `include` or `components` entry that is not a component;
- no component found;
- an unknown option, an unknown tag selector key or a negative `importTimeout`.

## Selections

A rule starts from a selection. Selections are immutable and lazy: nothing is evaluated until a rule runs.

| Start | Selects |
|---|---|
| `app.components()` | Every component |
| `app.controllers()`, `app.services()`, `app.repositories()`, `app.middlewares()`, `app.validators()`, `app.websockets()`, `app.schedules()`, `app.eventServices()`, `app.messageControllers()`, `app.frontendControllers()`, `app.exceptionHandlers()`, `app.configs()`, `app.entrypoints()` | Components carrying that tag |
| `app.routes()` | Every HTTP route of every `@Controller` |
| `app.files()` | Every scanned file, and the entry file |
| `app.methods()` | Every prototype method of every component, inherited ones included |

Repositories register as services, so `app.services()` includes them. Use `app.services().except(app.repositories())` for the service layer alone.

Filters narrow a selection:

| Selection | Filters |
|---|---|
| components | `inFolder(glob)`, `named(glob or RegExp)`, `tagged(tag)`, `extending(Base)`, `implementing(key)`, `withMetadata(key)` |
| routes | `method(...verbs)`, `path(glob)`, `of(components)` |
| files | `inFolder(glob)`, `named(glob or RegExp)` (the file name, or the path when the pattern contains `/`) |
| methods | `of(components)`, `named(glob or RegExp)`, `withMetadata(key)` |

Every selection also has:

| Combinator | Result |
|---|---|
| `that(description, predicate)` | Subjects for which the predicate returns `true`; the description appears in messages |
| `and(other)` | Subjects in both selections |
| `or(other)` | Subjects in either selection |
| `except(other)` | Subjects not in `other` |
| `toArray()` | The subjects, in a stable order |

Paths and globs are relative to `root`. `inFolder('src/services')` matches the folder and everything below it; `inFolder('src/*/internal/**')` takes a glob.

```typescript
const adminRoutes = app.routes().path('/admin/**');
const writeRoutes = app.routes().method('POST', 'PUT', 'PATCH', 'DELETE');
const domain = app.files().inFolder('src/domain');
const gateways = app.components().named(/Gateway$/).except(app.components().inFolder('src/legacy'));
const handlers = app.methods().of(app.controllers()).named('handle*');
const big = app.components().that('has more than five dependencies', (component) => component.dependencies.length > 5);
```

## Assertions

`should()` starts a positive assertion and `shouldNot()` a negated one. Each returns an `ArchRule`.

```typescript
app.controllers().should().resideIn('src/controllers/**').allowEmpty().verify();
app.services().shouldNot().importPackage('hono').allowEmpty().verify();
app.routes().path('/admin/**').should().beProtected().verify();
app.files().inFolder('src/domain').shouldNot().importPackage('drizzle-orm').verify();
app.methods().of(app.services()).shouldNot().haveNameMatching(/^handle/).allowEmpty().verify();
```

The `/admin/**` and `src/domain` rules have no `allowEmpty()` on purpose: they name a path the project is expected to have, so a selection that matches nothing points to a typo and fails. Add `allowEmpty()` where an empty selection is legitimate, such as an application without controllers.

### Components

| Assertion | `should()` | `shouldNot()` | Checks |
|---|:-:|:-:|---|
| `dependOn(selection, { via?, transitive? })` | ✓ | ✓ | Depends on a component of `selection`. `via` limits the dependency kinds, `transitive` follows chains |
| `onlyDependOn(selection)` | ✓ | | Depends on no project component outside `selection` (packages do not count) |
| `onlyBeDependedOnBy(selection)` | ✓ | | No component outside `selection` depends on it |
| `beDependedOn()` | ✓ | ✓ | Some other project component depends on it |
| `importPackage(glob)` | ✓ | ✓ | Its file imports a package matching `glob` (`'drizzle-orm'`, `'@aws-sdk/*'`, `'node:*'`) |
| `beFreeOfCycles()` | ✓ | | No dependency cycle among the selected components; the shortest cycle of each group is reported |
| `resolveInjections()` | ✓ | | Every `@Inject` names a component, an `@Implements` key or a core service |
| `beExported()` | ✓ | ✓ | Exported from its module |
| `useEveryInjection()` | ✓ | | Every injected field is used in the class or its subclasses |
| `haveNameMatching(pattern)` | ✓ | ✓ | Registered name matches the glob or `RegExp` |
| `resideIn(glob)` | ✓ | ✓ | Declared in a file matching `glob` |
| `haveScope('singleton' \| 'prototype')` | ✓ | ✓ | IoC scope |
| `extend(Base)` | ✓ | ✓ | Extends `Base` |
| `implement(key)` | ✓ | ✓ | Declares `@Implements(key)` |
| `haveAtMostDependencies(max)` | ✓ | | At most `max` outgoing dependencies |
| `satisfy(description, predicate)` | ✓ | ✓ | Custom predicate |

A dependency has a kind: `inject` (`@Inject`), `strategy` (`@Strategy`), `middleware` (a middleware a controller or route uses) or `import` (the file imports a project component as a value and the class body uses it, with no injection of the same target):

```typescript
app.controllers().shouldNot().dependOn(app.repositories(), { via: 'inject' }).allowEmpty().verify();
app.services().shouldNot().dependOn(app.controllers(), { transitive: true }).allowEmpty().verify();
```

### Routes

| Assertion | `should()` | `shouldNot()` | Checks |
|---|:-:|:-:|---|
| `haveMiddleware(Class or name)` | ✓ | ✓ | The route runs that middleware (controller-level or route-level) |
| `beProtected()` | ✓ | ✓ | The effective guard mark is protected (`@Protected` or `@Roles`) |
| `declareAccess()` | ✓ | ✓ | The route carries any access mark, `@Public()` included |
| `validateBody()` | ✓ | ✓ | A validator or route context contract validates the body |
| `beUnique()` | ✓ | | No two routes share verb and path; parameter names are ignored, so `/users/:id` collides with `/users/:userId` |
| `havePathMatching(pattern)` | ✓ | ✓ | Full path matches the glob or `RegExp` |
| `satisfy(description, predicate)` | ✓ | ✓ | Custom predicate |

### Files

| Assertion | `should()` | `shouldNot()` | Checks |
|---|:-:|:-:|---|
| `dependOn(files)` | ✓ | ✓ | Imports (type-only imports included) or injects from a file of `files` |
| `onlyDependOn(files)` | ✓ | | Depends on no project file outside `files` |
| `importPackage(glob)` | ✓ | ✓ | Imports a package matching `glob` |
| `beFreeOfCycles()` | ✓ | | No dependency cycle among the selected files; type-only imports are ignored |
| `reference(name)` | ✓ | ✓ | The token sequence appears outside comments and strings, so `reference('process.env')` ignores a comment that mentions it |
| `constructComponents()` | ✓ | ✓ | Creates a project component with `new` |
| `haveAtMostLines(max)` | ✓ | | At most `max` lines |
| `satisfy(description, predicate)` | ✓ | ✓ | Custom predicate |

### Methods

| Assertion | `should()` | `shouldNot()` | Checks |
|---|:-:|:-:|---|
| `beDeclaredIn(components)` | ✓ | ✓ | The method belongs to a component of `components` |
| `haveNameMatching(pattern)` | ✓ | ✓ | Name matches the glob or `RegExp` |
| `satisfy(description, predicate)` | ✓ | ✓ | Custom predicate |

## Rule Options

Every rule is an immutable value: each option returns a new rule.

```typescript
app
  .controllers()
  .shouldNot()
  .dependOn(app.repositories())
  .as('the web layer never touches data access')
  .because('data access goes through a service')
  .ignoring('LegacyReportController', 'scheduled for removal')
  .allowEmpty()
  .verify();
```

The sample shows every option at once. `LegacyReportController` stands for a controller of your project that has this violation: an `ignoring` entry that matches no violation fails the rule, so add one only for a finding your project actually has.

| Option | Effect |
|---|---|
| `because(reason)` | Printed under the rule title when it fails |
| `as(description)` | Replaces the rule title |
| `ignoring(subject, reason)` | Drops the violations of a subject. An entry that matches no violation **fails** the rule, so a stale exception cannot linger |
| `allowEmpty()` | Lets the selection (or the `dependOn` / `beDeclaredIn` target, or a layer) be empty |
| `freeze(id)` | Accepts the current violations, see [Baselines](#baselines-freeze) |

An empty selection fails a rule by default, because a typo in a folder or a name pattern would otherwise make it pass on nothing. Call `allowEmpty()` where empty is a valid state.

`ignoring` takes the subject as it appears in violations: a string is an exact match, or a glob when it contains `*`, `?` or `{`; a `RegExp` is searched. Subjects are:

| Subject of | Format |
|---|---|
| a component | `UserService` |
| a route | `GET /users/:id (UserController.getById)` |
| a file | `src/services/user.ts` |
| a method | `UserService.create` |

## Presets

```typescript
import { presets } from '@asenajs/asena/arch';

app.verify(presets.recommended(app));
app.verify(presets.strict(app));
```

`presets.recommended(app)`:

- entrypoints do not depend on repositories;
- no dependency cycle between components;
- every `@Inject` resolves;
- every component is exported;
- every route is unique;
- no file constructs a component with `new`.

`presets.strict(app)` is `recommended` plus:

- `POST`, `PUT` and `PATCH` routes validate their body;
- `process.env` and `Bun.env` appear only in `@Config` files and the entry file;
- no `console`, use the injected logger;
- no import cycle between files;
- every injected field is used.

Both return `ArchRule[]` and allow empty selections, so an application without repositories or routes can adopt them. Combine them with your own rules in one `verify`:

```typescript
app.verify([
  ...presets.recommended(app),
  app.services().shouldNot().importPackage('hono').allowEmpty(),
]);
```

## Architectures

### Layered

```typescript
app
  .layered({
    layers: {
      web: app.entrypoints(),
      service: app.services().except(app.repositories()),
      data: app.repositories(),
    },
    access: {
      web: ['service'],
      service: ['data'],
    },
  })
  .allowEmpty()
  .verify();
```

`access` lists the layers each layer may depend on. Access inside a layer is always allowed, and a layer missing from `access` may depend on no other layer. With `exhaustive: true`, a component that belongs to no layer is a violation; the sample would then also need layers for `@Config` classes, middlewares and every other kind the application has.

A layer that matches nothing fails the rule unless `allowEmpty()`; the sample allows it because an application without repositories leaves `data` empty. The file-based samples below leave it out, so a mistyped folder fails.

All layers are component selections or all are file selections; mixing them throws, and so does a subject that belongs to two layers. Between file layers, an injection counts as a dependency as well as an import.

```typescript
app
  .layered({
    layers: {
      domain: app.files().inFolder('src/domain'),
      application: app.files().inFolder('src/application'),
      infrastructure: app.files().inFolder('src/infrastructure'),
    },
    access: {
      application: ['domain'],
      infrastructure: ['application', 'domain'],
    },
  })
  .verify();
```

### Onion

```typescript
app
  .onion({
    domain: app.files().inFolder('src/domain'),
    application: app.files().inFolder('src/application'),
    adapters: {
      web: app.files().inFolder('src/adapters/web'),
      persistence: app.files().inFolder('src/adapters/persistence'),
    },
  })
  .verify();
```

The domain depends on no other ring, the application only on the domain, and an adapter on the application and the domain but never on another adapter. `exhaustive: true` works as in `layered`.

### Diagram

`adhereToDiagram` takes a Mermaid `graph` or `flowchart` and allows exactly the arrows it draws:

```typescript
const diagram = `
flowchart LR
  Web --> Service
  Service --> Data
`;

app
  .adhereToDiagram(diagram, {
    Web: app.controllers(),
    Service: app.services().except(app.repositories()),
    Data: app.repositories(),
  })
  .allowEmpty()
  .verify();
```

`allowEmpty()` lets the `Data` layer be empty in an application without repositories, as in `layered`. Every node of the diagram must appear in the layers map. Arrows with labels (`A -->|reads| B`), dotted (`-.->`) and thick (`==>`) arrows are read; a line that cannot be parsed throws.

## Modules

`app.modules(glob)` treats every folder matching the glob as a module, named after the folder. A file belongs to its outermost matching folder.

```typescript
const modules = app.modules('src/modules/*', {
  publicApi: ['index.ts'],
  allow: { orders: ['billing', 'shipping'] },
});

app.verify(modules.rules());
```

| Member | Result |
|---|---|
| `beFreeOfCycles()` | Rule: modules form no cycle |
| `onlyUsePublicApi()` | Rule: another module is imported only through files matching `publicApi` (globs relative to the module folder, default `['index.ts']`), and injected only through components such a file declares or re-exports |
| `onlyUseAllowed()` | Rule: every dependency between modules is listed in `allow` |
| `beIndependent()` | Rule: no module depends on another |
| `rules()` | `beFreeOfCycles()` and `onlyUsePublicApi()`, plus `onlyUseAllowed()` when `allow` is set |
| `metrics()` | `{ name, afferent, efferent, instability }` for each module |
| `toMermaid()` | The module graph as a Mermaid flowchart |

A dependency between modules is an import, type-only imports included, or an injection: a component injected by its string name from another module's internals is a violation even though no import exists.

## Custom Rules

When no built-in assertion says what you need, `app.rule(description, selection, check)` runs `check` once for each subject of any selection. Return nothing when the subject is fine, or one or more findings:

```typescript
const TRANSACTIONS = Symbol.for('asena:drizzle:transaction:methods');

app
  .rule('transactions start in services', app.methods().withMetadata(TRANSACTIONS), (method) =>
    method.component.kind === 'service'
      ? null
      : { message: `${method.component.name}.${method.name} starts a transaction outside a service` },
  )
  .allowEmpty()
  .verify();
```

The drizzle pack ships this rule as [`transactionsOnlyInServices`](#drizzle-rules); the same shape works for metadata of your own decorators. `allowEmpty()` keeps it passing in a project with no `@Transaction` method, as the packaged rule does.

A finding is `{ message, file?, line?, key?, help? }`. `file` and `line` default to the subject's location. `key` identifies the finding in a [baseline](#baselines-freeze) and defaults to the message; set it when the message holds something that changes, such as a count. The check must be synchronous.

The result is an ordinary `ArchRule`, with `because`, `ignoring`, `allowEmpty` and `freeze`. Like any rule it fails on an empty selection unless `allowEmpty()`.

The model gives a check everything the loader found: `component.dependencies`, `component.metadata(key)`, `component.tags`, `route.guard`, `route.middlewares`, `file.imports` (with `typeOnly`, `dynamic`, `line` and the resolved `target` or `package`) and `method.metadata(key)`.

## Baselines: `freeze`

An existing project rarely passes every rule on day one. `freeze(id)` accepts the violations that exist today and fails only on new ones:

```typescript
app.components().should().useEveryInjection().freeze('unused-injections').verify();
```

```bash
ASENA_ARCH_UPDATE_BASELINE=1 bun test
```

The first run fails and prints the command above. Running it writes `arch-baseline/unused-injections.json` (under `baselineDir`), a sorted list of violation keys to commit. From then on:

| State | Result |
|---|---|
| Only known violations | Pass |
| A new violation | Fail, showing only the new one |
| A known violation fixed, outside CI | Pass, and the file shrinks |
| A known violation fixed, `CI` set | Fail: the baseline is stale, run the tests locally and commit the file |
| No baseline file | Fail, even with no violations |

Nothing is written while `CI` is set, so a pipeline can never accept new violations by itself. An id matches `[a-z0-9-]+`. Problems of the rule itself, an empty selection or a stale `ignoring` entry, are never frozen.

## Exporting the Graph

```typescript
await Bun.write('docs/components.mmd', app.toMermaid());
await Bun.write('docs/components.dot', app.toDot());
await Bun.write('docs/components.json', JSON.stringify(app.toJSON(), null, 2));
```

`toMermaid()` and `toDot()` draw every component with its kind and every dependency with its kind:

```text
flowchart LR
  UserController["UserController (controller)"]
  UserRepository["UserRepository (service)"]
  UserService["UserService (service)"]
  UserController -->|inject| UserService
  UserService -->|inject| UserRepository
```

`toJSON()` returns the components (name, kind, tags, scope, file, line, dependencies) and the routes (verb, path, handler, middlewares, validator, contract, guard) as a stable, serializable object. `modules.toMermaid()` draws the module graph.

## Package Rule Packs

Official packages ship rules for their own conventions from an `/arch` subpath. Each pack has `recommended(app)` plus one exported function per rule, so you can adopt rules one by one. Every rule passes an application that does not use the feature.

```typescript
import { loadArchProject, presets } from '@asenajs/asena/arch';
import { drizzleRules } from '@asenajs/asena-drizzle/arch';
import { redisRules } from '@asenajs/asena-redis/arch';

const app = await loadArchProject();

app.verify([...presets.recommended(app), ...drizzleRules.recommended(app), ...redisRules.recommended(app)]);
```

Every pack needs `@asenajs/asena` 0.13.2 or newer. Opt-in rules are left out of `recommended` because a correct application can break them; add them when they match your conventions.

### Drizzle {#drizzle-rules}

`import { drizzleRules } from '@asenajs/asena-drizzle/arch'` (`@asenajs/asena-drizzle` 4.2.0 or newer)

| Rule | In `recommended` | Catches |
|---|:-:|---|
| `transactionsOnlyInServices` | ✓ | A `@Transaction` method on a controller, middleware, WebSocket namespace or plain component. Repositories and `@Database` classes register as services and pass |
| `repositoriesOnlyInjectedIntoServices` | ✓ | A non-service component that injects a repository through `@Inject` or `@Strategy` |
| `noDrizzleOrmInWebComponents` | ✓ | A controller, WebSocket namespace or middleware whose file imports `drizzle-orm` or a subpath at runtime. Type-only imports pass |

### Redis {#redis-rules}

`import { redisRules } from '@asenajs/asena-redis/arch'` (`@asenajs/asena-redis` 4.2.0 or newer)

| Rule | In `recommended` | Catches |
|---|:-:|---|
| `noCacheableWithCachePut` | ✓ | A method carrying both `@Cacheable` and `@CachePut`, which fails the boot; inherited decorators count |
| `redisCacheDeclared` | ✓ | Cache decorators in an application with no `@RedisCache` class, so nothing reads them and every call runs the method |
| `singleRedisCache` | ✓ | More than one `@RedisCache` class, each wrapping the cached methods again |
| `cacheServiceResolves` | ✓ | A cache decorator whose `redis` option (method, `@CacheConfig` or `@RedisCache`) names no `@Redis` service, names one that another component also answers to, or is unset while zero or several `@Redis` services exist. The cache resolves its service on the first call, so this passes the boot and fails in production |
| `cachedComponentsOutsidePostProcessors` | ✓ | A singleton with cache decorators inside a post-processor's dependency closure: it is created before post-processing and never wrapped |
| `noCachedRouteHandlers` | opt-in | `@Cacheable` or `@CachePut` on a controller route handler. The cache stores JSON and a handler returning `context.send()` returns a `Response`, so a hit answers `{}`. Opt-in because on Ergenecore a handler may return plain data, which caches correctly |

A `@Redis` service or `@RedisCache` class that the entry file registers belongs in `include`, or the rules cannot see it.

### Auth {#auth-rules}

`import { authRules } from '@asenajs/asena-auth/arch'` (`@asenajs/asena-auth` 1.1.0 or newer)

| Rule | In `recommended` | Catches |
|---|:-:|---|
| `guardMarksOnlyOnControllers` | ✓ | `@Protected`, `@Public` or `@Roles` on a component that is not a `@Controller` (a service, a WebSocket namespace), where `AuthGuard` ignores them. A WebSocket namespace authenticates with `AuthWebSocketMiddleware` instead |
| `protectedRoutesHaveProvider` | ✓ | A protected route naming a provider that is not registered, or a protected route when no provider is registered at all |
| `routesDeclareAccess` | opt-in | A route with no `@Protected`, `@Roles` or `@Public` on it or its controller. Opt-in because an unmarked route is public by design; adopt it to make "public" an explicit decision |

Providers are the components registered under `AUTH_PROVIDER_KEY` (`@Auth`, `@BetterAuth`, `@TestAuth`). A provider from another package belongs in `include`.

```typescript
import { authRules, routesDeclareAccess } from '@asenajs/asena-auth/arch';

app.verify([...authRules.recommended(app), routesDeclareAccess(app)]);
```

### OpenAPI {#openapi-rules}

`import { openApiRules } from '@asenajs/asena-openapi/arch'` (`@asenajs/asena-openapi` 3.3.0 or newer)

| Rule | In `recommended` | Catches |
|---|:-:|---|
| `hiddenOnlyOnControllers` | ✓ | A class-level `@Hidden()` on a component that is not a `@Controller`, where it hides nothing |
| `hiddenOnlyOnRouteHandlers` | ✓ | A method-level `@Hidden()` on a method that handles no route, so the route it was meant for is still published |
| `documentedRoutesDeclareInput` | opt-in | A published `POST`, `PUT` or `PATCH` route with neither a route context contract nor a validator, which the document shows as taking no input. Opt-in because a body verb without input (`POST /auth/logout`) is a correct route |

A project with such a route adopts the rule and ignores that route:

```typescript
import { documentedRoutesDeclareInput } from '@asenajs/asena-openapi/arch';

app.verify([documentedRoutesDeclareInput(app).ignoring(/^POST \/auth\/logout /, 'takes no input')]);
```

An `ignoring` entry that matches no violation fails the rule, so keep it only while the project has a `POST /auth/logout` route without input.

### Kafka {#kafka-rules}

`import { kafkaRules } from '@asenajs/asena-kafka/arch'` (`@asenajs/asena-kafka` 4.1.0 or newer)

| Rule | In `recommended` | Catches |
|---|:-:|---|
| `kafkaServicesInjectedOnlyIntoServices` | ✓ | A `@Kafka` service (any class extending `AsenaKafkaService`) injected or imported by anything other than a `@Service`, `@Component` or `@Config`. `@Config` is allowed because handing the service to `KafkaMicroserviceTransport` from `transport()` is the documented way to reuse its connection |

## Known Limits

The model is built from decorator metadata and a source reader, not from a type checker. What it does not see:

- **An entry file imported indirectly.** Loading fails when a scanned file imports the entry file directly. When a scanned file imports a file outside the scan (outside `sourceFolder`, or excluded) that imports the entry file, loading does not catch it and importing the scanned file starts the application.
- **Arrow-function properties are not methods.** `app.methods()` holds functions on the class prototype. `handle = () => {}` is an instance field, so method selections, method rules and `withMetadata` do not see it; getters and setters are not methods either.
- **Top-level code runs.** Every scanned file is imported. Side effects at module level (opening a connection, reading a file) happen during loading.
- **Components registered by the entry file.** Components that only the entry file registers are visible only through `include`. Without it, injections into them are reported as unresolved and package rules cannot find them.
- **Runtime-only wiring.** Components swapped by test `overrides`, options computed by a thunk at boot and anything decided by the environment are not in the model.
- **`.tsx` and `.jsx` files.** Imports are read, but class outlines are best effort: lines can be `null`, and `useEveryInjection` skips components declared there. It also skips injected fields declared by a package base class.
- **Only `@Controller` routes.** `app.routes()` holds HTTP routes of controllers; frontend pages, WebSocket namespaces and message handlers are components, not routes.

## Related

- [Testing Overview](/docs/testing/overview) - Every testing utility Asena ships
- [Dependency Injection](/docs/concepts/dependency-injection) - `@Inject`, `@Strategy`, `@Implements` and `imports`
- [CLI Configuration](/docs/cli/configuration) - `asena-config.ts`, where `sourceFolder` and `rootFile` come from
- [Asena Drizzle](/docs/packages/drizzle) - Repositories and `@Transaction`
