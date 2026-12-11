# Building from source

```sh
dotnet build -c Release
dotnet test -c Release
tools/aot-check.sh        # NativeAOT publishes; needs a native toolchain (clang or gcc)
```

Build output goes to `artifacts/` (ignored). Set `ArtifactsPath` to put it elsewhere.

## Repository layout

| Path | What it holds |
|---|---|
| `src/` | The packages (see the README). In the core, `JsonRpc`, `Sse`, `Http`, `OAuth` and `Jose` are the base layer and hold no protocol types. |
| `docs/` | Notes on [HTTP limits](http-limits.md), the [HTTP client](http-client.md), [tool schemas](tool-schemas.md), [stores](stores.md), [adapters](adapters.md) and the pages linked from the README |
| `samples/` | Small programs for each way of using the library, with tests ([samples/README.md](../samples/README.md)) |
| `tests/` | Unit tests, the sample tests and the NativeAOT smoke programs |
| `templates/` | The `dotnet new` template pack |
| `conformance/`, `interop/`, `bench/`, `fuzz/` | Runners for the protocol's conformance suite, an interop matrix against other SDKs and servers, benchmarks and fuzz targets |
| `tools/` | `aot-check.sh`: publishes core, a stdio server, an HTTP server and the CLI with NativeAOT and runs them |

