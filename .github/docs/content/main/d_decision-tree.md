# Árvore de Decisão - Design Patterns

> [Retornar](../../../../README.md#introdução) a página anterior

## CRIACIONAIS

**Singleton**:

```plaintext
Preciso garantir apenas uma instância?
└─ SIM → Essa instância é compartilhada globalmente?
    └─ SIM → Use Singleton
    └─ NÃO → Reconsidere a necessidade
```

*Exemplo Node.js:* Conexão com banco de dados

**Factory Method**:

```plaintext
Preciso criar objetos sem especificar a classe exata?
└─ SIM → A criação depende de condições em runtime?
    └─ SIM → Use Factory Method
    └─ NÃO → Use construtor direto
```

*Exemplo React:* Renderizar componentes baseado em tipo de dados

**3. Abstract Factory**:

```plaintext
Preciso criar famílias de objetos relacionados?
└─ SIM → Esses objetos devem ser compatíveis entre si?
    └─ SIM → Use Abstract Factory
    └─ NÃO → Use Factory Method simples
```

*Exemplo:* Temas UI (dark/light) com componentes consistentes

**4. Builder**:

```plaintext
Objeto tem muitos parâmetros opcionais?
└─ SIM → A construção é complexa/em etapas?
    └─ SIM → Use Builder
    └─ NÃO → Use objeto de configuração simples
```

*Exemplo:* Construir queries SQL complexas

**5. Prototype**:

```plaintext
Criação de objeto é custosa?
└─ SIM → Posso clonar um existente?
    └─ SIM → Use Prototype
    └─ NÃO → Use Factory
```

*Exemplo:* Clonar configurações complexas

### **ESTRUTURAIS**

**6. Adapter**:

```plaintext
Preciso usar uma classe incompatível?
└─ SIM → Posso criar uma interface intermediária?
    └─ SIM → Use Adapter
    └─ NÃO → Refatore a classe original
```

*Exemplo:* Integrar bibliotecas de terceiros

**7. Decorator**:

```plaintext
Preciso adicionar funcionalidades dinamicamente?
└─ SIM → Sem modificar o objeto original?
    └─ SIM → Use Decorator
    └─ NÃO → Estenda a classe
```

*Exemplo React:* HOCs para adicionar autenticação

**8. Facade**:

```plaintext
Sistema é muito complexo para o cliente?
└─ SIM → Posso criar uma interface simplificada?
    └─ SIM → Use Facade
    └─ NÃO → Documente melhor a API
```

*Exemplo:* Custom hooks que abstraem lógica complexa

**9. Proxy**:

```plaintext
Preciso controlar acesso a um objeto?
└─ SIM → Adicionar lógica antes/depois do acesso?
    └─ SIM → Use Proxy
    └─ NÃO → Use o objeto diretamente
```

*Exemplo:* Cache, lazy loading, validação

**10. Composite**:

```plaintext
Tenho estrutura de árvore/hierarquia?
└─ SIM → Trato folhas e compostos igualmente?
    └─ SIM → Use Composite
    └─ NÃO → Use estrutura simples
```

*Exemplo:* Estrutura de componentes React

**11. Bridge**:

```plaintext
Abstração e implementação variam independentemente?
└─ SIM → Preciso combinar múltiplas variações?
    └─ SIM → Use Bridge
    └─ NÃO → Use herança simples
```

*Exemplo:* Diferentes renderizadores para diferentes plataformas

**12. Flyweight**:

```plaintext
Tenho muitos objetos similares?
└─ SIM → Consomem muita memória?
    └─ SIM → Posso compartilhar estado?
        └─ SIM → Use Flyweight
        └─ NÃO → Otimize de outra forma
```

*Exemplo:* Cache de ícones/imagens

### **COMPORTAMENTAIS**

**13. Observer**:

```plaintext
Um objeto precisa notificar vários outros?
└─ SIM → Os observadores podem mudar dinamicamente?
    └─ SIM → Use Observer
    └─ NÃO → Use callbacks simples
```

*Exemplo:* EventEmitter, pub/sub

**14. Strategy**:

```plaintext
Tenho vários algoritmos para mesma tarefa?
└─ SIM → Preciso trocar em runtime?
    └─ SIM → Use Strategy
    └─ NÃO → Use if/else ou switch
```

*Exemplo:* Diferentes estratégias de autenticação

**15. Iterator**:

```plaintext
Preciso percorrer uma coleção?
└─ SIM → Sem expor estrutura interna?
    └─ SIM → Use Iterator
    └─ NÃO → Use loops diretos
```

*Exemplo:* Generators em JavaScript

**16. Template Method**:

```plaintext
Tenho algoritmo com passos fixos?
└─ SIM → Alguns passos variam por subclasse?
    └─ SIM → Use Template Method
    └─ NÃO → Use Strategy
```

*Exemplo:* Ciclo de vida de componentes

**17. Chain of Responsibility**:

```plaintext
Requisição pode ser tratada por vários handlers?
└─ SIM → Ordem dos handlers importa?
    └─ SIM → Use Chain of Responsibility
    └─ NÃO → Use Observer
```

*Exemplo:* Middleware do Express

**18. Command**:

```plaintext
Preciso encapsular requisição como objeto?
└─ SIM → Preciso de undo/redo ou fila?
    └─ SIM → Use Command
    └─ NÃO → Use método direto
```

*Exemplo:* Sistema de undo/redo

**19. Mediator**:

```plaintext
Muitos objetos se comunicam entre si?
└─ SIM → Comunicação está complexa/confusa?
    └─ SIM → Use Mediator
    └─ NÃO → Mantenha comunicação direta
```

*Exemplo:* Redux/Context API

**20. State**:

```plaintext
Comportamento muda com estado interno?
└─ SIM → Tenho muitos if/else baseados em estado?
    └─ SIM → Use State
    └─ NÃO → Use variáveis de estado simples
```

*Exemplo:* Estados de um pedido (novo, pago, enviado)

**21. Visitor**:

```plaintext
Preciso operações em estrutura de objetos?
└─ SIM → Estrutura raramente muda, operações mudam?
    └─ SIM → Use Visitor
    └─ NÃO → Adicione métodos aos objetos
```

*Exemplo:* Processar AST

**22. Memento**:

```plaintext
Preciso salvar/restaurar estado?
└─ SIM → Sem violar encapsulamento?
    └─ SIM → Use Memento
    └─ NÃO → Use serialização simples
```

*Exemplo:* Sistema de checkpoints

**23. Interpreter**:

```plaintext
Tenho linguagem/gramática para interpretar?
└─ SIM → Gramática é simples e estável?
    └─ SIM → Use Interpreter
    └─ NÃO → Use parser library
```

*Exemplo:* DSL simples, expressões matemáticas
