---
name: design-patterns-behavioral
description: >-
  Applies behavioral GoF patterns (Strategy, Observer, Command, State, Chain of
  Responsibility, etc.) per Refactoring Guru for algorithms, collaboration, and
  control flow. Use for pluggable behavior, events, workflows, undo, or
  replacing large conditionals.
---

# Padrões comportamentais

Referência: [Refactoring Guru — Comportamentais](https://refactoring.guru/pt-br/design-patterns/behavioral-patterns)

Visão geral: **design-patterns-overview**

## Strategy

**Intenção:** Família de algoritmos intercambiáveis.

**Substitutos C#:** interface + DI; `Func<TIn,TOut>` para casos simples; keyed services (.NET 8+) por nome.

```csharp
builder.Services.AddKeyedScoped<IFreightCalculator, AirFreight>("air");
builder.Services.AddKeyedScoped<IFreightCalculator, SeaFreight>("sea");
```

**Smell:** Replace Conditional with Polymorphism (refactoring.guru).

## State

**Intenção:** Objeto altera comportamento quando estado interno muda.

**Use quando:** Máquina de estados finita clara (pedido: Draft → Paid → Shipped).

**Implementação:** Cada estado implementa interface; contexto delega; transições retornam novo state ou `Result`.

Evite duplicar **Strategy** e **State**: State transiciona; Strategy é escolhido externamente.

## Command

**Intenção:** Encapsular solicitação como objeto (parâmetros, fila, log, undo).

**.NET:** Commands como `record` na Application; worker/API enfileira o mesmo tipo.

Undo: stack de comandos inversos ou event sourcing — só se requisito existir.

## Chain of Responsibility

**Intenção:** Vários handlers processam solicitação até um tratar.

**Use quando:** Pipeline middleware (ASP.NET), validações em cadeia, approval flows.

**Garanta:** último elo ou resultado explícito `NotHandled` — não falhar silenciosamente.

```csharp
public interface IOrderValidator
{
    Task<ValidationResult> ValidateAsync(Order order, CancellationToken ct);
    IOrderValidator? Next { get; set; }
}
```

Ou `IEnumerable<IOrderValidator>` executado em ordem registrada no DI.

## Observer

**Intenção:** Assinantes notificados quando subject muda.

**.NET:** Domain events; `IObservable`; message bus; **evite** acoplar UI a domínio.

Desinscreva / use weak refs onde assinantes são long-lived.

## Mediator

**Intenção:** Objetos não se referem diretamente; comunicação via mediador.

**Exemplo:** Chat room, dialog coordinator, **MediatR** `IRequest` (mediator de use cases — nome coincide, escopo diferente do GoF).

Cuidado: mediador não centralize **toda** regra (god class).

## Iterator

**Intenção:** Acesso sequencial sem expor representação interna.

**C#:** `IEnumerable<T>`, `IAsyncEnumerable<T>`, `await foreach`.

Custom iterator: `yield return` ou struct enumerator para performance.

## Template Method

**Intenção:** Esqueleto de algoritmo na classe base; subclasses customizam passos.

**Preferência moderna:** composição + Strategy para passos variáveis; Template Method quando herança já é modelo do domínio.

## Visitor

**Intenção:** Nova operação sobre hierarquia de tipos sem mudar classes dos elementos.

**Use quando:** Conjunto de tipos estável, operações novas frequentes (export, audit).

**Evite quando:** hierarquia muda often → pattern matching C# / double dispatch explícito.

## Memento

**Intenção:** Capturar/restaurar estado interno sem violar encapsulamento.

**Use quando:** Undo editor, snapshot de formulário.

Persistência: DTO de snapshot imutável; não serialize entidades EF inteiras.

## Comportamentais × Clean Architecture

| Padrão | Camada típica |
|--------|----------------|
| Strategy, State, Command | Application / Domain |
| Chain of Responsibility | API middleware ou Application validators |
| Observer | Domain events → Application handlers |
| Adapter, Facade | Infrastructure / API edge |
| Mediator (GoF UI) | Presentation; MediatR na Application |

## Checklist

- [ ] `switch`/enum gigante → Strategy ou State?
- [ ] Efeitos colaterais após commit → Observer + outbox
- [ ] Pipeline claro e testável (Chain ou middleware)
- [ ] Comportamento registrado no composition root, não escolhido com `new` escondido

## Refatoração relacionada

Consulte também code smells em [Refactoring Guru — Refatoração](https://refactoring.guru/pt-br/refactoring): **Replace Conditional with Polymorphism**, **Replace Type Code with State/Strategy**, **Extract Class** antes de Visitor pesado.
