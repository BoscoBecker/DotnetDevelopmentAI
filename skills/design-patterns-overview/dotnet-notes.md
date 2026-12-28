# Padrões em C# / .NET 10

## Factory Method

```csharp
public abstract class DocumentExporter
{
    public byte[] Export(Document doc) => CreateSerializer().Serialize(doc);
    protected abstract ISerializer CreateSerializer();
}
```

## Builder

```csharp
public sealed class EmailMessage
{
    public required string To { get; init; }
    public string? Cc { get; init; }
    // ...
}

public class EmailBuilder
{
    private string _to = "";
    public EmailBuilder To(string to) { _to = to; return this; }
    public EmailMessage Build() => new() { To = _to };
}
```

Prefer `EmailMessage` com factory estática `Create()` quando poucos campos.

## Adapter

```csharp
public sealed class LegacyPaymentAdapter(IPaymentGatewayV1 legacy) : IPaymentGateway
{
    public Task PayAsync(Payment p, CancellationToken ct) =>
        legacy.SendLegacyFormat(p.ToLegacyPayload(), ct);
}
```

## Decorator (DI)

```csharp
builder.Services.AddScoped<IOrderRepository, EfOrderRepository>();
builder.Services.Decorate<IOrderRepository, CachedOrderRepository>();
```

(Pacote `Scrutor` ou registro manual do decorator.)

## Strategy

```csharp
public interface IFreightCalculator
{
    decimal Calculate(FreightContext ctx);
}
// Registro: IEnumerable keyed ou factory por enum/ShippingMethod
```

## Observer

Domain events + `INotificationHandler<T>` (MediatR) ou `Channel<T>` para worker consumers.

## Command (application layer)

```csharp
public sealed record PlaceOrderCommand(Guid CustomerId, IReadOnlyList<Line> Lines);
public interface IPlaceOrderHandler
{
    Task<Result<OrderId>> HandleAsync(PlaceOrderCommand cmd, CancellationToken ct);
}
```

## State

```csharp
public interface IOrderState
{
    Task<Result> SubmitAsync(Order order, CancellationToken ct);
}
// Order delega para _state; transições retornam novo state
```

## Facade

`OrderApplicationService` orquestrando repositório + gateway + unit of work — fino, sem regra de domínio anêmica.

## Evitar

- Singleton static `Instance` → `AddSingleton<T>()` + interface
- Visitor em domínio que muda frequente → preferir pattern matching / double dispatch consciente
