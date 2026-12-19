---
title: CLI Commands
description: Reference for every CLI command - create, generate, dev start, console, build, init and doctor, including shortcuts
outline: deep
---

# CLI Commands

Asena CLI provides command-line utilities to help you manage your Asena applications efficiently.

## Installation

**Prerequisite:** [Bun runtime](https://bun.sh) (v1.4 or higher for the CLI; v1.5.0 or higher for `bun lint` and `bun check` in generated projects)

```bash
bun install -g @asenajs/asena-cli
```

Verify installation:

```bash
asena --version
```

## asena create

Bootstrap a new Asena project with a complete development environment setup.

### Features

- **Interactive Setup** - User-friendly setup experience with inquirer
- **Non-Interactive Mode** - Support for SSH and CI/CD environments with CLI arguments
- **Multi-Adapter Support** - Choose between Hono or Ergenecore adapters
- **Project Structure** - Creates complete project structure with necessary files
- **Default Components** - Generates default controller and server setup
- **Development Tools** - Optional Bun-native linting (`bun lint`), formatting (`bun fmt`), and type checking (`bun check`) configured in `bunfig.toml` — no ESLint or Prettier packages or config files
- **Dependency Management** - Automatically installs required dependencies, and the version of `@asenajs/asena-cli` that is running as a dev dependency

### Usage

**Interactive Mode** (prompts for all options):

```bash
asena create
# or create in current directory
asena create .
```

::: warning SSH Connection Issue
Interactive prompts may not work properly over SSH connections or in non-TTY environments (CI/CD pipelines). Use non-interactive mode instead.
:::

**Non-Interactive Mode** (specify options via CLI arguments):

```bash
# Create with all features enabled
asena create my-project --adapter=hono --logger --lint --format

# Create in current directory without optional features
asena create . --adapter=ergenecore --no-logger --no-lint --no-format

# Mix of CLI arguments and interactive prompts
asena create my-app --adapter=hono  # Will prompt for remaining options
```

### CLI Options

| Option | Description | Values | Default |
|:-------|:------------|:-------|:--------|
| `[project-name]` | Project name (use `.` for current directory) | Any string | Prompted |
| `--adapter <adapter>` | Adapter to use | `hono`, `ergenecore` | Prompted |
| `--logger` / `--no-logger` | Setup Asena logger | boolean | `true` |
| `--lint` / `--no-lint` | Set up linting with `bun lint`: a `[lint]` table in `bunfig.toml` and the scripts `lint` (`bun lint --no-script`) and `lint:fix` (`bun lint --no-script --fix`). Needs Bun 1.5.0 or later | boolean | `true` |
| `--format` / `--no-format` | Set up formatting with `bun fmt`: a `[fmt]` table in `bunfig.toml` and the scripts `format` (`bun fmt --no-config`) and `format:check` (`bun fmt --check --no-config`). Needs Bun 1.4.4 or later | boolean | `true` |
| `--eslint` / `--no-eslint` | Deprecated aliases of `--lint` / `--no-lint`; they print a warning. Combining one with the opposite `--lint` flag is an error | boolean | - |
| `--prettier` / `--no-prettier` | Deprecated aliases of `--format` / `--no-format`; they print a warning. Combining one with the opposite `--format` flag is an error | boolean | - |
| `--skip-install` | Skip dependency installation; the dependencies are written to `package.json` for a later `bun install` | boolean | `false` |

When the target directory already has a `bunfig.toml`, `asena create` keeps its other settings and adds the `[lint]` and `[fmt]`
tables. Keys an existing `[fmt]` table already sets keep their values, and `asena create` names the ones that differ from
its own. `asena create` exits with code `1` when it fails.

### Generated Scripts

Generated projects use Bun 1.5's built-in linter, formatter, and type checker instead of ESLint and Prettier (requiring Bun >= 1.5.0 for `bun lint` and `bun check`, >= 1.4.4 for `bun fmt`):

| Script | Command | Notes |
|:-------|:--------|:------|
| `lint` | `bun lint --no-script` | Reads `[lint]` from `bunfig.toml` |
| `lint:fix` | `bun lint --no-script --fix` | Auto-fixes lint findings |
| `format` | `bun fmt --no-config` | Reads `[fmt]` from `bunfig.toml` and ignores parent Prettier configs |
| `format:check` | `bun fmt --check --no-config` | Checks formatting without modifying files |
| `typecheck` | `bun check --no-script -p tsconfig.json` | Type checks with Bun's built-in checker |
| `check` | `bun run lint && bun run format:check` | Added when both lint and format are enabled |
| `check:fix` | `bun run lint:fix && bun run format` | Added when both lint and format are enabled |

::: info Why `--no-script`?
A `package.json` script named `lint`, `check`, or `fmt` shadows Bun's built-in command of the same name. Passing `--no-script` ensures Bun invokes the built-in tool instead of recursing into the `package.json` script.
:::

### Interactive Prompts

When using interactive mode without CLI arguments:

```bash
✔ Enter your project name: my-asena-app
✔ Select adapter: Ergenecore
✔ Do you want to setup logger? Yes
✔ Set up lint & format (bun)? Yes
⠙ Creating asena project...
```

### Generated Project Structure

```
my-asena-app/
├── src/
│   ├── controllers/
│   │   └── AsenaController.ts   # Sample controller
│   ├── logger/
│   │   └── logger.ts            # Only when the logger option is enabled
│   └── index.ts                 # Application entry point
├── .asena/
│   ├── config.json              # Adapter + suffix settings used by `asena generate`
│   └── config.schema.json
├── asena-config.ts              # Build configuration
├── package.json
├── tsconfig.json
├── .gitignore
└── bunfig.toml                  # [lint] and/or [fmt] tables, when lint or format is enabled
```

::: info Directories are created on demand
`asena create` does not pre-create `services/`, `middlewares/`, `config/`, `namespaces/`,
`tests/` or `public/`. `asena generate` creates the folder it needs the first time you use
it. Folder layout is a convention only - the component scanner walks the whole
`sourceFolder` tree and finds components wherever they live.
:::

## asena generate

Quickly and consistently create project components with proper structure and imports.

**Shortcut:** `asena g`

### Features

- **Multi-Component Support** - Generate controllers, services, middlewares, validators, configs, exception handlers and websockets
- **Automatic Code Generation** - Creates template code with base structure and necessary imports
- **Adapter-Aware** - Generates adapter-specific code based on project configuration
- **Suffix Configuration** - Customize component naming conventions (see [Suffix Configuration](/docs/cli/suffix-configuration))
- **Project Structure Integration** - Places files in the correct directories
- **Command Shortcuts** - Faster usage with aliases

### Commands

| Component  | Full Command                | Shortcut      | Description                 |
|:-----------|:----------------------------|:--------------|:----------------------------|
| Controller | `asena generate controller` | `asena g c`   | Generates a controller      |
| Service    | `asena generate service`    | `asena g s`   | Generates a service         |
| Middleware | `asena generate middleware` | `asena g m`   | Generates a middleware      |
| Validator  | `asena generate validator`  | `asena g v`   | Generates a Zod validator   |
| Config     | `asena generate config`     | `asena g config` | Generates a server config |
| Exception Handler | `asena generate exception-handler` | `asena g eh` | Generates an exception handler |
| WebSocket  | `asena generate websocket`  | `asena g ws`  | Generates a WebSocket namespace |

### Examples

#### Generate Controller

```bash
asena g c
# or
asena generate controller
```

**Prompt:**
```bash
✔ Enter controller name: User
```

**Generated:** `src/controllers/UserController.ts`

```typescript
import { Controller } from '@asenajs/asena/decorators';

@Controller()
export class UserController {}
```

::: tip The body is intentionally empty
The generator scaffolds the class and the `Controller` import only - add the path, your routes
and what they import yourself, e.g. `@Controller('/users')` with a `@Get('/')` handler that takes
the adapter's `Context`.
:::

#### Generate Service

```bash
asena g s
# or
asena generate service
```

**Prompt:**
```bash
✔ Enter service name: User
```

**Generated:** `src/services/UserService.ts`

```typescript
import { Service } from '@asenajs/asena/decorators';

@Service()
export class UserService {}
```

#### Generate Middleware

```bash
asena g m
# or
asena generate middleware
```

**Prompt:**
```bash
✔ Enter middleware name: Auth
```

**Generated:** `src/middlewares/AuthMiddleware.ts`

```typescript
import { Middleware } from '@asenajs/asena/decorators';
import { type Context, MiddlewareService } from '@asenajs/ergenecore';

@Middleware()
export class AuthMiddleware extends MiddlewareService {
  public async handle(context: Context, next: () => Promise<void>) {
    context.setValue('testValue', 'test');
    await next();
  }
}
```

::: warning Replace the placeholder body
The scaffolded `handle()` is a smoke-test stub. Real middleware should be `async`, take
`next: () => Promise<void>`, and `await next()`.
:::

#### Generate Config

```bash
asena g config
# or
asena generate config
```

**Prompt:**
```bash
✔ Enter config name: Server
```

**Generated:** `src/config/ServerConfig.ts`

```typescript
import { Config } from '@asenajs/asena/decorators';
import { ConfigService } from '@asenajs/ergenecore';

@Config()
export class ServerConfig extends ConfigService {}
```

The class is empty: add the [server options](/docs/guides/configuration) you need. Errors are
answered by an exception handler, which has a generator of its own.

#### Generate Exception Handler

```bash
asena g eh
# or
asena generate exception-handler
```

**Prompt:**
```bash
✔ Enter exception handler name: Api
```

**Generated:** `src/exceptions/ApiExceptionHandler.ts`

```typescript
import { ExceptionHandler } from '@asenajs/asena/decorators';
import { Catch, type ExceptionContext } from '@asenajs/asena/exception';
import { isHttpException } from '@asenajs/asena/adapter';
import { type Context } from '@asenajs/ergenecore';

@ExceptionHandler()
export class ApiExceptionHandler {
  @Catch()
  public fallback(error: unknown, ctx: ExceptionContext<Context>) {
    if (ctx.scope !== 'http' || isHttpException(error)) return;

    console.error('Unhandled error:', error);

    return ctx.context.send({ error: 'Internal Server Error' }, 500);
  }
}
```

The generated `@Catch()` is a catch-all that answers unexpected HTTP errors with `500`. It returns
nothing in two cases: for an HTTP exception, so validation failures and status exceptions keep the
adapter's own envelopes, and outside HTTP (`@On`, `@MessagePattern`, `@EventPattern`), so those
failures keep their default handling. Add `@Catch(YourError)` methods next to it for your domain
errors. See [Error Handling](/docs/guides/error-handling).

#### Generate WebSocket

```bash
asena g ws
# or
asena generate websocket
```

**Prompt:**
```bash
✔ Enter websocket namespace name: Chat
```

**Generated:** `src/namespaces/ChatNamespace.ts`

```typescript
import { WebSocket } from '@asenajs/asena/decorators';
import { AsenaWebSocketService, type Socket } from '@asenajs/asena/web-socket';

@WebSocket({ path: '/chat', name: 'ChatNamespace' })
export class ChatNamespace extends AsenaWebSocketService {
  protected async onOpen(_ws: Socket): Promise<void> {
    console.log('Client connected');
  }

  protected async onMessage(_ws: Socket, message: string): Promise<void> {
    console.log('Message received:', message);
  }

  protected async onClose(_ws: Socket): Promise<void> {
    console.log('Client disconnected');
  }
}
```

::: info Adapter-agnostic
WebSocket namespaces are generated the same way for both adapters - the base class and
`Socket` type come from `@asenajs/asena/web-socket`, not from the adapter package.
:::

::: tip Adapter-Specific Generation
The CLI automatically detects your adapter (Ergenecore or Hono) from `asena-config.ts` and generates appropriate imports and base classes.
:::

## asena dev start

Start the application in development mode with automatic building.

### Features

- **Automatic Build** - Builds the project before starting
- **Component Registration** - Automatically registers all controllers, services, and middlewares
- **Single Build + Run** - Builds once, then runs the bundle. `asena dev start` takes no options and does **not** watch for changes; use the scaffolded `bun run dev:hot` (`bun run --hot src/index.ts`) while iterating.

### Usage

```bash
asena dev start
```

### Output

```
Build completed successfully.
2025-10-15 14:30:19 [info]:
    ___    _____  ______ _   __ ___
   /   |  / ___/ / ____// | / //   |
  / /| |  \__ \ / __/  /  |/ // /| |
 / ___ | ___/ // /___ / /|  // ___ |
/_/  |_|/____//_____//_/ |_//_/  |_|

2025-10-15 14:30:20 [info]:   Adapter: ErgenecoreAdapter implemented
2025-10-15 14:30:20 [info]:   All components registered and ready to use
2025-10-15 14:30:20 [info]:   Controller: UserController found:
2025-10-15 14:30:20 [info]:   Successfully registered GET route for PATH: /users
2025-10-15 14:30:20 [info]:   Controller: UserController successfully registered.
2025-10-15 14:30:20 [info]:   Server started on port 3000
```

::: info Controller Names in Output
Controller names are visible in logs when `buildOptions.minify.identifiers` is set to `false` in `asena-config.ts`.
:::

## asena console

Run the app in development with a browser page for its component graph, runtime, endpoints, requests, messaging,
config and exceptions. It restarts the app when a file under `sourceFolder` changes, and does not start when
`NODE_ENV=production`.

### Usage

```bash
asena console                # free port, opens the browser
asena console --port 23530   # a fixed port for the console
asena console --no-open      # print the address only
asena console --no-watch     # restart by hand only
```

| Option | Description | Default |
|:-------|:------------|:--------|
| `--port <port>` | The console's own port; `0` picks a free one | A free port |
| `--no-open` | Do not open the browser | Opens it |
| `--no-watch` | Do not restart the app when a source file changes | Restarts |

The project needs `@asenajs/asena` 0.13.0 or newer. See [Asena Console](/docs/cli/console) for the panels and the
security model.

## asena build

Build the project for production deployment.

### Features

- **Configuration Processing** - Reads and processes `asena-config.ts`
- **Wrapper Entry** - Bundles through a temporary wrapper created **outside** your source folder; your entry file is never rewritten and its module-level code is not executed at build time
- **Import Management** - Detected components are handed to the server through the build component list. No manual imports needed
- **User-Owned `components:`** - A hand-written `components: [...]` array in your entry is left alone and, when non-empty, wins over the build's list. See [Which source wins](/docs/concepts/dependency-injection#which-source-wins)

### Usage

```bash
asena build
```

### Build Process

1. Reads `asena-config.ts`
2. Scans the source folder for controllers, services, middlewares, configs and websockets
3. Writes a temporary wrapper entry in the OS temp directory: it imports every scanned component, publishes them on `globalThis[Symbol.for('asena.buildComponents')]`, then imports your entry file
4. Bundles that wrapper with Bun's bundler and deletes the temporary files
5. Outputs the bundle to `buildOptions.outdir` (CLI default `./out`; the scaffolded `asena-config.ts` sets `dist`)

The output is always `<outdir>/index.asena.js`, whatever your entry file is called.
The bundle needs `@asenajs/asena` 0.11 or newer — that is what reads the build component
list — and the CLI declares it as a peer.

### Build Output

```
Build completed successfully.
Output: dist/index.asena.js
```

::: tip Production Deployment
After building, you can run your application with:
```bash
bun dist/index.asena.js
```
:::

### Minification and component names

Component registration is name-based: `@Inject('UserService')` and
`@Repository({ databaseService: 'MainDb' })` look their target up by the class's runtime `.name`.
Minifying identifiers renames the class, and the component registers under the mangled name — the
lookup then fails in production and only in production.

So when `buildOptions.minify` enables identifier minification, **the build turns it off** and says
so:

```
[build] minify.identifiers disabled: component names are read at runtime
```

`minify: true` (which implies all three flags) is likewise narrowed to
`{ whitespace: true, syntax: true, identifiers: false }`. Whitespace and syntax minification are
untouched — they are where the size win is anyway.

::: danger `keepNames` does not save you
`keepNames: true` looks like the answer and is not: Bun's bundler (measured on 1.4.0) does **not**
preserve class names under identifier minification, whether `keepNames` sits inside `minify` or
beside it. The only rule that works is `identifiers: false`, which is what `asena init` writes and
what the build enforces. `keepNames` is harmless — leave it or drop it — but do not treat it
as a safeguard.

[`asena doctor`](#asena-doctor) flags a config that enables identifier minification, so a project
that hand-edits `asena-config.ts` finds out before the deploy rather than after it.
:::

## asena init

Initialize an existing project with Asena configuration.

### Features

- **Configuration Generation** - Creates `asena-config.ts`
- **CLI Dev Dependency** - Installs the version of `@asenajs/asena-cli` that is running, not the one on `PATH`
- **Default Values** - Provides sensible defaults for quick start
- **No Need if Using `create`** - Not required if you used `asena create`

### Usage

```bash
asena init
```

### Generated Configuration

Creates `asena-config.ts`:

```typescript
import { defineConfig } from '@asenajs/asena-cli';

export default defineConfig({
  sourceFolder: 'src',
  rootFile: 'src/index.ts',
  // include: ['public'], // Directories/files to copy into outdir during build
  buildOptions: {
    outdir: 'dist',
    minify: {
      whitespace: true,
      syntax: true,
      identifiers: false, //It's better for you to make this false for better debugging during the running phase of the application.
      keepNames: true
    },
  },
});
```

::: tip Why `identifiers: false`
Component registration is name-based. Minifying identifiers renames your classes and breaks
`@Inject('UserService')` lookups at runtime. `keepNames: true` is written alongside it for
readable stack traces, but it is **not** what protects the component names — see
[Minification and component names](#minification-and-component-names).
:::

::: info When to Use `asena init`
Use `asena init` when:
- Adding Asena to an existing project
- Manually setting up a project without `asena create`
- Resetting configuration to defaults
:::

## asena doctor

Check the current project for common static configuration mistakes that the other commands do not
catch. It is **read-only** — it reports and never modifies anything.

### Usage

```bash
asena doctor        # one line per check
asena doctor --json # the result array as JSON
```

The exit code is `1` when any check failed and `0` otherwise, so it drops straight into CI.

### Checks

| Check | What it verifies |
|:------|:-----------------|
| `tsconfig-decorators` | `experimentalDecorators` and `emitDecoratorMetadata` are both `true` in `tsconfig.json` |
| `asena-config` | An `asena-config.ts` is found and importable, its `rootFile` and `sourceFolder` exist on disk, and `minify.identifiers` is not enabled |
| `direct-dependencies` | `@asenajs/asena` and `reflect-metadata` are direct dependencies, plus `hono` / `zod` when the matching adapter is installed — they are [peer dependencies](/docs/adapters/overview) your project owns |
| `duplicate-packages` | `@asenajs/asena`, `hono` and `zod` each resolve to a single version under `node_modules` (including the `.bun` store) |
| `peer-ranges` | Every installed `@asenajs/*` package's peer range for `@asenajs/asena` is satisfied by the installed core version |
| `auth-enforcement` | When `Protected` or `Roles` is imported from `@asenajs/asena/auth`, `authComponents` or `AuthGuard` is imported from `@asenajs/asena-auth` — without the [guard](/docs/packages/auth#route-guards) the marks are metadata only and those routes are served open |
| `auth-better-auth-dep` | When the Better Auth provider of `@asenajs/asena-auth` is used (`@BetterAuth`, `BetterAuthService` or `BetterAuthController`), `better-auth` is in `package.json` and installed |
| `auth-cookie` | The literal `cookie` options of each `@Auth` provider form a cookie browsers accept: a `__Host-` name has no `domain`, a `path` of `'/'` and no `secure: false`; a `__Secure-` name has no `secure: false`; `sameSite: 'none'` comes without `secure: false` |

The three `auth-*` checks read your source files as text, skipping `node_modules`, `dist` and
comments, and pass when they do not apply. `auth-cookie` evaluates literal values only; an option
computed at runtime is not checked.

### Output

```
✓ tsconfig-decorators — experimentalDecorators and emitDecoratorMetadata are enabled
✗ asena-config — minify.identifiers drops component names that are read at runtime (keepNames does not preserve them)
  hint: disable identifier minification: minify: { whitespace: true, syntax: true, identifiers: false }
✓ direct-dependencies — all required packages are direct dependencies
✓ duplicate-packages — @asenajs/asena@0.13.0, hono@4.12.9, zod@4.4.3
✓ peer-ranges — all @asenajs/* peer ranges are satisfied by @asenajs/asena@0.13.0
✗ auth-enforcement — @Protected/@Roles imported at src/controllers/MeController.ts:1 and @asenajs/asena-auth is a dependency, but neither authComponents nor AuthGuard is imported from it - the markers are metadata only and those routes are served open
  hint: add `imports: [...authComponents]` (from @asenajs/asena-auth) to AsenaServerFactory.create
✓ auth-better-auth-dep — Better Auth provider of @asenajs/asena-auth not used
✓ auth-cookie — no browser-rejected combination in the literal @Auth cookie options
```

A failing check prints an indented `hint:` line with the fix. A check that cannot run at all — no
`tsconfig.json`, unparsable JSON — reports as a failure explaining why rather than throwing.

::: tip Why `duplicate-packages` is worth a check of its own
Two installed copies of `@asenajs/asena`, `hono` or `zod` break every `instanceof`-shaped test in
the framework — most visibly the [`HttpException` brand](/docs/guides/error-handling), which stops
matching and turns a deliberate `404` into a `500`. The symptom never points at the cause. This
check is the fastest way to rule it in or out.
:::

## Command Reference

### Quick Reference

| Command              | Shortcut        | Description                          |
|:---------------------|:----------------|:-------------------------------------|
| `asena create`       | -               | Create a new Asena project           |
| `asena generate`     | `asena g`       | Generate project components          |
| `asena generate controller` | `asena g c` | Generate a controller         |
| `asena generate service` | `asena g s`    | Generate a service            |
| `asena generate middleware` | `asena g m` | Generate a middleware         |
| `asena generate config` | `asena g config` | Generate a config          |
| `asena generate exception-handler` | `asena g eh` | Generate an exception handler |
| `asena generate websocket` | `asena g ws` | Generate a WebSocket namespace |
| `asena dev start`    | -               | Start development server             |
| `asena console`      | -               | Run the app with a browser console   |
| `asena build`        | -               | Build for production                 |
| `asena init`         | -               | Initialize configuration             |
| `asena doctor`       | -               | Check the project for configuration mistakes |
| `asena --version`    | `asena -V`      | Show CLI version                     |
| `asena --help`       | `asena -h`      | Show help                            |

## Related

- [Asena Console](/docs/cli/console) - The browser console for a running app
- [Configuration](/docs/cli/configuration) - CLI configuration options
- [Suffix Configuration](/docs/cli/suffix-configuration) - Component naming conventions
- [CLI Examples](/docs/cli/examples) - See complete project examples
- [Controllers](/docs/concepts/controllers) - Controller patterns
- [Services](/docs/concepts/services) - Service patterns
- [Middleware](/docs/concepts/middleware) - Middleware patterns
- [WebSocket](/docs/concepts/websocket) - WebSocket patterns
