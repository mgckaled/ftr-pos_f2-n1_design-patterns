# Complexidade (Big O)

> [Retornar](../../../../README.md#introdução) a página anterior

A **complexidade de algoritmo**, expressa pela **notação Big O** (lê-se “O grande”), é uma forma de **medir a eficiência** de um algoritmo, especialmente em termos de **tempo de execução** ou **uso de memória**, conforme o tamanho da entrada aumenta.

## Conceito

A notação **Big O** descreve o **crescimento assintótico** — ou seja, como o tempo ou o espaço necessário para executar um algoritmo **escala** à medida que o tamanho da entrada (geralmente chamado `n`) cresce.

Formalmente:

$$
T(n) = O(f(n))
$$

significa que o tempo de execução `T(n)` do algoritmo **cresce no máximo** tão rápido quanto `f(n)`, multiplicado por alguma constante, para valores grandes de `n`.

## Por que é útil

* **Compara algoritmos** de forma independente da máquina ou linguagem.
* **Ajuda a prever desempenho** para entradas grandes.
* **Orienta decisões de otimização** em projetos de software.

## Principais classes de complexidade

| Notação        | Nome         | Exemplo típico                              | Crescimento     |
| -------------- | ------------ | ------------------------------------------- | --------------- |
| **O(1)**       | Constante    | Acesso a um elemento em um array (`arr[i]`) | Melhor possível |
| **O(log n)**   | Logarítmica  | Busca binária                               | Muito eficiente |
| **O(n)**       | Linear       | Percorrer uma lista com `for`               | Razoável        |
| **O(n log n)** | Linearítmica | Ordenação por mergesort/quicksort           | Eficiente       |
| **O(n²)**      | Quadrática   | Duplo `for` (comparações par a par)         | Lento           |
| **O(2ⁿ)**      | Exponencial  | Problemas de força bruta (ex: subconjuntos) | Muito lento     |
| **O(n!)**      | Fatorial     | Permutações completas                       | Impraticável    |

## Exemplos em Python

### O(1) – Constante

```python
def acessar_elemento(lista, i):
    return lista[i]
```

A operação ocorre em **tempo constante**, independente do tamanho da lista.

### O(n) – Linear

```python
def soma_elementos(lista):
    total = 0
    for item in lista:
        total += item
    return total
```

O tempo cresce proporcionalmente ao número de elementos.

---

### O(n²) – Quadrática

```python
def pares_unicos(lista):
    for i in range(len(lista)):
        for j in range(len(lista)):
            print(lista[i], lista[j])
```

Cada elemento é comparado com todos os outros.

---

### O(log n) – Logarítmica

```python
def busca_binaria(lista, alvo):
    inicio, fim = 0, len(lista) - 1
    while inicio <= fim:
        meio = (inicio + fim) // 2
        if lista[meio] == alvo:
            return True
        elif lista[meio] < alvo:
            inicio = meio + 1
        else:
            fim = meio - 1
    return False
```

A cada iteração, o problema é reduzido pela metade.

---

## Resumo visual

[![Tabela de complexidades](https://upload.wikimedia.org/wikipedia/commons/7/7e/Comparison_computational_complexity.svg)](https://en.wikipedia.org/wiki/Big_O_notation)

## Relação entre Big O e Design Patterns

A **notação Big O** e os **design patterns** (padrões de projeto) pertencem a áreas diferentes da engenharia de software, mas **se complementam profundamente**.

* A **complexidade Big O** descreve o **custo computacional** (tempo e memória) de um algoritmo.
* Os **design patterns** definem **estruturas de código reutilizáveis** para resolver problemas recorrentes de forma organizada e extensível.

Embora um **padrão de projeto não determine diretamente a complexidade**, a **escolha do padrão** pode **influenciar o desempenho** — positiva ou negativamente — dependendo da forma como os objetos interagem e dos algoritmos que implementam.

## 1. Padrões estruturais e impacto em complexidade

Padrões estruturais (como **Decorator**, **Adapter**, **Proxy**, **Composite**) podem **aumentar a sobrecarga de chamadas** e afetar a **complexidade constante (O(1))**.

* **Exemplo**
  O padrão **Decorator** permite adicionar funcionalidades dinamicamente, mas cada camada adiciona uma **chamada indireta** adicional, o que **aumenta o custo constante** (embora a complexidade assintótica continue igual).

```python
class Notificador:
    def enviar(self, msg):
        print(f"Enviando: {msg}")

class NotificadorEmail:
    def __init__(self, notificador):
        self.notificador = notificador

    def enviar(self, msg):
        self.notificador.enviar(msg)
        print(f"Email enviado: {msg}")
```

Se houver 5 decoradores encadeados, o Big O continua **O(1)**, mas o tempo real aumenta linearmente no número de camadas.

## 2. Padrões comportamentais e algoritmos

Alguns padrões comportamentais encapsulam **estratégias de decisão e iteração**, e a **escolha da implementação interna** muda o Big O.

* **Strategy Pattern**
  Permite trocar o algoritmo em tempo de execução. A **eficiência depende da estratégia escolhida**.

```python
class OrdenacaoRapida:
    def ordenar(self, lista):
        return sorted(lista)  # O(n log n)

class OrdenacaoLenta:
    def ordenar(self, lista):
        return [min(lista)]  # apenas ilustrativo, O(n²)

class Contexto:
    def __init__(self, estrategia):
        self.estrategia = estrategia

    def executar(self, lista):
        return self.estrategia.ordenar(lista)
```

Aqui, a estrutura do padrão não muda a complexidade, mas **facilita escolher a melhor** (ex.: `O(n log n)` em vez de `O(n²)`).

## 3. Padrões criacionais e uso de memória

Padrões como **Singleton**, **Factory** e **Prototype** impactam **complexidade espacial (memória)** mais do que temporal.

* **Prototype Pattern** pode evitar recriação custosa de objetos (`O(n)` para inicialização) reutilizando clones (`O(1)` para cópia rasa).
* **Flyweight Pattern** reduz consumo de memória ao **compartilhar instâncias**, otimizando espaço de `O(n)` para `O(k)` (onde `k ≪ n`).

## 4. Padrões que influenciam escalabilidade

* **Observer Pattern**: a complexidade de notificação é **O(n)**, pois cada observador deve ser atualizado.
  Se a lista de observadores cresce, o impacto de Big O se torna relevante.

* **Mediator Pattern**: pode reduzir a complexidade de interações entre objetos de **O(n²)** (cada um falando com todos) para **O(n)** (todos falando com o mediador).

```python
# Sem mediador: O(n²)
for obj1 in objetos:
    for obj2 in objetos:
        if obj1 != obj2:
            obj1.enviar_para(obj2)

# Com mediador: O(n)
for obj in objetos:
    mediador.enviar(obj)
```

---

## 5. Decisão orientada a Big O

Na prática, a escolha de um padrão deve equilibrar **três fatores principais**:

| Critério                                    | Influência                                                                   |
| ------------------------------------------- | ---------------------------------------------------------------------------- |
| **Complexidade Big O**                      | Evitar algoritmos ou estruturas com escalabilidade ruim.                     |
| **Complexidade de design**                  | Evitar padrões que compliquem o código desnecessariamente.                   |
| **Trade-offs de desempenho vs. manutenção** | Às vezes, um pequeno aumento em O(1) compensa uma arquitetura mais flexível. |

---

## 6. Resumo da relação

| Categoria de Padrão | Impacto comum em Big O                             | Exemplo de influência |
| ------------------- | -------------------------------------------------- | --------------------- |
| **Comportamental**  | Afeta **tempo de execução** (mudança de algoritmo) | Strategy, Iterator    |
| **Estrutural**      | Afeta **constantes de tempo e memória**            | Decorator, Composite  |
| **Criacional**      | Afeta **uso de memória e custo de inicialização**  | Flyweight, Prototype  |
| **Arquitetural**    | Afeta **complexidade de comunicação**              | Mediator, Observer    |

---

## Conclusão

A **notação Big O** orienta a **escolha de implementações dentro de um design pattern**, e não do padrão em si.
Um bom desenvolvedor deve:

* Usar o **padrão certo** para manter o código limpo e extensível.
* Implementar a **estratégia ou estrutura interna mais eficiente** conforme a análise de Big O.

Assim, alcança-se o equilíbrio entre **arquitetura elegante** e **desempenho escalável**.
