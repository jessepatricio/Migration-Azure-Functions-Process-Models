# Azure Functions Process Models

_Understanding the difference between In-Process and Isolated Worker Process_

---

## 🏠 In-Process Model (Old)

```
+-------------------------------+
| Azure Functions Runtime (.NET 6) |
|-------------------------------|
|      Your Function Code        |
+-------------------------------+
      Same Process & Memory Space
```

**Example: Program.cs (In-Process)**
```csharp
[FunctionName("HttpExample")]
public static async Task<IActionResult> Run(
    [HttpTrigger(AuthorizationLevel.Function, "get", "post")] HttpRequest req,
    ILogger log)
{
    return new OkObjectResult("Hello World!");
}
```

**Pros**
- ✓ Slightly faster startup
- ✓ Rich binding support
- ✓ Direct access to runtime

**Cons**
- ✗ Limited to .NET 6 LTS only
- ✗ Dependency conflicts
- ✗ Less flexibility
- ✗ Being deprecated Nov 2026

---

## 🔒 Isolated Process Model (New)

```
+-----------------------------+
| Azure Functions Host Process |
+-----------------------------+
            ⬇️ IPC Communication ⬇️
+-----------------------------+
|   Worker Process (.NET 8+)  |
+-----------------------------+
|     Your Function Code      |
+-----------------------------+
```

**Example: Program.cs (Isolated)**
```csharp
var host = new HostBuilder()
    .ConfigureFunctionsWorkerDefaults()
    .Build();

[Function("HttpExample")]
public HttpResponseData Run(
    [HttpTrigger(AuthorizationLevel.Function, "get", "post")] HttpRequestData req)
{
    var response = req.CreateResponse(HttpStatusCode.OK);
    response.WriteString("Hello World!");
    return response;
}
```

**Pros**
- ✓ Supports latest .NET versions
- ✓ Full control over dependencies
- ✓ Standard .NET DI patterns
- ✓ Middleware support
- ✓ Future-proof

**Cons**
- ✗ Slightly slower cold starts
- ✗ Different binding models
- ✗ Migration effort required

---

> ⚠️ **Important:** In-Process support ends November 10, 2026. Migrate to Isolated Process now!

---

# Isolated Process Model Deep Dive

The Isolated Worker Process model for Azure Functions provides a modern, flexible, and decoupled approach to building serverless applications on .NET. Here’s a deeper look at its architecture, features, and migration considerations:

## Architecture Overview

- **Host Process**: Runs the Azure Functions runtime, handling triggers, scaling, and communication.
- **Worker Process**: Runs your .NET code in a separate process, communicating with the host via gRPC (Inter-Process Communication).
- **Decoupling**: Your function app is not loaded into the host process, avoiding dependency conflicts and allowing independent updates.

```
+-----------------------------+
| Azure Functions Host Process |
+-----------------------------+
            ⬇️ gRPC / IPC ⬇️
+-----------------------------+
|   Worker Process (.NET 8+)  |
+-----------------------------+
|     Your Function Code      |
+-----------------------------+
```

## Key Features

- **Supports Latest .NET**: Use .NET 7, .NET 8, and future versions as soon as they’re available.
- **Dependency Isolation**: No more conflicts with Azure Functions runtime dependencies.
- **Standard .NET Patterns**: Full support for dependency injection, middleware, and modern .NET APIs.
- **Custom Middleware**: Add cross-cutting concerns (logging, auth, etc.) using standard middleware.
- **Flexible Startup**: Configure services and app behavior in `Program.cs` just like ASP.NET Core.

## Example: Minimal Startup

```csharp
var host = new HostBuilder()
    .ConfigureFunctionsWorkerDefaults(worker =>
    {
        worker.UseMiddleware<MyCustomMiddleware>();
    })
    .ConfigureServices(services =>
    {
        services.AddSingleton<IMyService, MyService>();
    })
    .Build();

host.Run();
```

## Migration Considerations

- **Bindings**: Some bindings differ from in-process; check [Azure docs](https://learn.microsoft.com/azure/azure-functions/dotnet-isolated-process-guide) for supported features.
- **Cold Start**: Slightly slower than in-process due to process isolation, but benefits outweigh this for most scenarios.
- **Code Changes**: Update function signatures and use `HttpRequestData`/`HttpResponseData` instead of `HttpRequest`/`IActionResult`.

## Resources
- [Azure Functions .NET Isolated Worker Guide](https://learn.microsoft.com/azure/azure-functions/dotnet-isolated-process-guide)
- [Migration Guide](https://learn.microsoft.com/azure/azure-functions/dotnet-migration-class-library)

---
