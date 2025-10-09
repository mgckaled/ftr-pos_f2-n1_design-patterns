# Decorator Pattern

> [!NOTE]
> [Retornar](../../../../README.md#padrões-estruturais-structural-patterns) a página anterior
>
> [SLIDES](../presentations/5_decorator.pdf) das aulas
>
> [CÓDIDO](../../../../src/e_decorator/) dado pelo professor

## Índice

- [Decorator Pattern](#decorator-pattern)
  - [Índice](#índice)
  - [Conceito Fundamental](#conceito-fundamental)
  - [Anatomia do Padrão](#anatomia-do-padrão)
  - [Implementações Profissionais](#implementações-profissionais)
    - [TypeScript](#typescript)
      - [1. **Decorator para Sistema de Notificações**](#1-decorator-para-sistema-de-notificações)
      - [2. **Decorator para HTTP Client (Middleware)**](#2-decorator-para-http-client-middleware)
    - [Python](#python)
      - [1. **Decorator para Data Processing Pipeline**](#1-decorator-para-data-processing-pipeline)
      - [2. **Decorator para Formatação de Texto**](#2-decorator-para-formatação-de-texto)
      - [3. **Decorator com Python's @decorator Syntax**](#3-decorator-com-pythons-decorator-syntax)
  - [Quando Usar Decorator](#quando-usar-decorator)
    - [1. Adicionar Responsabilidades Dinamicamente](#1-adicionar-responsabilidades-dinamicamente)
    - [2. Múltiplas Combinações Opcionais](#2-múltiplas-combinações-opcionais)
    - [3. Funcionalidades Cross-Cutting](#3-funcionalidades-cross-cutting)
    - [4. Conformidade com Single Responsibility](#4-conformidade-com-single-responsibility)
  - [Quando EVITAR Decorator](#quando-evitar-decorator)
    - [1. Comportamento Não É Opcional](#1-comportamento-não-é-opcional)
    - [2. Ordem dos Decorators Importa Muito](#2-ordem-dos-decorators-importa-muito)
    - [3. Muitos Decorators = Confusão](#3-muitos-decorators--confusão)
    - [4. Performance É Crítica](#4-performance-é-crítica)
    - [5. Interface Muda Significativamente](#5-interface-muda-significativamente)
  - [Decorator vs Alternativas](#decorator-vs-alternativas)
    - [Decorator vs Herança](#decorator-vs-herança)
    - [Decorator vs Strategy](#decorator-vs-strategy)
    - [Decorator vs Proxy](#decorator-vs-proxy)
  - [Resumo](#resumo)

## Conceito Fundamental

O **Decorator** anexa responsabilidades adicionais a um objeto **dinamicamente**, fornecendo uma alternativa flexível à herança para estender funcionalidades. Envolve (wraps) um objeto com outro que adiciona comportamento, mantendo a mesma interface.

**Analogia:** Como vestir roupas em camadas - você começa com uma camiseta (objeto base), adiciona um suéter (decorator 1), depois uma jaqueta (decorator 2). Cada camada adiciona funcionalidade mantendo você como "pessoa vestida".

## Anatomia do Padrão

**Elementos essenciais**:

1. **Component**: Interface comum para objetos base e decorators
2. **Concrete Component**: Objeto base sendo decorado
3. **Decorator**: Classe abstrata que mantém referência ao Component
4. **Concrete Decorators**: Adicionam comportamentos específicos

**Características chave**:

- Composição ao invés de herança
- Objetos podem ser decorados em runtime
- Múltiplos decorators podem ser empilhados
- Transparência para o cliente (mesma interface)

## Implementações Profissionais

### TypeScript

#### 1. **Decorator para Sistema de Notificações**

```typescript
// Component - Interface base
interface Notifier {
  send(message: string): void;
}

// Concrete Component - Implementação base
class EmailNotifier implements Notifier {
  constructor(private email: string) {}

  send(message: string): void {
    console.log(`📧 Sending email to ${this.email}: ${message}`);
  }
}

// Base Decorator
abstract class NotifierDecorator implements Notifier {
  constructor(protected wrapped: Notifier) {}

  send(message: string): void {
    this.wrapped.send(message);
  }
}

// Concrete Decorators
class SMSDecorator extends NotifierDecorator {
  constructor(wrapped: Notifier, private phone: string) {
    super(wrapped);
  }

  send(message: string): void {
    super.send(message); // Chama wrapped
    this.sendSMS(message);
  }

  private sendSMS(message: string): void {
    console.log(`📱 Sending SMS to ${this.phone}: ${message}`);
  }
}

class SlackDecorator extends NotifierDecorator {
  constructor(wrapped: Notifier, private channel: string) {
    super(wrapped);
  }

  send(message: string): void {
    super.send(message);
    this.sendSlack(message);
  }

  private sendSlack(message: string): void {
    console.log(`💬 Posting to Slack ${this.channel}: ${message}`);
  }
}

class FacebookDecorator extends NotifierDecorator {
  constructor(wrapped: Notifier, private pageId: string) {
    super(wrapped);
  }

  send(message: string): void {
    super.send(message);
    this.postFacebook(message);
  }

  private postFacebook(message: string): void {
    console.log(`📘 Posting to Facebook page ${this.pageId}: ${message}`);
  }
}

// Uso - Empilhando decorators dinamicamente
function clientCode() {
  // Apenas email
  let notifier: Notifier = new EmailNotifier('user@example.com');
  notifier.send('Simple notification');

  console.log('\n--- Adding SMS ---');
  // Email + SMS
  notifier = new SMSDecorator(notifier, '+55 11 99999-9999');
  notifier.send('Important notification');

  console.log('\n--- Adding Slack ---');
  // Email + SMS + Slack
  notifier = new SlackDecorator(notifier, '#alerts');
  notifier.send('Critical notification');

  console.log('\n--- Full Stack ---');
  // Email + SMS + Slack + Facebook
  notifier = new FacebookDecorator(notifier, 'company_page');
  notifier.send('Urgent: System down!');
}

clientCode();
```

#### 2. **Decorator para HTTP Client (Middleware)**

```typescript
// Component
interface HttpClient {
  request(url: string, options?: RequestOptions): Promise<Response>;
}

interface RequestOptions {
  method?: string;
  headers?: Record<string, string>;
  body?: any;
}

interface Response {
  status: number;
  data: any;
  headers: Record<string, string>;
}

// Concrete Component
class BasicHttpClient implements HttpClient {
  async request(url: string, options: RequestOptions = {}): Promise<Response> {
    console.log(`🌐 HTTP ${options.method || 'GET'} ${url}`);
    
    // Simulação
    return {
      status: 200,
      data: { result: 'success' },
      headers: { 'content-type': 'application/json' }
    };
  }
}

// Base Decorator
abstract class HttpClientDecorator implements HttpClient {
  constructor(protected client: HttpClient) {}

  async request(url: string, options?: RequestOptions): Promise<Response> {
    return this.client.request(url, options);
  }
}

// Concrete Decorators
class LoggingDecorator extends HttpClientDecorator {
  async request(url: string, options: RequestOptions = {}): Promise<Response> {
    console.log(`📝 [LOG] Request: ${options.method || 'GET'} ${url}`);
    const start = Date.now();
    
    const response = await super.request(url, options);
    
    const duration = Date.now() - start;
    console.log(`📝 [LOG] Response: ${response.status} (${duration}ms)`);
    
    return response;
  }
}

class AuthDecorator extends HttpClientDecorator {
  constructor(client: HttpClient, private token: string) {
    super(client);
  }

  async request(url: string, options: RequestOptions = {}): Promise<Response> {
    console.log(`🔐 [AUTH] Adding authorization token`);
    
    const newOptions = {
      ...options,
      headers: {
        ...options.headers,
        'Authorization': `Bearer ${this.token}`
      }
    };
    
    return super.request(url, newOptions);
  }
}

class RetryDecorator extends HttpClientDecorator {
  constructor(client: HttpClient, private maxRetries: number = 3) {
    super(client);
  }

  async request(url: string, options?: RequestOptions): Promise<Response> {
    let lastError: Error | null = null;
    
    for (let attempt = 1; attempt <= this.maxRetries; attempt++) {
      try {
        console.log(`🔄 [RETRY] Attempt ${attempt}/${this.maxRetries}`);
        return await super.request(url, options);
      } catch (error) {
        lastError = error as Error;
        if (attempt < this.maxRetries) {
          await this.delay(1000 * attempt); // Exponential backoff
        }
      }
    }
    
    throw lastError;
  }

  private delay(ms: number): Promise<void> {
    return new Promise(resolve => setTimeout(resolve, ms));
  }
}

class CacheDecorator extends HttpClientDecorator {
  private cache = new Map<string, { response: Response; expiry: number }>();
  
  constructor(client: HttpClient, private ttl: number = 60000) {
    super(client);
  }

  async request(url: string, options: RequestOptions = {}): Promise<Response> {
    const cacheKey = `${options.method || 'GET'}:${url}`;
    const cached = this.cache.get(cacheKey);
    
    if (cached && Date.now() < cached.expiry) {
      console.log(`💾 [CACHE] Hit for ${cacheKey}`);
      return cached.response;
    }
    
    console.log(`💾 [CACHE] Miss for ${cacheKey}`);
    const response = await super.request(url, options);
    
    this.cache.set(cacheKey, {
      response,
      expiry: Date.now() + this.ttl
    });
    
    return response;
  }
}

// Uso - Composição flexível de funcionalidades
async function demo() {
  let client: HttpClient = new BasicHttpClient();
  
  console.log('=== Basic Client ===');
  await client.request('https://api.example.com/users');
  
  console.log('\n=== With Logging ===');
  client = new LoggingDecorator(client);
  await client.request('https://api.example.com/users');
  
  console.log('\n=== With Auth + Logging ===');
  client = new AuthDecorator(client, 'secret_token_123');
  await client.request('https://api.example.com/users');
  
  console.log('\n=== Full Stack: Cache + Retry + Auth + Logging ===');
  client = new CacheDecorator(
    new RetryDecorator(
      new AuthDecorator(
        new LoggingDecorator(
          new BasicHttpClient()
        ),
        'token_456'
      ),
      3
    ),
    30000
  );
  
  await client.request('https://api.example.com/products');
  await client.request('https://api.example.com/products'); // Cache hit
}
```

### Python

#### 1. **Decorator para Data Processing Pipeline**

```python
from abc import ABC, abstractmethod
from typing import Any, List
import time

# Component
class DataProcessor(ABC):
    @abstractmethod
    def process(self, data: Any) -> Any:
        pass

# Concrete Component
class CSVProcessor(DataProcessor):
    def process(self, data: str) -> List[dict]:
        print("📄 Processing CSV data")
        # Simula parsing de CSV
        lines = data.strip().split('\n')
        headers = lines[0].split(',')
        
        result = []
        for line in lines[1:]:
            values = line.split(',')
            result.append(dict(zip(headers, values)))
        
        return result

# Base Decorator
class ProcessorDecorator(DataProcessor):
    def __init__(self, processor: DataProcessor):
        self._processor = processor
    
    def process(self, data: Any) -> Any:
        return self._processor.process(data)

# Concrete Decorators
class ValidationDecorator(ProcessorDecorator):
    def process(self, data: Any) -> Any:
        print("✅ Validating data...")
        
        if not data or not isinstance(data, str):
            raise ValueError("Invalid data format")
        
        result = super().process(data)
        
        # Valida resultado
        if not result or not isinstance(result, list):
            raise ValueError("Processing returned invalid result")
        
        print(f"✅ Validation passed: {len(result)} records")
        return result

class FilterDecorator(ProcessorDecorator):
    def __init__(self, processor: DataProcessor, 
                 field: str, value: str):
        super().__init__(processor)
        self.field = field
        self.value = value
    
    def process(self, data: Any) -> Any:
        result = super().process(data)
        
        print(f"🔍 Filtering by {self.field}={self.value}")
        filtered = [
            record for record in result 
            if record.get(self.field) == self.value
        ]
        
        print(f"🔍 Filtered: {len(filtered)}/{len(result)} records")
        return filtered

class TransformDecorator(ProcessorDecorator):
    def process(self, data: Any) -> Any:
        result = super().process(data)
        
        print("🔄 Transforming data...")
        # Converte strings numéricas para int
        for record in result:
            for key, value in record.items():
                if value.isdigit():
                    record[key] = int(value)
        
        print("🔄 Transformation complete")
        return result

class LoggingDecorator(ProcessorDecorator):
    def process(self, data: Any) -> Any:
        print(f"\n📝 [LOG] Starting processing at {time.strftime('%H:%M:%S')}")
        print(f"📝 [LOG] Input size: {len(data)} characters")
        
        start = time.time()
        result = super().process(data)
        duration = time.time() - start
        
        print(f"📝 [LOG] Processing completed in {duration:.3f}s")
        print(f"📝 [LOG] Output: {len(result)} records\n")
        
        return result

class CacheDecorator(ProcessorDecorator):
    def __init__(self, processor: DataProcessor):
        super().__init__(processor)
        self._cache = {}
    
    def process(self, data: Any) -> Any:
        cache_key = hash(data)
        
        if cache_key in self._cache:
            print("💾 Cache HIT - returning cached result")
            return self._cache[cache_key]
        
        print("💾 Cache MISS - processing data")
        result = super().process(data)
        self._cache[cache_key] = result
        
        return result

# Uso
csv_data = """name,age,city
Alice,30,SP
Bob,25,RJ
Charlie,30,SP
Diana,28,BH"""

print("=== Basic Processor ===")
processor = CSVProcessor()
result = processor.process(csv_data)
print(f"Result: {result[:2]}...\n")

print("=== With Validation ===")
processor = ValidationDecorator(CSVProcessor())
result = processor.process(csv_data)

print("\n=== With Logging + Validation ===")
processor = LoggingDecorator(
    ValidationDecorator(
        CSVProcessor()
    )
)
result = processor.process(csv_data)

print("\n=== Full Pipeline ===")
processor = CacheDecorator(
    LoggingDecorator(
        FilterDecorator(
            TransformDecorator(
                ValidationDecorator(
                    CSVProcessor()
                )
            ),
            field='city',
            value='SP'
        )
    )
)

result1 = processor.process(csv_data)
print(f"\nFiltered result: {result1}")

print("\n=== Second call (cached) ===")
result2 = processor.process(csv_data)
```

#### 2. **Decorator para Formatação de Texto**

```python
from abc import ABC, abstractmethod

# Component
class TextComponent(ABC):
    @abstractmethod
    def render(self) -> str:
        pass

# Concrete Component
class PlainText(TextComponent):
    def __init__(self, text: str):
        self._text = text
    
    def render(self) -> str:
        return self._text

# Base Decorator
class TextDecorator(TextComponent):
    def __init__(self, component: TextComponent):
        self._component = component
    
    def render(self) -> str:
        return self._component.render()

# Concrete Decorators
class BoldDecorator(TextDecorator):
    def render(self) -> str:
        return f"**{super().render()}**"

class ItalicDecorator(TextDecorator):
    def render(self) -> str:
        return f"_{super().render()}_"

class UnderlineDecorator(TextDecorator):
    def render(self) -> str:
        text = super().render()
        return f"{text}\n{'=' * len(text)}"

class UpperCaseDecorator(TextDecorator):
    def render(self) -> str:
        return super().render().upper()

class QuoteDecorator(TextDecorator):
    def render(self) -> str:
        lines = super().render().split('\n')
        return '\n'.join(f"> {line}" for line in lines)

class ColorDecorator(TextDecorator):
    COLORS = {
        'red': '\033[91m',
        'green': '\033[92m',
        'yellow': '\033[93m',
        'blue': '\033[94m',
        'reset': '\033[0m'
    }
    
    def __init__(self, component: TextComponent, color: str):
        super().__init__(component)
        self.color = color
    
    def render(self) -> str:
        color_code = self.COLORS.get(self.color, '')
        reset_code = self.COLORS['reset']
        return f"{color_code}{super().render()}{reset_code}"

# Uso - Combinações flexíveis
text = PlainText("Hello, World!")

print("Plain:")
print(text.render())

print("\nBold:")
text_bold = BoldDecorator(PlainText("Hello, World!"))
print(text_bold.render())

print("\nBold + Italic:")
text_formatted = ItalicDecorator(BoldDecorator(PlainText("Hello, World!")))
print(text_formatted.render())

print("\nFull formatting:")
text_fancy = QuoteDecorator(
    UnderlineDecorator(
        UpperCaseDecorator(
            ItalicDecorator(
                BoldDecorator(
                    PlainText("Important Message")
                )
            )
        )
    )
)
print(text_fancy.render())

print("\nColored:")
text_colored = ColorDecorator(
    BoldDecorator(
        PlainText("Error: Something went wrong!")
    ),
    'red'
)
print(text_colored.render())
```

#### 3. **Decorator com Python's @decorator Syntax**

```python
import functools
import time
from typing import Callable, Any

# Function decorators (Python idiomático)
def timer(func: Callable) -> Callable:
    """Decorator que mede tempo de execução"""
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        duration = time.time() - start
        print(f"⏱️  {func.__name__} took {duration:.3f}s")
        return result
    return wrapper

def logger(func: Callable) -> Callable:
    """Decorator que loga chamadas"""
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        print(f"📝 Calling {func.__name__} with args={args}, kwargs={kwargs}")
        result = func(*args, **kwargs)
        print(f"📝 {func.__name__} returned {result}")
        return result
    return wrapper

def retry(max_attempts: int = 3):
    """Decorator parametrizado para retry"""
    def decorator(func: Callable) -> Callable:
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(1, max_attempts + 1):
                try:
                    print(f"🔄 Attempt {attempt}/{max_attempts}")
                    return func(*args, **kwargs)
                except Exception as e:
                    if attempt == max_attempts:
                        raise
                    print(f"⚠️  Failed: {e}, retrying...")
            return None
        return wrapper
    return decorator

def cache(func: Callable) -> Callable:
    """Decorator que cacheia resultados"""
    cached_results = {}
    
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        # Cria chave do cache
        key = str(args) + str(kwargs)
        
        if key in cached_results:
            print(f"💾 Cache HIT for {func.__name__}")
            return cached_results[key]
        
        print(f"💾 Cache MISS for {func.__name__}")
        result = func(*args, **kwargs)
        cached_results[key] = result
        
        return result
    return wrapper

# Uso - empilhando decorators
@timer
@logger
@cache
def expensive_operation(n: int) -> int:
    """Simula operação custosa"""
    time.sleep(1)
    return n * n

@retry(max_attempts=3)
@timer
def unreliable_api_call(success_rate: float = 0.5) -> str:
    """Simula chamada de API instável"""
    import random
    if random.random() > success_rate:
        raise ConnectionError("API call failed")
    return "Success!"

# Testes
print("=== First call (cache miss) ===")
result1 = expensive_operation(5)

print("\n=== Second call (cache hit) ===")
result2 = expensive_operation(5)

print("\n=== Unreliable API ===")
try:
    result3 = unreliable_api_call(success_rate=0.7)
    print(f"Result: {result3}")
except ConnectionError as e:
    print(f"Failed after retries: {e}")
```

## Quando Usar Decorator

### 1. Adicionar Responsabilidades Dinamicamente

```python
# Runtime decision sobre quais features ativar
notifier = EmailNotifier(email)
if user.wants_sms:
    notifier = SMSDecorator(notifier, phone)
if user.wants_slack:
    notifier = SlackDecorator(notifier, channel)
```

### 2. Múltiplas Combinações Opcionais

```typescript
// Evita explosão de subclasses
// Sem decorator: EmailNotifier, SMSNotifier, EmailSMSNotifier, 
//                EmailSMSSlackNotifier... (2^n classes!)
// Com decorator: Combina conforme necessário
```

### 3. Funcionalidades Cross-Cutting

```python
# Logging, caching, retry, auth - aplicam a múltiplas classes
client = CacheDecorator(
    RetryDecorator(
        LoggingDecorator(BasicClient())
    )
)
```

### 4. Conformidade com Single Responsibility

```typescript
// Cada decorator tem uma responsabilidade
class LoggingDecorator { /* apenas logging */ }
class AuthDecorator { /* apenas auth */ }
class CacheDecorator { /* apenas cache */ }
```

## Quando EVITAR Decorator

### 1. Comportamento Não É Opcional

```python
# RUIM: Se sempre precisa de auth, não use decorator
auth_client = AuthDecorator(client)  # Sempre necessário

# MELHOR: Inclua no objeto base
class AuthenticatedClient:
    def __init__(self):
        self.auth = Auth()
```

### 2. Ordem dos Decorators Importa Muito

```typescript
// PROBLEMÁTICO: Ordem afeta resultado
cache(retry(client))  // Cache pode guardar erros
retry(cache(client))  // Correto, mas confuso

// MELHOR: Use pipeline explícito
```

### 3. Muitos Decorators = Confusão

```python
# RUIM: Stack profundo dificulta debug
result = DecoratorA(DecoratorB(DecoratorC(DecoratorD(DecoratorE(Base())))))

# MELHOR: Considere Strategy ou Chain of Responsibility
```

### 4. Performance É Crítica

```typescript
// Cada decorator adiciona chamada de função
for (let i = 0; i < 1000000; i++) {
  decorated.process(data[i]);  // Overhead acumulado
}
```

### 5. Interface Muda Significativamente

```python
# RUIM: Decorator que adiciona métodos novos
class ExtraMethodsDecorator(Decorator):
    def new_method(self):  # Cliente não espera isso
        pass

# MELHOR: Use Adapter ou crie nova interface
```

## Decorator vs Alternativas

### Decorator vs Herança

```typescript
// Herança: Estático, compile-time
class NotifierWithSMS extends EmailNotifier { }

// Decorator: Dinâmico, runtime
const notifier = new SMSDecorator(new EmailNotifier());
```

### Decorator vs Strategy

```python
# Strategy: Troca ALGORITMO inteiro
processor.set_strategy(NewAlgorithm())

# Decorator: ADICIONA comportamento
processor = LoggingDecorator(processor)  # Mantém original + adiciona
```

### Decorator vs Proxy

```typescript
// Proxy: Controla ACESSO
class ProxyImage { /* lazy loading, access control */ }

// Decorator: Adiciona FUNCIONALIDADE
class BorderDecorator { /* adiciona borda */ }
```

## Resumo

**Decorator é ideal para:**

- Adicionar responsabilidades em runtime
- Combinar funcionalidades opcionais
- Cross-cutting concerns (logging, cache, etc.)
- Evitar explosão de subclasses

**Evite Decorator para:**

- Funcionalidades sempre necessárias
- Quando ordem dos decorators é crítica e confusa
- Performance crítica (overhead de indireção)
- Mudanças significativas de interface

**Regra de ouro:** Use Decorator quando precisa **adicionar** comportamento opcional de forma flexível. Se precisa **substituir** comportamento, considere Strategy. Se precisa **controlar acesso**, considere Proxy.
