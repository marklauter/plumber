[![.NET Tests](https://github.com/msl-armory/plumber/actions/workflows/dotnet.tests.yml/badge.svg)](https://github.com/msl-armory/plumber/actions/workflows/dotnet.tests.yml)
[![.NET Publish](https://github.com/msl-armory/plumber/actions/workflows/dotnet.publish.yml/badge.svg?event=release)](https://github.com/msl-armory/plumber/actions/workflows/dotnet.publish.yml)
[![NuGet](https://img.shields.io/nuget/v/MSL.Plumber.Pipeline?logo=nuget)](https://www.nuget.org/packages/MSL.Plumber.Pipeline/)
[![Nuget](https://img.shields.io/badge/.NET-10.0-blue)](https://dotnet.microsoft.com/en-us/download/dotnet/10.0/)

![MSL Armory](https://raw.githubusercontent.com/msl-armory/plumber/main/images/msl.armory.small.png "MSL Armory")

# Plumber

*Another weapon from the MSL Armory*

Middleware pipelines for host-free .NET projects. Plumber brings the ASP.NET Core middleware model — a request, a response, and a chain of steps with dependency injection and configuration — to .NET projects that run without a host: console apps, AWS Lambdas, Azure Functions, queue consumers, file processors, and similar workloads.

The [wiki](https://github.com/msl-armory/plumber/wiki) is the full documentation: concepts, a tutorial, per-type reference, and deployment recipes.

## Packages

- **`MSL.Plumber.Pipeline`** — the core builder, handler, middleware, and request context. See [Pipeline](https://github.com/msl-armory/plumber/wiki/Building-A-Pipeline).
- **`MSL.Plumber.Pipeline.Testing`** — `PlumberApplicationFactory` for exercising a real pipeline in tests. See [Testing](https://github.com/msl-armory/plumber/wiki/Testing).
- **`MSL.Plumber.Serilog.Extensions`** — per-request Serilog request logging. See [Serilog Extensions](https://github.com/msl-armory/plumber/wiki/Serilog-Extensions).
- **`MSL.Plumber.Diagnostics`** — per-request OpenTelemetry tracing and metrics middleware. See [Diagnostics](https://github.com/msl-armory/plumber/wiki/Diagnostics).

## Install

```bash
dotnet add package MSL.Plumber.Pipeline
```

Plumber targets .NET 10.

## Hello, World

```csharp
using Plumber;

using var handler = RequestHandlerBuilder
    .Create<string, string>()
    .Build();

handler.Use((context, next) =>
{
    context.Response = $"Hello, {context.Request}!";
    return next(context);
});

var greeting = await handler.InvokeAsync("World");
Console.WriteLine(greeting); // Hello, World!
```

A Plumber application has four pieces: a builder, the handler it builds, one or more middleware, and an `InvokeAsync` call. Each invocation gets its own dependency injection scope and cancellation token.

## Where to go next

- **New to middleware pipelines?** Start with [Concepts](https://github.com/msl-armory/plumber/wiki/Concepts), then the [Tutorial](https://github.com/msl-armory/plumber/wiki/Tutorial).
- **Know the shape already?** Jump into [Building a pipeline](https://github.com/msl-armory/plumber/wiki/Building-A-Pipeline), [Middleware](https://github.com/msl-armory/plumber/wiki/Middleware), and [Request lifecycle](https://github.com/msl-armory/plumber/wiki/Request-Lifecycle).
- **Looking for a specific scenario?** Browse the recipes — AWS Lambda, Azure Functions, queue consumers, webhooks, and more — from the [wiki home](https://github.com/msl-armory/plumber/wiki).
- **Migrating from an earlier version?** See [Migration](https://github.com/msl-armory/plumber/wiki/Migration). v5 makes no breaking changes; v4 and v3 are covered with before-and-after examples.

---
[Repository](https://github.com/msl-armory/plumber) · [NuGet — Pipeline](https://www.nuget.org/packages/MSL.Plumber.Pipeline/) · [NuGet — Testing](https://www.nuget.org/packages/MSL.Plumber.Pipeline.Testing/) · [MIT License](https://github.com/msl-armory/plumber/blob/main/LICENSE) · [Report an issue](https://github.com/msl-armory/plumber/issues)
