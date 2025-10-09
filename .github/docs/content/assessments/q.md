# Questionário Avaliativo (com comentários)

[Retornar](../../../../README.md#conteúdo)

## Índice

- [Questionário Avaliativo (com comentários)](#questionário-avaliativo-com-comentários)
  - [Índice](#índice)
  - [1. Qual a principal vantagem do padrão Strategy abordado na aula?](#1-qual-a-principal-vantagem-do-padrão-strategy-abordado-na-aula)
  - [2. O padrão Iterator é qual tipo de padrão de projetos?](#2-o-padrão-iterator-é-qual-tipo-de-padrão-de-projetos)
  - [3. Quais são as principais responsabilidades dos métodos hasNext e next na classe Iterador?](#3-quais-são-as-principais-responsabilidades-dos-métodos-hasnext-e-next-na-classe-iterador)
  - [4. Em que situação o Adapter é geralmente utilizado?](#4-em-que-situação-o-adapter-é-geralmente-utilizado)
  - [5. Qual das seguintes afirmações sobre o padrão Factory Method é verdadeira?](#5-qual-das-seguintes-afirmações-sobre-o-padrão-factory-method-é-verdadeira)
  - [6. Quais as desvantagens do padrão Facade?](#6-quais-as-desvantagens-do-padrão-facade)
  - [7. Qual problema surge quando o cliente utiliza estruturas condicionais (if/else ou switch) para instanciar objetos de diferentes classes?](#7-qual-problema-surge-quando-o-cliente-utiliza-estruturas-condicionais-ifelse-ou-switch-para-instanciar-objetos-de-diferentes-classes)
  - [8. Qual o principal objetivo do padrão Decorator?](#8-qual-o-principal-objetivo-do-padrão-decorator)
  - [9. Qual a principal característica do padrão de projetos Decorator?](#9-qual-a-principal-característica-do-padrão-de-projetos-decorator)
  - [10. Quando o padrão Strategy é normalmente utilizado?](#10-quando-o-padrão-strategy-é-normalmente-utilizado)
  - [11. Qual o objetivo principal do padrão Iterator?](#11-qual-o-objetivo-principal-do-padrão-iterator)
  - [12. Qual dessas opções representa corretamente uma diferença entre Singleton e variáveis globais?](#12-qual-dessas-opções-representa-corretamente-uma-diferença-entre-singleton-e-variáveis-globais)
  - [13. Qual princípio de design o padrão Decorator ajuda a respeitar?](#13-qual-princípio-de-design-o-padrão-decorator-ajuda-a-respeitar)
  - [14. O que é o padrão Strategy?](#14-o-que-é-o-padrão-strategy)
  - [15. Qual é o principal objetivo do padrão Singleton?](#15-qual-é-o-principal-objetivo-do-padrão-singleton)
  - [16. Qual é o principal propósito do padrão Factory Method?](#16-qual-é-o-principal-propósito-do-padrão-factory-method)
  - [17. O que é o padrão de projetos Observer?](#17-o-que-é-o-padrão-de-projetos-observer)
  - [18. O que o padrão Builder ajuda a evitar?](#18-o-que-o-padrão-builder-ajuda-a-evitar)
  - [19. Em quais cenários de aplicação o padrão Singleton é comumente utilizado, conforme citado nas aulas?](#19-em-quais-cenários-de-aplicação-o-padrão-singleton-é-comumente-utilizado-conforme-citado-nas-aulas)
  - [20. Qual o objetivo principal do padrão Facade?](#20-qual-o-objetivo-principal-do-padrão-facade)
  - [21. Qual o foco principal do padrão de projetos Builder?](#21-qual-o-foco-principal-do-padrão-de-projetos-builder)
  - [22. Por que alguns autores consideram o padrão Singleton um antipadrão, conforme mencionado nas aulas?](#22-por-que-alguns-autores-consideram-o-padrão-singleton-um-antipadrão-conforme-mencionado-nas-aulas)
  - [23. O que é o padrão de projetos Adapter?](#23-o-que-é-o-padrão-de-projetos-adapter)

## 1. Qual a principal vantagem do padrão Strategy abordado na aula?

**Resposta:** O padrão Strategy permite alternar entre diferentes algoritmos de cálculo de rotas de forma flexível

## 2. O padrão Iterator é qual tipo de padrão de projetos?

**Resposta:** Padrão comportamental

O padrão Iterator pertence à categoria dos padrões comportamentais (behavioral patterns). Esses padrões têm como objetivo principal definir a forma como os objetos interagem entre si e como as responsabilidades são distribuídas, promovendo uma comunicação mais flexível e independente entre componentes. No caso do Iterator, ele permite percorrer os elementos de uma coleção sem expor sua estrutura interna, fornecendo uma interface uniforme para diferentes tipos de agregados (listas, conjuntos, árvores, etc.).

Ao separar a lógica de iteração da estrutura de dados, o padrão Iterator melhora a coesão e a reutilização do código. Ele facilita a implementação de diferentes formas de percorrer uma coleção — por exemplo, de frente para trás, apenas elementos pares, ou em ordem hierárquica — sem modificar a classe da coleção em si. Isso o torna essencial para sistemas que manipulam grandes volumes de dados ou coleções complexas, mantendo o código mais limpo e extensível.

## 3. Quais são as principais responsabilidades dos métodos hasNext e next na classe Iterador?

**Resposta:** Verificar se existe um próximo elemento na coleção e avançar para o próximo elemento, retornando-o.

O método **`hasNext()`** tem a responsabilidade de **verificar se ainda existem elementos a serem percorridos** na coleção. Ele retorna um valor booleano (`True` ou `False`), indicando se a iteração pode continuar. Dessa forma, evita erros de acesso a posições inexistentes e permite que o laço de iteração saiba quando parar.

Já o método **`next()`** é responsável por **retornar o próximo elemento da coleção** e **avançar o cursor interno** do iterador para o próximo item. Em outras palavras, ele fornece o acesso sequencial aos elementos, um de cada vez, na ordem definida pela coleção. Juntos, `hasNext()` e `next()` garantem uma navegação segura e controlada pelos elementos, sem expor detalhes internos da estrutura de dados.

## 4. Em que situação o Adapter é geralmente utilizado?

**Resposta:** O padrão **Adapter** é usado **quando se quer integrar bibliotecas ou APIs de terceiros com sistemas existentes**. Ele atua como um “tradutor” entre interfaces incompatíveis — permitindo que classes com métodos diferentes trabalhem juntas sem precisar alterar seu código original. Assim, o Adapter converte a interface esperada pelo sistema na interface oferecida pelo componente externo, garantindo compatibilidade e reaproveitamento de código.

As demais estão incorretas:

- **(b)** repete exatamente o mesmo texto da alternativa (a), portanto é redundante.
- **(c)** está errada porque o Adapter **não é usado para criar novas bibliotecas**, mas para adaptar código existente.
- **(d)** está incorreta porque o Adapter **não exige refatoração completa**; pelo contrário, ele é usado justamente para **evitar** grandes mudanças estruturais em sistemas já prontos.

## 5. Qual das seguintes afirmações sobre o padrão Factory Method é verdadeira?

**Resposta:** O **Factory Method** realmente **aumenta o número de classes no sistema**, já que cada tipo de produto geralmente exige uma subclasse da fábrica para criá-lo. Isso pode aumentar a **complexidade inicial** do projeto, mas em troca oferece **flexibilidade e baixo acoplamento**, permitindo que o código cliente trabalhe com interfaces genéricas sem conhecer classes concretas. Essa modularidade facilita a manutenção e a extensão do sistema no longo prazo.

As demais estão incorretas:

- **(a)** está errada porque o objetivo do Factory Method é **evitar** que o código cliente conheça as classes concretas — ele lida apenas com abstrações.
- **(b)** está incorreta pois o padrão **depende justamente de subclasses** para definir qual objeto concreto deve ser criado.
- **(d)** está errada porque o Factory Method **facilita**, e não dificulta, a adição de novos tipos de produtos: basta criar uma nova subclasse de fábrica que produza o novo tipo.

## 6. Quais as desvantagens do padrão Facade?

**Resposta:** Uma das principais **desvantagens do padrão Facade** é que ele **pode tornar a classe fachada muito grande e sobrecarregada**, especialmente se concentrar muitas responsabilidades ou tentar expor funcionalidades de vários subsistemas diferentes. Isso pode violar o princípio da **responsabilidade única** e dificultar a manutenção se o código interno mudar com frequência.

As demais estão incorretas:

- **(a)** está errada porque o Facade **tem desvantagens**, como a citada acima — portanto, não é “nenhuma das anteriores”.
- **(c)** está incorreta porque apenas a alternativa **(b)** é verdadeira, não há outra afirmativa correta.
- **(d)** está errada porque o Facade **reduz**, e não aumenta, a complexidade inicial: ele simplifica o uso de sistemas complexos oferecendo uma interface unificada e fácil de usar.

## 7. Qual problema surge quando o cliente utiliza estruturas condicionais (if/else ou switch) para instanciar objetos de diferentes classes?

A alternativa **(b)** está correta:
Quando o cliente utiliza estruturas condicionais como `if/else` ou `switch` para decidir **qual classe instanciar**, ele se torna **fortemente acoplado às classes concretas**. Isso significa que qualquer mudança ou adição de novas classes exigirá modificações diretas no código do cliente, violando o **princípio do aberto/fechado (Open/Closed Principle)** e tornando o sistema mais difícil de manter e expandir.

As demais estão incorretas:

- **(a)** está errada porque essas estruturas **não são ideais** para criação de objetos quando há várias classes envolvidas; padrões como **Factory Method** ou **Abstract Factory** são mais adequados.
- **(c)** está incorreta porque o acoplamento **aumenta**, não diminui — além de o código se tornar menos legível.
- **(d)** está errada, pois o uso dessas estruturas **não melhora a performance**; o impacto é mínimo no desempenho e negativo na manutenção.

## 8. Qual o principal objetivo do padrão Decorator?

A alternativa **(b)** está correta:
O principal objetivo do **padrão Decorator** é **evitar a explosão de subclasses** e **permitir combinações dinâmicas de funcionalidades** em tempo de execução. Em vez de criar várias subclasses para cada combinação possível de comportamentos, o Decorator permite **“empilhar” objetos decoradores** que adicionam responsabilidades de forma flexível, mantendo o código aberto para extensão e fechado para modificação (seguindo o *Open/Closed Principle*).

As demais estão incorretas:

- **(a)** está errada porque o Decorator **não tem relação direta com renderização**; ele trata da adição de comportamentos a objetos.
- **(c)** está incorreta, pois o padrão **não reduz necessariamente** o número total de classes — ele pode até aumentá-lo, mas oferece muito mais flexibilidade.
- **(d)** está errada porque o Decorator **não simplifica** a classe base, apenas **a estende de maneira controlada** sem alterar seu código original.

## 9. Qual a principal característica do padrão de projetos Decorator?

**O Decorator adiciona novos comportamentos a objetos dinamicamente, sem modificar a classe base.**

Esse é exatamente o propósito do **padrão Decorator**. Ele permite estender as funcionalidades de um objeto específico em tempo de execução, **sem alterar o código da classe original** nem precisar criar múltiplas subclasses. Isso é feito encapsulando o objeto original dentro de outro objeto (o *decorador*) que implementa a mesma interface e adiciona comportamentos antes ou depois das chamadas delegadas ao objeto interno.

## 10. Quando o padrão Strategy é normalmente utilizado?

**Resposta:** Quando há muitas classes similares com pequenas variações de comportamento

O padrão **Strategy** é normalmente utilizado quando existe **uma família de algoritmos ou comportamentos que podem ser trocados dinamicamente** e você quer que o código cliente **não dependa de implementações concretas**. Ele permite encapsular cada algoritmo em uma classe separada e fornecer uma interface comum, de modo que o cliente possa alternar entre estratégias em tempo de execução sem modificar o código que as utiliza.

Exemplos típicos incluem:

- Vários **algoritmos de ordenação ou pesquisa**.
- Diferentes **formas de cálculo de frete** em um sistema de e-commerce.
- Diversas **estratégias de autenticação** (senha, OAuth, biometria).

A ideia central é **separar a lógica de escolha do algoritmo da lógica do próprio sistema**, aumentando a flexibilidade e facilitando a manutenção.

## 11. Qual o objetivo principal do padrão Iterator?

**Resposta:** Percorrer elementos de uma coleção sem expor sua estrutura interna

O objetivo principal do **padrão Iterator** é **fornecer uma maneira uniforme de percorrer os elementos de uma coleção sem expor sua estrutura interna**. Ele permite que o cliente acesse sequencialmente os itens de uma lista, conjunto ou qualquer agregação de objetos de forma controlada, usando métodos como `hasNext()` e `next()`, sem precisar conhecer como os dados estão armazenados internamente.

Isso promove **desacoplamento** entre a coleção e o código que a utiliza, tornando o sistema mais flexível, seguro e fácil de manter, especialmente quando diferentes tipos de coleções precisam ser percorridos de maneira consistente.

## 12. Qual dessas opções representa corretamente uma diferença entre Singleton e variáveis globais?

A alternativa **(c)** está correta:
O **Singleton** garante que **apenas uma instância de uma classe seja criada** durante a execução do programa, controlando o acesso centralizado a esse objeto. Já **variáveis globais podem ser redefinidas livremente** de qualquer lugar do código, o que pode causar efeitos colaterais indesejados e dificultar o controle do estado do sistema.

As demais estão incorretas:

- **(a)** está errada, pois o Singleton **impede múltiplas instâncias**, justamente para manter controle centralizado.
- **(b)** está incorreta, pois Singleton e variáveis globais **não são a mesma coisa**; o Singleton é uma classe controlada, enquanto variáveis globais são acessíveis e mutáveis de qualquer lugar.
- **(d)** está errada porque variáveis globais **não são mais seguras**; elas tendem a gerar acoplamento forte e problemas de concorrência, enquanto o Singleton oferece controle sobre a instância única.

## 13. Qual princípio de design o padrão Decorator ajuda a respeitar?

O padrão **Decorator** ajuda a respeitar o **princípio do aberto/fechado (*Open/Closed Principle*)**.

Esse princípio afirma que **uma classe deve estar aberta para extensão, mas fechada para modificação**. Com o Decorator, é possível **adicionar novos comportamentos a objetos existentes dinamicamente**, sem alterar o código da classe original. Isso evita modificações diretas na classe base, reduz o risco de bugs e permite que funcionalidades sejam combinadas de maneira flexível e modular.

## 14. O que é o padrão Strategy?

O **padrão Strategy** é um **padrão de projeto comportamental** que **define uma família de algoritmos ou comportamentos, encapsula cada um deles e os torna intercambiáveis**. Ele permite que o cliente **escolha dinamicamente qual estratégia usar**, sem depender de implementações concretas, promovendo baixo acoplamento e maior flexibilidade no código.

A ideia central é separar **o que deve ser feito (interface da estratégia)** de **como é feito (implementações concretas)**. Exemplos comuns incluem: diferentes **algoritmos de cálculo de frete**, **formas de ordenação**, ou **estratégias de autenticação**, onde a lógica do sistema permanece a mesma, mas o comportamento pode variar conforme a estratégia escolhida.

## 15. Qual é o principal objetivo do padrão Singleton?

O principal objetivo do **padrão Singleton** é **garantir que uma classe tenha apenas uma única instância durante toda a execução do programa**, fornecendo **um ponto de acesso global controlado** a essa instância.

Isso é útil quando é necessário **coordenar ações ou compartilhar estado** entre diferentes partes do sistema sem permitir múltiplas instâncias que poderiam causar inconsistências, como em **gerenciadores de configuração, conexões de banco de dados** ou **logs centralizados**.

## 16. Qual é o principal propósito do padrão Factory Method?

O principal propósito do **padrão Factory Method** é **definir uma interface para a criação de objetos, mas deixar que subclasses decidam qual classe concreta instanciar**. Isso permite que o código cliente trabalhe com **abstrações** em vez de classes concretas, promovendo baixo acoplamento e maior flexibilidade na criação de objetos.

O Factory Method é especialmente útil quando o sistema precisa **criar objetos de diferentes tipos de forma extensível**, sem alterar o código existente do cliente, facilitando a manutenção e a adição de novos produtos no futuro.

## 17. O que é o padrão de projetos Observer?

O **padrão Observer** é um **padrão de projeto comportamental** que define uma relação **um-para-muitos** entre objetos. Ele permite que **quando um objeto (o sujeito ou *subject*) muda de estado, todos os objetos dependentes (os observadores ou *observers*) sejam automaticamente notificados e atualizados**.  

Esse padrão é muito útil para **manter consistência entre objetos sem criar acoplamento forte**, como em **interfaces gráficas que refletem mudanças de dados**, **sistemas de eventos**, ou **mecanismos de notificação em tempo real**. Ele promove **desacoplamento**, já que o sujeito não precisa conhecer detalhes de como os observadores respondem às mudanças.

## 18. O que o padrão Builder ajuda a evitar?

O padrão **Builder** ajuda a **evitar a complexidade de criar objetos com muitos parâmetros** ou diferentes configurações, que normalmente levaria a **construtores longos e confusos** (o chamado *telescoping constructor problem*).

Ele permite **construir objetos passo a passo**, separando a **representação de um objeto da sua construção**, tornando o código mais legível, flexível e fácil de manter. Além disso, facilita a criação de **variações complexas de objetos** sem precisar de múltiplos construtores ou subclasses.

## 19. Em quais cenários de aplicação o padrão Singleton é comumente utilizado, conforme citado nas aulas?

O padrão **Singleton** é comumente utilizado em cenários onde **é necessário garantir uma única instância de uma classe durante toda a execução do sistema**, geralmente para **coordenar ações ou compartilhar estado globalmente**. Alguns exemplos típicos citados nas aulas incluem:

- **Gerenciamento de configuração**: uma única instância que mantém parâmetros e opções do sistema.
- **Conexões com banco de dados**: evitar múltiplas conexões concorrentes desnecessárias.
- **Gerenciamento de logs**: um único objeto centraliza o registro de eventos e mensagens do sistema.
- **Gerenciadores de cache ou recursos compartilhados**: controlar o acesso a dados ou recursos que devem ser únicos.

Esses cenários aproveitam a característica do Singleton de **fornecer acesso global controlado** sem permitir múltiplas instâncias que poderiam gerar inconsistências.

## 20. Qual o objetivo principal do padrão Facade?

O objetivo principal do **padrão Facade** é **fornecer uma interface unificada e simplificada para um conjunto complexo de classes ou subsistemas**, facilitando o uso e reduzindo o acoplamento entre o cliente e a implementação interna.

Com o Facade, o cliente **não precisa conhecer detalhes internos** do sistema nem interagir diretamente com múltiplas classes; ele acessa todas as funcionalidades por meio de uma **interface única e consistente**, tornando o código mais legível, modular e fácil de manter.

## 21. Qual o foco principal do padrão de projetos Builder?

O foco principal do **padrão Builder** é **permitir a criação de objetos complexos de forma gradual, “por partes”**, separando a **construção do objeto da sua representação**. Isso torna o processo de criação mais organizado, flexível e legível, especialmente quando o objeto possui muitos parâmetros ou configurações opcionais.

## 22. Por que alguns autores consideram o padrão Singleton um antipadrão, conforme mencionado nas aulas?

A alternativa **(b)** está correta:
Alguns autores consideram o **Singleton um antipadrão** porque ele **viola o princípio da responsabilidade única**, concentrando controle e estado em uma única classe, e também **complica o gerenciamento em ambientes multi-thread**, exigindo cuidado extra para evitar condições de corrida. Além disso, o Singleton **dificulta testes unitários**, pois cria dependências globais difíceis de isolar.

As demais estão incorretas:

- **(a)** está errada, pois o Singleton **dificulta**, e não facilita, testes unitários.
- **(c)** está incorreta porque o Singleton **fornece acesso global**, não impede.
- **(d)** está errada, pois o problema não é acelerar a criação de instâncias, mas controlar a existência de apenas uma instância.

## 23. O que é o padrão de projetos Adapter?

O **padrão Adapter** é um **padrão estrutural** que tem como objetivo **permitir que classes com interfaces incompatíveis trabalhem juntas**. Ele atua como um “tradutor” entre a interface esperada pelo cliente e a interface existente de uma classe, tornando possível a integração de componentes que, de outra forma, não poderiam ser usados diretamente.

O Adapter é útil, por exemplo, quando se deseja **integrar bibliotecas ou APIs de terceiros** em um sistema existente sem modificar seu código interno, promovendo **reuso, flexibilidade e baixo acoplamento**. Ele pode ser implementado por **composição** (contendo o objeto adaptado) ou **herança** (estendendo a classe adaptada).
