---
description: Run comprehensive validation of the project to ensure the build, tests, formatting, and a local smoke test all pass.
---

Run comprehensive validation of the Data Dictionary solution to ensure the build,
tests, analyzers/formatting, and a local server smoke test are all working correctly.

Environment: Windows + PowerShell, .NET 8 (`net8.0`). Tests run against
`FakeSchemaIntrospector` — no live SQL Server required.

Execute the following steps in sequence and report results.

## 1. Build

```powershell
dotnet build DataDictionary.sln -warnaserror
```

**Expected:** "Build succeeded" with 0 errors and 0 warnings. `Nullable` is enabled
across the projects, so nullability and analyzer warnings act as the type-checking
gate; `-warnaserror` makes any warning fail the step.

## 2. Test Suite

```powershell
dotnet test DataDictionary.sln
```

**Expected:** All xUnit tests pass (0 failed, 0 errored). These run `Core` against
`FakeSchemaIntrospector`; no DB connection or user secrets are needed.

To run a single test or class while diagnosing a failure:

```powershell
dotnet test --filter "FullyQualifiedName~<Name>"
```

## 3. Formatting & Analyzers

```powershell
dotnet format DataDictionary.sln --verify-no-changes
```

**Expected:** Exits 0 with no changes required. If it reports changes, run
`dotnet format DataDictionary.sln` to apply them, then re-verify.

## 4. Local Server Smoke Test

Start the web app in the background (http profile listens on `http://localhost:5039`):

```powershell
$server = Start-Process dotnet -ArgumentList 'run','--project','src/DataDictionary.Web','--launch-profile','http' -PassThru
```

Wait for startup, then check the home page responds:

```powershell
Start-Sleep -Seconds 8
try {
  $r = Invoke-WebRequest -Uri 'http://localhost:5039/' -UseBasicParsing
  "HTTP Status: $($r.StatusCode)"
} catch {
  "Request failed: $($_.Exception.Message)"
}
```

**Expected:** HTTP Status: 200, and the response body lists the connections from
config (the home page).

Stop the server:

```powershell
if ($server) { Stop-Process -Id $server.Id -Force -ErrorAction SilentlyContinue }
```

> Note: the app creates its SQLite annotation store via `EnsureCreated` on first run.
> A first-run smoke test that writes a `<data-dictionary>.db` SQLite file is expected
> and harmless.

## 5. Summary Report

After all validations complete, provide a summary report with:

- Build status (errors / warnings)
- Total tests passed / failed
- Formatting & analyzer status
- Local server smoke-test status
- Any errors or warnings encountered
- Overall health assessment (PASS/FAIL)

**Format the report clearly with sections and status indicators (✅/❌).**
