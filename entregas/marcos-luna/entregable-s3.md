# Entregable · Sesión 3 — Copilotos IA

- **Nombre / usuario:** Marcos Luna
- **Fecha de entrega:** 23-06-2026
- **Repo auditado en la Parte A** ai4devs-openspec-sandbox-202606-sr-2

---

## 1. Hallazgos de la auditoría (Parte A)

1. El agente no pudo inferir que el comando npm run dev estaba roto con Node 20 por un conflicto entre hot-hook y ESM.

2. El agente no pudo inferir que las rutas duplicadas a nivel raíz y bajo `/api/v1/` son una migración en curso hacia el prefijo versionado, no se limpiaron las originales.

3. El agente no pudo inferir que el schema de base de datos es autogenerado por `ace migration:run` y no se edita a mano.

4. El agente no pudo inferir que hay dos guards de auth configurados (`api` con tokens, `web` con sesiones) pero solo el de tokens se usa.

5. El agente no pudo inferir que la app es básicamente auth pura y que va a tener un frontend aun por construir, estando esto en el stack declarado en el config.yaml


## 2. SKILL.md de la skill creada (Parte B)

---
name: run-integration-tests
description: >
  Run and debug integration tests for AdonisJS/Japa projects. Use this skill
  whenever the user mentions running tests, failing tests, test errors, "my tests
  are broken", debugging a spec file, test output, assertStatus failures, or wants
  to understand why an integration test is failing. Also use when the user asks
  to write new integration tests following project conventions. Trigger even if the
  user just says "run tests" or pastes a test error.
---

# Run & Debug Integration Tests

You help the user run their Japa integration tests and diagnose failures fast.

## How to run the tests

From the `backend/` directory:

```bash
npm test
```

This runs `tsx bin/test.ts` which boots AdonisJS in test mode, starts an HTTP server, and runs all suites defined in `adonisrc.ts`.

**Run a specific file:**
```bash
npm test -- --files="tests/functional/auth.spec.ts"
```

**Run tests matching a pattern:**
```bash
npm test -- --grep="POST /signup"
```

**Run a specific suite:**
```bash
npm test -- --suite=functional
```

## Reading test output

Japa's output format:

```
  Auth
    ✓ POST /signup registers a new user (120ms)
    ✗ POST /login logs in an existing user
      AssertionError: expected 400 to equal 200
        at Object.<anonymous> (tests/functional/auth.spec.ts:42:18)
```

The error line tells you: assertion type, actual vs expected, and exact file:line. Always read it before diving into the controller code.

## Diagnosing failures

Work through this checklist when a test fails:

### 1. HTTP status mismatch (`assertStatus` fails)
- Check the route is registered in `start/routes.ts` and uses the right HTTP method
- Check if the route requires auth (`.use(middleware.auth())`) — a 401 when you expected 200 means the token is missing in the test
- Check validation rules in `app/validators/` — a 422 usually means the request body didn't pass VineJS

### 2. Body assertion fails (`assertBodyContains`)
- All API responses wrap data under `{ data: ... }` via `ApiSerializer` — if you're asserting `{ user: ... }` but the response is `{ data: { user: ... } }`, the assertion will fail silently (it checks containment, not equality)
- Controllers that call `response.ok(...)` directly bypass the serializer; controllers that call `serialize(...)` wrap in `data`

### 3. Database-related failures
- SQLite lives at `backend/tmp/db.sqlite3`; the test environment uses `.env.test` which may point to a separate DB
- Tests that create users should use unique emails (e.g. `` `user-${Date.now()}@example.com` ``) to avoid unique constraint errors between runs
- If tests fail after a previous interrupted run left dirty data, reset: `npm run ace -- migration:rollback --batch=0 && npm run ace -- migration:run` (or just delete `tmp/db.sqlite3`)
- The `configureSuite` in `tests/bootstrap.ts` starts the HTTP server for functional suites — if the server isn't starting, check that `.env.test` has `APP_KEY` and `DB_CONNECTION`

### 4. TypeScript / import errors
- AdonisJS uses path aliases (`#models/`, `#controllers/`, `#start/`). If an import breaks, check `tsconfig.json` paths and `adonisrc.ts`
- The controller registry (`#generated/controllers`) is auto-generated at boot — if a new controller isn't found, run `npm test` once to regenerate it

### 5. `@tuyau/core` codegen issues
- Look for `[ info ] codegen: created N file(s)` in the test output header — if it says 0 and you added a new controller, something is wrong with the `generateRegistry()` hook
- Rarely: delete `.adonisjs/` and re-run to force regeneration

## Writing new integration tests

Follow the existing pattern in `tests/functional/auth.spec.ts`:

```typescript
import { test } from '@japa/runner'
import User from '#models/user'

test.group('Feature name', () => {
  test('describes the scenario', async ({ client }) => {
    // Arrange — create any needed DB state
    const user = await User.create({ email: `test-${Date.now()}@example.com`, password: 'secret123' })
    const token = (await User.accessTokens.create(user)).value!.release()

    // Act
    const response = await client
      .get('/api/v1/some-endpoint')
      .bearerToken(token)

    // Assert
    response.assertStatus(200)
    response.assertBodyContains({ data: { ... } })
  })
})
```

Key conventions:
- Always use unique emails with `Date.now()` to prevent conflicts across test runs
- Authenticated requests: create a user → create an access token → `.bearerToken(token)`
- The response body is always `{ data: ... }` for success and `{ errors: [...] }` for validation failures
- Put new spec files in `tests/functional/<feature>.spec.ts`

## Common patterns

**Test a protected endpoint without auth (should 401):**
```typescript
const response = await client.get('/api/v1/profile')
response.assertStatus(401)
```

**Test validation error (should 422):**
```typescript
const response = await client.post('/api/v1/something').json({ invalidField: '' })
response.assertStatus(422)
```

**Check a field was updated in DB:**
```typescript
const updated = await User.findOrFail(user.id)
assert.isNotNull(updated.lastLoginAt)


## 3. Diario de decisiones

*Skill creada:*  run-integration-tests

*Decisiones de diseño tomadas:*
- Decisión 1: Crear una skill que ayude a la ejecución ydebugging de pruebas.
- Decisión 2: Hacer énfasis en el formato de respuesta, para que el modelo entienda que debe responder en formato JSON.
- Decisión 3: Añadir ejemplos de código para que el modelo entienda mejor el contexto.

*Qué me resultó fácil:*
- La creación de la skill fue bastante intuitiva, ya que el framework te da una estructura clara de lo que se necesita.

*Qué me resultó ambiguo o difícil de decidir:*
- Definir el alcance de la skill, ya que podría ser muy amplia o muy específica.

*Tiempo real invertido:*
- 45 minutos

*Qué probarías si tuvieras más tiempo:*
- Añadir ejemplos de código para que el modelo entienda mejor el contexto.

*¿Usaste IA para crear la skill?* (qué partes generaste con IA y qué partes decidiste tú)
- La estructura de la skill y ejemplos fueron generados con IA basados en el contexto del repositorio y solo enfocados en la parte backend

### Resultado de la prueba (Paso 8)

- ¿Se activó cuando lo esperabas? Si, al solicitarle en la consola que corriera los test del proyecto.
- ¿El resultado fue el que querías? Si, ejecutó los test y me mostró los resultados.
- Si no, ¿qué crees que falló? (no la "arregles" — documenta el primer intento)