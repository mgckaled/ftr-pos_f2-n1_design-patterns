# Adapter Pattern

> [!NOTE]
> [Retornar](../../../../README.md#padrões-estruturais-structural-patterns) a página anterior
>
> [SLIDES](../presentations/4_adapter.pdf) das aulas
>
> [CÓDIDO](../../../../src/d_adapter/) dado pelo professor

## Índice

- [Adapter Pattern](#adapter-pattern)
  - [Índice](#índice)
  - [Conceito Fundamental](#conceito-fundamental)
  - [Anatomia do Padrão](#anatomia-do-padrão)
  - [Implementações Profissionais](#implementações-profissionais)
    - [TypeScript](#typescript)
      - [1. **Adapter para APIs Externas (Payment Gateway)**](#1-adapter-para-apis-externas-payment-gateway)
      - [2. **Adapter para Bibliotecas de Logging**](#2-adapter-para-bibliotecas-de-logging)
    - [Python](#python)
      - [1. **Adapter para ORMs de Banco de Dados**](#1-adapter-para-orms-de-banco-de-dados)
      - [2. **Adapter para APIs de Terceiros (Weather Services)**](#2-adapter-para-apis-de-terceiros-weather-services)
  - [Quando Usar Adapter](#quando-usar-adapter)
    - [1. Integração com Código Legado](#1-integração-com-código-legado)
    - [2. Bibliotecas de Terceiros](#2-bibliotecas-de-terceiros)
    - [3. Múltiplas Implementações](#3-múltiplas-implementações)
    - [4. Testes com Mocks](#4-testes-com-mocks)
  - [Quando EVITAR Adapter](#quando-evitar-adapter)
    - [1. Pode Modificar Código Fonte](#1-pode-modificar-código-fonte)
    - [2. Adaptação É Trivial](#2-adaptação-é-trivial)
    - [3. Muitas Camadas de Indireção](#3-muitas-camadas-de-indireção)
    - [4. Performance É Crítica](#4-performance-é-crítica)
  - [Resumo](#resumo)

## Conceito Fundamental

O **Adapter** (também chamado de Wrapper) converte a interface de uma classe em outra interface esperada pelos clientes. Permite que classes com **interfaces incompatíveis** trabalhem juntas, atuando como um tradutor entre dois sistemas que não foram projetados para se comunicar.

**Analogia:** Como um adaptador de tomada que permite conectar um plugue americano (110V, 2 pinos) em uma tomada brasileira (220V, 3 pinos).

## Anatomia do Padrão

**Elementos essenciais**:

1. **Target**: Interface esperada pelo cliente
2. **Adaptee**: Classe existente com interface incompatível
3. **Adapter**: Converte interface do Adaptee para Target
4. **Client**: Usa objetos através da interface Target

**Duas variações**:

- **Object Adapter**: Usa composição (mais flexível)
- **Class Adapter**: Usa herança múltipla (limitado em algumas linguagens)

## Implementações Profissionais

### TypeScript

#### 1. **Adapter para APIs Externas (Payment Gateway)**

```typescript
// Target - Interface que nosso código espera
interface PaymentProcessor {
  processPayment(amount: number, currency: string): Promise<PaymentResult>;
  refund(transactionId: string): Promise<boolean>;
  getTransactionStatus(transactionId: string): Promise<TransactionStatus>;
}

interface PaymentResult {
  success: boolean;
  transactionId: string;
  message: string;
}

interface TransactionStatus {
  status: 'pending' | 'completed' | 'failed' | 'refunded';
  amount: number;
}

// Adaptee 1 - Stripe API (interface incompatível)
class StripeAPI {
  charge(amountInCents: number, options: any): { id: string; status: string } {
    console.log(`Stripe: Charging ${amountInCents} cents`);
    return { id: `ch_${Date.now()}`, status: 'succeeded' };
  }

  refundCharge(chargeId: string): { refund_id: string; status: string } {
    console.log(`Stripe: Refunding charge ${chargeId}`);
    return { refund_id: `re_${Date.now()}`, status: 'succeeded' };
  }

  retrieveCharge(chargeId: string): { id: string; amount: number; status: string } {
    return { id: chargeId, amount: 10000, status: 'succeeded' };
  }
}

// Adapter 1 - Adapta Stripe para nossa interface
class StripeAdapter implements PaymentProcessor {
  constructor(private stripe: StripeAPI) {}

  async processPayment(amount: number, currency: string): Promise<PaymentResult> {
    const amountInCents = Math.round(amount * 100);
    const result = this.stripe.charge(amountInCents, { currency });

    return {
      success: result.status === 'succeeded',
      transactionId: result.id,
      message: result.status === 'succeeded' ? 'Payment processed' : 'Payment failed'
    };
  }

  async refund(transactionId: string): Promise<boolean> {
    const result = this.stripe.refundCharge(transactionId);
    return result.status === 'succeeded';
  }

  async getTransactionStatus(transactionId: string): Promise<TransactionStatus> {
    const charge = this.stripe.retrieveCharge(transactionId);
    
    return {
      status: this.mapStripeStatus(charge.status),
      amount: charge.amount / 100 // Converte cents para reais
    };
  }

  private mapStripeStatus(stripeStatus: string): TransactionStatus['status'] {
    const statusMap: Record<string, TransactionStatus['status']> = {
      'pending': 'pending',
      'succeeded': 'completed',
      'failed': 'failed',
      'refunded': 'refunded'
    };
    return statusMap[stripeStatus] || 'failed';
  }
}

// Adaptee 2 - PayPal API (interface diferente)
class PayPalAPI {
  createPayment(data: { total: string; currency: string }): { paymentID: string; state: string } {
    console.log(`PayPal: Creating payment for ${data.total} ${data.currency}`);
    return { paymentID: `PAY-${Date.now()}`, state: 'approved' };
  }

  executeRefund(paymentID: string): { success: boolean } {
    console.log(`PayPal: Executing refund for ${paymentID}`);
    return { success: true };
  }

  getPaymentDetails(paymentID: string): { id: string; amount: { total: string }; state: string } {
    return { id: paymentID, amount: { total: '100.00' }, state: 'approved' };
  }
}

// Adapter 2 - Adapta PayPal para nossa interface
class PayPalAdapter implements PaymentProcessor {
  constructor(private paypal: PayPalAPI) {}

  async processPayment(amount: number, currency: string): Promise<PaymentResult> {
    const result = this.paypal.createPayment({
      total: amount.toFixed(2),
      currency
    });

    return {
      success: result.state === 'approved',
      transactionId: result.paymentID,
      message: result.state === 'approved' ? 'Payment approved' : 'Payment denied'
    };
  }

  async refund(transactionId: string): Promise<boolean> {
    const result = this.paypal.executeRefund(transactionId);
    return result.success;
  }

  async getTransactionStatus(transactionId: string): Promise<TransactionStatus> {
    const payment = this.paypal.getPaymentDetails(transactionId);
    
    return {
      status: payment.state === 'approved' ? 'completed' : 'failed',
      amount: parseFloat(payment.amount.total)
    };
  }
}

// Client - Código não conhece APIs específicas
class PaymentService {
  constructor(private processor: PaymentProcessor) {}

  async checkout(amount: number): Promise<void> {
    const result = await this.processor.processPayment(amount, 'BRL');
    
    if (result.success) {
      console.log(`✓ Payment successful: ${result.transactionId}`);
      const status = await this.processor.getTransactionStatus(result.transactionId);
      console.log(`  Status: ${status.status}, Amount: R$ ${status.amount}`);
    } else {
      console.log(`✗ Payment failed: ${result.message}`);
    }
  }
}

// Uso - Troca de gateway sem modificar PaymentService
async function demo() {
  console.log('=== Using Stripe ===');
  const stripeService = new PaymentService(new StripeAdapter(new StripeAPI()));
  await stripeService.checkout(100.50);

  console.log('\n=== Using PayPal ===');
  const paypalService = new PaymentService(new PayPalAdapter(new PayPalAPI()));
  await paypalService.checkout(100.50);
}
```

#### 2. **Adapter para Bibliotecas de Logging**

```typescript
// Target - Interface unificada
interface Logger {
  info(message: string): void;
  error(message: string, error?: Error): void;
  warn(message: string): void;
  debug(message: string): void;
}

// Adaptee 1 - Winston (biblioteca popular)
class WinstonLogger {
  log(level: string, message: string, meta?: any): void {
    console.log(`[Winston ${level.toUpperCase()}] ${message}`, meta || '');
  }
}

// Adapter 1
class WinstonAdapter implements Logger {
  constructor(private winston: WinstonLogger) {}

  info(message: string): void {
    this.winston.log('info', message);
  }

  error(message: string, error?: Error): void {
    this.winston.log('error', message, { error: error?.stack });
  }

  warn(message: string): void {
    this.winston.log('warn', message);
  }

  debug(message: string): void {
    this.winston.log('debug', message);
  }
}

// Adaptee 2 - Console nativo
class ConsoleLogger {
  constructor(private prefix: string = '') {}

  log(message: string): void {
    console.log(`${this.prefix}${message}`);
  }

  err(message: string): void {
    console.error(`${this.prefix}ERROR: ${message}`);
  }
}

// Adapter 2
class ConsoleAdapter implements Logger {
  constructor(private consoleLogger: ConsoleLogger) {}

  info(message: string): void {
    this.consoleLogger.log(`INFO: ${message}`);
  }

  error(message: string, error?: Error): void {
    this.consoleLogger.err(`${message} ${error?.message || ''}`);
  }

  warn(message: string): void {
    this.consoleLogger.log(`WARN: ${message}`);
  }

  debug(message: string): void {
    this.consoleLogger.log(`DEBUG: ${message}`);
  }
}

// Client
class Application {
  constructor(private logger: Logger) {}

  start(): void {
    this.logger.info('Application starting...');
    this.logger.debug('Loading configuration');
    this.logger.warn('Using development mode');
    
    try {
      throw new Error('Something went wrong');
    } catch (e) {
      this.logger.error('Startup failed', e as Error);
    }
  }
}

// Uso - Troca de logger transparentemente
const app1 = new Application(new WinstonAdapter(new WinstonLogger()));
app1.start();

console.log('\n---\n');

const app2 = new Application(new ConsoleAdapter(new ConsoleLogger('[APP] ')));
app2.start();
```

### Python

#### 1. **Adapter para ORMs de Banco de Dados**

```python
from abc import ABC, abstractmethod
from typing import List, Dict, Any, Optional

# Target - Interface unificada
class DatabaseAdapter(ABC):
    @abstractmethod
    def connect(self) -> None:
        pass
    
    @abstractmethod
    def query(self, sql: str, params: tuple = ()) -> List[Dict[str, Any]]:
        pass
    
    @abstractmethod
    def execute(self, sql: str, params: tuple = ()) -> int:
        pass
    
    @abstractmethod
    def close(self) -> None:
        pass

# Adaptee 1 - SQLAlchemy (ORM complexo)
class SQLAlchemyEngine:
    def __init__(self, connection_string: str):
        self.connection_string = connection_string
        print(f"SQLAlchemy: Initializing engine for {connection_string}")
    
    def create_connection(self):
        print("SQLAlchemy: Creating connection")
        return self
    
    def exec_driver_sql(self, statement: str, parameters: dict = None):
        print(f"SQLAlchemy: Executing {statement}")
        return [{'id': 1, 'name': 'Alice'}, {'id': 2, 'name': 'Bob'}]
    
    def dispose(self):
        print("SQLAlchemy: Disposing engine")

# Adapter 1
class SQLAlchemyAdapter(DatabaseAdapter):
    def __init__(self, connection_string: str):
        self.engine = SQLAlchemyEngine(connection_string)
        self.connection = None
    
    def connect(self) -> None:
        self.connection = self.engine.create_connection()
    
    def query(self, sql: str, params: tuple = ()) -> List[Dict[str, Any]]:
        # Converte tuple params para dict (SQLAlchemy usa dict)
        param_dict = {f'param{i}': p for i, p in enumerate(params)}
        return self.engine.exec_driver_sql(sql, param_dict)
    
    def execute(self, sql: str, params: tuple = ()) -> int:
        result = self.query(sql, params)
        return len(result)  # Simplified
    
    def close(self) -> None:
        self.engine.dispose()

# Adaptee 2 - sqlite3 (API nativa Python)
import sqlite3

class SQLite3Adapter(DatabaseAdapter):
    def __init__(self, database: str):
        self.database = database
        self.connection: Optional[sqlite3.Connection] = None
    
    def connect(self) -> None:
        print(f"SQLite3: Connecting to {self.database}")
        self.connection = sqlite3.connect(self.database)
        self.connection.row_factory = sqlite3.Row  # Para retornar dicts
    
    def query(self, sql: str, params: tuple = ()) -> List[Dict[str, Any]]:
        cursor = self.connection.cursor()
        cursor.execute(sql, params)
        rows = cursor.fetchall()
        return [dict(row) for row in rows]
    
    def execute(self, sql: str, params: tuple = ()) -> int:
        cursor = self.connection.cursor()
        cursor.execute(sql, params)
        self.connection.commit()
        return cursor.rowcount
    
    def close(self) -> None:
        print("SQLite3: Closing connection")
        if self.connection:
            self.connection.close()

# Adaptee 3 - psycopg2 (PostgreSQL)
class Psycopg2Connection:
    def __init__(self, dsn: str):
        self.dsn = dsn
        print(f"Psycopg2: Connecting to {dsn}")
    
    def cursor(self):
        return self
    
    def execute(self, query: str, vars: tuple = None):
        print(f"Psycopg2: {query}")
    
    def fetchall(self):
        return [(1, 'Alice'), (2, 'Bob')]
    
    @property
    def rowcount(self):
        return 2
    
    def commit(self):
        print("Psycopg2: Committing")
    
    def close(self):
        print("Psycopg2: Closing")

# Adapter 3
class PostgreSQLAdapter(DatabaseAdapter):
    def __init__(self, connection_string: str):
        self.connection = Psycopg2Connection(connection_string)
    
    def connect(self) -> None:
        pass  # Já conectado no __init__
    
    def query(self, sql: str, params: tuple = ()) -> List[Dict[str, Any]]:
        cursor = self.connection.cursor()
        cursor.execute(sql, params)
        rows = cursor.fetchall()
        # Converte tuples para dicts (assumindo colunas conhecidas)
        return [{'id': row[0], 'name': row[1]} for row in rows]
    
    def execute(self, sql: str, params: tuple = ()) -> int:
        cursor = self.connection.cursor()
        cursor.execute(sql, params)
        self.connection.commit()
        return cursor.rowcount
    
    def close(self) -> None:
        self.connection.close()

# Client - Repository Pattern usando adapter
class UserRepository:
    def __init__(self, db: DatabaseAdapter):
        self.db = db
    
    def find_all(self) -> List[Dict[str, Any]]:
        self.db.connect()
        users = self.db.query("SELECT * FROM users")
        self.db.close()
        return users
    
    def find_by_id(self, user_id: int) -> Optional[Dict[str, Any]]:
        self.db.connect()
        users = self.db.query("SELECT * FROM users WHERE id = ?", (user_id,))
        self.db.close()
        return users[0] if users else None
    
    def create(self, name: str) -> int:
        self.db.connect()
        rows_affected = self.db.execute(
            "INSERT INTO users (name) VALUES (?)", 
            (name,)
        )
        self.db.close()
        return rows_affected

# Uso - Troca de database sem modificar repository
print("=== Using SQLAlchemy ===")
repo1 = UserRepository(SQLAlchemyAdapter("postgresql://localhost/mydb"))
users1 = repo1.find_all()
print(f"Found {len(users1)} users\n")

print("=== Using SQLite3 ===")
repo2 = UserRepository(SQLite3Adapter(":memory:"))
users2 = repo2.find_all()

print("\n=== Using PostgreSQL ===")
repo3 = UserRepository(PostgreSQLAdapter("host=localhost dbname=mydb"))
user = repo3.find_by_id(1)
```

#### 2. **Adapter para APIs de Terceiros (Weather Services)**

```python
from abc import ABC, abstractmethod
from dataclasses import dataclass
from typing import Optional

# Target - Interface unificada
@dataclass
class WeatherData:
    temperature: float
    humidity: float
    condition: str
    location: str

class WeatherService(ABC):
    @abstractmethod
    def get_current_weather(self, city: str) -> WeatherData:
        pass

# Adaptee 1 - OpenWeatherMap API
class OpenWeatherMapAPI:
    def fetch_weather(self, city: str) -> dict:
        print(f"OpenWeatherMap: Fetching weather for {city}")
        return {
            'main': {
                'temp': 298.15,  # Kelvin
                'humidity': 65
            },
            'weather': [{'description': 'clear sky'}],
            'name': city
        }

# Adapter 1
class OpenWeatherMapAdapter(WeatherService):
    def __init__(self, api_key: str):
        self.api = OpenWeatherMapAPI()
        self.api_key = api_key
    
    def get_current_weather(self, city: str) -> WeatherData:
        data = self.api.fetch_weather(city)
        
        # Converte Kelvin para Celsius
        temp_celsius = data['main']['temp'] - 273.15
        
        return WeatherData(
            temperature=round(temp_celsius, 1),
            humidity=data['main']['humidity'],
            condition=data['weather'][0]['description'],
            location=data['name']
        )

# Adaptee 2 - WeatherAPI.com
class WeatherAPIClient:
    def get_current(self, location: str) -> dict:
        print(f"WeatherAPI: Getting current weather for {location}")
        return {
            'location': {'name': location},
            'current': {
                'temp_c': 25.0,
                'humidity': 65,
                'condition': {'text': 'Partly cloudy'}
            }
        }

# Adapter 2
class WeatherAPIAdapter(WeatherService):
    def __init__(self, api_key: str):
        self.client = WeatherAPIClient()
        self.api_key = api_key
    
    def get_current_weather(self, city: str) -> WeatherData:
        data = self.client.get_current(city)
        
        return WeatherData(
            temperature=data['current']['temp_c'],
            humidity=data['current']['humidity'],
            condition=data['current']['condition']['text'],
            location=data['location']['name']
        )

# Adaptee 3 - Mock/Local API
class LocalWeatherAPI:
    def query(self, city_name: str) -> tuple:
        print(f"LocalAPI: Querying {city_name}")
        return (city_name, 23.5, 70, "sunny")

# Adapter 3
class LocalWeatherAdapter(WeatherService):
    def __init__(self):
        self.api = LocalWeatherAPI()
    
    def get_current_weather(self, city: str) -> WeatherData:
        location, temp, humidity, condition = self.api.query(city)
        
        return WeatherData(
            temperature=temp,
            humidity=humidity,
            condition=condition,
            location=location
        )

# Client
class WeatherApp:
    def __init__(self, service: WeatherService):
        self.service = service
    
    def display_weather(self, city: str) -> None:
        weather = self.service.get_current_weather(city)
        
        print(f"\n📍 {weather.location}")
        print(f"🌡️  Temperature: {weather.temperature}°C")
        print(f"💧 Humidity: {weather.humidity}%")
        print(f"☁️  Condition: {weather.condition}")

# Uso - Troca de API sem modificar app
services = [
    OpenWeatherMapAdapter("api_key_123"),
    WeatherAPIAdapter("api_key_456"),
    LocalWeatherAdapter()
]

for service in services:
    app = WeatherApp(service)
    app.display_weather("São Paulo")
    print()
```

## Quando Usar Adapter

### 1. Integração com Código Legado

```python
# Sistema antigo com interface incompatível
legacy_system = OldPaymentSystem()
adapter = OldPaymentAdapter(legacy_system)
new_system.set_payment_processor(adapter)  # Funciona!
```

### 2. Bibliotecas de Terceiros

```typescript
// Adapta biblioteca externa para sua interface
const logger = new WinstonAdapter(winston.createLogger());
app.setLogger(logger);  // Usa interface padrão
```

### 3. Múltiplas Implementações

```python
# Suporta diferentes provedores transparentemente
aws_storage = S3Adapter(boto3.client('s3'))
gcp_storage = GCSAdapter(storage.Client())
# Ambos implementam mesma interface
```

### 4. Testes com Mocks

```typescript
// Mock adapter para testes
class MockPaymentAdapter implements PaymentProcessor {
  async processPayment() { return { success: true, id: 'mock' }; }
}
```

## Quando EVITAR Adapter

### 1. Pode Modificar Código Fonte

```python
# DESNECESSÁRIO: Se você controla a classe
class MyClass:
    def new_method(self): pass

# MELHOR: Refatore diretamente
```

### 2. Adaptação É Trivial

```typescript
// OVERKILL: Adapter para conversão simples
const celsius = (fahrenheit - 32) * 5/9;  // Basta uma função
```

### 3. Muitas Camadas de Indireção

```python
# RUIM: Adapter sobre adapter sobre adapter
final = AdapterC(AdapterB(AdapterA(original)))  # Confuso!
```

### 4. Performance É Crítica

```typescript
// Adapter adiciona overhead em loops tight
for (let i = 0; i < 1000000; i++) {
  adapter.process(data[i]);  // Indireção custosa
}
```

## Resumo

**Adapter é ideal para:**

- Integrar sistemas incompatíveis
- Usar bibliotecas de terceiros
- Isolar dependências externas
- Trocar implementações facilmente

**Evite Adapter para:**

- Código que você pode modificar diretamente
- Conversões triviais (use funções)
- Situações onde adiciona complexidade desnecessária
- Loops de performance crítica

**Regra de ouro:** Use Adapter quando precisa fazer dois sistemas incompatíveis conversarem, mas não quando pode fazer eles falarem a mesma língua nativamente.
