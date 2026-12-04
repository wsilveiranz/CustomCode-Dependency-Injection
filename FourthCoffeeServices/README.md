# Fourth Coffee order services

This .NET 10 library provides region-based order routing and customer discount calculations. The `OrderRouter` Functions project consumes it as the `FourthCoffee.Orders.Services` NuGet package.

## Quick start

Build the package from the repository root:

```powershell
dotnet build .\FourthCoffeeServices\FourthCoffeeOrder\FourthCoffeeOrder.csproj
```

The project creates package version `1.2.0` and copies it to the local NuGet feed at `C:\dev\.packages` after the `Pack` target. The `OrderRouter` project uses that feed through `OrderRouter\nuget.config`. Keep approved NuGet sources configured for Microsoft dependencies.

To consume the package from a project that can access the local feed, add a package reference:

```xml
<PackageReference Include="FourthCoffee.Orders.Services" Version="1.2.0" />
```

The local folder feed is for demo purposes only. For production workloads, publish the package to an organization-wide NuGet feed, or to nuget.org if you release it as open source.

## Services

The package exposes `IRoutingService` and `IDiscountService` in the `FourthCoffee.Orders.Services` namespace.

```csharp
using FourthCoffee.Orders.Services;

IRoutingService routingService = new OrderRoutingService();
var destination = await routingService.RouteOrderAsync("EU");

IDiscountService discountService = new DiscountService();
var discountRate = await discountService.CalculateDiscountAsync("NA", "X-12345");
```

The Logic Apps Functions project registers these interfaces with dependency injection and receives them through its function class constructor. See [OrderRouter local functions](../OrderRouter/README.md) for the registration and Local Functions package rationale.

## Supported regions

| Region | Routing destination | VIP discount | Regular discount |
|---|---|---:|---:|
| `NA` | `Salesforce` | 20% | 10% |
| `EU` | `Dynamics365` | 15% | 0% |
| `APAC` | `CustomAPI` | 10% | 5% |

Region values are case-insensitive. An unknown region routes to `DefaultSystem` and receives no discount.

## Customer IDs

Use the format `TYPE-ID`. A customer ID whose type is `X` is treated as VIP; any other non-empty type is treated as a regular customer.

```text
X-12345  -> VIP
R-67890  -> regular
```

## Errors and behavior

| Service | Input condition | Behavior |
|---|---|---|
| `RouteOrderAsync` | Region is null, empty, or whitespace | Throws `ArgumentException`. |
| `CalculateDiscountAsync` | Region or customer ID is null, empty, or whitespace | Throws `ArgumentException`. |
| `CalculateDiscountAsync` | Customer ID does not contain a hyphen or has an empty type | Throws `ArgumentException`. |
| Either service | An unexpected processing error occurs | Throws `InvalidOperationException`. |

Both interfaces expose task-based methods. The current implementations return completed tasks and do not perform I/O.

## Package version

The project targets `net10.0` and currently sets `PackageVersion` to `1.2.0`. When you change the services, increment that version, build the package, and update consuming projects to reference the new version. Build the package before the Functions project so it can restore the updated package from `C:\dev\.packages`.
