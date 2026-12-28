---
name: design-patterns-structural
description: >-
  Applies structural GoF patterns (Adapter, Bridge, Composite, Decorator,
  Facade, Flyweight, Proxy) per Refactoring Guru for composition and
  interface design. Use when integrating legacy APIs, layering behavior,
  tree structures, or simplifying subsystems.
---

# Padrões estruturais

Referência: [Refactoring Guru — Estruturais](https://refactoring.guru/pt-br/design-patterns/structural-patterns)

Visão geral: **design-patterns-overview**

## Adapter

**Intenção:** Converter interface incompatível para a que o cliente espera.

**Camadas:** Adapter de **Infrastructure** (SDK legado, webhook payload); nunca vaze tipos legados para Domain.

```csharp
public sealed class StripePaymentAdapter(IStripeClient client) : IPaymentGateway
{
    public async Task<PaymentResult> ChargeAsync(ChargeRequest req, CancellationToken ct) { /* map */ }
}
```

Object adapter (composição) > class adapter (herança múltipla não existe em C#).

## Bridge

**Intenção:** Desacoplar abstração de implementação quando **ambas** variam independentemente.

**Exemplo:** `RemoteControl` (abstração) × `Device` (implementação TV/Radio).

**Use quando:** Duas hierarquias cresceriam em produto cartesiano (N×M classes).

**Alternativa .NET:** Injetar interface de implementação na abstração (composição), sem hierarquia profunda.

## Composite

**Intenção:** Tratar objetos individuais e composições uniformemente.

**Use quando:** Árvores (menu, permissões, categorias, expressões).

```csharp
public interface IComponent { decimal Total(); }
public sealed class Leaf : IComponent { /* ... */ }
public sealed class Composite : IComponent
{
    private readonly List<IComponent> _children = [];
    public void Add(IComponent c) => _children.Add(c);
}
```

Valide ciclos e profundidade máxima se usuário monta a árvore.

## Decorator

**Intenção:** Adicionar responsabilidades dinamicamente, envolvendo o mesmo interface.

**Use quando:** Logging, cache, retry, métricas em torno de repositório/gateway **sem** subclass explosion.

Ordem: ex. cache → retry → inner, documentada no registro DI.

## Facade

**Intenção:** Interface simples para subsistema complexo.

**Use quando:** Orquestrar 3+ dependências para um caso de uso (checkout, onboarding).

**Limite:** Facade chama handlers/domain; não vira “Big Ball of Mud” com regra de negócio.

## Flyweight

**Intenção:** Compartilhar estado intrínseco entre muitas instâncias.

**Use quando:** Milhões de células/tokens com mesmo glyph/style; pool de strings imutáveis.

**C#:** `string` interning é flyweight; `ConcurrentDictionary` para pool custom com cuidado de memória.

## Proxy

**Intenção:** Substituto com controle (lazy, permissão, remoto, logging).

**.NET:** `Lazy<T>`, decorators de `HttpClient`, EF lazy loading (usar consciente), `DispatchProxy` para interceptação.

Diferença **Proxy vs Decorator:** Proxy controla acesso/vida; Decorator empilha comportamento. Na prática, ambos compõem — nomeie pelo propósito.

## Checklist

- [ ] Adapter não contamina Domain
- [ ] Composite: operações agregadas bem definidas (Total, Render)
- [ ] Decorator/Proxy: mesma interface que o componente interno
- [ ] Facade: um método = um caso de uso coeso

## Smells relacionados (Refactoring Guru)

- **Inappropriate Intimacy** entre pacotes → Facade ou Adapter
- **Middle Man** → Facade engordou demais; extrair use cases
- **Incomplete Library Class** → Adapter ou Extension methods na borda
