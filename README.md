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
