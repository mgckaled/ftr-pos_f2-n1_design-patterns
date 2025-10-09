# Builder Pattern

> [!NOTE]
> [Retornar](../../../../README.md#padrões-criacionais-creational-patterns) a página anterior
>
> [SLIDES](../presentations/2_builder.pdf) das aulas
>
> [CÓDIDO](../../../../src/b_builder/) dado pelo professor

## Índice

- [Builder Pattern](#builder-pattern)
  - [Índice](#índice)
  - [Conceito Fundamental](#conceito-fundamental)
  - [Anatomia do Padrão](#anatomia-do-padrão)
  - [Implementações Profissionais](#implementações-profissionais)
    - [TypeScript: Múltiplas Abordagens](#typescript-múltiplas-abordagens)
      - [1. **Builder Fluente (Mais Comum)**](#1-builder-fluente-mais-comum)
      - [2. **Builder com Director (SQL Query)**](#2-builder-com-director-sql-query)
      - [3. **Builder Stepwise (Type-Safe)**](#3-builder-stepwise-type-safe)
    - [Python: Múltiplas Abordagens](#python-múltiplas-abordagens)
      - [1. **Builder Clássico**](#1-builder-clássico)
      - [2. **Builder com Context Manager**](#2-builder-com-context-manager)
      - [3. **Builder com Director (Document Generation)**](#3-builder-com-director-document-generation)
      - [4. **Builder com Decorators (Pythonic)**](#4-builder-com-decorators-pythonic)
  - [Quando Usar Builder](#quando-usar-builder)
    - [1. Muitos Parâmetros de Construção](#1-muitos-parâmetros-de-construção)
    - [2. Configurações Opcionais Complexas](#2-configurações-opcionais-complexas)
    - [3. Validação Complexa Durante Construção](#3-validação-complexa-durante-construção)
    - [4. Objetos Imutáveis](#4-objetos-imutáveis)
    - [5. Múltiplas Representações\*\*](#5-múltiplas-representações)
  - [Quando EVITAR Builder](#quando-evitar-builder)
    - [1. Objeto Simples com Poucos Parâmetros](#1-objeto-simples-com-poucos-parâmetros)
    - [2. Parâmetros Nomeados Suficientes](#2-parâmetros-nomeados-suficientes)
    - [3. Overhead Desnecessário](#3-overhead-desnecessário)
    - [4. Performance Crítica](#4-performance-crítica)
  - [Alternativas ao Builder](#alternativas-ao-builder)
    - [1. Named Parameters / Kwargs](#1-named-parameters--kwargs)
    - [2. Dataclasses com Defaults](#2-dataclasses-com-defaults)
    - [3. Factory Methods](#3-factory-methods)
  - [Resumo](#resumo)

## Conceito Fundamental

O **Builder** separa a construção de um objeto complexo de sua representação, permitindo criar diferentes representações usando o mesmo processo de construção. Resolve o problema de construtores com muitos parâmetros e objetos com configurações opcionais complexas.

## Anatomia do Padrão

**Elementos essenciais**:

1. **Builder**: Interface que define passos de construção
2. **Concrete Builder**: Implementa os passos e mantém o produto
3. **Director** (opcional): Orquestra a ordem de construção
4. **Product**: Objeto complexo sendo construído

**Problema que resolve**:

- Construtores telescópicos (muitos parâmetros)
- Objetos com muitas configurações opcionais
- Validação complexa durante construção
- Imutabilidade após construção

## Implementações Profissionais

### TypeScript: Múltiplas Abordagens

#### 1. **Builder Fluente (Mais Comum)**

```typescript
// Product - Objeto complexo
class HttpRequest {
  private constructor(
    public readonly url: string,
    public readonly method: string,
    public readonly headers: Map<string, string>,
    public readonly body?: any,
    public readonly timeout?: number,
    public readonly retries?: number
  ) {}

  static builder(url: string): HttpRequestBuilder {
    return new HttpRequestBuilder(url);
  }

  toString(): string {
    return `${this.method} ${this.url}`;
  }
}

// Builder com interface fluente
class HttpRequestBuilder {
  private method: string = 'GET';
  private headers: Map<string, string> = new Map();
  private body?: any;
  private timeout: number = 30000;
  private retries: number = 3;

  constructor(private url: string) {}

  setMethod(method: 'GET' | 'POST' | 'PUT' | 'DELETE'): this {
    this.method = method;
    return this;
  }

  addHeader(key: string, value: string): this {
    this.headers.set(key, value);
    return this;
  }

  setBody(body: any): this {
    this.body = body;
    return this;
  }

  setTimeout(timeout: number): this {
    this.timeout = timeout;
    return this;
  }

  setRetries(retries: number): this {
    this.retries = retries;
    return this;
  }

  // Validação antes de construir
  build(): HttpRequest {
    if (this.body && this.method === 'GET') {
      throw new Error('GET requests cannot have body');
    }
    
    return new HttpRequest(
      this.url,
      this.method,
      this.headers,
      this.body,
      this.timeout,
      this.retries
    );
  }
}

// Uso
const request = HttpRequest.builder('https://api.example.com/users')
  .setMethod('POST')
  .addHeader('Content-Type', 'application/json')
  .addHeader('Authorization', 'Bearer token123')
  .setBody({ name: 'Alice', email: 'alice@example.com' })
  .setTimeout(5000)
  .setRetries(5)
  .build();

console.log(request.toString()); // POST https://api.example.com/users
```

#### 2. **Builder com Director (SQL Query)**

```typescript
// Product
class SQLQuery {
  constructor(
    public readonly query: string,
    public readonly params: any[]
  ) {}
}

// Builder Interface
interface QueryBuilder {
  select(...columns: string[]): this;
  from(table: string): this;
  where(condition: string, ...params: any[]): this;
  orderBy(column: string, direction?: 'ASC' | 'DESC'): this;
  limit(limit: number): this;
  build(): SQLQuery;
}

// Concrete Builder
class PostgreSQLQueryBuilder implements QueryBuilder {
  private selectedColumns: string[] = ['*'];
  private tableName: string = '';
  private conditions: string[] = [];
  private params: any[] = [];
  private orderByClause: string = '';
  private limitValue?: number;

  select(...columns: string[]): this {
    this.selectedColumns = columns;
    return this;
  }

  from(table: string): this {
    this.tableName = table;
    return this;
  }

  where(condition: string, ...params: any[]): this {
    this.conditions.push(condition);
    this.params.push(...params);
    return this;
  }

  orderBy(column: string, direction: 'ASC' | 'DESC' = 'ASC'): this {
    this.orderByClause = `ORDER BY ${column} ${direction}`;
    return this;
  }

  limit(limit: number): this {
    this.limitValue = limit;
    return this;
  }

  build(): SQLQuery {
    if (!this.tableName) {
      throw new Error('Table name is required');
    }

    let query = `SELECT ${this.selectedColumns.join(', ')} FROM ${this.tableName}`;

    if (this.conditions.length > 0) {
      query += ` WHERE ${this.conditions.join(' AND ')}`;
    }

    if (this.orderByClause) {
      query += ` ${this.orderByClause}`;
    }

    if (this.limitValue) {
      query += ` LIMIT ${this.limitValue}`;
    }

    return new SQLQuery(query, this.params);
  }
}

// Director (opcional) - Encapsula queries comuns
class QueryDirector {
  constructor(private builder: QueryBuilder) {}

  getUserById(userId: number): SQLQuery {
    return this.builder
      .select('id', 'name', 'email', 'created_at')
      .from('users')
      .where('id = $1', userId)
      .build();
  }

  getActiveUsers(limit: number = 10): SQLQuery {
    return this.builder
      .select('*')
      .from('users')
      .where('status = $1', 'active')
      .orderBy('created_at', 'DESC')
      .limit(limit)
      .build();
  }
}

// Uso direto
const query1 = new PostgreSQLQueryBuilder()
  .select('id', 'name', 'email')
  .from('users')
  .where('age > $1', 18)
  .where('country = $2', 'BR')
  .orderBy('name', 'ASC')
  .limit(20)
  .build();

console.log(query1.query);
// SELECT id, name, email FROM users WHERE age > $1 AND country = $2 ORDER BY name ASC LIMIT 20

// Uso com Director
const director = new QueryDirector(new PostgreSQLQueryBuilder());
const query2 = director.getUserById(123);
```

#### 3. **Builder Stepwise (Type-Safe)**

```typescript
// Builder com tipos que forçam ordem de construção
interface EmailBuilder {
  to(email: string): EmailWithRecipient;
}

interface EmailWithRecipient {
  subject(subject: string): EmailWithSubject;
}

interface EmailWithSubject {
  body(body: string): EmailWithBody;
}

interface EmailWithBody {
  from(email: string): EmailComplete;
  attachment(file: string): EmailWithBody;
}

interface EmailComplete {
  attachment(file: string): EmailComplete;
  priority(level: 'high' | 'normal' | 'low'): EmailComplete;
  build(): Email;
}

class Email {
  constructor(
    public readonly to: string,
    public readonly subject: string,
    public readonly body: string,
    public readonly from: string,
    public readonly attachments: string[] = [],
    public readonly priority: string = 'normal'
  ) {}

  static builder(): EmailBuilder {
    return new EmailBuilderImpl();
  }
}

class EmailBuilderImpl implements EmailBuilder, EmailWithRecipient, 
  EmailWithSubject, EmailWithBody, EmailComplete {
  
  private _to!: string;
  private _subject!: string;
  private _body!: string;
  private _from!: string;
  private _attachments: string[] = [];
  private _priority: 'high' | 'normal' | 'low' = 'normal';

  to(email: string): EmailWithRecipient {
    this._to = email;
    return this;
  }

  subject(subject: string): EmailWithSubject {
    this._subject = subject;
    return this;
  }

  body(body: string): EmailWithBody {
    this._body = body;
    return this;
  }

  from(email: string): EmailComplete {
    this._from = email;
    return this;
  }

  attachment(file: string): any {
    this._attachments.push(file);
    return this;
  }

  priority(level: 'high' | 'normal' | 'low'): EmailComplete {
    this._priority = level;
    return this;
  }

  build(): Email {
    return new Email(
      this._to,
      this._subject,
      this._body,
      this._from,
      this._attachments,
      this._priority
    );
  }
}

// Uso - TypeScript força ordem correta!
const email = Email.builder()
  .to('user@example.com')        // Deve ser primeiro
  .subject('Important Update')    // Deve ser segundo
  .body('This is the email body') // Deve ser terceiro
  .from('admin@example.com')      // Deve ser quarto
  .attachment('report.pdf')       // Opcional, pode vir depois
  .priority('high')               // Opcional
  .build();

// Isso NÃO compila (ordem errada):
// Email.builder().subject('Test').to('user@example.com') // ERROR!
```

### Python: Múltiplas Abordagens

#### 1. **Builder Clássico**

```python
from typing import Optional, Dict, List
from dataclasses import dataclass

# Product - Objeto complexo
@dataclass(frozen=True)  # Imutável após construção
class HttpRequest:
    url: str
    method: str
    headers: Dict[str, str]
    body: Optional[any] = None
    timeout: int = 30000
    retries: int = 3
    
    def __str__(self):
        return f"{self.method} {self.url}"

# Builder com interface fluente
class HttpRequestBuilder:
    def __init__(self, url: str):
        self._url = url
        self._method = 'GET'
        self._headers: Dict[str, str] = {}
        self._body: Optional[any] = None
        self._timeout = 30000
        self._retries = 3
    
    def set_method(self, method: str) -> 'HttpRequestBuilder':
        self._method = method
        return self
    
    def add_header(self, key: str, value: str) -> 'HttpRequestBuilder':
        self._headers[key] = value
        return self
    
    def set_body(self, body: any) -> 'HttpRequestBuilder':
        self._body = body
        return self
    
    def set_timeout(self, timeout: int) -> 'HttpRequestBuilder':
        self._timeout = timeout
        return self
    
    def set_retries(self, retries: int) -> 'HttpRequestBuilder':
        self._retries = retries
        return self
    
    def build(self) -> HttpRequest:
        # Validação antes de construir
        if self._body and self._method == 'GET':
            raise ValueError('GET requests cannot have body')
        
        return HttpRequest(
            url=self._url,
            method=self._method,
            headers=self._headers.copy(),
            body=self._body,
            timeout=self._timeout,
            retries=self._retries
        )

# Factory method no Product
HttpRequest.builder = lambda url: HttpRequestBuilder(url)

# Uso
request = (HttpRequestBuilder('https://api.example.com/users')
    .set_method('POST')
    .add_header('Content-Type', 'application/json')
    .add_header('Authorization', 'Bearer token123')
    .set_body({'name': 'Alice', 'email': 'alice@example.com'})
    .set_timeout(5000)
    .set_retries(5)
    .build())

print(request)  # POST https://api.example.com/users
```

#### 2. **Builder com Context Manager**

```python
from contextlib import contextmanager
from typing import List, Optional

class Report:
    def __init__(self, title: str, content: List[str], 
                 footer: Optional[str] = None):
        self.title = title
        self.content = content
        self.footer = footer
    
    def __str__(self):
        result = [f"=== {self.title} ===\n"]
        result.extend(f"{i+1}. {line}" for i, line in enumerate(self.content))
        if self.footer:
            result.append(f"\n{self.footer}")
        return '\n'.join(result)

class ReportBuilder:
    def __init__(self, title: str):
        self._title = title
        self._sections: List[str] = []
        self._footer: Optional[str] = None
    
    def add_section(self, section: str) -> 'ReportBuilder':
        self._sections.append(section)
        return self
    
    def set_footer(self, footer: str) -> 'ReportBuilder':
        self._footer = footer
        return self
    
    def build(self) -> Report:
        if not self._sections:
            raise ValueError('Report must have at least one section')
        return Report(self._title, self._sections, self._footer)
    
    # Context manager para construção automática
    def __enter__(self):
        return self
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        return False

# Uso com context manager
with ReportBuilder('Monthly Report') as builder:
    builder.add_section('Sales: $50,000')
    builder.add_section('Expenses: $30,000')
    builder.add_section('Profit: $20,000')
    builder.set_footer('Generated on 2025-01-15')
    report = builder.build()

print(report)
```

#### 3. **Builder com Director (Document Generation)**

```python
from abc import ABC, abstractmethod
from typing import List
from datetime import datetime

# Product
class Document:
    def __init__(self):
        self.title: str = ""
        self.sections: List[str] = []
        self.metadata: dict = {}
    
    def __str__(self):
        lines = [f"Title: {self.title}"]
        lines.extend(f"- {section}" for section in self.sections)
        lines.append(f"Metadata: {self.metadata}")
        return '\n'.join(lines)

# Abstract Builder
class DocumentBuilder(ABC):
    def __init__(self):
        self.reset()
    
    def reset(self):
        self._document = Document()
    
    @abstractmethod
    def set_title(self, title: str): pass
    
    @abstractmethod
    def add_section(self, section: str): pass
    
    @abstractmethod
    def add_metadata(self, key: str, value: any): pass
    
    def get_result(self) -> Document:
        document = self._document
        self.reset()
        return document

# Concrete Builder - HTML
class HTMLDocumentBuilder(DocumentBuilder):
    def set_title(self, title: str):
        self._document.title = f"<h1>{title}</h1>"
    
    def add_section(self, section: str):
        self._document.sections.append(f"<p>{section}</p>")
    
    def add_metadata(self, key: str, value: any):
        self._document.metadata[key] = f"<meta name='{key}' content='{value}'>"

# Concrete Builder - Markdown
class MarkdownDocumentBuilder(DocumentBuilder):
    def set_title(self, title: str):
        self._document.title = f"# {title}"
    
    def add_section(self, section: str):
        self._document.sections.append(f"## {section}")
    
    def add_metadata(self, key: str, value: any):
        self._document.metadata[key] = f"{key}: {value}"

# Director - Orquestra construção
class DocumentDirector:
    def __init__(self, builder: DocumentBuilder):
        self._builder = builder
    
    def create_user_manual(self, product_name: str) -> Document:
        self._builder.reset()
        self._builder.set_title(f"{product_name} User Manual")
        self._builder.add_section("Introduction")
        self._builder.add_section("Installation")
        self._builder.add_section("Usage")
        self._builder.add_metadata("author", "Documentation Team")
        self._builder.add_metadata("date", datetime.now().isoformat())
        return self._builder.get_result()
    
    def create_report(self, title: str, data: List[str]) -> Document:
        self._builder.reset()
        self._builder.set_title(title)
        for item in data:
            self._builder.add_section(item)
        self._builder.add_metadata("generated", datetime.now().isoformat())
        return self._builder.get_result()

# Uso
html_builder = HTMLDocumentBuilder()
md_builder = MarkdownDocumentBuilder()

director = DocumentDirector(html_builder)
html_doc = director.create_user_manual("MyApp")
print("HTML Document:")
print(html_doc)

director = DocumentDirector(md_builder)
md_doc = director.create_user_manual("MyApp")
print("\nMarkdown Document:")
print(md_doc)
```

#### 4. **Builder com Decorators (Pythonic)**

```python
from functools import wraps
from typing import Callable, Any

def builder_method(func: Callable) -> Callable:
    """Decorator que torna método fluente (retorna self)"""
    @wraps(func)
    def wrapper(self, *args, **kwargs):
        func(self, *args, **kwargs)
        return self
    return wrapper

class Pizza:
    def __init__(self):
        self.size: str = "medium"
        self.crust: str = "regular"
        self.toppings: List[str] = []
        self.cheese: bool = True
    
    def __str__(self):
        return f"{self.size} pizza with {self.crust} crust, " \
               f"{'cheese, ' if self.cheese else ''}" \
               f"toppings: {', '.join(self.toppings)}"

class PizzaBuilder:
    def __init__(self):
        self._pizza = Pizza()
    
    @builder_method
    def set_size(self, size: str):
        self._pizza.size = size
    
    @builder_method
    def set_crust(self, crust: str):
        self._pizza.crust = crust
    
    @builder_method
    def add_topping(self, topping: str):
        self._pizza.toppings.append(topping)
    
    @builder_method
    def no_cheese(self):
        self._pizza.cheese = False
    
    def build(self) -> Pizza:
        return self._pizza

# Uso
pizza = (PizzaBuilder()
    .set_size("large")
    .set_crust("thin")
    .add_topping("pepperoni")
    .add_topping("mushrooms")
    .add_topping("olives")
    .build())

print(pizza)
```

## Quando Usar Builder

### 1. Muitos Parâmetros de Construção

```python
# RUIM: Construtor telescópico
user = User("Alice", "alice@example.com", 30, "BR", "SP", 
            "São Paulo", "123456", True, False, "premium", None)

# BOM: Builder
user = (UserBuilder("Alice", "alice@example.com")
    .set_age(30)
    .set_location("BR", "SP", "São Paulo")
    .set_premium(True)
    .build())
```

### 2. Configurações Opcionais Complexas

```typescript
// Produto com muitas configurações opcionais
const server = ServerBuilder.create()
  .setPort(8080)
  .enableSSL()
  .setCertificate('/path/to/cert')
  .setMaxConnections(1000)
  .enableLogging()
  .build();
```

### 3. Validação Complexa Durante Construção

```python
# Builder valida progressivamente
builder = (FormBuilder()
    .add_field("email", required=True, validator=email_validator)
    .add_field("password", required=True, min_length=8)
    .build())  # Valida tudo aqui
```

### 4. Objetos Imutáveis

```typescript
// Builder cria objeto imutável final
const config = ConfigBuilder.create()
  .setDatabase('postgres')
  .setHost('localhost')
  .build();  // Config é readonly após build()
```

### 5. Múltiplas Representações**

```python
# Mesmo builder, diferentes formatos
html_doc = DocumentDirector(HTMLBuilder()).create_report(data)
pdf_doc = DocumentDirector(PDFBuilder()).create_report(data)
```

## Quando EVITAR Builder

### 1. Objeto Simples com Poucos Parâmetros

```python
# DESNECESSÁRIO: Builder para objeto simples
point = PointBuilder().set_x(10).set_y(20).build()

# MELHOR: Construtor direto
point = Point(10, 20)
```

### 2. Parâmetros Nomeados Suficientes

```python
# Python tem kwargs - builder é overkill
user = User(
    name="Alice",
    email="alice@example.com",
    age=30,
    country="BR"
)
```

### 3. Overhead Desnecessário

```typescript
// RUIM: Builder adiciona complexidade sem benefício
const color = ColorBuilder.create()
  .setRed(255)
  .setGreen(0)
  .setBlue(0)
  .build();

// MELHOR: Factory method ou construtor
const color = Color.rgb(255, 0, 0);
```

### 4. Performance Crítica

```python
# Builder cria objeto temporário (builder) + objeto final
# Para loops tight, pode ser custoso
for i in range(1000000):
    obj = Builder().set_a(i).set_b(i*2).build()  # Overhead!
```

## Alternativas ao Builder

### 1. Named Parameters / Kwargs

```python
# Mais simples que Builder em linguagens com kwargs
def create_user(name, email, age=None, country=None, **kwargs):
    return User(name, email, age, country, **kwargs)
```

### 2. Dataclasses com Defaults

```python
from dataclasses import dataclass, field

@dataclass
class Config:
    host: str = "localhost"
    port: int = 8080
    ssl: bool = False
    timeout: int = 30

config = Config(host="example.com", ssl=True)
```

### 3. Factory Methods

```typescript
class User {
  static fromEmail(email: string): User { /* ... */ }
  static fromOAuth(token: string): User { /* ... */ }
  static guest(): User { /* ... */ }
}
```

## Resumo

**Builder é ideal para:**

- Objetos complexos com muitas configurações
- Construção passo a passo com validação
- Múltiplas representações do mesmo objeto
- Imutabilidade após construção

**Evite Builder para:**

- Objetos simples (< 4-5 parâmetros)
- Linguagens com bom suporte a parâmetros nomeados
- Situações onde performance é crítica
- Quando alternativas mais simples existem
