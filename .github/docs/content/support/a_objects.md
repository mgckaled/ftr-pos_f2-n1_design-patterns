# O Que É Um Objeto?

> [Retornar](../../../../README.md#introdução)

## Para Uma Criança de 5 Anos

**Um objeto é uma "coisa" no computador que tem nome e pode fazer coisas.**

Como seu **cachorro de brinquedo**:

- Tem um **nome** (Rex)
- Tem **características** (é marrom, tem 4 patas)
- Pode **fazer coisas** (latir, correr)

No computador é igual:

```plaintext
Objeto: meuCachorro
- nome: "Rex"
- cor: "marrom"
- latir() → "Au au!"
```

Você pode ter vários objetos diferentes, como vários brinquedos diferentes!

---

## Para Um Estudante

**Um objeto é uma entidade que combina dados (propriedades) e comportamentos (métodos) em uma única unidade.**

**Características:**

- **Estado**: valores das propriedades
- **Comportamento**: métodos que pode executar
- **Identidade**: único na memória

**Exemplo:**

```python
# Objeto = dados + comportamento
carro = {
    "marca": "Toyota",      # Estado (dados)
    "velocidade": 0,
    "acelerar": lambda: ..., # Comportamento (método)
}
```

**Diferença importante:**

- **Classe**: molde/blueprint
- **Instância/Objeto**: o "biscoito" feito do molde

Em programação, "instância" e "objeto" são praticamente sinônimos - uma instância É um objeto criado a partir de uma classe.

---

## Para Um Profissional

**Um objeto é uma estrutura de dados que encapsula estado (fields) e comportamento (methods), representando uma entidade com identidade única em memória.**

**Definição formal:**

```plaintext
Objeto = Estado + Comportamento + Identidade
```

**Na prática:**

```typescript
// Objeto literal (JavaScript)
const user = {
  name: "Alice",           // Estado
  email: "a@example.com",
  login() { /* ... */ }    // Comportamento
};

// Objeto de instância (TypeScript/Java)
const user = new User("Alice", "a@example.com");
```

**Terminologia:**

- **Objeto genérico**: qualquer estrutura com dados + comportamento (dict, literal, instance)
- **Instância**: objeto especificamente criado de uma classe via `new`
- **Prática**: usados intercambiavelmente em OOP

**Memory layout:**

```plaintext
Heap: [vtable_ptr | field1 | field2 | ... ]
       ↓
    [method pointers]
```

**Conceitos relacionados:**

- **First-class objects**: tratados como valores (passados, retornados)
- **Value objects**: imutáveis, definidos por valores
- **Reference types**: acessados via ponteiro/referência
