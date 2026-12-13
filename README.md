# FullStackAppGenerator — StockPro

> A template-driven, security-first full-stack application generator.
> Generates a complete, runnable **Spring Boot 3.x (Java 17) backend** and
> **Next.js 14 (App Router) frontend** from a JSON application model.

## 1. Project overview

`FullStackAppGenerator` (a.k.a. **StockPro generator**) is a Node.js code-generation
platform that produces a functional full-stack application from its own
Handlebars templates. You describe your domain as a set of JSON entity schemas
(interactively through the CLI wizard or headless), and the generator emits:

* a **Spring Boot backend** — JPA entities, DTOs, repositories, services,
  service implementations, mappers, REST controllers with method-level security,
  JWT authentication (login / refresh / logout), access guard, Excel export, and
  a bootable `pom.xml`;
* a **Next.js frontend** — App Router pages, auth context, login, protected
  routes, dashboard layout, a generic per-entity CRUD harness, typed
  entities registry, and API rewiring to the backend.

The generator is designed around **strong and stable security levels**:
configurable `low` / `medium` / `high` security per entity, role-based access
control (RBAC), method-level `@PreAuthorize` guards, permission codes, JWT
refresh-token flow, and write-only sensitive fields (e.g. passwords).

## Demo & Poster

### Poster

![Information System Generator Infographic](./Information%20System%20Generator%20Infographic.png)

### Demo videos

| Asset | Description |
|-------|-------------|
| [StockPro Focused Demo](./StockPro_Focused_Demo.mp4) | Short demo showcasing the generated application core flows. |
| [StockPro Full Process (1.25x)](./StockPro_Full_Process_1_25x.mp4) | Full end-to-end generation and run-through at 1.25× speed. |

<details>
<summary>Watch demo videos inline</summary>

<video controls src="./StockPro_Focused_Demo.mp4" width="100%" title="StockPro Focused Demo"></video>
<video controls src="./StockPro_Full_Process_1_25x.mp4" width="100%" title="StockPro Full Process (1.25x)"></video>

</details>

## 2. What it generates

### Backend (per entity)

| Layer | Artifact | Purpose |
|-------|----------|---------|
| Entity | `<Entity>.java` | JPA entity with relations, validation, UUID/String/Long ids |
| DTO | `<Entity>DTO.java` | Flat relation ids, validation, optional write-only fields |
| Repository | `<Entity>Repository.java` | Spring Data JPA, custom finders, JPA specifications |
| Service | `<Entity>Service.java` | Business logic interface |
| ServiceImpl | `<Entity>ServiceImpl.java` | Business logic, relation resolution (`resolve<Target>()`) |
| Mapper | `<Entity>Mapper.java` | Entity <-> DTO mapping |
| Controller | `<Entity>Controller.java` | REST endpoints with method-level security |

Built-in auth core (emitted for every backend project): `User` / `Role` /
`RefreshToken` entities, `AuthController` (`/api/auth/*`), JWT filter, `JwtService`,
`AccessGuard`, exception handling, and `ExcelExporter`.

### Frontend (per entity)

* `entities-registry.ts` — generated from the schemas
* `EntityCrud.tsx` — shared list + form harness calling `/api/<urlPath>`
* Auth context, login page, protected routes, dashboard layout, sidebar
* Template-pack driven UI (`.spack` ZIP) — fully decoupled from the generator

## 3. Security specifications

Security is a first-class concern, not an afterthought.

### Security levels (`securityLevel`)

| Level | Protected operations |
|-------|----------------------|
| `low` | Consultation (read) only |
| `medium` | Consultation, create (add), update |
| `high` | Consultation, create, update, delete, export |

Every mutation endpoint is guarded with `@PreAuthorize` when
`features.security` is enabled; when disabled no `@PreAuthorize` is emitted.
Permission codes follow `<permissionPrefix>_<ENTITY>` (e.g. `ADMIN_USER`) and are
seeded into bootstrap data.

### Authentication & authorization

* JWT access token + refresh-token rotation flow
* `/api/auth/login`, `/api/auth/refresh`, `/api/auth/logout`, `/api/auth/me`
* Method-level security on controllers (`@PreAuthorize`)
* RBAC with roles and permission codes
* Write-only fields (passwords excluded from responses)
* CORS-aware API, seeded `admin / admin123` account

### Validation

* Bean validation on required/unique/length/minLength/maxLength/email fields
* Human-readable `errorMessage` per required field
* Frontend typed controls and relation selects driven by schema metadata

## 4. Input model (JSON schema)

Each entity lives in its own `*.json` file shaped as `{ "entity": { ... } }`.
Files are read in alphabetical order (also the generation order, important for
relation targets).

Key entity properties:

* `module`, `name`, `tableName`, `idField`, `idColumn`, `urlPath`
* `idType`: `UUID` (`UUID.randomUUID()`), `String` (UUID text), `Long`
  (database `IDENTITY`)
* `securityLevel`: `low` / `medium` / `high`
* `features`: `pagination`, `search`, `filtering`, `export`, `security`,
  `validation`, `auditFields`, `softDelete`, `apiDocumentation`
* `fields[]`: `name`, `javaType` (String/Long/Integer/Boolean/LocalDate/
  LocalDateTime/Double/BigDecimal/UUID), `required`, `unique`, `length`,
  `writeOnly`, `minLength`/`maxLength`/`email`, `errorMessage`
* `manyToOne[]`, `oneToMany[]` (with `mappedBy`), `relationIds[]`,
  `customFinders[]`, `exportColumns[]`

Relation targets must exist in the schema set; `--strict-relations` aborts on a
missing target.

## 5. Template packs (`.spack`)

The frontend is generated entirely from a **template pack** — a single
self-contained `.spack` ZIP describing the exact UI/shape/design:

* project files copied verbatim into the generated client
* Handlebars templates (`*.hbs`) rendered against the entity schemas
* a root `pack.json` manifest (framework, uiLibrary, state, templates)

Bundled packs: `next-tailwind.spack` and `stockpro.spack`. Build your own with
`tools/pack-frontend.js`. This decouples the frontend from the generator: build
a pack once, reuse it everywhere, swap designs without touching generator code.

## 6. CLI & wizard

Interactive wizard (`npm run wizard`) collects the complete application model
(app info, database, build tool, target, features, security, entities, fields,
relations), writes `project.json` + one schema file per entity, then invokes the
generators.

CLI options on `generate.js`: `--force`, `--dry-run`, `--strict-relations`,
`--verbose`, `--help`.

Frontend generation via `generate-frontend.js <schemaDir> <clientRoot>
[--frontend=next] [--frontend-template=<file.spack>] [--force] [--dry-run]`.

Piped/non-interactive input is supported: `node cli.js < answers.txt`.
Flags `--run` / `--skip-run` control whether the generated app is launched.

## 7. Generated application structure (`target: both`)

```
<output>/
  project.json
  schemas/<NN>-<Entity>.json
  server/                         # Spring Boot backend
    pom.xml
    src/main/java/com/stockpro/
      entity/<module>/<Entity>.java
      entity/security/{User,Role,RefreshToken}.java   # built-in auth core
      dto/<module>/<Entity>DTO.java
      repository/<module>/<Entity>Repository.java
      service/<module>/<Entity>Service.java
      service/<module>/impl/<Entity>ServiceImpl.java
      mapper/<module>/<Entity>Mapper.java
      controller/<module>/<Entity>Controller.java
      controller/auth/AuthController.java
      security/{JwtFilter,JwtService,AccessGuard}.java
      util/ExcelExporter.java
  client/                         # Next.js frontend
    package.json
    next.config.mjs               # /api -> http://localhost:8080
    src/
      lib/entities-registry.ts
      features/shared/EntityCrud.tsx
      features/auth/...
```

## 8. Running the generated app

Backend (needs PostgreSQL):
```bash
cd <output>/server && mvn spring-boot:run        # http://localhost:8080
```
Frontend:
```bash
cd <output>/client && npm install && npm run dev  # http://localhost:3000
```
Login: `admin / admin123`.

Launcher scripts (`dev-run.cmd` / `dev-run.ps1` / `dev-run.sh`) are written into
the output directory to start both servers.

## 9. Verification

```bash
npm test                       # generator test suite (41 Node regression tests)
npm run test-app -- <output>   # verifies a generated application
```
`verify-app.js` checks the manifest vs. generation order, confirms expected Java
files exist, and fails if any backend file still contains an unresolved
Handlebars placeholder.

Example generated backend compiles under Maven (Java 17): ~130 Java source files
for the reference domain (`Product`, `Category`, `Customer`, `User`).

## 10. Tech stack

| Concern | Technology |
|---------|------------|
| Generator runtime | Node.js >= 18 |
| Templating | Handlebars |
| Backend | Spring Boot 3.x, Java 17, Spring Data JPA, Maven |
| Frontend | Next.js 14 (App Router), TypeScript, Tailwind, Zustand, TanStack Query |
| Auth | JWT + refresh tokens |
| Database | PostgreSQL (configurable: MySQL, H2, Oracle) |
| Diagrams / docs | UML class & sequence diagrams, relational model, architecture flow |

## 11. Repository contents

* `stockpro-backend-generator/` — the generator engine (CLI, wizards, Handlebars
  templates, `.spack` packs, tests, tools)
* `stockpro/` — an example generated application (backend + frontend)
* `output/`, `tmp/` — generation outputs and report tooling
* `*.png`, `*.jfif` — UML class / sequence diagrams, relational model, admin
  module screenshots, architecture flow
* `stockpro-report.pdf`, `stockpro-report-overleaf.zip` — project report

## 12. License

ISC
