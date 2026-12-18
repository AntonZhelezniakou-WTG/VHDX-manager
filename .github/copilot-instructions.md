# VHDX Manager — Copilot instructions

Windows-only .NET 10 tool that manages `.vhdx` virtual disks. A privileged Windows
Service (`VhdxManager.Service`) performs all VHDX operations and exposes them
over gRPC on a local named pipe; an unprivileged CLI (`vhmgr`) is the user
surface. See `README.md` for the full overview.

## Build / test / run

```powershell
dotnet build VhdxManager.slnx
dotnet test  VhdxManager.slnx                                   # unit tests, no admin
dotnet test  VhdxManager.slnx --filter "Category=Integration"   # needs admin + real VHDX
dotnet test  tests\VhdxManager.E2E.Tests\VhdxManager.E2E.Tests.csproj --filter "Category=E2E"
dotnet test  VhdxManager.slnx --filter "FullyQualifiedName~MyTestName"   # single test
```

The MSI is **not** in `VhdxManager.slnx`; build it separately:

```powershell
dotnet publish src\VhdxManager.Service -c Release -r win-x64 --self-contained false -o publish\service
dotnet publish src\VhdxManager.Cli     -c Release -r win-x64 --self-contained false -o publish\cli
dotnet build   installer\VhdxManager.Installer.wixproj -c Release -p:Version=1.0.0
```

Common targets are also wrapped in `build.release.cmd`.

## Architecture (the parts you must keep in your head)

- **Four projects under `src/`**: `Contracts` (proto + `ServiceConstants`),
  `Service` (Windows Service, gRPC server, all P/Invoke), `Client` (typed
  async wrapper over the gRPC channel), `Cli` (`vhmgr`, System.CommandLine +
  Spectre.Console).
- **Wire protocol**: gRPC/HTTP2 over a Windows named pipe
  `\\.\pipe\VhdxManagerService`. Pipe ACLs grant `BUILTIN\Users`;
  `TokenImpersonationLevel.Anonymous` blocks privilege escalation from the
  client. Don't introduce TCP, HTTP, or shared-memory transports.
- **VHDX I/O**: direct Win32 VirtDisk API via **CsWin32** source-generated
  P/Invoke (`src/VhdxManager.Service/Native/`). Do **not** add a dependency on
  Hyper-V PowerShell cmdlets or the Hyper-V role — the service must work on
  SKUs where Hyper-V is unavailable.
- **Mount lifetime**: attaches use `ATTACH_VIRTUAL_DISK_FLAG_PERMANENT_LIFETIME`
  so mounts survive a service restart. The set of live mounts is persisted in
  `%ProgramData%\VhdxManager\state.json` and reconciled on startup
  (`State/JsonStateStore`).
- **Differencing-disk model** (central to every verb): one immutable parent
  VHDX, multiple children. Modifying the parent (`publish`) detaches all
  children, merges the overlay, and recreates children from the new baseline.
- **Path safety**: every request goes through `Security/PathValidator` against
  the `AllowedParentPaths` / `AllowedMountBasePaths` / `AllowedChildBasePaths`
  allow-lists from `appsettings.json`. New service RPCs that take a path must
  use the validator.

## Conventions

- Target framework, nullable, implicit usings, and `win-x64` RID are set
  centrally in `Directory.Build.props` — don't override per-project.
- Package versions are centralised: `<ManagePackageVersionsCentrally>true</…>`.
  Add new packages to `Directory.Packages.props`, then reference without a
  `Version=` attribute in the csproj.
- C# style (`.editorconfig`): **tabs** (width 4), CRLF, file-scoped namespaces,
  `using` directives **outside** the namespace. Same tab style for
  `csproj/props/proto/json`.
- Tests use **NUnit + NSubstitute + FluentAssertions**. Tag integration tests
  with `[Category("Integration")]`; the default `dotnet test` run must stay
  admin-free.
- E2E tests (`tests/VhdxManager.E2E.Tests`) drive a real Hyper-V VM and call
  `Assert.Ignore` (not Fail) when prerequisites are missing — preserve that so
  unconfigured machines see *Skipped*, not *Failed*. The CLI is non-interactive
  in E2E: always pass `--mount ""` when no mount is wanted and
  `--add-defender-exclusion false` on state-mutating verbs, otherwise the CLI
  blocks on a Spectre/`InteractivePrompt` prompt against a redirected stdin.
- Logging is **Serilog**: file sink at `%ProgramData%\VhdxManager\logs\` (30-day
  rolling) + Windows Event Log (source `VhdxManager`, warnings and above) +
  Console when interactive. Use structured logging (`{Property}` placeholders),
  not string interpolation.
- CLI **exit codes** are part of the contract: `0` success, `1` operational
  failure, `2` service unreachable, `3` timeout. Keep them stable.
- The WiX installer layout is mirrored by `Installer_Tests` — when you add a
  component to `installer/*.wxs`, update the expected-paths table in
  `tests/VhdxManager.E2E.Tests/README.md` and the corresponding assertion.
- Releases are tag-driven: pushing `vX.Y.Z` runs `.github/workflows/release.yml`
  which builds, signs (if `CODESIGN_PFX_*` secrets are set), and publishes the
  MSI. Manual workflow dispatch produces a draft release for dry-runs.
