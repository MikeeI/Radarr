# Repository Guidelines

## Project Overview

Radarr is a self-hosted movie collection manager and PVR for Usenet and BitTorrent users.
The repository combines a .NET 8 backend, an ASP.NET Core API and host, and a React/TypeScript frontend.
It targets Windows, Linux, macOS, and Raspberry Pi-class Linux systems.

## Architecture & Data Flow

- Process startup begins in `src/NzbDrone.Console/ConsoleApp.cs` or `src/NzbDrone/WindowsApp.cs`.
- `src/NzbDrone.Host/Bootstrap.cs` selects service, interactive, or utility mode and builds a DryIoc generic host.
- `src/NzbDrone.Host/Startup.cs` owns middleware, API authentication, MVC, SignalR, databases, and startup events.
- API controllers in `src/Radarr.Api.V3/` map resources to models and delegate to `src/NzbDrone.Core/` services.
- Core services coordinate repositories, configuration, and events; repository subclasses use Dapper through `IDatabase`.
- Mutation services publish typed events through `EventAggregator`; handlers update dependent state and notifications.
- Scheduled work flows through `Scheduler`, `CommandQueueManager`, and workers that resolve `IExecute<TCommand>`.
- `frontend/src/bootstrap.tsx` creates the React root, browser history, and Redux store.
- `frontend/src/App/App.tsx` composes TanStack Query, Redux, connected routing, theme handling, and feature routes.
- Frontend state uses Redux actions, reducers, and selectors under `frontend/src/Store/`, plus typed hooks and React Query.

## Key Directories

- `src/NzbDrone.Core/`: domain features, services, repositories, datastore, messaging, jobs, and integrations.
- `src/Radarr.Api.V3/`: versioned API controllers, resources, validators, and resource/model mappings by feature.
- `src/Radarr.Http/`: shared REST bases, authentication, middleware, error handling, and frontend serving.
- `src/NzbDrone.Host/`: dependency composition, ASP.NET Core startup, lifecycle, and hosting.
- `src/NzbDrone.Common/`: cross-platform filesystem, environment, logging, HTTP, and composition abstractions.
- `src/NzbDrone.*.Test/` and `src/Radarr.*.Test/`: unit, integration, platform, and browser tests.
- `frontend/src/`: React features, reusable components, Redux state, selectors, hooks, styles, and TypeScript types.
- `frontend/build/`: webpack configuration; compiled UI assets are written to `_output/UI`.
- `src/Targets/`: shared MSBuild publish and runtime-copy targets.
- `distribution/`: platform packaging and installer definitions.

## Development Commands

Use repository-owned Yarn and shell entry points rather than substituting another package manager.

```bash
# Tool setup and frontend dependencies
corepack enable
yarn install

# Frontend development, production build, and static checks
yarn start
yarn build
yarn lint
yarn stylelint-linux       # use stylelint-windows on Windows

# Debug backend publish for local development
dotnet clean src/Radarr.sln -c Debug
dotnet msbuild -restore src/Radarr.sln \
  -p:Configuration=Debug -p:Platform=Posix -t:PublishAllRids
./_output/net8.0/Radarr

# Scoped release build or full build/package/lint pipeline
./build.sh --backend
./build.sh --frontend
./build.sh --lint
./build.sh
```

`build.sh` without flags runs backend, frontend, packaging, and lint stages.
It cleans generated output.
Version and extra-platform options can mutate tracked metadata, so inspect those code paths before use.

## Code Conventions & Common Patterns

- Follow `.editorconfig`: C# uses four spaces; JavaScript, TypeScript, CSS, and JSON use two spaces.
- C# builds enforce code style and treat warnings as errors through `src/Directory.Build.props`.
- Prefer feature-local service and repository interface/implementation pairs, models, events, and handlers.
- Use constructor injection and existing interfaces.
- Assembly scanning registers interfaces as singletons and concrete classes as transients.
- Keep controllers thin: validate, map resources to models, delegate to Core, and map results back.
- Publish typed events after successful domain mutations rather than coupling features directly.
- Let REST bases and `RadarrErrorPipeline` translate expected API errors instead of catching them in controllers.
- Keep most Core service and controller flows synchronous.
- Use established command or `IHandleAsync<T>` infrastructure only for genuine background work.
- Frontend code is a deliberate JavaScript-to-TypeScript mix.
- Do not rewrite adjacent JavaScript solely to modernize it; follow nearby `.ts`/`.tsx` patterns for new code.
- Extend existing Redux actions, reducers, selectors, middleware, and `AppState`; do not add a parallel store.
- Use local React state for local UI state and React Query where the surrounding feature already uses it.
- Test fixtures are public, named `*Fixture`, and use snake_case behavior names such as `should_update_movie`.
- Do not edit generated `*.css.d.ts` files or `src/Radarr.Api.V3/openapi.json` by hand.

## Important Files

- `src/Radarr.sln`: backend solution and project graph.
- `src/Directory.Build.props`: target frameworks, runtimes, warnings, shared dependencies, and output paths.
- `global.json`: authoritative .NET SDK pin.
- `package.json` and `yarn.lock`: frontend dependencies, scripts, and Node/Yarn pins.
- `frontend/tsconfig.json`: strict no-emit TypeScript contract.
- `frontend/src/bootstrap.tsx`: browser entry point.
- `src/NzbDrone.Host/Bootstrap.cs`: process mode and dependency-composition root.
- `src/NzbDrone.Host/Startup.cs`: application and HTTP pipeline composition root.
- `src/NzbDrone.Core/Datastore/BasicRepository.cs`: shared persistence behavior.
- `src/NzbDrone.Core/Messaging/Events/EventAggregator.cs`: typed event dispatch.
- `src/NzbDrone.Core/Messaging/Commands/CommandExecutor.cs`: background command execution.
- `build.sh`, `test.sh`, and `docs.sh`: build/package, test, and OpenAPI generation entry points.

## Runtime/Tooling Preferences

- Use .NET SDK `8.0.421` from `global.json`; current project targets are `net8.0`.
- Use Node `20.11.1` and Yarn `1.22.19` from the `package.json` Volta block.
- `CONTRIBUTING.md` still contains stale .NET 6 wording; current manifests, scripts, and SDK pins take precedence.
- Yarn is the repository package manager because `yarn.lock`, `.yarnrc`, build scripts, and CI own that workflow.
- Outputs are `_output/`, `_tests/`, `_artifacts/`, and `_temp/` for builds, tests, packages, and intermediates.
- The development server uses port `7878`; `.devcontainer/` provides a .NET 8 and Node 20 environment.
- NuGet sources are explicitly controlled by `src/NuGet.config`; do not replace or bypass them casually.

## Testing & QA

Backend tests use NUnit, Moq, AutoMoqer, FluentAssertions, NBuilder, and Coverlet.
Shared setup is in `src/NzbDrone.Test.Common/TestBase.cs`.
Core tests derive from `CoreTest<T>`; database tests derive from `DbTest<T>`.

```bash
# Build test assemblies first, then run repository category filters
./test.sh Linux Unit Test
./test.sh Linux Unit Coverage
./test.sh Linux Integration Test
./test.sh Linux Automation Test

# Focus a project or fixture during iteration
dotnet test src/NzbDrone.Core.Test/Radarr.Core.Test.csproj \
  --filter 'FullyQualifiedName~MovieServiceTests'
```

- Script platforms are `Windows`, `Linux`, and `Mac`; types are `Unit`, `Integration`/`int`, and `Automation`.
- `ManualTest` is always excluded, and unit runs exclude integration and automation categories.
- Use `[TestCase]` matrices for parser cases, Moq for collaboration, and FluentAssertions for outcomes.
- Platform-specific fixtures use NUnit platform attributes plus `WindowsOnly()` or `PosixOnly()` guards.
- `CONTRIBUTING.md` expects backend unit tests and at least 80% coverage for new code.
- `test.sh` masks the `dotnet test` exit code and may exit zero after failures.
- Inspect `TestResult.xml` and test output rather than trusting only the shell status.
- Coverage uses `src/coverlet.runsettings` and writes Cobertura data under `CoverageResults/`.
