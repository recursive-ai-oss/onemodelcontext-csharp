# OneModelContext: a .NET SDK for the Model Context Protocol®

[Website](https://recursiveai.org/onemodelcontext/) · [Docs](https://recursiveai.org/onemodelcontext/docs/) · [Cookbook](https://recursiveai.org/onemodelcontext/cookbook/)

**Build MCP servers and clients in .NET with one API for every published protocol
revision (2024-11-05, 2025-03-26, 2025-06-18, 2025-11-25 and the stateless
2026-07-28), in a core package that depends on nothing beyond .NET and runs
under NativeAOT.** It passes every protocol scenario of the MCP conformance
suite, as server and as client, and brings OAuth 2.1 authorization with it, down to an
embedded authorization server.

A server answers old and new clients on one stdio stream or HTTP
endpoint, and a client negotiates the revision per server, while your code
is written once against the current semantics. Pick it when you publish
with NativeAOT or trimming, talk to servers and clients of different
revisions, or need authorization done in-process.

[![NuGet](https://img.shields.io/nuget/v/RecursiveAI.OneModelContext)](https://www.nuget.org/packages/RecursiveAI.OneModelContext)
[![.NET 10](https://img.shields.io/badge/.NET-10.0-512BD4)](#install)
[![License](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue)](#license)

## A server and a client

```csharp
using RecursiveAI.OneModelContext;

await ModelContext.ServeAsync(new WeatherTools());   // stdio; ServeHttpAsync serves Streamable HTTP

public partial class WeatherTools
{
    /// <summary>Gets the forecast for a city.</summary>
    /// <param name="city">The city name.</param>
    [Tool(ReadOnly = true)]
    public string Forecast(string city) => $"Sunny in {city}, 22 °C";
}
```

A source generator writes each tool's JSON Schema 2020-12 from the
signature and the doc comments, and an invoker that needs no reflection.
Any MCP client can now call `forecast`. The client side, here against the
reference filesystem server (which needs Node.js for `npx`):

```csharp
using RecursiveAI.OneModelContext;

await using var client = await ModelContext.ConnectAsync("npx -y @modelcontextprotocol/server-filesystem .");
var tools = await client.ListToolsAsync();
var result = await client.CallToolAsync("read_file", new { path = "README.md" });
Console.WriteLine(result.Text);
```

The object-argument call uses reflection and is not trim- or NativeAOT-safe.
For AOT, pass your arguments record with its source-generated
`JsonTypeInfo`: `client.CallToolAsync("read_file", new ReadFileArguments("README.md"), argumentsJsonTypeInfo)`.
More in [`samples/`](samples/README.md), from a [complete indexed search
server](samples/IndexedSearch) to a protected HTTP server.

## Install

```sh
dotnet add package RecursiveAI.OneModelContext
dotnet new install RecursiveAI.OneModelContext.Templates   # optional: dotnet new onemodelcontext-server
```

The namespace is `RecursiveAI.OneModelContext`. Target framework `net10.0`.

## What it does

- **Both protocol eras, one API.** The stateless 2026-07-28 revision first, and one legacy codec for 2024-11-05 through 2025-11-25. A
  client negotiates the era per server; a server answers both on one stdio stream or endpoint. Your code is written against the modern
  semantics and the era is a codec detail.
- **Transports.** [stdio and any duplex `Stream`](docs/stdio.md); Streamable HTTP as a client, as a host-agnostic server core, on a small built-in HTTP/1.1
  listener (loopback by default) and on ASP.NET Core with `MapModelContext`; the deprecated HTTP+SSE transport as a client fallback.
- **Tools, resources and prompts**, declared with attributes or registered while the server runs, with `RequestContext` for cancellation,
  progress, user confirmation and elicitation. A handler that asks for input behaves the same on both eras ([multi-round-trip](docs/multi-round-trip.md)).
- **Authorization.** A resource server (protected resource metadata, challenges, step-up, audience checks; JWT/JWKS, introspection,
  static-token and delegate validators), a full OAuth 2.1 client, Client Credentials and Enterprise-Managed Authorization, and an embedded
  `AuthorizationServer` whose login and consent stay with the host. See [resource-server](docs/resource-server.md),
  [oauth-client](docs/oauth-client.md) and [authorization-server](docs/authorization-server.md).
- **Extensions.** A public extension mechanism, MCP Apps, and Tasks, Skills and Server Cards, which are `[Experimental]` until their
  specifications are stable. See [extensions](docs/extensions.md).
- **Sampling, Roots and Logging** are implemented and marked `[Obsolete]` (diagnostic IDs `OMC0001`-`OMC0003`), following the revision that deprecates them.
- **Observability.** An `ActivitySource` and `Meter` named `RecursiveAI.OneModelContext`, a diagnostics event stream and a per-call audit hook.
- **Safe by default.** Every size, depth and time limit is a documented default on a public option ([limits](docs/http-limits.md)).
- **A command line tool** (`onemodelcontext inspect | call | read | prompt | login | logout | proxy`) and `dotnet new` templates.

## Packages

All packages share one version.

| Package | Adds | Depends on |
|---|---|---|
| `RecursiveAI.OneModelContext` | Protocol (both eras), client, server, transports, built-in listener, auth, extensions, stores, the `[Tool]` generator | the .NET base class library |
| `RecursiveAI.OneModelContext.AspNetCore` | `MapModelContext`, the authentication handler, authorization server endpoints | ASP.NET Core (framework reference) |
| `RecursiveAI.OneModelContext.Hosting` | `AddContextServer<T>()`, hosted stdio and listener lifetimes, `ILogger` bridge | `Microsoft.Extensions.Hosting.Abstractions` |
| `RecursiveAI.OneModelContext.Extensions.AI` | Tools as `AIFunction`s both ways; Sampling answered by an `IChatClient` | `Microsoft.Extensions.AI.Abstractions` |
| `RecursiveAI.OneModelContext.EntityFrameworkCore` | Authorization, token and task stores on your `DbContext`, for several instances | EF Core and EF Core Relational |
| `RecursiveAI.OneModelContext.OneLite` | The same stores in one embedded database file, for a single host | `RecursiveAI.OneLite` |
| `RecursiveAI.OneModelContext.Cli` | The `onemodelcontext` tool | the core package |
| `RecursiveAI.OneModelContext.Templates` | `dotnet new onemodelcontext-server` and `onemodelcontext-client` | none |

Third-party licenses: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## Where to go

- **Coming from the official C# SDK:** [the task map](docs/coming-from-the-official-sdk.md).
- **Transports:** [stdio and streams](docs/stdio.md), [the HTTP client](docs/http-client.md), [HTTP limits](docs/http-limits.md).
- **Authorization:** [resource server](docs/resource-server.md), [OAuth client](docs/oauth-client.md), [authorization server](docs/authorization-server.md), [stores](docs/stores.md).
- **Servers:** [tool schemas](docs/tool-schemas.md), [multi-round-trip handlers](docs/multi-round-trip.md), [extensions](docs/extensions.md), [adapters](docs/adapters.md).
- **Evidence:** [conformance results](conformance/README.md), [interop harness](interop/README.md), [benchmarks](bench/README.md).
- **Building from source:** [docs/building.md](docs/building.md).
- **What changed:** [CHANGELOG.md](CHANGELOG.md).

## License

`MIT OR Apache-2.0`, Copyright (c) 2026 Recursive AI, LLC. See [LICENSE-MIT](LICENSE-MIT) and [LICENSE-APACHE](LICENSE-APACHE).

Model Context Protocol® is a registered trademark of LF Projects, LLC. OneModelContext is an independent project and is not affiliated with or endorsed by LF Projects, LLC or the Model Context Protocol project.
