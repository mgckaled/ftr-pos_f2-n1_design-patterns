# Fundamentos da Taxonomia de Padrões de Projeto

> [Retornar](../../../../README.md#introdução) a página anterior

## Índice

- [Fundamentos da Taxonomia de Padrões de Projeto](#fundamentos-da-taxonomia-de-padrões-de-projeto)
  - [Índice](#índice)
  - [O Propósito da Catalogação e Divisão](#o-propósito-da-catalogação-e-divisão)
  - [Pilares Fundamentais da Classificação GoF](#pilares-fundamentais-da-classificação-gof)
    - [1. **Escopo: Classe vs. Objeto**](#1-escopo-classe-vs-objeto)
    - [2. **Propósito: Criacional, Estrutural, Comportamental**](#2-propósito-criacional-estrutural-comportamental)
      - [**Padrões Criacionais**](#padrões-criacionais)
      - [**Padrões Estruturais**](#padrões-estruturais)
      - [**Padrões Comportamentais**](#padrões-comportamentais)
  - [Dimensões Adicionais de Classificação](#dimensões-adicionais-de-classificação)
    - [3. **Granularidade e Escala**](#3-granularidade-e-escala)
    - [4. **Momento de Aplicação**](#4-momento-de-aplicação)
    - [5. **Acoplamento vs. Coesão**](#5-acoplamento-vs-coesão)
  - [Pilares da Classificação Moderna (Pós-GoF)](#pilares-da-classificação-moderna-pós-gof)
    - [1. **Domínio de Aplicação**](#1-domínio-de-aplicação)
    - [2. **Arquitetura de Sistema**](#2-arquitetura-de-sistema)
    - [3. **Contexto Tecnológico**](#3-contexto-tecnológico)
  - [Princípios Unificadores da Catalogação](#princípios-unificadores-da-catalogação)
    - [**1. Separação de Conceitos (Separation of Concerns)**](#1-separação-de-conceitos-separation-of-concerns)
    - [**2. Encapsulamento de Variação**](#2-encapsulamento-de-variação)
    - [**3. Preferência por Composição**](#3-preferência-por-composição)
    - [**4. Inversão de Controle**](#4-inversão-de-controle)
    - [**5. Interface Segregation**](#5-interface-segregation)
  - [A Evolução da Catalogação](#a-evolução-da-catalogação)
    - [**Era Clássica (1990s)**](#era-clássica-1990s)
    - [**Era Enterprise (2000s)**](#era-enterprise-2000s)
    - [**Era Distribuída (2010s)**](#era-distribuída-2010s)
    - [**Era Moderna (2020s)**](#era-moderna-2020s)
  - [Critérios para Identificar Bons Padrões](#critérios-para-identificar-bons-padrões)
  - [A Importância da Classificação Sistemática](#a-importância-da-classificação-sistemática)
  - [Conclusão: A Natureza Evolutiva da Taxonomia](#conclusão-a-natureza-evolutiva-da-taxonomia)

## O Propósito da Catalogação e Divisão

A organização e catalogação de padrões de projeto não é meramente acadêmica - ela representa um esforço sistemático para criar uma **linguagem compartilhada** e um **corpo de conhecimento estruturado** que transcende projetos, equipes e até gerações de desenvolvedores. Compreender os pilares dessa divisão é fundamental para aplicar padrões efetivamente.

## Pilares Fundamentais da Classificação GoF

### 1. **Escopo: Classe vs. Objeto**

A primeira dimensão de classificação distingue onde o padrão atua:

**Padrões de Classe**: Operam no nível de classes e suas relações através de herança. São estabelecidos em tempo de compilação e, portanto, **mais estáticos**. Utilizam herança para compor implementações ou definir interfaces.

- Exemplos: Factory Method, Template Method, Adapter (versão de classe), Interpreter
- Características: Relacionamentos fixos, definidos estaticamente, aproveitam polimorfismo de subclasses
- Limitação: Menos flexíveis, pois herança cria acoplamento forte entre classes

**Padrões de Objeto**: Focam em relacionamentos entre objetos através de composição. São definidos em tempo de execução e oferecem **maior flexibilidade**.

- Exemplos: Strategy, Decorator, Composite, Observer, a maioria dos padrões GoF
- Características: Relacionamentos dinâmicos, podem mudar durante execução, favorecem composição sobre herança
- Vantagem: Permitem variação de comportamento sem herança múltipla ou explosão de subclasses

Esta distinção reflete o princípio fundamental: **"favoreça composição de objetos sobre herança de classes"**.

### 2. **Propósito: Criacional, Estrutural, Comportamental**

A segunda dimensão classifica padrões pelo **tipo de problema** que resolvem:

#### **Padrões Criacionais**

**Escopo**: Abstraem o processo de instanciação de objetos.

**Finalidade**: Tornar o sistema independente de como seus objetos são criados, compostos e representados. Aumentam a flexibilidade sobre **o que** é criado, **quem** cria, **como** é criado e **quando**.

**Problemática que resolvem**:

- Dependência direta de classes concretas (viola Open-Closed Principle)
- Necessidade de decidir qual classe instanciar em tempo de execução
- Complexidade na criação de objetos com múltiplas configurações
- Controle sobre número de instâncias
- Custo alto de instanciação

**Princípios subjacentes**:

- Encapsular conhecimento sobre classes concretas
- Ocultar como instâncias dessas classes são criadas e combinadas
- Programar para interfaces, não implementações

**Espectro de abstração**:

- **Singleton**: Mais concreto - controla instanciação de uma classe específica
- **Factory Method**: Médio - delega decisão de instanciação para subclasses
- **Abstract Factory**: Mais abstrato - trabalha com famílias inteiras de produtos relacionados

#### **Padrões Estruturais**

**Escopo**: Tratam da composição de classes e objetos para formar estruturas maiores.

**Finalidade**: Facilitar o design identificando maneiras simples de realizar relacionamentos entre entidades. Garantem que mudanças em uma parte do sistema causem mínimo impacto em outras.

**Problemática que resolvem**:

- Incompatibilidade de interfaces entre componentes
- Necessidade de transparência no tratamento de objetos simples e compostos
- Adição de responsabilidades sem modificar código existente
- Complexidade de subsistemas
- Alto custo de memória com muitos objetos similares
- Controle de acesso a objetos

**Princípios subjacentes**:

- Composição recursiva (Composite)
- Delegação de responsabilidades
- Separação de interface e implementação
- Adaptação e conversão de interfaces

**Níveis de estruturação**:

- **Nível de interface**: Adapter, Facade - simplificam ou convertem interfaces
- **Nível de implementação**: Bridge - separa abstração de implementação
- **Nível de responsabilidade**: Decorator, Proxy - adicionam comportamento dinamicamente
- **Nível de composição**: Composite, Flyweight - organizam objetos em estruturas

#### **Padrões Comportamentais**

**Escopo**: Caracterizam as maneiras pelas quais classes e objetos interagem e distribuem responsabilidades.

**Finalidade**: Não apenas descrevem padrões de objetos ou classes, mas também os **padrões de comunicação** entre eles. Deslocam o foco de fluxo de controle para as maneiras como objetos são conectados.

**Problemática que resolvem**:

- Acoplamento forte entre objetos que interagem
- Algoritmos complexos embutidos em uma única classe
- Dificuldade em variar comportamento independentemente
- Necessidade de notificar múltiplos objetos de mudanças
- Coordenação de operações complexas
- Encapsulamento de requisições como objetos

**Princípios subjacentes**:

- Baixo acoplamento através de abstração
- Delegação de responsabilidades
- Encapsulamento de variação
- Comunicação indireta (mediação)

**Categorias de comunicação**:

- **Encapsulamento de operações**: Command, Memento - transformam operações/estados em objetos
- **Iteração e acesso**: Iterator, Visitor - percorrem estruturas de diferentes formas
- **Coordenação**: Mediator, Chain of Responsibility - gerenciam interações complexas
- **Comportamento variável**: Strategy, State, Template Method - variam algoritmos e comportamentos
- **Notificação**: Observer - mantém dependentes sincronizados

## Dimensões Adicionais de Classificação

### 3. **Granularidade e Escala**

**Padrões de Baixo Nível (Idioms)**:

- Específicos de linguagem
- Exemplos: RAII em C++, Duck Typing em Python
- Lidam com detalhes de implementação

**Padrões de Nível Médio (Design Patterns)**:

- Os 23 padrões GoF se encaixam aqui
- Independentes de linguagem mas dependentes de paradigma (OOP)
- Aplicáveis a componentes e classes

**Padrões de Alto Nível (Architectural Patterns)**:

- MVC, Microservices, Layered Architecture
- Estruturam sistema inteiro
- Definem subsistemas e responsabilidades em grande escala

### 4. **Momento de Aplicação**

**Tempo de Compilação**:

- Factory Method, Template Method
- Decisões fixadas durante desenvolvimento
- Baseados em herança

**Tempo de Execução**:

- Strategy, State, Decorator
- Decisões podem mudar durante execução
- Baseados em composição e delegação

**Tempo de Design**:

- Alguns padrões (como Facade) são decisões arquiteturais
- Estruturam o sistema desde o início

### 5. **Acoplamento vs. Coesão**

**Redução de Acoplamento**:

- Observer, Mediator, Chain of Responsibility
- Objetos não conhecem uns aos outros diretamente
- Comunicação através de interfaces abstratas

**Aumento de Coesão**:

- Composite, Strategy, State
- Responsabilidades relacionadas agrupadas
- Cada classe tem propósito único e bem definido

## Pilares da Classificação Moderna (Pós-GoF)

### 1. **Domínio de Aplicação**

**Padrões de Persistência**:

- Repository, Unit of Work, Data Mapper
- Lidam com armazenamento e recuperação de dados
- Mediam entre domínio e infraestrutura

**Padrões de Concorrência**:

- Thread Pool, Producer-Consumer, Active Object
- Gerenciam execução paralela e sincronização
- Críticos para sistemas multi-threaded

**Padrões de Integração**:

- Gateway, Anti-Corruption Layer, Circuit Breaker
- Conectam sistemas heterogêneos
- Lidam com falhas e latência de rede

**Padrões de Apresentação**:

- MVC, MVVM, MVP
- Separam lógica de negócio de interface
- Facilitam testabilidade de UI

### 2. **Arquitetura de Sistema**

**Monolítico vs. Distribuído**:

- Padrões tradicionais (GoF) assumem execução em processo único
- Padrões modernos (Saga, Event Sourcing) lidam com distribuição
- Diferentes garantias de consistência e latência

**Síncrono vs. Assíncrono**:

- Command vs. Event-Driven
- Request-Reply vs. Fire-and-Forget
- Trade-offs entre simplicidade e escalabilidade

### 3. **Contexto Tecnológico**

**Padrões de Backend**:

- Service Layer, Repository, CQRS
- Focam em lógica de negócio e dados
- Priorizam consistência e integridade

**Padrões de Frontend**:

- Flux/Redux, HOC, Hooks
- Gerenciam estado de UI e reatividade
- Priorizam experiência do usuário

**Padrões de DevOps/Cloud**:

- Circuit Breaker, Health Check, Bulkhead
- Tratam resiliência e operação
- Fundamentais para SLAs e disponibilidade

## Princípios Unificadores da Catalogação

### **1. Separação de Conceitos (Separation of Concerns)**

Todos os padrões, de alguma forma, separam aspectos que variam independentemente:

- **Criacionais**: Separam construção de uso
- **Estruturais**: Separam interface de implementação
- **Comportamentais**: Separam algoritmo de contexto

### **2. Encapsulamento de Variação**

Identificar o que varia e encapsulá-lo:

- Strategy encapsula algoritmos variáveis
- State encapsula comportamento dependente de estado
- Factory encapsula tipos concretos
- Decorator encapsula responsabilidades opcionais

### **3. Preferência por Composição**

Maioria dos padrões modernos favorece:

- Delegação sobre herança
- Interfaces pequenas e coesas
- Objetos que colaboram ao invés de hierarquias profundas

### **4. Inversão de Controle**

Padrões frequentemente invertem dependências:

- Hollywood Principle: "Don't call us, we'll call you"
- Template Method: framework chama código do usuário
- Dependency Injection: framework fornece dependências
- Observer: sujeito notifica observadores

### **5. Interface Segregation**

Padrões promovem interfaces pequenas e específicas:

- Clientes não devem depender de métodos que não usam
- Facade oferece interface simplificada
- Adapter converte para interface necessária

## A Evolução da Catalogação

### **Era Clássica (1990s)**

- Foco em OOP tradicional
- Sistemas monolíticos
- Execução síncrona e local
- Padrões GoF dominantes

### **Era Enterprise (2000s)**

- Aplicações web e n-tier
- Padrões de persistência
- J2EE e .NET patterns
- Fowler's Enterprise Patterns

### **Era Distribuída (2010s)**

- Microservices e cloud
- Event-driven architecture
- Padrões de resiliência
- DevOps patterns

### **Era Moderna (2020s)**

- Serverless e edge computing
- Real-time e streaming
- AI/ML integration patterns
- Observabilidade e telemetria

## Critérios para Identificar Bons Padrões

Um padrão bem definido deve ter:

**1. Nome Evocativo**: Vocabulário compartilhado (ex: "Singleton" imediatamente comunica conceito)

**2. Problema Claro**: Contexto específico onde padrão se aplica

**3. Solução Comprovada**: Testada em múltiplos contextos reais

**4. Consequências Explícitas**: Trade-offs e limitações documentados

**5. Estrutura Reconhecível**: Diagrama de classes/sequência identificável

**6. Código de Exemplo**: Implementações em diferentes linguagens

**7. Variações Conhecidas**: Diferentes implementações e adaptações

**8. Padrões Relacionados**: Como se conecta a outros padrões

## A Importância da Classificação Sistemática

A catalogação estruturada oferece:

**Para Aprendizado**:

- Progressão lógica do simples ao complexo
- Agrupamento por similaridade facilita memorização
- Comparação explícita de alternativas

**Para Comunicação**:

- Vocabulário comum entre desenvolvedores
- Documentação mais concisa e precisa
- Reduz ambiguidade em discussões técnicas

**Para Seleção**:

- Framework para escolher padrão apropriado
- Comparação de trade-offs
- Identificação rápida de candidatos

**Para Composição**:

- Entender como padrões colaboram
- Identificar padrões complementares
- Evitar anti-padrões e conflitos

## Conclusão: A Natureza Evolutiva da Taxonomia

A classificação de padrões não é estática. Novos padrões emergem conforme:

- **Novas tecnologias** criam novos problemas (ex: padrões de blockchain, edge computing)
- **Paradigmas evoluem** (ex: programação funcional, reativa)
- **Escala aumenta** (ex: padrões para sistemas com bilhões de usuários)
- **Requisitos mudam** (ex: privacidade, segurança, sustentabilidade)

A verdadeira maestria vem não de memorizar todos os padrões, mas de compreender os **princípios subjacentes** que os unificam. Isso permite não apenas aplicar padrões existentes, mas **identificar e criar** novos padrões quando necessário, contribuindo para o corpo coletivo de conhecimento da engenharia de software.
