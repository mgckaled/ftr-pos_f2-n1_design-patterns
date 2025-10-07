# Padrões de Projeto Além da Gangue dos Quatro

> [Retornar](../../../../README.md#introdução) a página anterior

## Índice

- [Padrões de Projeto Além da Gangue dos Quatro](#padrões-de-projeto-além-da-gangue-dos-quatro)
  - [Índice](#índice)
  - [Padrões Arquiteturais](#padrões-arquiteturais)
  - [Padrões de Concorrência](#padrões-de-concorrência)
  - [Padrões de Persistência](#padrões-de-persistência)
  - [Padrões de Interface e Apresentação](#padrões-de-interface-e-apresentação)
  - [Padrões de Integração](#padrões-de-integração)
  - [Padrões de Injeção de Dependência](#padrões-de-injeção-de-dependência)
  - [Padrões de Resiliência e Confiabilidade](#padrões-de-resiliência-e-confiabilidade)
  - [Padrões de Domínio (Domain-Driven Design)](#padrões-de-domínio-domain-driven-design)
  - [Padrões de Código e Refatoração](#padrões-de-código-e-refatoração)
  - [Padrões Modernos de Frontend](#padrões-modernos-de-frontend)
  - [Padrões de Mensageria e Comunicação](#padrões-de-mensageria-e-comunicação)
  - [Padrões de Testes](#padrões-de-testes)

Desde a publicação do livro da Gangue dos Quatro, a comunidade de desenvolvimento de software identificou e documentou diversos outros padrões que se tornaram essenciais na engenharia de software moderna.

## Padrões Arquiteturais

**MVC (Model-View-Controller)**: Separa a aplicação em três componentes interconectados - Model (dados e lógica de negócio), View (interface do usuário) e Controller (intermediário). Fundamental em frameworks web como Ruby on Rails, ASP.NET MVC e Spring MVC.

**MVVM (Model-View-ViewModel)**: Evolução do MVC, especialmente popular em aplicações front-end. O ViewModel atua como intermediário entre View e Model, facilitando data binding. Amplamente usado em Angular, Vue.js e WPF.

**MVP (Model-View-Presenter)**: Variante do MVC onde o Presenter contém a lógica de apresentação, tornando a View completamente passiva. Comum em aplicações Android e Windows Forms.

**Microservices**: Arquitetura que estrutura uma aplicação como coleção de serviços fracamente acoplados, independentemente implantáveis. Cada microserviço implementa uma capacidade de negócio específica.

**Event-Driven Architecture**: Sistema onde componentes comunicam-se através de eventos assíncronos. Promove desacoplamento e escalabilidade, essencial em sistemas distribuídos modernos.

**Layered Architecture (N-Tier)**: Organiza o sistema em camadas horizontais (apresentação, negócio, persistência, dados), onde cada camada só depende da camada imediatamente abaixo.

**Hexagonal Architecture (Ports and Adapters)**: Proposta por Alistair Cockburn, coloca a lógica de negócio no centro, isolando-a de dependências externas através de portas e adaptadores. Facilita testes e manutenção.

**Clean Architecture**: Popularizada por Robert C. Martin (Uncle Bob), organiza o código em camadas concêntricas com dependências apontando para dentro. Promove independência de frameworks, UI e banco de dados.

**CQRS (Command Query Responsibility Segregation)**: Separa operações de leitura (queries) e escrita (commands) em modelos distintos, otimizando cada um para sua finalidade específica.

**Event Sourcing**: Armazena mudanças de estado como sequência de eventos ao invés de apenas o estado atual. Permite auditoria completa e reconstrução de estados passados.

## Padrões de Concorrência

**Active Object**: Desacopla execução de método de sua invocação, permitindo execução assíncrona. Cada objeto tem sua própria thread de controle.

**Monitor Object**: Sincroniza acesso concorrente a um objeto, garantindo que apenas uma thread execute métodos do objeto por vez.

**Thread Pool**: Mantém múltiplas threads aguardando tarefas, reutilizando-as ao invés de criar novas. Reduz overhead de criação/destruição de threads.

**Producer-Consumer**: Coordena threads produtoras e consumidoras através de uma fila compartilhada, balanceando produção e consumo de dados.

**Read-Write Lock**: Permite múltiplas leituras simultâneas mas escrita exclusiva, otimizando cenários com mais leituras que escritas.

**Double-Checked Locking**: Reduz overhead de sincronização verificando condição antes e depois de adquirir lock. Requer cuidado com reordenação de instruções.

## Padrões de Persistência

**Repository**: Abstrai a lógica de acesso a dados, mediando entre domínio e camada de mapeamento de dados. Oferece interface de coleção para acessar objetos de domínio.

**Unit of Work**: Mantém lista de objetos afetados por transação de negócio e coordena escrita de mudanças. Resolve problemas de concorrência.

**Data Mapper**: Camada de mapeadores que transfere dados entre objetos e banco de dados mantendo-os independentes. Diferente de Active Record.

**Active Record**: O próprio objeto de domínio conhece como se persistir e carregar do banco. Combina dados e comportamento de persistência.

**Identity Map**: Garante que cada objeto seja carregado apenas uma vez mantendo mapa de objetos já carregados. Evita inconsistências e queries duplicadas.

**Lazy Loading**: Adia carregamento de dados até o momento em que são realmente necessários. Otimiza performance e uso de memória.

**Query Object**: Encapsula consultas ao banco em objetos, permitindo construção programática e composição de queries complexas.

## Padrões de Interface e Apresentação

**Front Controller**: Ponto centralizado de entrada para requisições web, delegando para handlers apropriados. Base de frameworks MVC modernos.

**Page Controller**: Cada página ou grupo de páginas tem seu próprio controlador. Mais simples que Front Controller para aplicações pequenas.

**Service Layer**: Define fronteira da aplicação com conjunto de operações disponíveis, coordenando resposta para cada operação.

**DTO (Data Transfer Object)**: Objeto que carrega dados entre processos, reduzindo número de chamadas remotas ao agrupar múltiplos parâmetros.

**View Helper**: Encapsula lógica de apresentação para reutilização em múltiplas views, mantendo views simples e focadas em apresentação.

## Padrões de Integração

**Gateway**: Objeto que encapsula acesso a sistema ou recurso externo, fornecendo API mais simples e adequada ao contexto da aplicação.

**Adapter/Wrapper para APIs**: Similar ao Adapter da GoF, mas focado em integração com APIs externas, normalizando interfaces inconsistentes.

**Anti-Corruption Layer**: Camada de isolamento entre sistemas para prevenir que conceitos de um sistema "contaminem" outro sistema.

**API Gateway**: Ponto único de entrada para múltiplos microserviços, agregando chamadas, autenticação, rate limiting, etc.

**Circuit Breaker**: Previne que aplicação tente executar operação fadada ao fracasso, falhando rápido e se recuperando graciosamente.

**Retry Pattern**: Automaticamente retenta operações que falharam de forma transiente, com estratégias como exponential backoff.

**Bulkhead**: Isola recursos críticos para prevenir que falha em um componente derrube todo o sistema. Inspirado em compartimentos de navios.

## Padrões de Injeção de Dependência

**Dependency Injection**: Técnica onde objetos recebem suas dependências externamente ao invés de criá-las. Promove baixo acoplamento e testabilidade.

**Constructor Injection**: Dependências são fornecidas através do construtor, garantindo que objeto esteja em estado válido após construção.

**Setter Injection**: Dependências são definidas através de métodos setter, permitindo dependências opcionais e reconfiguração.

**Interface Injection**: Interface define método que injeta dependência no objeto dependente. Menos comum que as anteriores.

**Service Locator**: Registro central onde objetos podem buscar dependências. Alternativa à DI, porém mais acoplada.

## Padrões de Resiliência e Confiabilidade

**Saga Pattern**: Gerencia transações distribuídas através de sequência de transações locais, cada uma com compensação em caso de falha.

**Throttling**: Limita taxa de requisições para proteger recursos e garantir qualidade de serviço.

**Rate Limiting**: Controla quantidade de requisições que cliente pode fazer em período de tempo, prevenindo abuso.

**Timeout Pattern**: Define limite de tempo para operações, evitando que sistema fique bloqueado indefinidamente.

**Cache-Aside**: Aplicação gerencia cache manualmente, verificando cache antes de acessar banco de dados e atualizando quando necessário.

**Health Check**: Endpoint que monitora saúde do serviço, reportando status de dependências e recursos críticos.

## Padrões de Domínio (Domain-Driven Design)

**Aggregate**: Cluster de objetos de domínio tratados como unidade única para mudanças de dados. Tem raiz (Aggregate Root) que garante consistência.

**Entity**: Objeto definido por identidade única que persiste através do tempo e diferentes representações.

**Value Object**: Objeto imutável definido por seus atributos, sem identidade conceitual. Dois value objects com mesmos valores são considerados iguais.

**Domain Event**: Evento que captura ocorrência de algo importante no domínio, permitindo que outras partes do sistema reajam.

**Specification**: Encapsula regra de negócio booleana reutilizável que pode ser combinada com outras specifications.

**Factory**: Extensão do padrão GoF focada em criar aggregates complexos respeitando invariantes de domínio.

## Padrões de Código e Refatoração

**Null Object**: Fornece objeto que não faz nada mas conforma à interface esperada, eliminando verificações de null.

**Object Pool**: Mantém conjunto de objetos inicializados prontos para uso, reutilizando-os ao invés de criar novos. Útil para objetos custosos.

**Dependency Inversion Principle**: Módulos de alto nível não devem depender de módulos de baixo nível; ambos devem depender de abstrações.

**Plugin/Extension**: Permite adicionar funcionalidades sem modificar código existente, carregando extensões dinamicamente.

**Registry**: Objeto bem conhecido que outros objetos podem usar para encontrar serviços e objetos comuns.

## Padrões Modernos de Frontend

**Flux/Redux**: Arquitetura unidirecional de fluxo de dados onde ações disparam mudanças de estado através de reducers, popularizada pelo React.

**Container/Presenter (Smart/Dumb Components)**: Separa componentes que gerenciam estado e lógica (containers) de componentes puramente de apresentação.

**HOC (Higher-Order Component)**: Função que recebe componente e retorna novo componente com funcionalidade adicional. Padrão de composição React.

**Render Props**: Técnica para compartilhar código entre componentes usando prop cujo valor é função que retorna elemento React.

**Hooks Pattern**: Funções especiais que permitem usar estado e outros recursos sem escrever classes. Revolucionou desenvolvimento React.

**JAMstack**: Arquitetura moderna baseada em JavaScript, APIs e Markup pré-renderizado, promovendo performance e segurança.

## Padrões de Mensageria e Comunicação

**Publish-Subscribe**: Extensão do Observer onde publicadores e assinantes são desacoplados através de message broker.

**Message Queue**: Comunicação assíncrona onde mensagens são armazenadas em fila até serem processadas pelo consumidor.

**Request-Reply**: Padrão de comunicação onde requisição espera resposta, comumente implementado sobre message queues.

**Point-to-Point**: Cada mensagem tem exatamente um remetente e um destinatário específico.

**Fire and Forget**: Remetente envia mensagem sem esperar confirmação ou resposta, maximizando throughput.

## Padrões de Testes

**Test Double**: Termo genérico para objetos que substituem colaboradores reais em testes (mocks, stubs, fakes, spies, dummies).

**Arrange-Act-Assert (AAA)**: Estrutura padrão para testes unitários - prepara (arrange), executa (act), verifica (assert).

**Builder Pattern for Tests**: Usa builders para criar objetos de teste complexos de forma fluente e legível.

**Object Mother**: Centraliza criação de objetos de teste típicos, fornecendo métodos factory para cenários comuns.

**Fixture**: Conjunto conhecido de objetos usado como baseline para testes, garantindo estado inicial consistente.

---

Estes padrões representam a evolução contínua das práticas de engenharia de software, refletindo desafios modernos como sistemas distribuídos, cloud computing, microserviços, programação reativa e arquiteturas serverless. Muitos foram documentados em livros como "Patterns of Enterprise Application Architecture" (Martin Fowler), "Enterprise Integration Patterns" (Hohpe e Woolf), "Domain-Driven Design" (Eric Evans) e diversos outros recursos da comunidade de desenvolvimento.
