# Design Patterns

## Ìndice

- [Design Patterns](#design-patterns)
  - [Ìndice](#ìndice)
  - [Sobre](#sobre)
  - [Conteúdo](#conteúdo)
    - [Introdução](#introdução)
    - [Padrões Criacionais (Creational Patterns)](#padrões-criacionais-creational-patterns)
    - [Padrões Estruturais (Structural Patterns)](#padrões-estruturais-structural-patterns)
    - [Padrões Comportamentais (Behavioral Patterns)](#padrões-comportamentais-behavioral-patterns)
    - [Os Mais Importantes no Contexto Node.js/React](#os-mais-importantes-no-contexto-nodejsreact)
    - [Áreas Complementares para Consolidar Design Patterns](#áreas-complementares-para-consolidar-design-patterns)

## Sobre

Repositório pessoal de registro, referência e suporte para fins de aprendizado, consulta e acompanhamento do curso de **Design Patterns (Níível 1)**, **Fase 2 (Estratégia e Inovação)**, do curso de Pós-Graduação **Tech Developer 360**, desenvolvido pela Faculdade de Tecnologia Rocketseat (FTR).

## Conteúdo

> [!NOTE]
> [SLIDES](./.github/docs/content/presentations/) das aulas
>
> [EXEMPLOS EM CÓDIGO](./src/) d peladoo profes
>
> [QUESTIONÁRIO AVALIATIVO](./.github/docs/content/assessments/q.md)

### Introdução

**Design Patterns** (Padrões de Projeto) são **soluções reutilizáveis e comprovadas** para problemas recorrentes no desenvolvimento de software. Assim como arquitetos usam padrões estabelecidos para projetar edifícios (arcos, colunas, fundações), engenheiros de software usam design patterns para resolver desafios comuns de design orientado a objetos. Eles não são código pronto para copiar e colar, mas sim **templates conceituais** que descrevem como organizar classes e objetos para resolver um problema específico de forma elegante, flexível e manutenível. Catalogados principalmente pela "Gangue dos Quatro" (Erich Gamma, Richard Helm, Ralph Johnson e John Vlissides) em 1994, os 23 padrões clássicos tornaram-se uma **linguagem comum** entre desenvolvedores, permitindo que conceitos complexos sejam comunicados de forma concisa - dizer "use um Singleton aqui" transmite instantaneamente uma solução completa, suas implicações e trade-offs.

A verdadeira importância dos design patterns vai além de simplesmente resolver problemas técnicos: eles encapsulam **décadas de experiência coletiva** da comunidade de desenvolvimento, promovem **princípios fundamentais** como baixo acoplamento, alta coesão e responsabilidade única, e facilitam a **evolução do software** ao torná-lo mais flexível a mudanças. Organizados em três categorias principais - **Criacionais** (como objetos são criados), **Estruturais** (como objetos são organizados) e **Comportamentais** (como objetos interagem) - eles fornecem um toolkit mental que transforma desenvolvedores iniciantes em arquitetos de software experientes. Dominar design patterns não significa aplicá-los indiscriminadamente, mas sim **reconhecer quando** um problema se encaixa em um padrão conhecido e **saber avaliar** se a solução canônica é apropriada para o contexto específico, sempre lembrando que simplicidade deve prevalecer sobre complexidade desnecessária.

- [Design Patterns: Gangue dos Quatro](./.github/docs/content/main/a_gang-of-four.md)
- [Padrões de Projeto Além da Gangue dos Quatro](./.github/docs/content/main/b_beyond-gof.md)
- [Fundamentos da Taxonomia de Padrões de Projeto](./.github/docs/content/main/c_taxonomy.md)
- [Árvore de Decisões de cada Design Patter](./.github/docs/content/main/d_decision-tree.md)

**Conceitos Importantes(suporte e aprofundamento)**:

- [O Que É Um Objeto?](./.github/docs/content/support/a_objects.md)
- [O Que É Uma Instância?](./.github/docs/content/support/b_instances.md)
- [Complexidade (Big O)](./.github/docs/content/support/)

---

### Padrões Criacionais (Creational Patterns)

Os padrões criacionais abstraem e encapsulam o processo de criação de objetos, tornando o sistema independente de como seus objetos são criados, compostos e representados. Eles promovem flexibilidade ao substituir a instanciação direta (`new`) por mecanismos que determinam qual classe concreta instanciar em tempo de execução. O objetivo central é **desacoplar o código cliente das classes concretas**, permitindo que o sistema evolua sem quebrar dependências existentes. Esses padrões resolvem problemas como construtores complexos (Builder), controle de instâncias únicas (Singleton), criação sem especificar classes exatas (Factory Method), famílias de objetos relacionados (Abstract Factory) e clonagem de objetos custosos (Prototype). Em essência, tratam do **"nascimento"** dos objetos, garantindo que a criação seja flexível, controlada e desacoplada da lógica de negócio.

- [Singleton](./.github/docs/content/main/1_singleton.md) / [`código`](./src/a_singleton/)
- [Builder](./.github/docs/content/main/2_builder.md) / [`código`](./src/b_builder/)
- [Factory Method](./.github/docs/content/main/3_factory-method.md) / [`código`](./src/c_factory-method/)

---

### Padrões Estruturais (Structural Patterns)

Os padrões estruturais focam em como classes e objetos são **compostos para formar estruturas maiores e mais complexas**, mantendo essas estruturas flexíveis e eficientes. Eles facilitam o design identificando maneiras simples de realizar relacionamentos entre entidades, seja através de herança (composição de classes) ou composição de objetos. O objetivo é garantir que mudanças em uma parte do sistema causem **mínimo impacto** em outras partes. Esses padrões resolvem problemas como incompatibilidade de interfaces (Adapter), simplificação de subsistemas complexos (Facade), adição dinâmica de responsabilidades (Decorator), separação de abstração e implementação (Bridge), tratamento uniforme de objetos simples e compostos (Composite), otimização de memória (Flyweight) e controle de acesso (Proxy). Em essência, tratam das **"relações"** entre objetos, organizando-os em arquiteturas coesas e manuteníveis.

- [Adapter](./.github/docs/content/main/4_adapter.md) / [`código`](./src/d_adapter/)
- [Decorator](./.github/docs/content/main/5_decorator.md) / [`código`](./src/e_decorator/)
- [Facade](./.github/docs/content/main/6_facade.md) / [`código`](./src/f_facade/)

---

### Padrões Comportamentais (Behavioral Patterns)

Os padrões comportamentais caracterizam as formas como classes e objetos **interagem e distribuem responsabilidades**, focando não apenas em estruturas de objetos, mas principalmente nos **padrões de comunicação** entre eles. Eles deslocam o foco do fluxo de controle para as conexões e colaborações entre objetos, promovendo baixo acoplamento através de abstrações e delegação. O objetivo é tornar essas interações flexíveis, permitindo que algoritmos e responsabilidades variem independentemente dos objetos que os utilizam. Esses padrões resolvem problemas como notificação de múltiplos objetos (Observer), encapsulamento de requisições (Command), variação de algoritmos (Strategy), coordenação de interações complexas (Mediator), travessia de estruturas (Iterator/Visitor), mudança de comportamento baseada em estado (State), definição de esqueletos de algoritmos (Template Method) e distribuição de responsabilidades em cadeia (Chain of Responsibility). Em essência, tratam das **"conversas"** entre objetos, definindo como eles colaboram para realizar tarefas complexas de forma elegante e desacoplada.

- [Iterator](./.github/docs/content/main/7_iterator.md) / [`código`](./src/g_iterator/)
- [Strategy](./.github/docs/content/main/8_strategy.md) / [`código`](./src/h_strategy/)
- [Observer](./.github/docs/content/main/9_observer.md) / [`código`](./src/i_observer/)

---

### Os Mais Importantes no Contexto Node.js/React

1. **Singleton** - Conexões de banco, configurações
2. **Factory Method** - Criação de componentes React dinamicamente
3. **Observer** - Event Emitters, useState/useEffect do React
4. **Strategy** - Diferentes algoritmos de validação/processamento
5. **Facade** - APIs simplificadas, custom hooks
6. **Adapter** - Integração com APIs externas
7. **Decorator** - HOCs (Higher Order Components) no React
8. **Proxy** - Interceptação de requisições, lazy loading

### Áreas Complementares para Consolidar Design Patterns

**Princípios SOLID**:

- Single Responsibility
- Open/Closed
- Liskov Substitution
- Interface Segregation
- Dependency Inversion

**Arquitetura de Software**:

- Clean Architecture
- Hexagonal Architecture
- Domain-Driven Design (DDD)
- Microservices patterns

**Paradigmas de Programação**:

- Programação Orientada a Objetos (aprofundar)
- Programação Funcional (complementar)
- Programação Reativa

**Estruturas de Dados e Algoritmos**:

- Complexidade (Big O)
- Árvores, Grafos, Hash Tables
- Algoritmos de ordenação e busca

**Refactoring**:

- Code smells
- Técnicas de refatoração
- Clean Code (Uncle Bob)

**Testing**:

- TDD (Test-Driven Development)
- Mocking e Stubs
- Testes de integração

**Conceitos Avançados JavaScript/TypeScript**:

- Prototypes e cadeia de protótipos
- Closures avançadas
- Metaprogramação
- Decorators TypeScript
- Generics avançados
