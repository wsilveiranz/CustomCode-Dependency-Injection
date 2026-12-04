# Dependency injection in Logic Apps local functions

This workspace demonstrates how an Azure Logic Apps Standard workflow calls .NET 10 local functions that use dependency injection to consume the Fourth Coffee order services.

## Quick start

### Prerequisites

- Visual Studio Code with the Azure Logic Apps (Standard) and C# extensions.
- .NET 10 SDK.
- The local runtime dependencies installed by the Azure Logic Apps (Standard) extension.
- An Azure Storage connection for local execution, or Azurite running if you use development storage.
- Access to your approved NuGet sources for Microsoft packages. The custom Fourth Coffee package uses the local feed at `C:\dev\.packages`.

Run these commands from the repository root:

```powershell
code .\CustomCode-Dependency-Injection.code-workspace
dotnet build .\FourthCoffeeServices\FourthCoffeeOrder\FourthCoffeeOrder.csproj
dotnet build .\OrderRouter\OrderRouter.csproj
```

Build the services first. Their project generates `FourthCoffee.Orders.Services` version `1.2.0` and copies the package to `C:\dev\.packages` after the `Pack` target completes. `OrderRouter\nuget.config` adds that directory as a package source; keep your approved upstream sources configured for the remaining dependencies. The local feed is for demo purposes only; production workloads should consume the package from an organization-wide NuGet feed, or from nuget.org if it is released as open source.

Building `OrderRouter` also invokes its `Publish` target. `LogicAppFolderToPublish` points to the sibling `LogicApps` folder so the Workflows SDK can publish the custom code for the Logic App.

### Run the workflow

1. Configure `LogicApps\local.settings.json` for your local storage and runtime. Keep credentials out of source control. The custom-code runtime setting is `LOGIC_APPS_CUSTOMCODE_DOTNETVERSION=net10.0`.
2. Start Azurite if you configured development storage.
3. In Visual Studio Code, select **Run/Debug logic app with local function LogicApps** and press **F5**. Wait for the Logic Apps host to start before sending a request.
4. Open the `receive-order` workflow in the designer and copy the HTTP request trigger's callback URL.
5. Replace `REPLACE_WITH_WORKFLOW_TRIGGER_URL` in `Test-Dependency-Injection.http` with that URL. Send the request using the Visual Studio Code REST Client extension, or post the same JSON with your preferred HTTP client.

For the supplied North American VIP order, the functions calculate a total of `100.00`, a discount of `20.00`, and a final total of `80.00`. The routing function returns `Salesforce` and logs the destination.

## Workspace layout

| Path | Purpose |
|---|---|
| `LogicApps` | Logic Apps Standard host configuration and the stateful `receive-order` workflow. |
| `OrderRouter` | Local Functions project containing `OrderRouter`, `CalculateDiscount`, and dependency registration. |
| `FourthCoffeeServices` | Source and package project for `FourthCoffee.Orders.Services`. |
| `Test-Dependency-Injection.http` | Sample HTTP order request. |

## Workflow and dependency flow

```text
HTTP order request
  -> receive-order
     -> OrderRouter(region)
        -> IRoutingService / OrderRoutingService
     -> CalculateDiscount(order)
        -> IDiscountService / DiscountService
     -> Merge the calculated totals into the order
     -> HTTP 200 response
```

The workflow calls both functions using `InvokeFunction` actions, not separate HTTP endpoints. The response includes the original order and calculated totals. Although the workflow calls the routing function, it does not add the destination system to the response.

`StartupConfiguration` registers the service interfaces and implementations as singletons. The Local Functions runtime supplies those services to the `OrderRouter` constructor.

**The services cross the project boundary as a NuGet package, not a project reference.** This is a workaround for a Local Functions issue encountered with project references in this sample. It is not a general restriction of .NET dependency injection. See the [Functions project README](OrderRouter/README.md) for the registration code, constructor injection, and package update steps.

## Configuration and package updates

Both C# projects target `net10.0`. The Functions project currently references `Microsoft.Azure.Workflows.Webjobs.Sdk` version `1.4.1` and `FourthCoffee.Orders.Services` version `1.2.0`.

When you change the services, increment their `PackageVersion`, build the service project, update the Functions project's `PackageReference` to the same version, and rebuild it. Use a new package version rather than overwriting one already restored into NuGet's global package cache.

## Project documentation

- [Local functions and dependency injection](OrderRouter/README.md)
- [Fourth Coffee services](FourthCoffeeServices/README.md)
