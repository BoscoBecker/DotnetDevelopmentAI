---
name: design-patterns-creational
description: >-
  Applies creational GoF patterns (Factory Method, Abstract Factory, Builder,
  Prototype, Singleton) per Refactoring Guru when designing object creation in
  C# or .NET. Use for factories, builders, cloning, single-instance design, or
  decoupling new from concrete types.
---

# Padrões criacionais

Referência: [Refactoring Guru — Criacionais](https://refactoring.guru/pt-br/design-patterns/creational-patterns)

Visão geral e árvore de decisão: **design-patterns-overview**

## Quando usar este skill

- Código cliente faz `new Concrete()` espalhado ou `switch` por tipo
- Construção de objeto complexo com muitas combinações válidas
- Precisa trocar família inteira de implementações (UI themes, multi-cloud)
- Clonar é mais barato que reconstruir

## Factory Method

**Intenção:** Subclasse (ou implementação) decide qual tipo concreto instanciar.

**Use quando:** Um único produto varia; extensão via nova subclass/factory registration.

**Evite quando:** Várias famílias de produtos correlacionados → Abstract Factory.

```csharp
public interface INotificationSenderFactory
{
    INotificationSender Create(NotificationChannel channel);
}
```

Registre implementações no DI; handlers recebem a factory, não `new SmsSender()`.

## Abstract Factory

**Intenção:** Criar famílias de objetos relacionados sem acoplar a classes concretas.

**Use quando:** `SqlConnection` + `SqlCommand` vs `Npgsql*` sempre juntos; tema Win/Mac; AWS vs Azure clients.

**Evite quando:** Uma única abstração basta (Factory Method ou DI direto).

Mantenha a factory como **port** na Application; implementação na Infrastructure.

## Builder

**Intenção:** Separar construção de representação; mesmos passos, produtos diferentes.

**Use quando:** Invariantes de construção, ordem de passos, objetos imutáveis grandes.

**Evite quando:** `record` com `required` + validador cobre o caso.

Padrão fluente opcional; `Build()` valida e lança ou retorna `Result`.

## Prototype

**Intenção:** Copiar instância existente (shallow/deep conforme necessidade).

**Use quando:** Custo de criação alto ou preset a partir de template (ex.: documento, config).

**C#:** `MemberwiseClone` só shallow; deep copy via serialização controlada, ou construtor de cópia explícito.

## Singleton

**Intenção:** Garantir uma instância (Refactoring Guru lista prós/contras).

**Preferência em .NET:** `services.AddSingleton<TInterface, TImpl>()` — uma instância **por container**, testável com scope de teste.

**Evite:** `static Instance`, estado global mutável, singleton em biblioteca de domínio.

## Checklist de implementação

- [ ] Cliente depende de abstração (`INotificationSender`), não de `new`
- [ ] Criação concentrada (factory/builder/DI registration), não espalhada
- [ ] Testes substituem factory por fake/double
- [ ] Nome reflete domínio, não “SingletonManagerFactory”

## Code smells que levam aqui

- **Primitive Obsession** na construção → Builder ou Value Object
- **Switch Statements** ao instanciar → Factory Method + registro
- **Speculative Generality** → não introduza Abstract Factory antes da segunda família real
