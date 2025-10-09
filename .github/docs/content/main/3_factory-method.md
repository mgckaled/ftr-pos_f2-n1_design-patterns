# Factory Method Pattern

> [!NOTE]
> [Retornar](../../../../README.md#padrões-criacionais-creational-patterns) a página anterior
>
> [SLIDES](../presentations/3_factory-method.pdf) das aulas
>
> [CÓDIDO](../../../../src/c_factory-method/) dado pelo professor

## Índice

- [Factory Method Pattern](#factory-method-pattern)
  - [Índice](#índice)
  - [Conceito Fundamental](#conceito-fundamental)
  - [Anatomia do Padrão](#anatomia-do-padrão)
  - [Implementações Profissionais](#implementações-profissionais)
    - [TypeScript: Múltiplas Abordagens](#typescript-múltiplas-abordagens)
      - [1. **Factory Method Clássico (Logistics)**](#1-factory-method-clássico-logistics)
      - [2. **Factory Method para Database Connections**](#2-factory-method-para-database-connections)
      - [3. **Factory Method com Registro Dinâmico**](#3-factory-method-com-registro-dinâmico)
    - [Python: Múltiplas Abordagens](#python-múltiplas-abordagens)
      - [1. **Factory Method Clássico (Payment Processing)**](#1-factory-method-clássico-payment-processing)
      - [2. **Factory Method com @classmethod (Pythonic)**](#2-factory-method-com-classmethod-pythonic)
      - [3. **Factory Method com Decorators e Registry**](#3-factory-method-com-decorators-e-registry)
      - [4. **Factory Method com Parâmetros (Parameterized)**](#4-factory-method-com-parâmetros-parameterized)
  - [Quando Usar Factory Method](#quando-usar-factory-method)
    - [1. Não Conhece Tipos Exatos Antecipadamente](#1-não-conhece-tipos-exatos-antecipadamente)
    - [2. Framework que Delega Criação para Usuários](#2-framework-que-delega-criação-para-usuários)
    - [3. Centralizar Lógica de Criação Complexa](#3-centralizar-lógica-de-criação-complexa)
    - [4. Promover Open/Closed Principle](#4-promover-openclosed-principle)
    - [5. Encapsular Construção com Dependências](#5-encapsular-construção-com-dependências)
  - [Quando EVITAR Factory Method](#quando-evitar-factory-method)
    - [1. Tipos São Conhecidos e Fixos](#1-tipos-são-conhecidos-e-fixos)
    - [2. Simple Factory É Suficiente](#2-simple-factory-é-suficiente)
    - [3. Adiciona Complexidade Sem Benefício](#3-adiciona-complexidade-sem-benefício)
    - [4. Sem Necessidade de Polimorfismo](#4-sem-necessidade-de-polimorfismo)
    - [5. Performance É Crítica](#5-performance-é-crítica)
  - [Comparação: Factory Method vs Alternativas](#comparação-factory-method-vs-alternativas)
    - [**Factory Method vs Simple Factory**](#factory-method-vs-simple-factory)
    - [**Factory Method vs Abstract Factory**](#factory-method-vs-abstract-factory)
    - [**Factory Method vs Builder**](#factory-method-vs-builder)
  - [Padrões Relacionados e Variações](#padrões-relacionados-e-variações)
    - [**1. Static Factory Method (não confundir com Factory Method padrão)**](#1-static-factory-method-não-confundir-com-factory-method-padrão)
    - [**2. Factory Method com Lazy Initialization**](#2-factory-method-com-lazy-initialization)
    - [**3. Factory Method com Pooling**](#3-factory-method-com-pooling)
  - [Exemplos do Mundo Real](#exemplos-do-mundo-real)
    - [**1. Python - Diferentes Backends de Cache**](#1-python---diferentes-backends-de-cache)
    - [**2. TypeScript - HTTP Client com Diferentes Estratégias**](#2-typescript---http-client-com-diferentes-estratégias)
  - [Anti-Patterns e Armadilhas](#anti-patterns-e-armadilhas)
    - [**1. God Factory (Factory que cria tudo)**](#1-god-factory-factory-que-cria-tudo)
    - [**2. Factory Method que Não É Sobrescrito**](#2-factory-method-que-não-é-sobrescrito)
    - [**3. Factory com Lógica de Negócio**](#3-factory-com-lógica-de-negócio)
  - [Checklist: Devo Usar Factory Method?](#checklist-devo-usar-factory-method)
    - [✅ Use Factory Method SE](#-use-factory-method-se)
    - [❌ NÃO Use Factory Method SE](#-não-use-factory-method-se)
  - [Resumo](#resumo)

## Conceito Fundamental

O **Factory Method** define uma interface para criar objetos, mas permite que subclasses decidam qual classe instanciar. Delega a responsabilidade de instanciação para subclasses, promovendo o princípio **"programe para interfaces, não implementações"**.

**Diferença chave**:

- **Factory Method**: método em classe (herança)
- **Abstract Factory**: objeto que cria famílias de objetos (composição)
- **Simple Factory**: apenas uma função que cria objetos (não é padrão GoF)

## Anatomia do Padrão

**Elementos essenciais**:

1. **Product**: Interface do objeto a ser criado
2. **Concrete Products**: Implementações específicas
3. **Creator**: Declara factory method (pode ter implementação padrão)
4. **Concrete Creators**: Sobrescreve factory method para retornar produto específico

**Problema que resolve**:

- Acoplamento entre código cliente e classes concretas
- Código que precisa criar objetos sem conhecer tipo exato
- Extensibilidade sem modificar código existente (Open/Closed)

## Implementações Profissionais

### TypeScript: Múltiplas Abordagens

#### 1. **Factory Method Clássico (Logistics)**

```typescript
// Product Interface
interface Transport {
  deliver(): string;
  getCost(): number;
  getEstimatedTime(): number;
}

// Concrete Products
class Truck implements Transport {
  deliver(): string {
    return "Delivering by land in a truck";
  }
  
  getCost(): number {
    return 100;
  }
  
  getEstimatedTime(): number {
    return 24; // horas
  }
}

class Ship implements Transport {
  deliver(): string {
    return "Delivering by sea in a container ship";
  }
  
  getCost(): number {
    return 500;
  }
  
  getEstimatedTime(): number {
    return 120; // horas
  }
}

class Airplane implements Transport {
  deliver(): string {
    return "Delivering by air in a cargo plane";
  }
  
  getCost(): number {
    return 1000;
  }
  
  getEstimatedTime(): number {
    return 6; // horas
  }
}

// Creator (Abstract)
abstract class Logistics {
  // Factory Method - subclasses implementam
  abstract createTransport(): Transport;
  
  // Lógica de negócio que usa o factory method
  planDelivery(): string {
    const transport = this.createTransport();
    return `${transport.deliver()}\nCost: $${transport.getCost()}\nETA: ${transport.getEstimatedTime()}h`;
  }
  
  calculateBulkCost(items: number): number {
    const transport = this.createTransport();
    return transport.getCost() * items * 0.9; // 10% desconto bulk
  }
}

// Concrete Creators
class RoadLogistics extends Logistics {
  createTransport(): Transport {
    return new Truck();
  }
}

class SeaLogistics extends Logistics {
  createTransport(): Transport {
    return new Ship();
  }
}

class AirLogistics extends Logistics {
  createTransport(): Transport {
    return new Airplane();
  }
}

// Client code - não conhece classes concretas
function clientCode(logistics: Logistics) {
  console.log(logistics.planDelivery());
  console.log(`Bulk cost (10 items): $${logistics.calculateBulkCost(10)}`);
}

// Uso
console.log("=== Road Logistics ===");
clientCode(new RoadLogistics());

console.log("\n=== Sea Logistics ===");
clientCode(new SeaLogistics());

console.log("\n=== Air Logistics ===");
clientCode(new AirLogistics());
```

#### 2. **Factory Method para Database Connections**

```typescript
// Product Interface
interface DatabaseConnection {
  connect(): void;
  disconnect(): void;
  query(sql: string): Promise<any>;
  getConnectionString(): string;
}

// Concrete Products
class PostgresConnection implements DatabaseConnection {
  constructor(
    private host: string,
    private port: number,
    private database: string
  ) {}
  
  connect(): void {
    console.log(`Connecting to PostgreSQL at ${this.host}:${this.port}`);
  }
  
  disconnect(): void {
    console.log("Disconnecting from PostgreSQL");
  }
  
  async query(sql: string): Promise<any> {
    console.log(`PostgreSQL Query: ${sql}`);
    return { rows: [], rowCount: 0 };
  }
  
  getConnectionString(): string {
    return `postgresql://${this.host}:${this.port}/${this.database}`;
  }
}

class MySQLConnection implements DatabaseConnection {
  constructor(
    private host: string,
    private port: number,
    private database: string
  ) {}
  
  connect(): void {
    console.log(`Connecting to MySQL at ${this.host}:${this.port}`);
  }
  
  disconnect(): void {
    console.log("Disconnecting from MySQL");
  }
  
  async query(sql: string): Promise<any> {
    console.log(`MySQL Query: ${sql}`);
    return [];
  }
  
  getConnectionString(): string {
    return `mysql://${this.host}:${this.port}/${this.database}`;
  }
}

class MongoDBConnection implements DatabaseConnection {
  constructor(
    private host: string,
    private port: number,
    private database: string
  ) {}
  
  connect(): void {
    console.log(`Connecting to MongoDB at ${this.host}:${this.port}`);
  }
  
  disconnect(): void {
    console.log("Disconnecting from MongoDB");
  }
  
  async query(sql: string): Promise<any> {
    console.log(`MongoDB Query (translated): ${sql}`);
    return [];
  }
  
  getConnectionString(): string {
    return `mongodb://${this.host}:${this.port}/${this.database}`;
  }
}

// Creator
abstract class DatabaseManager {
  protected host: string;
  protected port: number;
  protected database: string;
  
  constructor(host: string, port: number, database: string) {
    this.host = host;
    this.port = port;
    this.database = database;
  }
  
  // Factory Method
  abstract createConnection(): DatabaseConnection;
  
  // Template Method usando Factory Method
  async executeQuery(sql: string): Promise<any> {
    const connection = this.createConnection();
    connection.connect();
    
    try {
      const result = await connection.query(sql);
      return result;
    } finally {
      connection.disconnect();
    }
  }
  
  getInfo(): string {
    const connection = this.createConnection();
    return `Database: ${connection.getConnectionString()}`;
  }
}

// Concrete Creators
class PostgresManager extends DatabaseManager {
  createConnection(): DatabaseConnection {
    return new PostgresConnection(this.host, this.port, this.database);
  }
}

class MySQLManager extends DatabaseManager {
  createConnection(): DatabaseConnection {
    return new MySQLConnection(this.host, this.port, this.database);
  }
}

class MongoDBManager extends DatabaseManager {
  createConnection(): DatabaseConnection {
    return new MongoDBConnection(this.host, this.port, this.database);
  }
}

// Uso
async function runDatabaseExample() {
  const dbManagers: DatabaseManager[] = [
    new PostgresManager('localhost', 5432, 'myapp'),
    new MySQLManager('localhost', 3306, 'myapp'),
    new MongoDBManager('localhost', 27017, 'myapp')
  ];
  
  for (const manager of dbManagers) {
    console.log(`\n${manager.getInfo()}`);
    await manager.executeQuery('SELECT * FROM users');
  }
}
```

#### 3. **Factory Method com Registro Dinâmico**

```typescript
// Product
interface NotificationService {
  send(to: string, message: string): Promise<boolean>;
  getType(): string;
}

// Concrete Products
class EmailNotification implements NotificationService {
  async send(to: string, message: string): Promise<boolean> {
    console.log(`Sending email to ${to}: ${message}`);
    return true;
  }
  
  getType(): string {
    return 'email';
  }
}

class SMSNotification implements NotificationService {
  async send(to: string, message: string): Promise<boolean> {
    console.log(`Sending SMS to ${to}: ${message}`);
    return true;
  }
  
  getType(): string {
    return 'sms';
  }
}

class PushNotification implements NotificationService {
  async send(to: string, message: string): Promise<boolean> {
    console.log(`Sending push notification to ${to}: ${message}`);
    return true;
  }
  
  getType(): string {
    return 'push';
  }
}

// Creator com registro
type NotificationFactory = () => NotificationService;

class NotificationManager {
  private static factories = new Map<string, NotificationFactory>();
  
  // Registra factory methods dinamicamente
  static register(type: string, factory: NotificationFactory): void {
    this.factories.set(type, factory);
  }
  
  // Factory Method dinâmico
  static create(type: string): NotificationService {
    const factory = this.factories.get(type);
    
    if (!factory) {
      throw new Error(`Unknown notification type: ${type}`);
    }
    
    return factory();
  }
  
  // Método de conveniência
  static async sendNotification(
    type: string,
    to: string,
    message: string
  ): Promise<boolean> {
    const service = this.create(type);
    return service.send(to, message);
  }
}

// Registro de factories
NotificationManager.register('email', () => new EmailNotification());
NotificationManager.register('sms', () => new SMSNotification());
NotificationManager.register('push', () => new PushNotification());

// Uso - extensível sem modificar código
async function sendNotifications() {
  await NotificationManager.sendNotification('email', 'user@example.com', 'Hello!');
  await NotificationManager.sendNotification('sms', '+5511999999999', 'Hello!');
  await NotificationManager.sendNotification('push', 'device123', 'Hello!');
}

// Facilmente extensível - apenas registre novo tipo
class SlackNotification implements NotificationService {
  async send(to: string, message: string): Promise<boolean> {
    console.log(`Sending Slack message to ${to}: ${message}`);
    return true;
  }
  
  getType(): string {
    return 'slack';
  }
}

NotificationManager.register('slack', () => new SlackNotification());
```

### Python: Múltiplas Abordagens

#### 1. **Factory Method Clássico (Payment Processing)**

```python
from abc import ABC, abstractmethod
from typing import Dict

# Product Interface
class PaymentProcessor(ABC):
    @abstractmethod
    def process_payment(self, amount: float) -> bool:
        pass
    
    @abstractmethod
    def refund(self, transaction_id: str, amount: float) -> bool:
        pass
    
    @abstractmethod
    def get_fee(self, amount: float) -> float:
        pass

# Concrete Products
class CreditCardProcessor(PaymentProcessor):
    def process_payment(self, amount: float) -> bool:
        print(f"Processing credit card payment: ${amount:.2f}")
        # Lógica específica de cartão de crédito
        return True
    
    def refund(self, transaction_id: str, amount: float) -> bool:
        print(f"Refunding credit card: ${amount:.2f} (Transaction: {transaction_id})")
        return True
    
    def get_fee(self, amount: float) -> float:
        return amount * 0.029 + 0.30  # 2.9% + $0.30

class PayPalProcessor(PaymentProcessor):
    def process_payment(self, amount: float) -> bool:
        print(f"Processing PayPal payment: ${amount:.2f}")
        return True
    
    def refund(self, transaction_id: str, amount: float) -> bool:
        print(f"Refunding PayPal: ${amount:.2f} (Transaction: {transaction_id})")
        return True
    
    def get_fee(self, amount: float) -> float:
        return amount * 0.034 + 0.30  # 3.4% + $0.30

class CryptoProcessor(PaymentProcessor):
    def process_payment(self, amount: float) -> bool:
        print(f"Processing cryptocurrency payment: ${amount:.2f}")
        return True
    
    def refund(self, transaction_id: str, amount: float) -> bool:
        print(f"Refunding crypto: ${amount:.2f} (Transaction: {transaction_id})")
        return True
    
    def get_fee(self, amount: float) -> float:
        return amount * 0.01  # 1% fee

# Creator
class PaymentGateway(ABC):
    @abstractmethod
    def create_processor(self) -> PaymentProcessor:
        """Factory Method"""
        pass
    
    # Lógica de negócio usando factory method
    def process_order(self, order_id: str, amount: float) -> Dict:
        processor = self.create_processor()
        fee = processor.get_fee(amount)
        total = amount + fee
        
        success = processor.process_payment(total)
        
        return {
            'order_id': order_id,
            'amount': amount,
            'fee': fee,
            'total': total,
            'success': success,
            'processor': processor.__class__.__name__
        }
    
    def process_refund(self, transaction_id: str, amount: float) -> bool:
        processor = self.create_processor()
        return processor.refund(transaction_id, amount)

# Concrete Creators
class CreditCardGateway(PaymentGateway):
    def create_processor(self) -> PaymentProcessor:
        return CreditCardProcessor()

class PayPalGateway(PaymentGateway):
    def create_processor(self) -> PaymentProcessor:
        return PayPalProcessor()

class CryptoGateway(PaymentGateway):
    def create_processor(self) -> PaymentProcessor:
        return CryptoProcessor()

# Uso
def client_code(gateway: PaymentGateway, order_id: str, amount: float):
    result = gateway.process_order(order_id, amount)
    print(f"Order {result['order_id']}: ${result['amount']:.2f} + "
          f"${result['fee']:.2f} fee = ${result['total']:.2f}")
    print(f"Processor: {result['processor']}, Success: {result['success']}\n")

# Exemplo de uso
gateways = [
    CreditCardGateway(),
    PayPalGateway(),
    CryptoGateway()
]

for i, gateway in enumerate(gateways, 1):
    client_code(gateway, f"ORD-{i:03d}", 100.00)
```

#### 2. **Factory Method com @classmethod (Pythonic)**

```python
from datetime import datetime
from typing import Optional
from enum import Enum

class DocumentFormat(Enum):
    PDF = "pdf"
    DOCX = "docx"
    HTML = "html"

# Product Interface
class Document:
    def __init__(self, content: str, metadata: Optional[dict] = None):
        self.content = content
        self.metadata = metadata or {}
        self.created_at = datetime.now()
    
    def render(self) -> str:
        raise NotImplementedError
    
    def save(self, filepath: str) -> None:
        raise NotImplementedError

# Concrete Products
class PDFDocument(Document):
    def render(self) -> str:
        return f"<PDF>\n{self.content}\n</PDF>"
    
    def save(self, filepath: str) -> None:
        print(f"Saving PDF to {filepath}")
        # Lógica de salvar PDF

class DOCXDocument(Document):
    def render(self) -> str:
        return f"<DOCX>\n{self.content}\n</DOCX>"
    
    def save(self, filepath: str) -> None:
        print(f"Saving DOCX to {filepath}")

class HTMLDocument(Document):
    def render(self) -> str:
        return f"<html><body>{self.content}</body></html>"
    
    def save(self, filepath: str) -> None:
        print(f"Saving HTML to {filepath}")

# Creator com factory methods como classmethods (Pythonic!)
class DocumentCreator:
    @classmethod
    def create_document(cls, format: DocumentFormat, 
                       content: str, **kwargs) -> Document:
        """Factory Method principal"""
        if format == DocumentFormat.PDF:
            return cls.create_pdf(content, **kwargs)
        elif format == DocumentFormat.DOCX:
            return cls.create_docx(content, **kwargs)
        elif format == DocumentFormat.HTML:
            return cls.create_html(content, **kwargs)
        else:
            raise ValueError(f"Unknown format: {format}")
    
    @classmethod
    def create_pdf(cls, content: str, **kwargs) -> PDFDocument:
        """Factory method específico para PDF"""
        metadata = kwargs.get('metadata', {})
        metadata['format'] = 'pdf'
        metadata['page_size'] = kwargs.get('page_size', 'A4')
        return PDFDocument(content, metadata)
    
    @classmethod
    def create_docx(cls, content: str, **kwargs) -> DOCXDocument:
        """Factory method específico para DOCX"""
        metadata = kwargs.get('metadata', {})
        metadata['format'] = 'docx'
        metadata['margins'] = kwargs.get('margins', '1in')
        return DOCXDocument(content, metadata)
    
    @classmethod
    def create_html(cls, content: str, **kwargs) -> HTMLDocument:
        """Factory method específico para HTML"""
        metadata = kwargs.get('metadata', {})
        metadata['format'] = 'html'
        metadata['encoding'] = kwargs.get('encoding', 'utf-8')
        return HTMLDocument(content, metadata)
    
    @classmethod
    def from_file(cls, filepath: str) -> Document:
        """Factory method conveniente para criar de arquivo"""
        with open(filepath, 'r') as f:
            content = f.read()
        
        # Detecta formato pela extensão
        if filepath.endswith('.pdf'):
            return cls.create_pdf(content)
        elif filepath.endswith('.docx'):
            return cls.create_docx(content)
        elif filepath.endswith('.html'):
            return cls.create_html(content)
        else:
            raise ValueError(f"Unknown file extension: {filepath}")

# Uso
doc1 = DocumentCreator.create_document(
    DocumentFormat.PDF, 
    "This is a PDF document",
    page_size='Letter'
)

doc2 = DocumentCreator.create_pdf(
    "Direct PDF creation",
    metadata={'author': 'John Doe'}
)

doc3 = DocumentCreator.create_html(
    "<h1>HTML Document</h1>",
    encoding='utf-8'
)

print(doc1.render())
print(f"Metadata: {doc1.metadata}")
```

#### 3. **Factory Method com Decorators e Registry**

```python
from typing import Callable, Dict, Type
import functools

# Product Interface
class Serializer:
    def serialize(self, data: dict) -> str:
        raise NotImplementedError
    
    def deserialize(self, data: str) -> dict:
        raise NotImplementedError

# Concrete Products
class JSONSerializer(Serializer):
    def serialize(self, data: dict) -> str:
        import json
        return json.dumps(data)
    
    def deserialize(self, data: str) -> dict:
        import json
        return json.loads(data)

class XMLSerializer(Serializer):
    def serialize(self, data: dict) -> str:
        # Simplificado
        items = ''.join(f"<{k}>{v}</{k}>" for k, v in data.items())
        return f"<root>{items}</root>"
    
    def deserialize(self, data: str) -> dict:
        # Simplificado
        return {'parsed': 'from_xml'}

class YAMLSerializer(Serializer):
    def serialize(self, data: dict) -> str:
        # Simplificado (normalmente usaria PyYAML)
        return '\n'.join(f"{k}: {v}" for k, v in data.items())
    
    def deserialize(self, data: str) -> dict:
        return {'parsed': 'from_yaml'}

# Registry com decorator
class SerializerFactory:
    _serializers: Dict[str, Type[Serializer]] = {}
    
    @classmethod
    def register(cls, format: str):
        """Decorator para registrar serializers"""
        def decorator(serializer_class: Type[Serializer]):
            cls._serializers[format] = serializer_class
            return serializer_class
        return decorator
    
    @classmethod
    def create(cls, format: str) -> Serializer:
        """Factory Method"""
        serializer_class = cls._serializers.get(format)
        
        if not serializer_class:
            raise ValueError(f"Unknown format: {format}")
        
        return serializer_class()
    
    @classmethod
    def list_formats(cls) -> list:
        return list(cls._serializers.keys())

# Registrando serializers com decorator
@SerializerFactory.register('json')
class JSONSerializer(Serializer):
    def serialize(self, data: dict) -> str:
        import json
        return json.dumps(data, indent=2)
    
    def deserialize(self, data: str) -> dict:
        import json
        return json.loads(data)

@SerializerFactory.register('xml')
class XMLSerializer(Serializer):
    def serialize(self, data: dict) -> str:
        items = ''.join(f"<{k}>{v}</{k}>" for k, v in data.items())
        return f"<root>{items}</root>"
    
    def deserialize(self, data: str) -> dict:
        return {'parsed': 'from_xml'}

@SerializerFactory.register('yaml')
class YAMLSerializer(Serializer):
    def serialize(self, data: dict) -> str:
        return '\n'.join(f"{k}: {v}" for k, v in data.items())
    
    def deserialize(self, data: str) -> dict:
        return {'parsed': 'from_yaml'}

# Uso
data = {'name': 'Alice', 'age': 30, 'city': 'São Paulo'}

print("Available formats:", SerializerFactory.list_formats())

for format in SerializerFactory.list_formats():
    serializer = SerializerFactory.create(format)
    serialized = serializer.serialize(data)
    print(f"\n{format.upper()}:")
    print(serialized)

# Facilmente extensível
@SerializerFactory.register('csv')
class CSVSerializer(Serializer):
    def serialize(self, data: dict) -> str:
        return ','.join(f"{k}:{v}" for k, v in data.items())
    
    def deserialize(self, data: str) -> dict:
        return {'parsed': 'from_csv'}

# Automaticamente disponível
print("\nUpdated formats:", SerializerFactory.list_formats())
```

#### 4. **Factory Method com Parâmetros (Parameterized)**

```python
from abc import ABC, abstractmethod
from typing import Optional

# Product Interface
class Logger(ABC):
    @abstractmethod
    def log(self, message: str, level: str = 'INFO') -> None:
        pass
    
    @abstractmethod
    def close(self) -> None:
        pass

# Concrete Products
class FileLogger(Logger):
    def __init__(self, filepath: str, append: bool = True):
        self.filepath = filepath
        self.mode = 'a' if append else 'w'
        self.file = open(filepath, self.mode)
    
    def log(self, message: str, level: str = 'INFO') -> None:
        self.file.write(f"[{level}] {message}\n")
        self.file.flush()
    
    def close(self) -> None:
        self.file.close()

class ConsoleLogger(Logger):
    def __init__(self, colored: bool = True):
        self.colored = colored
    
    def log(self, message: str, level: str = 'INFO') -> None:
        if self.colored:
            colors = {'INFO': '\033[94m', 'ERROR': '\033[91m', 
                     'WARN': '\033[93m', 'END': '\033[0m'}
            color = colors.get(level, '')
            print(f"{color}[{level}]{colors['END']} {message}")
        else:
            print(f"[{level}] {message}")
    
    def close(self) -> None:
        pass  # Nada a fazer

class DatabaseLogger(Logger):
    def __init__(self, table: str = 'logs'):
        self.table = table
        print(f"Connected to database, table: {table}")
    
    def log(self, message: str, level: str = 'INFO') -> None:
        print(f"INSERT INTO {self.table} (level, message) VALUES ('{level}', '{message}')")
    
    def close(self) -> None:
        print("Closing database connection")

# Creator with parameterized factory method
class Application:
    def __init__(self, name: str):
        self.name = name
        self.logger: Optional[Logger] = None
    
    def create_logger(self, logger_type: str, **kwargs) -> Logger:
        """Parameterized Factory Method"""
        if logger_type == 'file':
            filepath = kwargs.get('filepath', f'{self.name}.log')
            append = kwargs.get('append', True)
            return FileLogger(filepath, append)
        
        elif logger_type == 'console':
            colored = kwargs.get('colored', True)
            return ConsoleLogger(colored)
        
        elif logger_type == 'database':
            table = kwargs.get('table', 'logs')
            return DatabaseLogger(table)
        
        else:
            raise ValueError(f"Unknown logger type: {logger_type}")
    
    def run(self, logger_type: str, **logger_kwargs):
        """Template method usando factory method"""
        self.logger = self.create_logger(logger_type, **logger_kwargs)
        
        self.logger.log(f"{self.name} started", 'INFO')
        self.logger.log("Processing...", 'INFO')
        self.logger.log("Warning: Low memory", 'WARN')
        self.logger.log(f"{self.name} finished", 'INFO')
        
        self.logger.close()

# Uso
app1 = Application("MyApp")
app1.run('console', colored=True)

print("\n" + "="*50 + "\n")

app2 = Application("DataProcessor")
app2.run('file', filepath='data.log', append=False)

print("\n" + "="*50 + "\n")

app3 = Application("APIServer")
app3.run('database', table='api_logs')
```

## Quando Usar Factory Method

### 1. Não Conhece Tipos Exatos Antecipadamente

```python
# Tipo determinado em runtime
def process_payment(payment_type: str, amount: float):
    gateway = create_gateway(payment_type)  # Factory method
    gateway.process(amount)
```

### 2. Framework que Delega Criação para Usuários

```typescript
// Framework define estrutura
abstract class Game {
  abstract createEnemy(): Enemy;  // Usuários implementam
  
  startLevel() {
    const enemy = this.createEnemy();
    enemy.spawn();
  }
}

// Usuários estendem
class MarioGame extends Game {
  createEnemy(): Enemy {
    return new Goomba();
  }
}
```

### 3. Centralizar Lógica de Criação Complexa

```python
class ReportGenerator:
    def create_report(self, format: str) -> Report:
        # Lógica complexa: validação, configuração, otimização
        if format == 'pdf':
            report = PDFReport()
            report.set_compression(True)
            report.set_quality('high')
        # ...
        return report
```

### 4. Promover Open/Closed Principle

```typescript
// Adicionar novo tipo sem modificar código existente
class SlackNotifier extends Notifier {
  createService(): NotificationService {
    return new SlackService();
  }
}
```

### 5. Encapsular Construção com Dependências

```python
def create_database_connection(db_type: str):
    # Encapsula dependências complexas
    if db_type == 'postgres':
        config = load_postgres_config()
        pool = create_connection_pool(config)
        return PostgresConnection(pool, config)
```

## Quando EVITAR Factory Method

### 1. Tipos São Conhecidos e Fixos

```python
# DESNECESSÁRIO: Factory method para tipos fixos
user = UserFactory.create()  # Overkill

# MELHOR: Instancie diretamente
user = User()
```

### 2. Simple Factory É Suficiente

```typescript
// RUIM: Herança desnecessária
abstract class ShapeFactory {
  abstract createShape(): Shape;
}
class CircleFactory extends ShapeFactory { /* ... */ }
class SquareFactory extends ShapeFactory { /* ... */ }

// BOM: Função simples
function createShape(type: string): Shape {
  switch(type) {
    case 'circle': return new Circle();
    case 'square': return new Square();
  }
}
```

### 3. Adiciona Complexidade Sem Benefício

```python
# RUIM: Factory method para objeto trivial
class PointFactory:
    def create_point(self) -> Point:
        return Point(0, 0)

# BOM: Construtor direto ou função
point = Point(0, 0)
# ou
point = Point.origin()  # Class method
```

### 4. Sem Necessidade de Polimorfismo

```typescript
// Se não precisa trocar implementações, não use factory method
const logger = new ConsoleLogger();  // Simples e direto
```

### 5. Performance É Crítica

```python
# Factory method adiciona indireção
for i in range(1000000):
    obj = factory.create()  # Overhead de virtual dispatch

# Direto é mais rápido para loops tight
for i in range(1000000):
    obj = ConcreteClass()
```

## Comparação: Factory Method vs Alternativas

### **Factory Method vs Simple Factory**

```python
# Simple Factory (não é padrão GoF)
def create_transport(type: str) -> Transport:
    if type == 'truck':
        return Truck()
    elif type == 'ship':
        return Ship()
    # Adicionar novo tipo = modificar função (viola Open/Closed)

# Factory Method (padrão GoF)
class TransportFactory(ABC):
    @abstractmetho
d
    def create_transport(self) -> Transport:
        pass

class TruckFactory(TransportFactory):
    def create_transport(self) -> Transport:
        return Truck()

class ShipFactory(TransportFactory):
    def create_transport(self) -> Transport:
        return Ship()

# Adicionar novo tipo = nova classe (Open/Closed respeitado)
```

**Quando usar cada um:**

- **Simple Factory**: Lógica simples, poucos tipos, não precisa extensibilidade
- **Factory Method**: Precisa extensibilidade, hierarquia de creators, framework design

### **Factory Method vs Abstract Factory**

```typescript
// Factory Method - cria UM produto
abstract class Dialog {
  abstract createButton(): Button;  // Cria botão
  
  render() {
    const button = this.createButton();
    button.onClick(() => alert('Clicked!'));
  }
}

// Abstract Factory - cria FAMÍLIA de produtos relacionados
interface GUIFactory {
  createButton(): Button;      // Múltiplos produtos
  createCheckbox(): Checkbox;  // relacionados
  createInput(): Input;
}

class WindowsFactory implements GUIFactory {
  createButton() { return new WindowsButton(); }
  createCheckbox() { return new WindowsCheckbox(); }
  createInput() { return new WindowsInput(); }
}
```

**Quando usar cada um:**

- **Factory Method**: Um produto por vez, hierarquia de classes
- **Abstract Factory**: Família de produtos relacionados, composição

### **Factory Method vs Builder**

```python
# Factory Method - tipo determina produto
transport = RoadLogistics().create_transport()  # Retorna Truck

# Builder - configuração complexa determina produto
transport = TransportBuilder()
    .set_capacity(1000)
    .set_speed(80)
    .set_fuel_type('diesel')
    .build()  # Configuração complexa
```

**Quando usar cada um:**

- **Factory Method**: Tipo/categoria determina objeto
- **Builder**: Muitas configurações/opções determinam objeto

## Padrões Relacionados e Variações

### **1. Static Factory Method (não confundir com Factory Method padrão)**

```typescript
// Static factory method - método estático conveniente
class User {
  constructor(
    public name: string,
    public email: string,
    public role: string
  ) {}
  
  // Static factory methods
  static admin(name: string, email: string): User {
    return new User(name, email, 'admin');
  }
  
  static guest(): User {
    return new User('Guest', 'guest@example.com', 'guest');
  }
  
  static fromJSON(json: string): User {
    const data = JSON.parse(json);
    return new User(data.name, data.email, data.role);
  }
}

// Uso - mais expressivo que construtor
const admin = User.admin('Alice', 'alice@example.com');
const guest = User.guest();
```

### **2. Factory Method com Lazy Initialization**

```python
class ResourceManager:
    def __init__(self):
        self._resource = None
    
    def create_resource(self) -> Resource:
        """Factory method"""
        raise NotImplementedError
    
    def get_resource(self) -> Resource:
        """Lazy initialization usando factory method"""
        if self._resource is None:
            self._resource = self.create_resource()
        return self._resource

class DatabaseManager(ResourceManager):
    def create_resource(self) -> Resource:
        print("Creating expensive database connection...")
        return DatabaseConnection()

# Conexão só é criada quando necessária
manager = DatabaseManager()
# ... código ...
connection = manager.get_resource()  # Criado apenas aqui
```

### **3. Factory Method com Pooling**

```typescript
abstract class ConnectionFactory {
  private pool: Connection[] = [];
  
  abstract createNewConnection(): Connection;
  
  getConnection(): Connection {
    // Tenta reusar conexão do pool
    const available = this.pool.find(c => !c.inUse);
    
    if (available) {
      available.inUse = true;
      return available;
    }
    
    // Cria nova se necessário (factory method)
    const newConnection = this.createNewConnection();
    this.pool.push(newConnection);
    return newConnection;
  }
  
  releaseConnection(connection: Connection): void {
    connection.inUse = false;
  }
}

class PostgresFactory extends ConnectionFactory {
  createNewConnection(): Connection {
    return new PostgresConnection();
  }
}
```

## Exemplos do Mundo Real

### **1. Python - Diferentes Backends de Cache**

```python
from abc import ABC, abstractmethod
from typing import Any, Optional
import pickle

class CacheBackend(ABC):
    @abstractmethod
    def get(self, key: str) -> Optional[Any]:
        pass
    
    @abstractmethod
    def set(self, key: str, value: Any, ttl: int = 3600) -> None:
        pass
    
    @abstractmethod
    def delete(self, key: str) -> bool:
        pass

class MemoryCache(CacheBackend):
    def __init__(self):
        self._cache = {}
    
    def get(self, key: str) -> Optional[Any]:
        return self._cache.get(key)
    
    def set(self, key: str, value: Any, ttl: int = 3600) -> None:
        self._cache[key] = value
    
    def delete(self, key: str) -> bool:
        return self._cache.pop(key, None) is not None

class FileCache(CacheBackend):
    def __init__(self, cache_dir: str = './cache'):
        self.cache_dir = cache_dir
    
    def get(self, key: str) -> Optional[Any]:
        filepath = f"{self.cache_dir}/{key}.pkl"
        try:
            with open(filepath, 'rb') as f:
                return pickle.load(f)
        except FileNotFoundError:
            return None
    
    def set(self, key: str, value: Any, ttl: int = 3600) -> None:
        filepath = f"{self.cache_dir}/{key}.pkl"
        with open(filepath, 'wb') as f:
            pickle.dump(value, f)
    
    def delete(self, key: str) -> bool:
        import os
        filepath = f"{self.cache_dir}/{key}.pkl"
        try:
            os.remove(filepath)
            return True
        except FileNotFoundError:
            return False

class RedisCache(CacheBackend):
    def __init__(self, host: str = 'localhost', port: int = 6379):
        self.host = host
        self.port = port
        print(f"Connected to Redis at {host}:{port}")
    
    def get(self, key: str) -> Optional[Any]:
        print(f"GET {key} from Redis")
        return None  # Simplificado
    
    def set(self, key: str, value: Any, ttl: int = 3600) -> None:
        print(f"SET {key} in Redis with TTL {ttl}")
    
    def delete(self, key: str) -> bool:
        print(f"DEL {key} from Redis")
        return True

# Creator
class CacheManager:
    def __init__(self):
        self._backend: Optional[CacheBackend] = None
    
    def create_backend(self, backend_type: str, **kwargs) -> CacheBackend:
        """Factory Method"""
        if backend_type == 'memory':
            return MemoryCache()
        elif backend_type == 'file':
            cache_dir = kwargs.get('cache_dir', './cache')
            return FileCache(cache_dir)
        elif backend_type == 'redis':
            host = kwargs.get('host', 'localhost')
            port = kwargs.get('port', 6379)
            return RedisCache(host, port)
        else:
            raise ValueError(f"Unknown backend: {backend_type}")
    
    def initialize(self, backend_type: str, **kwargs):
        """Inicializa com backend específico"""
        self._backend = self.create_backend(backend_type, **kwargs)
    
    def get(self, key: str) -> Optional[Any]:
        return self._backend.get(key) if self._backend else None
    
    def set(self, key: str, value: Any, ttl: int = 3600) -> None:
        if self._backend:
            self._backend.set(key, value, ttl)

# Uso - troca facilmente entre backends
cache = CacheManager()

# Desenvolvimento - usa memória
cache.initialize('memory')
cache.set('user:1', {'name': 'Alice'})
print(cache.get('user:1'))

# Produção - usa Redis
cache.initialize('redis', host='prod-redis.example.com', port=6379)
cache.set('user:1', {'name': 'Alice'})
```

### **2. TypeScript - HTTP Client com Diferentes Estratégias**

```typescript
// Product Interface
interface HttpClient {
  get(url: string): Promise<any>;
  post(url: string, data: any): Promise<any>;
  getTimeout(): number;
}

// Concrete Products
class FetchClient implements HttpClient {
  constructor(private timeout: number = 30000) {}
  
  async get(url: string): Promise<any> {
    console.log(`Fetch GET: ${url}`);
    const controller = new AbortController();
    const timeoutId = setTimeout(() => controller.abort(), this.timeout);
    
    try {
      const response = await fetch(url, { signal: controller.signal });
      return response.json();
    } finally {
      clearTimeout(timeoutId);
    }
  }
  
  async post(url: string, data: any): Promise<any> {
    console.log(`Fetch POST: ${url}`);
    const response = await fetch(url, {
      method: 'POST',
      body: JSON.stringify(data),
      headers: { 'Content-Type': 'application/json' }
    });
    return response.json();
  }
  
  getTimeout(): number {
    return this.timeout;
  }
}

class AxiosClient implements HttpClient {
  constructor(private timeout: number = 30000) {}
  
  async get(url: string): Promise<any> {
    console.log(`Axios GET: ${url}`);
    // Simulado - normalmente importaria axios
    return { data: 'from axios' };
  }
  
  async post(url: string, data: any): Promise<any> {
    console.log(`Axios POST: ${url}`, data);
    return { data: 'from axios' };
  }
  
  getTimeout(): number {
    return this.timeout;
  }
}

class XMLHttpRequestClient implements HttpClient {
  constructor(private timeout: number = 30000) {}
  
  async get(url: string): Promise<any> {
    console.log(`XHR GET: ${url}`);
    return new Promise((resolve, reject) => {
      const xhr = new XMLHttpRequest();
      xhr.timeout = this.timeout;
      xhr.open('GET', url);
      xhr.onload = () => resolve(JSON.parse(xhr.responseText));
      xhr.onerror = () => reject(new Error('XHR failed'));
      xhr.send();
    });
  }
  
  async post(url: string, data: any): Promise<any> {
    console.log(`XHR POST: ${url}`);
    return new Promise((resolve) => {
      setTimeout(() => resolve({ data: 'from xhr' }), 100);
    });
  }
  
  getTimeout(): number {
    return this.timeout;
  }
}

// Creator
abstract class ApiService {
  abstract createHttpClient(): HttpClient;
  
  async fetchUser(userId: number): Promise<any> {
    const client = this.createHttpClient();
    const url = `https://api.example.com/users/${userId}`;
    return client.get(url);
  }
  
  async createUser(userData: any): Promise<any> {
    const client = this.createHttpClient();
    const url = `https://api.example.com/users`;
    return client.post(url, userData);
  }
}

// Concrete Creators
class ModernApiService extends ApiService {
  createHttpClient(): HttpClient {
    return new FetchClient(5000);
  }
}

class LegacyApiService extends ApiService {
  createHttpClient(): HttpClient {
    return new XMLHttpRequestClient(10000);
  }
}

class NodeApiService extends ApiService {
  createHttpClient(): HttpClient {
    return new AxiosClient(15000);
  }
}

// Uso - cliente não sabe qual HTTP client está sendo usado
async function runExample() {
  const services = [
    new ModernApiService(),
    new LegacyApiService(),
    new NodeApiService()
  ];
  
  for (const service of services) {
    console.log(`\n${service.constructor.name}:`);
    await service.fetchUser(123);
    await service.createUser({ name: 'Alice', email: 'alice@example.com' });
  }
}
```

## Anti-Patterns e Armadilhas

### **1. God Factory (Factory que cria tudo)**

```python
# RUIM: Factory fazendo demais
class ObjectFactory:
    def create(self, type: str, **kwargs):
        if type == 'user':
            return User(**kwargs)
        elif type == 'product':
            return Product(**kwargs)
        elif type == 'order':
            return Order(**kwargs)
        # ... 50 tipos diferentes
        # Viola Single Responsibility

# BOM: Factories específicas
class UserFactory:
    def create(self, **kwargs) -> User:
        return User(**kwargs)

class ProductFactory:
    def create(self, **kwargs) -> Product:
        return Product(**kwargs)
```

### **2. Factory Method que Não É Sobrescrito**

```typescript
// RUIM: Factory method sem propósito
class Base {
  createObject(): Object {
    return new Object();  // Nunca sobrescrito
  }
}

// BOM: Se não há variação, não use factory method
class Base {
  constructor(private obj: Object = new Object()) {}
}
```

### **3. Factory com Lógica de Negócio**

```python
# RUIM: Factory fazendo mais que criar
class PaymentFactory:
    def create_processor(self, type: str):
        processor = self._create(type)
        processor.validate()  # Lógica de negócio
        processor.connect()   # Não é responsabilidade da factory
        return processor

# BOM: Factory só cria
class PaymentFactory:
    def create_processor(self, type: str):
        return self._create(type)  # Apenas criação
```

## Checklist: Devo Usar Factory Method?

### ✅ Use Factory Method SE

1. ☑️ Classes não sabem quais objetos concretos criar
2. ☑️ Precisa delegar criação para subclasses
3. ☑️ Quer localizar conhecimento sobre criação
4. ☑️ Código precisa ser extensível (Open/Closed)
5. ☑️ Tem hierarquia de produtos relacionados

### ❌ NÃO Use Factory Method SE

1. ☒ Tipos são conhecidos e fixos em compile-time
2. ☒ Não há necessidade de polimorfismo
3. ☒ Simple factory (função) resolve o problema
4. ☒ Adiciona complexidade sem benefício claro
5. ☒ Performance é extremamente crítica

## Resumo

**Factory Method é ideal para:**

- Frameworks que delegam criação aos usuários
- Código que precisa ser extensível sem modificação
- Múltiplas implementações de mesma interface
- Encapsular lógica de criação complexa

**Evite Factory Method para:**

- Objetos simples com tipos conhecidos
- Quando função/método estático resolve
- Situações sem necessidade de polimorfismo
- Quando adiciona complexidade desnecessária

**Regra de ouro:** Se você tem `if/switch` decidindo qual classe instanciar em múltiplos lugares, considere Factory Method. Se é apenas um lugar, uma função simples basta.
