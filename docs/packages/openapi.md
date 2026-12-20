---
title: Asena OpenAPI
description: Zero-config OpenAPI 3.1 spec generation from your route context contracts and validators, with built-in Swagger UI and Scalar API Reference
outline: deep
---

# Asena OpenAPI

Automatic OpenAPI 3.1 spec generation for AsenaJS — zero config. Your `@Controller` routes, their [route context contracts](#route-context-contracts) and validator schemas (`json()`, `query()`, `param()`, `response()`) are converted to a full OpenAPI specification. No extra annotations needed.

## Features

- **Zero Config** - Extracts schemas from route context contracts and validators, no extra annotations needed
- **OpenAPI 3.1** - Generates JSON Schema draft-2020-12 compatible spec
- **Built-in API Docs UIs** - Swagger UI or Scalar, CDN-based, no npm install required
- **@Hidden Decorator** - Class and method level exclusion from spec
- **Zod v4 Native** - Uses `z.toJSONSchema()` for accurate conversion
- **Pluggable Converters** - `SchemaConverter` interface for custom schema types
- **IoC Integrated** - PostProcessor pattern, auto-discovers controllers during bootstrap
- **Zero Runtime Dependencies** - Only peer deps (asena, reflect-metadata, zod)

## Installation

```bash
bun add @asenajs/asena-openapi
```

**Requirements:**
- [Bun](https://bun.sh) v1.4 or higher
- [@asenajs/asena](https://github.com/AsenaJs/Asena) v0.12.0 or higher
- [Zod](https://zod.dev) v4.3 or higher

## Quick Start

```typescript
// src/openapi/AppOpenApi.ts
import { OpenApi, OpenApiPostProcessor } from '@asenajs/asena-openapi';

@OpenApi({
  info: { title: 'My API', version: '1.0.0' },
  path: '/api/openapi',
  ui: 'scalar', // or true / 'swagger' — API docs UI at /api/openapi/ui
})
export class AppOpenApi extends OpenApiPostProcessor {}
```

Asena automatically discovers it — that's it.

Now:

- `GET /api/openapi` → OpenAPI 3.1 JSON spec
- `GET /api/openapi/ui` → API docs UI (Swagger UI or Scalar)

::: tip Zero Setup
You don't need to register `AppOpenApi` anywhere. It lives in your `sourceFolder`, so the component scan discovers and initializes it during bootstrap, just like any other component.
:::

## How It Works

The `OpenApiPostProcessor` automatically:

1. **Intercepts** every `@Controller` during IoC setup
2. **Extracts** route metadata (`@Get`, `@Post`, `@Put`, `@Patch`, `@Delete`, … — `@All` and `@Connect` are skipped, OpenAPI has no path item field for them)
3. **Resolves** each route's context contract or validator and converts its Zod schemas to JSON Schema
4. **Generates** a complete OpenAPI 3.1 spec
5. **Registers** GET endpoints on the adapter for spec and the docs UI

The schemas that validate a request are the ones that document it.

### Routes That Cannot Be Documented

- **Two routes claiming the same path and method throw.** Generation stops and the error names both controllers, so neither endpoint silently disappears from the docs. With `OpenApiPostProcessor` this surfaces on the first request to the spec endpoint, not at boot.
- **`operationId` collisions get a numeric suffix.** Two controller classes sharing a name would otherwise produce duplicate ids, which OpenAPI forbids. The first occurrence keeps the bare id.

## Validator Mapping

Each validator method maps to a specific part of the OpenAPI spec:

| Validator Method | OpenAPI Output | Location |
|:-----------------|:---------------|:---------|
| `json()` | RequestBody | `application/json` |
| `form()` | RequestBody | `multipart/form-data` |
| `query()` | ParameterObject[] | `in: query` |
| `param()` | ParameterObject[] | `in: path` |
| `header()` | ParameterObject[] | `in: header` |
| `response()` | ResponseObject | by status code |

### Complete Validator Example

```typescript
import { Middleware } from '@asenajs/asena/decorators';
import { ValidationService } from '@asenajs/hono-adapter'; // or '@asenajs/ergenecore'
import { z } from 'zod';

@Middleware({ validator: true })
export class CreateUserValidator extends ValidationService {
  // → requestBody (application/json)
  json() {
    return z.object({
      name: z.string().min(1),
      email: z.string().email(),
    });
  }

  // → query parameters
  query() {
    return z.object({
      page: z.coerce.number().optional(),
    });
  }

  // → path parameters
  param() {
    return z.object({
      id: z.string().uuid(),
    });
  }

  // → response schemas by status code
  response() {
    return {
      201: z.object({ id: z.string(), name: z.string() }),
      400: { schema: z.object({ error: z.string() }), description: 'Validation error' },
    };
  }
}
```

::: info Response Format
The `response()` method supports two formats per status code:
- **Simple:** A Zod schema directly (e.g., `201: z.object({ ... })`)
- **Detailed:** An object with `schema` and optional `description` (e.g., `400: { schema: z.object({ ... }), description: '...' }`)
:::

### Path Parameters

Every variable in a route path is documented, whether or not a `param()` validator describes it. `@Get('/:id')` on its own emits `id` as a required `string`; a `param()` schema replaces that default with its own definition. A `param()` field the path template does not mention is dropped — OpenAPI has nowhere to put it.

### Descriptions

The text the docs UI shows comes from code you already write:

| Source | Lands in |
|:-------|:---------|
| `@Controller({ path, description })` | Tag description — the controller's section in the UI |
| `@Get({ path, summary, description })` (any verb decorator) | Operation summary and description |
| `.describe()` on a `query()` / `param()` / `header()` field | Parameter description |
| `.describe()` on a field inside a `json()` / `form()` / `response()` schema | Property description |
| `.describe()` on the `json()` / `form()` object itself | `requestBody.description` — the schema itself does not carry it, so UIs that print both show it once |
| `response()` detailed form `{ schema, description }` | Response description |

```typescript
@Controller({ path: '/api/users', description: 'User accounts and profiles' })
export class UserController {
  @Post({
    path: '/',
    validator: CreateUserValidator,
    summary: 'Create a user',
    description: 'Creates the account and sends the welcome email.',
  })
  create(context: Context) { /* ... */ }
}

// CreateUserValidator
json() {
  return z
    .object({
      name: z.string().min(1).describe('Display name, 1-200 characters'),
      email: z.string().email().describe('Must be unique across accounts'),
    })
    .describe('New account');
}
```

## Route Context Contracts

A route that takes a [`Context.define()`](/docs/concepts/validation#route-context-contracts)
subclass as its first parameter is documented from that contract - no validator class needed:

| Contract key | OpenAPI Output | Location |
|:-------------|:---------------|:---------|
| `body` | RequestBody (required) | `application/json` |
| `form` | RequestBody (required) | `multipart/form-data` |
| `query` | ParameterObject[] | `in: query` |
| `params` | ParameterObject[] | `in: path` |
| `headers` | ParameterObject[] | `in: header` |

```typescript
import { Context } from '@asenajs/hono-adapter'; // or '@asenajs/ergenecore'
import { z } from 'zod';

class ListOrdersContext extends Context.define({
  query: z.object({ page: z.coerce.number().int().default(1) }),
  params: z.object({ shopId: z.string() }),
}) {}

@Get('/:shopId/orders')
async list(context: ListOrdersContext) { /* ... */ }
```

`page` appears as an optional query parameter, because the client may omit it - the default is
applied on the server.

### Input and output shapes

A schema with a transform, coercion or default has two shapes: what the client sends and what the
handler receives. The spec documents each side from the perspective of the client:

- **Request** schemas - contract targets and the validator's `json()`, `form()`, `query()`,
  `param()`, `header()` - use the **input** shape.
- **Response** schemas from `response()` use the **output** shape.

`z.string().pipe(z.coerce.number())` is documented as a `string` in a request and as a `number` in
a response; a field with `.default()` is optional in a request and required in a response. A
`.transform()` has no JSON Schema for its result, so its output side is documented as an
unconstrained schema (`{}`).

### Contracts that cannot be documented

Each declared contract target must be convertible. When a converter cannot turn a target into JSON
Schema, or a `query`, `params` or `headers` schema does not convert to an object with properties,
spec generation fails with an error naming the route and the target. No partial spec is cached.

A contract can use any Standard Schema library at runtime, but OpenAPI needs a
[converter](#custom-converters) for it. The built-in `ZodSchemaConverter` covers Zod.

## @Hidden Decorator

Hide controllers or individual routes from the spec:

```typescript
import { Hidden } from '@asenajs/asena-openapi';
import { Controller } from '@asenajs/asena/decorators';
import { Get } from '@asenajs/asena/decorators/http';

// Hide entire controller
@Hidden()
@Controller('/internal')
export class InternalController {
  @Get('/metrics')
  metrics() { /* hidden from spec */ }
}

// Hide single route
@Controller('/api')
export class ApiController {
  @Hidden()
  @Get('/health')
  healthCheck() { /* hidden from spec */ }

  @Get('/users')  // this route IS in the spec
  listUsers() { /* visible in spec */ }
}
```

## Configuration

### OpenApiDecoratorOptions

```typescript
@OpenApi({
  info: {
    title: 'My API',         // Required
    version: '1.0.0',        // Required
    description: 'My app',   // Optional
  },
  path: '/api/openapi',      // Default: '/openapi'
  ui: 'scalar',              // Default: none — 'swagger' (or true), 'scalar', or { provider, configuration }
  servers: [                 // Optional
    { url: 'https://api.example.com', description: 'Production' },
  ],
  converters: [              // Default: [ZodSchemaConverter]
    new ZodSchemaConverter(),
  ],
})
export class AppOpenApi extends OpenApiPostProcessor {}
```

| Option | Type | Default | Description |
|:-------|:-----|:--------|:------------|
| `info` | `{ title, version, description? }` | — | API metadata (required) |
| `path` | `string` | `'/openapi'` | Base path for spec and UI endpoints |
| `ui` | `boolean \| 'swagger' \| 'scalar' \| { provider, configuration? }` | — | API docs UI served at `{path}/ui` |
| `servers` | `ServerObject[]` | — | Server URLs for the spec |
| `converters` | `SchemaConverter[]` | `[ZodSchemaConverter]` | Schema converters |

### Custom Converters

A converter teaches the generator a schema library other than Zod. The first converter whose
`canConvert()` returns `true` handles the schema:

```typescript
import type { JsonSchema, SchemaConverter, SchemaDirection } from '@asenajs/asena-openapi';

export class MySchemaConverter implements SchemaConverter {
  canConvert(schema: unknown, direction?: SchemaDirection): boolean {
    return isMySchema(schema);
  }

  convert(schema: unknown, direction: SchemaDirection = 'output', options?: { strict?: boolean }): JsonSchema | undefined {
    return toJsonSchema(schema, direction);
  }
}
```

- `direction` is `'input'` for request schemas and `'output'` for response schemas - see
  [Input and output shapes](#input-and-output-shapes).
- `options.strict` is `true` for route context contracts. A strict conversion should throw, or
  return `undefined`, rather than approximate a part it cannot represent; either one fails spec
  generation with the route and target named.

Keep `ZodSchemaConverter` in the list when you add one, so Zod schemas are still converted.

## API Docs UI

Set `ui` to serve an API documentation page at `{path}/ui`. Both providers load from CDN — zero npm dependencies:

| Value | UI served |
|:------|:----------|
| `true` / `'swagger'` | Swagger UI (`swagger-ui-dist@5` from unpkg) |
| `'scalar'` | Scalar API Reference (`@scalar/api-reference@1` from jsdelivr) |
| `{ provider, configuration }` | Either provider, with raw provider configuration merged over the defaults |
| `false` / unset | None |

```typescript
@OpenApi({
  info: { title: 'My API', version: '1.0.0' },
  ui: {
    provider: 'scalar',
    configuration: { theme: 'purple', darkMode: true },
  },
})
export class AppOpenApi extends OpenApiPostProcessor {}
```

`configuration` is passed straight through: for Scalar it lands in `Scalar.createApiReference`, for Swagger in `SwaggerUIBundle`. Its keys override the defaults — including `url`, if you want the UI to read a spec from somewhere else. An unknown provider fails at boot with a clear error instead of serving a broken page.

::: warning Production Consideration
Both UIs load from CDN, which requires internet access. If your production environment has no external network access, consider leaving `ui` unset and using an external API documentation tool.
:::

## Manual Spec Generation

`OpenApiGenerator` builds the spec from a started server's container on demand, without registering any endpoint. Prefer `OpenApiPostProcessor` for serving it.

```typescript
import { OpenApiGenerator, ZodSchemaConverter } from '@asenajs/asena-openapi';

const generator = new OpenApiGenerator({
  info: { title: 'My API', version: '1.0.0' },
  converters: [new ZodSchemaConverter()],
});

const spec = await generator.generate(server.coreContainer.container);
```

`OpenApiGenerator` has no default converter — pass `ZodSchemaConverter` explicitly. Both builders share one operation builder, so a route documents identically either way.

## Best Practices

### 1. Use @Hidden for Internal Endpoints

```typescript
// ✅ Good: Hide health checks and internal endpoints
@Hidden()
@Controller('/internal')
export class InternalController { }

// ❌ Bad: Exposing internal endpoints in public API docs
@Controller('/internal')
export class InternalController { }
```

### 2. Prefer Contracts for Request Schemas

```typescript
// ✅ Good: The contract types the handler and documents the request
class CreateUserContext extends Context.define({
  body: z.object({ name: z.string(), email: z.email() }),
}) {}

@Post('/')
async create(context: CreateUserContext) { /* ... */ }
```

### 3. Use Response Schemas

```typescript
// ✅ Good: Document response schemas in a validator's response()
response() {
  return {
    200: z.object({ users: z.array(userSchema) }),
    404: { schema: z.object({ error: z.string() }), description: 'Not found' },
  };
}
```

## Architecture Rules

`@asenajs/asena-openapi/arch` checks in an [architecture test](/docs/testing/architecture) that every `@Hidden()` mark actually hides something: class-level marks sit on controllers, method-level marks on route handlers.

```typescript
import { loadArchProject, presets } from '@asenajs/asena/arch';
import { openApiRules } from '@asenajs/asena-openapi/arch';

const app = await loadArchProject();

app.verify([...presets.recommended(app), ...openApiRules.recommended(app)]);
```

`documentedRoutesDeclareInput` is opt-in: it requires every published `POST`, `PUT` and `PATCH` route to declare a contract or validator. Needs `@asenajs/asena` 0.13.2 or newer. See [the rule table](/docs/testing/architecture#openapi-rules).

## Related

- [Validation](/docs/concepts/validation) - Route context contracts and validators, the source of the schemas
- [Controllers](/docs/concepts/controllers) - HTTP route handling
- [Middleware](/docs/concepts/middleware) - Middleware and validators
- [PostProcessor](/docs/concepts/post-processor) - The interception system this package is built on
- [Configuration](/docs/guides/configuration) - Server configuration
