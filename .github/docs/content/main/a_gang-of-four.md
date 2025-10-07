# A Gangue dos Quatro e os Padrões de Projeto

> [Retornar](../../../../README.md#introdução) a página anterior

## Índice

- [A Gangue dos Quatro e os Padrões de Projeto](#a-gangue-dos-quatro-e-os-padrões-de-projeto)
  - [Índice](#índice)
  - [O Legado e Importância](#o-legado-e-importância)
  - [Os 23 Padrões Divididos em 3 Categorias](#os-23-padrões-divididos-em-3-categorias)
    - [1. **Padrões Criacionais (Creational Patterns)**](#1-padrões-criacionais-creational-patterns)
    - [2. **Padrões Estruturais (Structural Patterns)**](#2-padrões-estruturais-structural-patterns)
    - [3. **Padrões Comportamentais (Behavioral Patterns)**](#3-padrões-comportamentais-behavioral-patterns)
  - [Impacto Duradouro](#impacto-duradouro)

A "**Gangue dos Quatro**" (Gang of Four - GoF) refere-se aos quatro autores do livro seminal "*Design Patterns: Elements of Reusable Object-Oriented Software*", publicado em 1994: **Erich Gamma, Richard Helm, Ralph Johnson e John Vlissides**. Esta obra tornou-se um dos pilares fundamentais da engenharia de software **orientada a objetos**, estabelecendo uma linguagem comum para discutir soluções recorrentes de design.

## O Legado e Importância

O trabalho da GoF revolucionou a forma como desenvolvedores pensam sobre arquitetura de software. Eles catalogaram 23 padrões de projeto que representam soluções comprovadas para problemas comuns de design, promovendo:

- **Reutilização de código** e conhecimento
- **Comunicação eficiente** entre desenvolvedores
- **Flexibilidade e manutenibilidade** do software
- **Boas práticas** de programação orientada a objetos

## Os 23 Padrões Divididos em 3 Categorias

### 1. **Padrões Criacionais (Creational Patterns)**

Estes padrões lidam com mecanismos de criação de objetos, tornando o sistema independente de como seus objetos são criados, compostos e representados.

**Abstract Factory**: Fornece uma interface para criar famílias de objetos relacionados sem especificar suas classes concretas. Útil quando o sistema precisa ser independente de como seus produtos são criados.

**Builder**: Separa a construção de um objeto complexo de sua representação, permitindo que o mesmo processo de construção crie diferentes representações. Ideal para objetos com muitos parâmetros opcionais.

**Factory Method**: Define uma interface para criar um objeto, mas deixa as subclasses decidirem qual classe instanciar. Promove o princípio de inversão de dependência.

**Prototype**: Especifica os tipos de objetos a criar usando uma instância prototípica e cria novos objetos copiando este protótipo. Útil quando a criação de objetos é custosa.

**Singleton**: Garante que uma classe tenha apenas uma instância e fornece um ponto global de acesso a ela. Comumente usado para gerenciadores de configuração, pools de conexão, etc.

### 2. **Padrões Estruturais (Structural Patterns)**

Estes padrões tratam da composição de classes e objetos, facilitando o design ao identificar maneiras simples de realizar relacionamentos entre entidades.

**Adapter**: Converte a interface de uma classe em outra interface esperada pelos clientes. Permite que classes com interfaces incompatíveis trabalhem juntas.

**Bridge**: Desacopla uma abstração de sua implementação, permitindo que ambas variem independentemente. Útil para evitar uma hierarquia de classes permanente.

**Composite**: Compõe objetos em estruturas de árvore para representar hierarquias parte-todo. Permite que clientes tratem objetos individuais e composições uniformemente.

**Decorator**: Anexa responsabilidades adicionais a um objeto dinamicamente. Fornece uma alternativa flexível à herança para estender funcionalidades.

**Facade**: Fornece uma interface unificada para um conjunto de interfaces em um subsistema. Define uma interface de nível mais alto que torna o subsistema mais fácil de usar.

**Flyweight**: Usa compartilhamento para suportar eficientemente grandes quantidades de objetos de granularidade fina. Reduz o uso de memória ao compartilhar dados comuns.

**Proxy**: Fornece um substituto ou placeholder para outro objeto controlar o acesso a ele. Útil para lazy loading, controle de acesso, logging, etc.

### 3. **Padrões Comportamentais (Behavioral Patterns)**

Estes padrões focam na comunicação entre objetos, definindo como eles interagem e distribuem responsabilidades.

**Chain of Responsibility**: Evita acoplar o remetente de uma requisição ao seu receptor, dando a mais de um objeto a chance de tratar a requisição. Encadeia os objetos receptores.

**Command**: Encapsula uma requisição como um objeto, permitindo parametrizar clientes com diferentes requisições, enfileirar ou registrar requisições e suportar operações que podem ser desfeitas.

**Interpreter**: Define uma representação para a gramática de uma linguagem e um interpretador que usa essa representação para interpretar sentenças na linguagem.

**Iterator**: Fornece uma maneira de acessar sequencialmente os elementos de um objeto agregado sem expor sua representação subjacente.

**Mediator**: Define um objeto que encapsula como um conjunto de objetos interage. Promove acoplamento fraco ao evitar que objetos se refiram uns aos outros explicitamente.

**Memento**: Sem violar o encapsulamento, captura e externaliza o estado interno de um objeto para que ele possa ser restaurado posteriormente. Útil para implementar funcionalidades de desfazer.

**Observer**: Define uma dependência um-para-muitos entre objetos, de modo que quando um objeto muda de estado, todos os seus dependentes são notificados automaticamente. Base do padrão publish-subscribe.

**State**: Permite que um objeto altere seu comportamento quando seu estado interno muda. O objeto parecerá ter mudado de classe.

**Strategy**: Define uma família de algoritmos, encapsula cada um deles e os torna intercambiáveis. Permite que o algoritmo varie independentemente dos clientes que o utilizam.

**Template Method**: Define o esqueleto de um algoritmo em uma operação, postergando alguns passos para subclasses. Permite que subclasses redefinam certos passos sem mudar a estrutura do algoritmo.

**Visitor**: Representa uma operação a ser realizada sobre elementos de uma estrutura de objetos. Permite definir uma nova operação sem mudar as classes dos elementos sobre os quais opera.

## Impacto Duradouro

Embora publicado há mais de 30 anos, o trabalho da Gangue dos Quatro permanece extremamente relevante. Estes padrões transcendem linguagens de programação específicas e continuam sendo ensinados em cursos de ciência da computação e aplicados em projetos modernos. Eles formam a base para frameworks, bibliotecas e arquiteturas contemporâneas, provando que boas ideias de design são atemporais.
