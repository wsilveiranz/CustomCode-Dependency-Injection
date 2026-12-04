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

**The package reference is the workaround used in this sample for an issue encountered with a direct project reference.** Keep this dependency as a `PackageReference` rather than replacing it with a `ProjectReference` to `FourthCoffeeOrder.csproj`.

Logic Apps Standard uses a specialized Functions host and an isolated .NET worker, so dependency loading involves the Functions hosting and worker layer, not just dependency injection. The [Microsoft .NET 8 custom-code announcement](https://techcommunity.microsoft.com/blog/integrationsonazureblog/announcing-general-availability-azure-logic-apps-standard-custom-code-with-net-8/4421882) describes loading custom-code dependencies in a separate assembly context to reduce conflicts with the worker host, with exceptions for shared abstractions.

Related reports describe dependency-loading failures in .NET 8 local functions. A [Microsoft Q&A post](https://learn.microsoft.com/en-us/answers/questions/2007073/azure-logic-app-standard-with-custom-code-doesnt-i) reports missing assemblies from both referenced projects and NuGet packages. [Azure/logicapps#1146](https://github.com/Azure/logicapps/issues/1146) reports unresolved transitive NuGet dependencies during local debugging and was closed for inactivity.

These reports do not establish the cause or affected versions for this sample, or confirm that switching to NuGet fixes every dependency-loading issue.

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
