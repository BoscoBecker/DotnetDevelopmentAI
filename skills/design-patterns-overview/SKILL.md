---
name: design-patterns-overview
description: >-
  Selects and applies Gang of Four design patterns from the Refactoring Guru
  catalog by problem type, with balance against over-engineering. Use when the
  user mentions design patterns, GoF, refactoring.guru, or asks how to structure
  code for extensibility, decoupling, or object creation.
---

# Padrões de Projeto (Refactoring Guru)

Referência canônica: [Padrões de Projeto — Refactoring Guru (PT-BR)](https://refactoring.guru/pt-br/design-patterns)

## Antes de escolher um padrão

1. **Nomeie o problema** (criação acoplada, muitos `if/switch`, integração legada, etc.).
2. **Prefira a solução mais simples** que atende: função pura, DI, record, strategy via delegate.
3. **Aplique o padrão** quando o custo de mudança futura justificar a estrutura extra.
4. **Documente em uma frase** por que aquele padrão foi escolhido (ADR curto no PR se relevante).

Leia as críticas do site: padrões não são balas de prata; uso errado aumenta complexidade.

## Árvore de decisão (rápida)

```
Precisa criar objetos sem acoplar ao tipo concreto?
  → Creational (ver design-patterns-creational)

Precisa compor objetos / adaptar interfaces / reduzir acoplamento estrutural?
  → Structural (ver design-patterns-structural)

Precisa variar algoritmo, notificar eventos, encapsular solicitações ou estados?
  → Behavioral (ver design-patterns-behavioral)
```

## Catálogo (22 clássicos)

| Grupo | Padrões |
|-------|---------|
| **Criacionais** | Factory Method, Abstract Factory, Builder, Prototype, Singleton |
| **Estruturais** | Adapter, Bridge, Composite, Decorator, Facade, Flyweight, Proxy |
| **Comportamentais** | Chain of Responsibility, Command, Iterator, Mediator, Memento, Observer, State, Strategy, Template Method, Visitor |

Detalhes por padrão: [catalog.md](catalog.md)

## Mapeamento problema → padrão

| Sintoma / necessidade | Padrões candidatos |
|----------------------|-------------------|
| `switch` cresce ao criar produtos/famílias | Factory Method, Abstract Factory |
| Objeto com muitos parâmetros opcionais | Builder |
| Clonar configuração pesada | Prototype |
| Uma instância global (evitar se possível) | Singleton → preferir DI singleton |
| API incompatível com código existente | Adapter |
| Duas dimensões de variação independentes | Bridge |
| Árvore parte-todo (UI, pastas) | Composite |
| Empilhar comportamentos sem subclasses | Decorator |
| API simples sobre subsistema complexo | Facade |
| Muitos objetos repetindo estado intrínseco | Flyweight |
| Controle de acesso / lazy / remoto | Proxy |
| Vários handlers para mesma solicitação | Chain of Responsibility |
| Undo, fila, log de ações | Command |
| Percorrer coleção sem expor estrutura | Iterator |
| Muitos objetos conversando entre si | Mediator |
| Snapshot / undo de estado interno | Memento |
| Eventos pub-sub | Observer |
| Comportamento muda com “modo” interno | State |
| Família de algoritmos intercambiáveis | Strategy |
| Esqueleto de algoritmo com passos customizáveis | Template Method |
| Operações sobre hierarquia de tipos | Visitor |

## Skills por categoria

- **design-patterns-creational** — criação de objetos
- **design-patterns-structural** — composição e interfaces
- **design-patterns-behavioral** — responsabilidades e colaboração

## .NET / C# (atalhos idiomáticos)

| Padrão | Idioma C# / .NET |
|--------|------------------|
| Strategy | `Func<>` / interface + DI |
| Observer | `IObservable` / events / `Channel` / MediatR notifications |
| Iterator | `IEnumerable` / `IAsyncEnumerable` |
| Command | `ICommand` record + handler (não confundir com UI ICommand) |
| Facade | Application service enxuto |
| Singleton | `AddSingleton` no DI (evitar static singleton) |
| Decorator | Decorator de interface registrado no DI |
| Proxy | `DispatchProxy`, HttpClient handlers, interceptors |

Mais exemplos: [dotnet-notes.md](dotnet-notes.md)

## Ao implementar

- Nomeie classes/interfaces pelo **papel** (`IOrderPricingStrategy`), não pelo padrão (`OrderStrategyPattern`).
- Mantenha interfaces pequenas (ISP).
- Testes: mock de portas; teste comportamento, não estrutura do padrão.
- Refatore **depois** que o code smell aparecer (YAGNI), salvo arquitetura acordada.

## Ao revisar código

- [ ] O padrão remove duplicação ou acoplamento real?
- [ ] Há alternativa mais simples ainda não tentada?
- [ ] Novos tipos podem ser adicionados sem editar código existente (OCP)?
