# Catálogo resumido (Refactoring Guru)

Links base: `https://refactoring.guru/pt-br/design-patterns/<nome-em-ingles>` (ex.: `factory-method`).

## Criacionais

| Padrão | Intenção | Cuidado |
|--------|----------|---------|
| **Factory Method** | Subclasses decidem qual produto instanciar | Não virar Abstract Factory por engano |
| **Abstract Factory** | Famílias de produtos relacionados | Explode em muitas interfaces se exagerar |
| **Builder** | Construção passo a passo, mesmo processo | Records + optional params às vezes bastam |
| **Prototype** | Clonar em vez de reconstruir | Deep copy em grafos de objetos |
| **Singleton** | Uma instância global | Testabilidade; preferir DI scoped/singleton |

## Estruturais

| Padrão | Intenção | Cuidado |
|--------|----------|---------|
| **Adapter** | Converter interface | Não misturar domínio com DTO de integração |
| **Bridge** | Abstração vs implementação separadas | Só quando duas dimensões variam de fato |
| **Composite** | Tratar folha e composto uniformemente | Valide invariantes na raiz |
| **Decorator** | Responsabilidades empilhadas | Ordem dos decorators importa |
| **Facade** | Interface simplificada | Facade não deve esconder regras de negócio críticas |
| **Flyweight** | Compartilhar estado intrínseco | Thread-safety do pool |
| **Proxy** | Substituto com controle | Latência extra; documentar |

## Comportamentais

| Padrão | Intenção | Cuidado |
|--------|----------|---------|
| **Chain of Responsibility** | Cadeia de handlers | Garantir que alguém trate ou falhe explicitamente |
| **Command** | Encapsular ação + parâmetros | Tamanho do histórico (undo) |
| **Iterator** | Traversal sem expor coleção | Modificar coleção durante iteração |
| **Mediator** | Centralizar comunicação | Mediator virando god object |
| **Memento** | Snapshot de estado | Privacidade; tamanho do snapshot |
| **Observer** | Assinantes reagem a mudanças | Vazamento de memória se não desinscrever |
| **State** | Comportamento muda com estado interno | Muitos estados → considerar máquina explícita |
| **Strategy** | Algoritmos plugáveis | Escolha da strategy no composition root |
| **Template Method** | Esqueleto em base class | Herança rígida; preferir composição quando possível |
| **Visitor** | Operações novas sobre hierarquia | Quebra ao adicionar novos tipos na hierarquia |
