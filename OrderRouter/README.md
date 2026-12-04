# OrderRouter local functions

This .NET 10 project exposes order routing and discount calculation as local functions for the sibling Logic Apps Standard project.

## Quick start

Run these commands from the repository root:

```powershell
dotnet build .\FourthCoffeeServices\FourthCoffeeOrder\FourthCoffeeOrder.csproj
dotnet build .\OrderRouter\OrderRouter.csproj
```

You need the .NET 10 SDK and approved NuGet sources for the Microsoft dependencies. The first build packs the services and copies the package to `C:\dev\.packages`. This project's `nuget.config` adds that local feed.

The second build also invokes `Publish`. The project sets `LogicAppFolderToPublish` to `..\LogicApps`, which is the target Logic App for the custom-code publication.

Open `CustomCode-Dependency-Injection.code-workspace` and use **Run/Debug logic app with local function LogicApps** to start the host before testing. These functions use `WorkflowActionTrigger`; they are invoked by the workflow, not through individual HTTP endpoints. See the [workspace README](../README.md) for storage setup and the sample request.

## How FourthCoffeeServices is injected

The source lives in `FourthCoffeeServices`, but the assembly, namespace, and NuGet package are named `FourthCoffee.Orders.Services`.

### 1. Reference the service package

`OrderRouter.csproj` consumes the library through NuGet:

```xml
<PackageReference Include="FourthCoffee.Orders.Services" Version="1.2.0"/>
```

### 2. Register the implementations at startup

`StartupConfiguration.cs` implements the Logic Apps `IConfigureStartup` hook from `Microsoft.Azure.Functions.Extensions.Workflows`:

```csharp
public class StartupConfiguration : IConfigureStartup
{
    public void Configure(IServiceCollection services)
    {
        services.AddSingleton<IRoutingService, OrderRoutingService>();
        services.AddSingleton<IDiscountService, DiscountService>();
    }
}
```

The Local Functions runtime uses this hook to configure its service collection. Each registration maps an interface to its concrete implementation. The singleton lifetime reuses each service instance within the worker's service provider, so implementations must remain safe for concurrent workflow calls.

### 3. Receive the services through the constructor

`OrderRouter.cs` declares its dependencies in the constructor:

```csharp
public OrderRouter(
    ILoggerFactory loggerFactory,
    IRoutingService routingService,
    IDiscountService discountService)
{
    this.logger = loggerFactory.CreateLogger<OrderRouter>();
    this.routingService = routingService;
    this.discountService = discountService;
}
```

The runtime creates `OrderRouter` and resolves the interfaces from the registrations above. The function class does not construct the services itself. `OrderRouterRun` calls `routingService.RouteOrderAsync`, and `CalculateDiscountRun` calls `discountService.CalculateDiscountAsync`.

## Why a NuGet package instead of a project reference?

**Keep the service library as a `PackageReference`. Do not replace it with a `ProjectReference` to `FourthCoffeeOrder.csproj`.**

With a direct project reference, the service assembly did not load at runtime. Packaging the library and restoring it through NuGet resolved it. This is a .NET and Azure Functions dependency-resolution issue, not a dependency injection or Logic Apps workflow issue. Local Functions run on the Functions host and .NET worker, so they inherit the same behavior.

This sample uses a local folder feed for demo purposes only. The service project copies the `.nupkg` to the local folder feed at `C:\dev\.packages`, and this project's `nuget.config` adds that folder as a package source:

```xml
<packageSources>
  <add key="local" value="c:\dev\.packages" />
</packageSources>
```

The project then restores it like any other package:

```xml
<PackageReference Include="FourthCoffee.Orders.Services" Version="1.2.0" />
```

For production workloads, publish the package to an organization-wide NuGet feed, such as Azure Artifacts or GitHub Packages. If you release the library as open source, publish it to nuget.org instead. Then replace the `local` source in `nuget.config` with that feed and keep the `PackageReference` unchanged.

### Why the package loads

.NET resolves application assemblies from the `*.deps.json` file that the build generates:

- [Default probing](https://learn.microsoft.com/en-us/dotnet/core/dependency-loading/default-probing) (Microsoft Learn): when a `*.deps.json` file is present, the runtime parses it to build the list of trusted assemblies. `APP_PATHS`, the directory-probing list, is not populated by default. An assembly that is on disk but missing from `deps.json` is not guaranteed to load.
- [FunctionAssemblyLoadContext](https://github.com/Azure/azure-functions-host/blob/fe291a2030a902dadb4db98951a2013851e068ac/src/WebJobs.Script/Description/DotNet/FunctionAssemblyLoadContext.cs) (Azure Functions host source): the host reads `function.deps.json` and tries those runtime assets before it probes the function folder.

A NuGet package is recorded in `deps.json` as a runtime asset. In this project's published `OrderRouter.deps.json`, the service appears as:

```json
"FourthCoffee.Orders.Services/1.2.0": {
  "runtime": {
    "lib/net8.0/FourthCoffee.Orders.Services.dll": { "assemblyVersion": "1.2.0.0" }
  }
}
```

[Stack Overflow 74621556](https://stackoverflow.com/questions/74621556/net-core-why-do-classic-assembly-references-not-get-put-into-the-generated) documents both sides of this behavior. A directly referenced DLL was copied to the output folder but left out of the application's `deps.json`, so it failed to load at runtime. NuGet dependencies of the same library appeared in `deps.json` and loaded. The author reports that packing the DLL into a NuGet package made it work.

### Related failure reports

These reports show the same failure in Azure Functions and Logic Apps custom code. They do not test the NuGet workaround, so treat them as symptoms, not as proof of the fix.

- [Microsoft Q&A 2121173](https://learn.microsoft.com/en-us/answers/questions/2121173/how-to-fix-error-when-publishing-azure-function-wi) - A project reference broke publishing a .NET 8 isolated Functions app. The Microsoft answer says a DLL referenced by path must be copied to the output folder. The author resolved it by restructuring the code into a shared library.
- [Microsoft Q&A 2007073](https://learn.microsoft.com/en-us/answers/questions/2007073/azure-logic-app-standard-with-custom-code-doesnt-i) - Logic Apps custom code fails with "cannot find the assembly" because referenced DLLs are missing from `lib\custom\net8`. The Microsoft answer suggests `CopyLocalLockFileAssemblies`. The author reports the files were copied but the error remained, which is consistent with a resolution problem rather than a missing-file problem.

The sample has not isolated the exact failing step for the project-reference case. Do not treat these sources as proof that every Functions or Local Functions version rejects project references.

### Update the service dependency

1. Change the service code under `FourthCoffeeServices\FourthCoffeeOrder`.
2. Increment `PackageVersion` in `FourthCoffeeOrder.csproj`.
3. Build that project. `GeneratePackageOnBuild` produces the package, and `CopyToLocalNuGetFeed` copies it to `C:\dev\.packages` after `Pack`.
4. Update the version in this project's `PackageReference`.
5. Rebuild this project and restart the Logic Apps host before testing.

Use a new package version for each changed package. Repacking the same version can leave the Functions project using an older copy from NuGet's global package cache.

## Functions

| Function name | Workflow input | Result |
|---|---|---|
| `OrderRouter` | `orderLocation`: region string | Destination system returned by `IRoutingService`. |
| `CalculateDiscount` | `order`: JSON order with `region`, `customerId`, and `orderDetails` | `OrderCost` containing `TotalBeforeDiscount`, `AppliedDiscount`, and `TotalAfterDiscount`. |

`CalculateDiscount` sums each line's `unitPrice * quantity`, gets a discount rate from `IDiscountService`, and subtracts the discount amount from the total.

The `receive-order` workflow passes the request's `region` to `OrderRouter` and the full request body to `CalculateDiscount`. It merges the calculated totals into the original order for the HTTP response. The routing result is logged but is not included in that response.
