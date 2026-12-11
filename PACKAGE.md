# OneModelContext: a .NET SDK for the Model Context Protocol®

**Build MCP servers and clients in .NET with one API for every published protocol revision (2024-11-05, 2025-03-26, 2025-06-18, 2025-11-25 and the stateless 2026-07-28), in a core package that depends on nothing beyond .NET and runs under NativeAOT.** It passes every protocol scenario of the MCP conformance suite, as server and as client, and brings OAuth 2.1 authorization with it, down to an embedded authorization server. Targets .NET 10.

```sh
dotnet add package RecursiveAI.OneModelContext
```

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

A source generator writes each tool's JSON Schema from the signature and doc comments. Connecting as a client is `await ModelContext.ConnectAsync("npx -y @modelcontextprotocol/server-filesystem .")`, then `ListToolsAsync` and `CallToolAsync`.

- stdio, any duplex `Stream`, Streamable HTTP (client, host-agnostic server core, a small built-in listener) and, in `.AspNetCore`, `MapModelContext`.
- Tools, resources and prompts declared with `[Tool]`, `[Resource]` and `[Prompt]`, or registered while a server runs.
- A resource server, an OAuth 2.1 client and an embedded authorization server; MCP Apps, and Tasks, Skills and Server Cards as experimental extensions.
- Bounded by default: message size, nesting depth, concurrent requests and waits all have documented limits.

README and documentation: https://github.com/recursive-ai-oss/onemodelcontext-csharp#readme. Coming from the official C# SDK: https://github.com/recursive-ai-oss/onemodelcontext-csharp/blob/main/docs/coming-from-the-official-sdk.md

License: `MIT OR Apache-2.0`, Copyright (c) 2026 Recursive AI, LLC.

Model Context Protocol® is a registered trademark of LF Projects, LLC. OneModelContext is an independent project and is not affiliated with or endorsed by LF Projects, LLC or the Model Context Protocol project.
