# Project: Novel Reader (diploma thesis, WSIiZ)
A cross-platform app for reading web/light novels: chapters, library, ratings, comments,
reports, achievements, notifications and chapter translation (DeepL / LibreTranslate / OpenAI).
Flutter client + NestJS REST API + PostgreSQL on Neon via Prisma.
Next feature: eye-tracking in the reader (see Project notes).

## Stack
- Client: Flutter (Dart SDK ^3.8), `http` for REST, `shared_preferences`, `image_picker`,
  `flutter_localizations` (EN + PL). State: plain `setState` + `ChangeNotifier`
  (`SettingsController`). No Provider/Riverpod/Bloc; don't introduce one without asking.
- Backend: NestJS 11 (Express platform), TypeScript, class-validator DTOs, Passport JWT,
  bcrypt, Swagger at `/api`, Cloudinary for image uploads.
- Database: PostgreSQL on Neon, Prisma 6.
- Tests: Jest + ts-jest (backend unit specs next to the code, `*.spec.ts`), `flutter test` (client).
- Deployment: backend on Render (`https://diploma-kkqq.onrender.com`, free tier, cold start
  30-50 s); DB on Neon.

## Repo structure
- `webnovels_server/` NestJS API
  - `src/<module>/` one folder per feature module: auth, users, novels, comments, library,
    ratings, notifications, achievements, reports, translation, uploads
  - `src/dto/` shared DTOs; `src/prisma/` PrismaService; `src/common/` CloudinaryService
  - `src/translation/adapters/` one adapter per provider, chosen by `TRANSLATOR_PROVIDER`;
    translations are cached in the `ChapterTranslation` table
  - `prisma/schema.prisma`, `prisma/migrations/`
  - `web_admin/index.html` standalone admin panel
- `novel_app/` Flutter client
  - `lib/api/` one `*_api.dart` per backend module (raw `http` calls, Bearer token)
  - `lib/screens/` pages (`novel_reader_page.dart` is the reader), `lib/widgets/` shared widgets
  - `lib/theme/` app + reader themes, `lib/settings/`, `lib/storage/auth_storage.dart`,
    `lib/config/api_config.dart`, `lib/l10n/` translations
- The client talks to the backend over REST only; only the backend touches the database.

## Commands
Backend (run in `webnovels_server/`):
- Install: `npm install`
- Dev (watch): `npm run start:dev`
- Build: `npm run build`
- Test all: `npm test`
- Test one file: `npm test -- novels.service` (Jest rootDir is `src`)
- E2E: `npm run test:e2e`
- Lint: `npm run lint` (runs with `--fix`, so it edits files)
- Format: `npm run format`
- Prisma client: `npx prisma generate`
- Inspect data: `npx prisma studio`

Flutter (run in `novel_app/`):
- Packages: `flutter pub get`
- Run against production API: `flutter run` (default `BASE_URL`)
- Run against local backend (Android emulator): `flutter run --dart-define=BASE_URL=http://10.0.2.2:3000`
- Regenerate translations after editing `.arb` files: `flutter gen-l10n`
- Analyze: `flutter analyze`
- Format: `dart format .`
- Test: `flutter test` / `flutter test test/path_test.dart`

## Backend rules
- Follow the NestJS module pattern: controller (thin) -> service (logic) -> PrismaService.
- Every request body is a class-validator DTO. The global ValidationPipe uses
  `whitelist` + `forbidNonWhitelisted`, so unknown fields return 400. Add new fields to the DTO.
- Protect endpoints with `JwtAuthGuard`; admin-only endpoints also need `@Roles('admin')` + `RolesGuard`.
  Get the user with `@CurrentUser()`.
- Use `select`/`include` deliberately; never return `passwordHash`.
- Avoid N+1 queries; use `include` or batched queries.
- New list endpoints must paginate (`take`/`skip` or cursor).
- New translation providers go in `src/translation/adapters/` behind the adapter interface.
- Secrets come from `.env` (see `.env.example`); never hardcode, log or commit them.
- Add or update `*.spec.ts` tests for new service logic.

## Prisma and Neon rules (important)
- The migrations in `prisma/migrations/` are placeholders ("already applied in DB");
  they do not match `schema.prisma`. Therefore:
  - NEVER run `prisma migrate dev`, `migrate reset`, `db push --force-reset` or anything that
    can drop data. `migrate dev` will detect drift and offer to reset the database.
  - For a schema change: edit `schema.prisma`, show me the change and the SQL
    (`npx prisma migrate diff --from-schema-datasource prisma/schema.prisma --to-schema-datamodel prisma/schema.prisma --script`),
    and wait for my OK before applying anything.
- There is one database: the local `.env` `DATABASE_URL` points at the same Neon database
  the deployed API uses. Treat every write as a write to production. No test data, no
  destructive scripts without asking.
- `DATABASE_URL` is Neon's pooled (`-pooler`) connection. There is no `DIRECT_URL` yet;
  if migration commands fail through the pooler, tell me instead of working around it.
- Neon and Render both sleep when idle: the first request can take 30-50 s. The client
  must show a loading state and handle timeouts/errors, not hang or crash.

## Flutter rules
- Keep the existing architecture: API calls only in `lib/api/`, never directly in widgets.
- State is `setState` / `ChangeNotifier`; keep it that way unless I agree to change it.
- All user-facing strings go in `lib/l10n/app_en.arb` AND `app_pl.arb`, then run `flutter gen-l10n`.
  Use `AppLocalizations.of(context)`.
- Handle loading, empty and error states on every screen (cold starts make these common).
- `novel_reader_page.dart` is already large (~40 KB). Put new reader features in separate
  widgets/files instead of growing it. Avoid rebuilding the whole chapter text on every change.
- Dispose controllers, streams, subscriptions and timers (and any camera controller).
- Keep Dart models consistent with backend responses; update both sides together.
- Use `const` constructors where possible.

## Workflow
- For anything bigger than a small fix, propose a plan first (files, endpoints and tables
  that change) and wait for my OK.
- Work in small steps; after each, summarize what changed and in which files.
- Before saying a task is done: `flutter analyze`, `npm run lint`, `npm test`.
- Don't add dependencies (npm or pub) without asking and explaining why.
- This is a diploma project: briefly explain non-obvious design decisions so I can
  justify them in the thesis.

## Review checklist
Bugs and edge cases, error handling, security (auth guards, roles, DTO validation, secrets),
inefficient Prisma queries, schema changes without a reviewed SQL diff, missing EN/PL strings,
undisposed objects in Flutter, missing tests, unnecessary complexity. List issues by severity.

## Project notes
- Auth: JWT (Passport, `JWT_SECRET`, expires in `JWT_EXPIRES_IN`, default 7d), passwords hashed
  with bcrypt, roles `user` / `admin`. The client stores the token in `shared_preferences`
  (`AuthStorage`) and sends it as `Authorization: Bearer <token>`.
- Images: uploaded through `/uploads` to Cloudinary; `webnovels_server/uploads/` is legacy
  local storage served statically.
- Eye-tracking (in progress): TODO: package/SDK, supported platforms, and how gaze data is used
  in the reader. Rule: raw camera frames never leave the device; only aggregated reading data
  (if any) is sent to the backend. Ask for camera permission with a clear explanation.
- Don't edit generated files: `lib/l10n/app_localizations*.dart` (from `.arb`),
  `webnovels_server/dist/`, platform `GeneratedPluginRegistrant*`, the Prisma client.
- Don't commit or print `webnovels_server/.env`.
- `test/widget_test.dart` is still the Flutter counter template and fails; replace it
  before relying on `flutter test`.
