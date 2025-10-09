# Iterator Pattern

> [!NOTE]
> [Retornar](../../../../README.md#padrões-comportamentais-behavioral-patterns) a página anterior
>
> [SLIDES](../presentations/7_iterator.pdf) das aulas
>
> [CÓDIDO](../../../../src/g_iterator/) dado pelo professor

## Índice

- [Iterator Pattern](#iterator-pattern)
  - [Índice](#índice)
  - [Conceito Fundamental](#conceito-fundamental)
  - [Anatomia do Padrão](#anatomia-do-padrão)
  - [Implementações Profissionais](#implementações-profissionais)
    - [Em TypeScript](#em-typescript)
      - [1. **Iterator para Estrutura de Dados Customizada**](#1-iterator-para-estrutura-de-dados-customizada)
      - [2. **Iterator para Árvore Binária (DFS/BFS)**](#2-iterator-para-árvore-binária-dfsbfs)
    - [Em Python](#em-python)
      - [1. **Iterator para Paginação de Dados**](#1-iterator-para-paginação-de-dados)
      - [2. **Iterator com Python Generator (Pythonic)**](#2-iterator-com-python-generator-pythonic)
      - [3. **Iterator Customizado com Protocolo Python**](#3-iterator-customizado-com-protocolo-python)
  - [Quando Usar Iterator](#quando-usar-iterator)
    - [1. Estrutura Interna Deve Ser Oculta](#1-estrutura-interna-deve-ser-oculta)
    - [2. Múltiplas Formas de Travessia](#2-múltiplas-formas-de-travessia)
    - [3. Interface Uniforme para Coleções Diferentes](#3-interface-uniforme-para-coleções-diferentes)
    - [4. Lazy Loading / Processamento Sob Demanda](#4-lazy-loading--processamento-sob-demanda)
  - [Quando EVITAR Iterator](#quando-evitar-iterator)
    - [1. Coleção Já Tem Iterator Nativo](#1-coleção-já-tem-iterator-nativo)
    - [2. Acesso Aleatório É Necessário](#2-acesso-aleatório-é-necessário)
    - [3. Travessia É Trivial](#3-travessia-é-trivial)
    - [4. Performance É Crítica](#4-performance-é-crítica)
  - [Iterator em Linguagens Modernas](#iterator-em-linguagens-modernas)
    - [TypeScript/JavaScript](#typescriptjavascript)
    - [Python](#python)
  - [Resumo](#resumo)

## Conceito Fundamental

O **Iterator** fornece uma maneira de **acessar sequencialmente** os elementos de uma coleção sem expor sua representação interna (lista, árvore, grafo, etc.). Separa a lógica de travessia da estrutura de dados, permitindo múltiplas formas de percorrer a mesma coleção.

**Analogia:** Como um controle remoto de TV - você navega pelos canais com "próximo/anterior" sem precisar saber como os canais são armazenados internamente (array, lista encadeada, etc.).

## Anatomia do Padrão

**Elementos essenciais**:

1. **Iterator**: Interface que define `next()`, `hasNext()`, `current()`
2. **Concrete Iterator**: Implementa travessia específica
3. **Aggregate/Collection**: Interface que retorna Iterator
4. **Concrete Aggregate**: Cria iterators concretos

**Características chave**:

- Encapsula lógica de travessia
- Permite múltiplos iterators simultâneos
- Suporta diferentes algoritmos de travessia
- Cursor independente da coleção

## Implementações Profissionais

### Em TypeScript

#### 1. **Iterator para Estrutura de Dados Customizada**

```typescript
// Iterator Interface
interface Iterator<T> {
  next(): T | null;
  hasNext(): boolean;
  current(): T | null;
}

// Aggregate Interface
interface Iterable<T> {
  createIterator(): Iterator<T>;
}

// Concrete Aggregate - Coleção de livros
class Book {
  constructor(
    public title: string,
    public author: string,
    public year: number,
    public genre: string
  ) {}

  toString(): string {
    return `"${this.title}" by ${this.author} (${this.year})`;
  }
}

class BookCollection implements Iterable<Book> {
  private books: Book[] = [];

  addBook(book: Book): void {
    this.books.push(book);
  }

  getBooks(): Book[] {
    return [...this.books]; // Cópia para proteger dados internos
  }

  // Factory methods para diferentes iterators
  createIterator(): Iterator<Book> {
    return new SequentialIterator(this.books);
  }

  createReverseIterator(): Iterator<Book> {
    return new ReverseIterator(this.books);
  }

  createGenreIterator(genre: string): Iterator<Book> {
    return new GenreFilterIterator(this.books, genre);
  }

  createYearRangeIterator(startYear: number, endYear: number): Iterator<Book> {
    return new YearRangeIterator(this.books, startYear, endYear);
  }
}

// Concrete Iterator 1 - Travessia sequencial
class SequentialIterator implements Iterator<Book> {
  private position: number = 0;

  constructor(private collection: Book[]) {}

  next(): Book | null {
    if (this.hasNext()) {
      return this.collection[this.position++];
    }
    return null;
  }

  hasNext(): boolean {
    return this.position < this.collection.length;
  }

  current(): Book | null {
    return this.collection[this.position] || null;
  }
}

// Concrete Iterator 2 - Travessia reversa
class ReverseIterator implements Iterator<Book> {
  private position: number;

  constructor(private collection: Book[]) {
    this.position = collection.length - 1;
  }

  next(): Book | null {
    if (this.hasNext()) {
      return this.collection[this.position--];
    }
    return null;
  }

  hasNext(): boolean {
    return this.position >= 0;
  }

  current(): Book | null {
    return this.collection[this.position] || null;
  }
}

// Concrete Iterator 3 - Filtro por gênero
class GenreFilterIterator implements Iterator<Book> {
  private filteredBooks: Book[];
  private position: number = 0;

  constructor(collection: Book[], private genre: string) {
    this.filteredBooks = collection.filter(
      book => book.genre.toLowerCase() === genre.toLowerCase()
    );
  }

  next(): Book | null {
    if (this.hasNext()) {
      return this.filteredBooks[this.position++];
    }
    return null;
  }

  hasNext(): boolean {
    return this.position < this.filteredBooks.length;
  }

  current(): Book | null {
    return this.filteredBooks[this.position] || null;
  }
}

// Concrete Iterator 4 - Filtro por período
class YearRangeIterator implements Iterator<Book> {
  private filteredBooks: Book[];
  private position: number = 0;

  constructor(
    collection: Book[],
    private startYear: number,
    private endYear: number
  ) {
    this.filteredBooks = collection.filter(
      book => book.year >= startYear && book.year <= endYear
    );
  }

  next(): Book | null {
    if (this.hasNext()) {
      return this.filteredBooks[this.position++];
    }
    return null;
  }

  hasNext(): boolean {
    return this.position < this.filteredBooks.length;
  }

  current(): Book | null {
    return this.filteredBooks[this.position] || null;
  }
}

// Cliente
function demonstrateIterators() {
  const library = new BookCollection();
  
  library.addBook(new Book("1984", "George Orwell", 1949, "Fiction"));
  library.addBook(new Book("Clean Code", "Robert Martin", 2008, "Tech"));
  library.addBook(new Book("The Hobbit", "J.R.R. Tolkien", 1937, "Fantasy"));
  library.addBook(new Book("Refactoring", "Martin Fowler", 1999, "Tech"));
  library.addBook(new Book("Dune", "Frank Herbert", 1965, "Sci-Fi"));

  console.log("=== Sequential Iteration ===");
  let iterator = library.createIterator();
  while (iterator.hasNext()) {
    console.log(`📖 ${iterator.next()}`);
  }

  console.log("\n=== Reverse Iteration ===");
  iterator = library.createReverseIterator();
  while (iterator.hasNext()) {
    console.log(`📖 ${iterator.next()}`);
  }

  console.log("\n=== Tech Books Only ===");
  iterator = library.createGenreIterator("Tech");
  while (iterator.hasNext()) {
    console.log(`💻 ${iterator.next()}`);
  }

  console.log("\n=== Books from 1940-1970 ===");
  iterator = library.createYearRangeIterator(1940, 1970);
  while (iterator.hasNext()) {
    console.log(`📚 ${iterator.next()}`);
  }
}

demonstrateIterators();
```

#### 2. **Iterator para Árvore Binária (DFS/BFS)**

```typescript
// Node da árvore
class TreeNode<T> {
  constructor(
    public value: T,
    public left: TreeNode<T> | null = null,
    public right: TreeNode<T> | null = null
  ) {}
}

// Binary Tree com múltiplos iterators
class BinaryTree<T> implements Iterable<T> {
  constructor(public root: TreeNode<T> | null = null) {}

  createIterator(): Iterator<T> {
    return new InOrderIterator(this.root);
  }

  createPreOrderIterator(): Iterator<T> {
    return new PreOrderIterator(this.root);
  }

  createPostOrderIterator(): Iterator<T> {
    return new PostOrderIterator(this.root);
  }

  createBFSIterator(): Iterator<T> {
    return new BFSIterator(this.root);
  }
}

// Iterator 1 - In-Order (esquerda, raiz, direita)
class InOrderIterator<T> implements Iterator<T> {
  private stack: TreeNode<T>[] = [];
  private current: TreeNode<T> | null;

  constructor(root: TreeNode<T> | null) {
    this.current = root;
    this.pushLeft(this.current);
  }

  private pushLeft(node: TreeNode<T> | null): void {
    while (node) {
      this.stack.push(node);
      node = node.left;
    }
  }

  next(): T | null {
    if (!this.hasNext()) return null;

    const node = this.stack.pop()!;
    this.pushLeft(node.right);
    return node.value;
  }

  hasNext(): boolean {
    return this.stack.length > 0;
  }

  current(): T | null {
    return this.stack[this.stack.length - 1]?.value || null;
  }
}

// Iterator 2 - Pre-Order (raiz, esquerda, direita)
class PreOrderIterator<T> implements Iterator<T> {
  private stack: TreeNode<T>[] = [];

  constructor(root: TreeNode<T> | null) {
    if (root) this.stack.push(root);
  }

  next(): T | null {
    if (!this.hasNext()) return null;

    const node = this.stack.pop()!;
    
    // Push direita primeiro (LIFO)
    if (node.right) this.stack.push(node.right);
    if (node.left) this.stack.push(node.left);

    return node.value;
  }

  hasNext(): boolean {
    return this.stack.length > 0;
  }

  current(): T | null {
    return this.stack[this.stack.length - 1]?.value || null;
  }
}

// Iterator 3 - Post-Order (esquerda, direita, raiz)
class PostOrderIterator<T> implements Iterator<T> {
  private stack: TreeNode<T>[] = [];
  private lastVisited: TreeNode<T> | null = null;

  constructor(root: TreeNode<T> | null) {
    this.pushLeft(root);
  }

  private pushLeft(node: TreeNode<T> | null): void {
    while (node) {
      this.stack.push(node);
      node = node.left;
    }
  }

  next(): T | null {
    if (!this.hasNext()) return null;

    let node: TreeNode<T> | null = null;

    while (this.stack.length > 0) {
      node = this.stack[this.stack.length - 1];

      if (node.right && node.right !== this.lastVisited) {
        this.pushLeft(node.right);
      } else {
        node = this.stack.pop()!;
        this.lastVisited = node;
        return node.value;
      }
    }

    return null;
  }

  hasNext(): boolean {
    return this.stack.length > 0;
  }

  current(): T | null {
    return this.stack[this.stack.length - 1]?.value || null;
  }
}

// Iterator 4 - BFS (Breadth-First Search)
class BFSIterator<T> implements Iterator<T> {
  private queue: TreeNode<T>[] = [];

  constructor(root: TreeNode<T> | null) {
    if (root) this.queue.push(root);
  }

  next(): T | null {
    if (!this.hasNext()) return null;

    const node = this.queue.shift()!;
    
    if (node.left) this.queue.push(node.left);
    if (node.right) this.queue.push(node.right);

    return node.value;
  }

  hasNext(): boolean {
    return this.queue.length > 0;
  }

  current(): T | null {
    return this.queue[0]?.value || null;
  }
}

// Uso
function demonstrateTreeIterators() {
  // Construindo árvore:
  //       1
  //      / \
  //     2   3
  //    / \
  //   4   5
  
  const tree = new BinaryTree(
    new TreeNode(1,
      new TreeNode(2,
        new TreeNode(4),
        new TreeNode(5)
      ),
      new TreeNode(3)
    )
  );

  console.log("=== In-Order (4,2,5,1,3) ===");
  let iterator = tree.createIterator();
  const inOrder: number[] = [];
  while (iterator.hasNext()) {
    inOrder.push(iterator.next()!);
  }
  console.log(inOrder.join(', '));

  console.log("\n=== Pre-Order (1,2,4,5,3) ===");
  iterator = tree.createPreOrderIterator();
  const preOrder: number[] = [];
  while (iterator.hasNext()) {
    preOrder.push(iterator.next()!);
  }
  console.log(preOrder.join(', '));

  console.log("\n=== Post-Order (4,5,2,3,1) ===");
  iterator = tree.createPostOrderIterator();
  const postOrder: number[] = [];
  while (iterator.hasNext()) {
    postOrder.push(iterator.next()!);
  }
  console.log(postOrder.join(', '));

  console.log("\n=== BFS (1,2,3,4,5) ===");
  iterator = tree.createBFSIterator();
  const bfs: number[] = [];
  while (iterator.hasNext()) {
    bfs.push(iterator.next()!);
  }
  console.log(bfs.join(', '));
}

demonstrateTreeIterators();
```

### Em Python

#### 1. **Iterator para Paginação de Dados**

```python
from typing import TypeVar, Generic, List, Optional
from abc import ABC, abstractmethod

T = TypeVar('T')

# Iterator Interface
class Iterator(ABC, Generic[T]):
    @abstractmethod
    def __next__(self) -> T:
        pass
    
    @abstractmethod
    def has_next(self) -> bool:
        pass

# Aggregate Interface
class IterableCollection(ABC, Generic[T]):
    @abstractmethod
    def create_iterator(self) -> Iterator[T]:
        pass

# Concrete Aggregate - API com paginação
class PaginatedAPI:
    def __init__(self, total_items: int, page_size: int = 10):
        # Simula dados de API
        self.data = [f"Item-{i}" for i in range(1, total_items + 1)]
        self.page_size = page_size
    
    def fetch_page(self, page_number: int) -> List[str]:
        """Simula chamada de API para página específica"""
        start = page_number * self.page_size
        end = start + self.page_size
        
        print(f"🌐 Fetching page {page_number + 1} (items {start + 1}-{min(end, len(self.data))})")
        
        return self.data[start:end]
    
    def get_total_pages(self) -> int:
        return (len(self.data) + self.page_size - 1) // self.page_size

# Concrete Iterator - Lazy loading de páginas
class PaginatedIterator(Iterator[str]):
    def __init__(self, api: PaginatedAPI):
        self.api = api
        self.current_page = 0
        self.current_items: List[str] = []
        self.item_index = 0
        self._load_next_page()
    
    def _load_next_page(self) -> bool:
        """Carrega próxima página (lazy)"""
        if self.current_page >= self.api.get_total_pages():
            return False
        
        self.current_items = self.api.fetch_page(self.current_page)
        self.current_page += 1
        self.item_index = 0
        
        return len(self.current_items) > 0
    
    def __next__(self) -> str:
        if not self.has_next():
            raise StopIteration
        
        # Se terminou items da página atual, carrega próxima
        if self.item_index >= len(self.current_items):
            if not self._load_next_page():
                raise StopIteration
        
        item = self.current_items[self.item_index]
        self.item_index += 1
        return item
    
    def has_next(self) -> bool:
        # Tem items na página atual ou tem mais páginas
        return (self.item_index < len(self.current_items) or 
                self.current_page < self.api.get_total_pages())
    
    def __iter__(self):
        return self

# Wrapper para tornar API iterável
class PaginatedCollection(IterableCollection[str]):
    def __init__(self, api: PaginatedAPI):
        self.api = api
    
    def create_iterator(self) -> Iterator[str]:
        return PaginatedIterator(self.api)
    
    def __iter__(self):
        return self.create_iterator()

# Uso
print("=== Paginated API Iterator ===\n")

api = PaginatedAPI(total_items=35, page_size=10)
collection = PaginatedCollection(api)

# Iterator carrega páginas sob demanda
iterator = collection.create_iterator()

print("First 15 items:")
for i in range(15):
    if iterator.has_next():
        print(f"  {next(iterator)}")

print("\n=== Using Python's for loop ===\n")

# Pythonic way - usa __iter__ e __next__
api2 = PaginatedAPI(total_items=25, page_size=5)
collection2 = PaginatedCollection(api2)

for item in collection2:
    print(f"  📦 {item}")
```

#### 2. **Iterator com Python Generator (Pythonic)**

```python
from typing import Generator, Any, List
import time

# Python generators são iterators nativos
class SocialMediaFeed:
    def __init__(self, user_id: str):
        self.user_id = user_id
        self.posts = self._fetch_initial_posts()
    
    def _fetch_initial_posts(self) -> List[dict]:
        """Simula carregamento inicial"""
        return [
            {'id': i, 'content': f'Post {i}', 'likes': i * 10}
            for i in range(1, 6)
        ]
    
    def _fetch_more_posts(self, last_id: int) -> List[dict]:
        """Simula infinite scroll"""
        print(f"🔄 Loading more posts after ID {last_id}...")
        time.sleep(0.5)  # Simula latência de rede
        
        return [
            {'id': last_id + i, 'content': f'Post {last_id + i}', 
             'likes': (last_id + i) * 10}
            for i in range(1, 6)
        ]
    
    # Generator como iterator (Pythonic!)
    def infinite_scroll(self) -> Generator[dict, None, None]:
        """
        Generator que implementa infinite scroll.
        Lazy evaluation - carrega sob demanda.
        """
        # Retorna posts iniciais
        for post in self.posts:
            yield post
        
        # Infinite scroll - carrega mais conforme necessário
        last_id = self.posts[-1]['id']
        
        while True:
            new_posts = self._fetch_more_posts(last_id)
            
            if not new_posts:
                break
            
            for post in new_posts:
                yield post
            
            last_id = new_posts[-1]['id']
    
    # Generator com filtro
    def popular_posts(self, min_likes: int = 50) -> Generator[dict, None, None]:
        """Generator que filtra posts populares"""
        for post in self.infinite_scroll():
            if post['likes'] >= min_likes:
                yield post
    
    # Generator com transformação
    def post_titles(self) -> Generator[str, None, None]:
        """Generator que extrai apenas títulos"""
        for post in self.infinite_scroll():
            yield post['content']

# Uso
print("=== Infinite Scroll Iterator ===\n")

feed = SocialMediaFeed('user123')

print("First 12 posts:")
for i, post in enumerate(feed.infinite_scroll(), 1):
    print(f"  📱 {post['content']} ({post['likes']} likes)")
    
    if i >= 12:  # Limita para demo
        break

print("\n=== Popular Posts (>= 50 likes) ===\n")

for i, post in enumerate(feed.popular_posts(min_likes=50), 1):
    print(f"  🔥 {post['content']} ({post['likes']} likes)")
    
    if i >= 8:
        break

print("\n=== Post Titles Only ===\n")

for i, title in enumerate(feed.post_titles(), 1):
    print(f"  📝 {title}")
    
    if i >= 10:
        break
```

#### 3. **Iterator Customizado com Protocolo Python**

```python
from typing import Any, List
from collections.abc import Iterator as ABCIterator

# Implementando protocolo de iterator Python
class MatrixIterator(ABCIterator):
    """Iterator que percorre matriz em diferentes padrões"""
    
    def __init__(self, matrix: List[List[int]], pattern: str = 'row'):
        self.matrix = matrix
        self.pattern = pattern
        self.positions = self._calculate_positions()
        self.index = 0
    
    def _calculate_positions(self) -> List[tuple]:
        """Calcula ordem de travessia baseada no padrão"""
        rows, cols = len(self.matrix), len(self.matrix[0])
        
        if self.pattern == 'row':
            # Row-major order
            return [(i, j) for i in range(rows) for j in range(cols)]
        
        elif self.pattern == 'column':
            # Column-major order
            return [(i, j) for j in range(cols) for i in range(rows)]
        
        elif self.pattern == 'diagonal':
            # Diagonal travessia
            positions = []
            # Diagonais superiores
            for d in range(cols):
                i, j = 0, d
                while i < rows and j >= 0:
                    positions.append((i, j))
                    i += 1
                    j -= 1
            # Diagonais inferiores
            for d in range(1, rows):
                i, j = d, cols - 1
                while i < rows and j >= 0:
                    positions.append((i, j))
                    i += 1
                    j -= 1
            return positions
        
        elif self.pattern == 'spiral':
            # Espiral (complexo!)
            positions = []
            top, bottom, left, right = 0, rows - 1, 0, cols - 1
            
            while top <= bottom and left <= right:
                # Direita
                for j in range(left, right + 1):
                    positions.append((top, j))
                top += 1
                
                # Baixo
                for i in range(top, bottom + 1):
                    positions.append((i, right))
                right -= 1
                
                # Esquerda
                if top <= bottom:
                    for j in range(right, left - 1, -1):
                        positions.append((bottom, j))
                    bottom -= 1
                
                # Cima
                if left <= right:
                    for i in range(bottom, top - 1, -1):
                        positions.append((i, left))
                    left += 1
            
            return positions
        
        return []
    
    def __iter__(self):
        return self
    
    def __next__(self) -> int:
        if self.index >= len(self.positions):
            raise StopIteration
        
        i, j = self.positions[self.index]
        self.index += 1
        return self.matrix[i][j]

# Collection que suporta múltiplos patterns
class Matrix:
    def __init__(self, data: List[List[int]]):
        self.data = data
    
    def __iter__(self):
        """Iterator padrão (row-major)"""
        return MatrixIterator(self.data, 'row')
    
    def iter_column(self):
        """Iterator por coluna"""
        return MatrixIterator(self.data, 'column')
    
    def iter_diagonal(self):
        """Iterator diagonal"""
        return MatrixIterator(self.data, 'diagonal')
    
    def iter_spiral(self):
        """Iterator espiral"""
        return MatrixIterator(self.data, 'spiral')
    
    def __repr__(self):
        return '\n'.join([' '.join(map(str, row)) for row in self.data])

# Uso
matrix = Matrix([
    [1,  2,  3,  4],
    [5,  6,  7,  8],
    [9, 10, 11, 12]
])

print("Matrix:")
print(matrix)

print("\n=== Row-major (default) ===")
print(list(matrix))

print("\n=== Column-major ===")
print(list(matrix.iter_column()))

print("\n=== Diagonal ===")
print(list(matrix.iter_diagonal()))

print("\n=== Spiral ===")
print(list(matrix.iter_spiral()))
```

## Quando Usar Iterator

### 1. Estrutura Interna Deve Ser Oculta

```python
# Cliente não deve saber se é lista, árvore ou grafo
for item in collection:  # Abstração!
    process(item)
```

### 2. Múltiplas Formas de Travessia

```typescript
tree.createInOrderIterator()
tree.createPreOrderIterator()
tree.createBFSIterator()
```

### 3. Interface Uniforme para Coleções Diferentes

```python
# Mesma interface para lista, set, árvore, grafo
for item in any_collection:
    print(item)
```

### 4. Lazy Loading / Processamento Sob Demanda

```python
# Generator não carrega tudo na memória
for item in infinite_stream():  # Processa um por vez
    if condition:
        break
```

## Quando EVITAR Iterator

### 1. Coleção Já Tem Iterator Nativo

```python
# DESNECESSÁRIO: Python já tem iterators nativos
class MyListIterator:  # Reinventando a roda
    pass

# MELHOR: Use built-in
for item in my_list:
    pass
```

### 2. Acesso Aleatório É Necessário

```typescript
// RUIM: Iterator para acesso por índice
while (iterator.hasNext()) {
    if (needIndex5) iterator.jumpTo(5);  // Não é propósito do iterator
}

// MELHOR: Acesso direto
const item = array[5];
```

### 3. Travessia É Trivial

```python
# OVERKILL: Iterator para loop simples
class SimpleIterator:
    def __init__(self, items):
        self.items = items
        self.index = 0

# MELHOR: Loop direto
for item in items:
    pass
```

### 4. Performance É Crítica

```typescript
// Iterator adiciona overhead
for (let i = 0; i < 1000000; i++) {
    iterator.next();  // Chamadas de função custosas
}

// Acesso direto é mais rápido
for (let i = 0; i < array.length; i++) {
    process(array[i]);
}
```

## Iterator em Linguagens Modernas

### TypeScript/JavaScript

```typescript
// Protocol nativo
class MyCollection {
  *[Symbol.iterator]() {  // Generator
    yield 1;
    yield 2;
    yield 3;
  }
}

for (const item of new MyCollection()) {
  console.log(item);
}
```

### Python

```python
# Protocol __iter__ e __next__
class MyCollection:
    def __iter__(self):
        return self
    
    def __next__(self):
        # ...
        raise StopIteration

# Ou generator (mais simples)
def my_generator():
    yield 1
    yield 2
    yield 3
```

## Resumo

**Iterator é ideal para:**

- Esconder estrutura interna de coleções
- Suportar múltiplas formas de travessia
- Lazy loading e processamento sob demanda
- Interface uniforme para diferentes coleções

**Evite Iterator para:**

- Linguagens com iterators nativos (use os built-in)
- Acesso aleatório frequente
- Travessias triviais
- Loops de performance crítica

**Regra de ouro:** Use Iterator quando precisa abstrair a travessia de estruturas complexas ou oferecer múltiplas formas de percorrer a mesma coleção. Para coleções simples, use os iterators nativos da linguagem.
