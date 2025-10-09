# Observer Pattern

> [!NOTE]
> [Retornar](../../../../README.md#padrões-comportamentais-behavioral-patterns) a página anterior
>
> [SLIDES](../presentations/9_observer.pdf) das aulas
>
> [CÓDIDO](../../../../src/i_observer/) dado pelo professor

## Índice

- [Observer Pattern](#observer-pattern)
  - [Índice](#índice)
  - [Conceito Fundamental](#conceito-fundamental)
  - [Anatomia do Padrão](#anatomia-do-padrão)
  - [Implementações Profissionais](#implementações-profissionais)
    - [TypeScript](#typescript)
      - [1. **Observer para Sistema de Notificações em Tempo Real**](#1-observer-para-sistema-de-notificações-em-tempo-real)
      - [2. **Observer para Sistema de Streaming de Dados**](#2-observer-para-sistema-de-streaming-de-dados)
    - [Python](#python)
      - [1. **Observer para Sistema de Eventos com Decorators**](#1-observer-para-sistema-de-eventos-com-decorators)
      - [2. **Observer com Property Observers (Pythonic)**](#2-observer-com-property-observers-pythonic)
      - [3. **Observer com Context Manager e Decorators**](#3-observer-com-context-manager-e-decorators)
  - [Quando Usar Observer](#quando-usar-observer)
    - [1. Mudança em Um Objeto Requer Atualizar Outros](#1-mudança-em-um-objeto-requer-atualizar-outros)
    - [2. Objetos Precisam Ser Notificados Sem Conhecer Uns aos Outros\*\*](#2-objetos-precisam-ser-notificados-sem-conhecer-uns-aos-outros)
    - [3. Sistema de Eventos/Mensagens](#3-sistema-de-eventosmensagens)
    - [4. Broadcast de Mudanças](#4-broadcast-de-mudanças)
    - [5. Desacoplamento Entre Camadas](#5-desacoplamento-entre-camadas)
  - [Quando EVITAR Observer](#quando-evitar-observer)
    - [1. Dependência É Simples e Direta](#1-dependência-é-simples-e-direta)
    - [2. Ordem de Notificação É Crítica](#2-ordem-de-notificação-é-crítica)
    - [3. Performance É Crítica](#3-performance-é-crítica)
    - [4. Debugging Difícil](#4-debugging-difícil)
    - [5. Memory Leaks com Observers Não Removidos](#5-memory-leaks-com-observers-não-removidos)
    - [6. Muitos Observers com Lógica Pesada](#6-muitos-observers-com-lógica-pesada)
  - [Observer vs Outros Padrões](#observer-vs-outros-padrões)
    - [Observer vs Mediator](#observer-vs-mediator)
    - [Observer vs Pub/Sub](#observer-vs-pubsub)
    - [Observer vs Event Listener](#observer-vs-event-listener)
  - [Problemas Comuns e Soluções](#problemas-comuns-e-soluções)
    - [1. Memory Leaks](#1-memory-leaks)
    - [2. Notificações Excessivas](#2-notificações-excessivas)
    - [3. Ciclos Infinitos](#3-ciclos-infinitos)
    - [4. Ordem de Execução](#4-ordem-de-execução)
  - [Observer em Frameworks Modernos](#observer-em-frameworks-modernos)
  - [Resumo](#resumo)

## Conceito Fundamental

O **Observer** (também conhecido como **Publisher-Subscriber** ou **Event-Listener**) define uma dependência **um-para-muitos** entre objetos, de modo que quando um objeto muda de estado, todos os seus **dependentes são notificados e atualizados automaticamente**.

**Analogia:** Como uma inscrição em canal do YouTube - quando o canal (Subject) publica novo vídeo, todos os inscritos (Observers) recebem notificação automaticamente. Os inscritos não precisam ficar verificando constantemente se há conteúdo novo.

## Anatomia do Padrão

**Elementos essenciais**:

1. **Subject (Observable)**: Mantém lista de observers e notifica mudanças
2. **Observer**: Interface com método `update()` para receber notificações
3. **Concrete Subject**: Implementa lógica de notificação e mantém estado
4. **Concrete Observers**: Implementam reação específica às notificações

**Características chave**:

- Desacoplamento entre Subject e Observers
- Comunicação broadcast (um-para-muitos)
- Observers podem se inscrever/desinscrever dinamicamente
- Subject não conhece detalhes dos Observers

## Implementações Profissionais

### TypeScript

#### 1. **Observer para Sistema de Notificações em Tempo Real**

```typescript
// Observer Interface
interface Observer {
  update(data: any): void;
  getId(): string;
}

// Subject Interface
interface Subject {
  attach(observer: Observer): void;
  detach(observer: Observer): void;
  notify(data: any): void;
}

// Concrete Subject - Sistema de pedidos
class OrderSystem implements Subject {
  private observers: Set<Observer> = new Set();
  private orders: Order[] = [];

  attach(observer: Observer): void {
    this.observers.add(observer);
    console.log(`✅ ${observer.getId()} inscrito no sistema de pedidos`);
  }

  detach(observer: Observer): void {
    this.observers.delete(observer);
    console.log(`❌ ${observer.getId()} removido do sistema de pedidos`);
  }

  notify(data: any): void {
    console.log(`📢 Notificando ${this.observers.size} observers...`);
    for (const observer of this.observers) {
      observer.update(data);
    }
  }

  // Lógica de negócio
  createOrder(order: Order): void {
    this.orders.push(order);
    console.log(`\n🛒 Novo pedido criado: #${order.id}`);
    
    this.notify({
      event: 'ORDER_CREATED',
      order: order,
      timestamp: new Date()
    });
  }

  updateOrderStatus(orderId: string, status: OrderStatus): void {
    const order = this.orders.find(o => o.id === orderId);
    
    if (order) {
      order.status = status;
      console.log(`\n📦 Pedido #${orderId} atualizado: ${status}`);
      
      this.notify({
        event: 'ORDER_STATUS_CHANGED',
        order: order,
        oldStatus: order.status,
        newStatus: status,
        timestamp: new Date()
      });
    }
  }

  cancelOrder(orderId: string): void {
    const index = this.orders.findIndex(o => o.id === orderId);
    
    if (index !== -1) {
      const order = this.orders[index];
      console.log(`\n🚫 Pedido #${orderId} cancelado`);
      
      this.notify({
        event: 'ORDER_CANCELLED',
        order: order,
        timestamp: new Date()
      });
      
      this.orders.splice(index, 1);
    }
  }
}

// Tipos auxiliares
interface Order {
  id: string;
  customerId: string;
  items: string[];
  total: number;
  status: OrderStatus;
}

enum OrderStatus {
  PENDING = 'PENDING',
  PROCESSING = 'PROCESSING',
  SHIPPED = 'SHIPPED',
  DELIVERED = 'DELIVERED',
  CANCELLED = 'CANCELLED'
}

// Concrete Observers
class EmailNotifier implements Observer {
  constructor(private email: string) {}

  getId(): string {
    return `EmailNotifier(${this.email})`;
  }

  update(data: any): void {
    switch (data.event) {
      case 'ORDER_CREATED':
        this.sendOrderConfirmation(data.order);
        break;
      case 'ORDER_STATUS_CHANGED':
        this.sendStatusUpdate(data.order, data.newStatus);
        break;
      case 'ORDER_CANCELLED':
        this.sendCancellationNotice(data.order);
        break;
    }
  }

  private sendOrderConfirmation(order: Order): void {
    console.log(`  📧 [Email] Enviando confirmação para ${this.email}`);
    console.log(`     Pedido #${order.id} - R$ ${order.total}`);
  }

  private sendStatusUpdate(order: Order, status: OrderStatus): void {
    console.log(`  📧 [Email] Status atualizado para ${this.email}`);
    console.log(`     Pedido #${order.id} agora está ${status}`);
  }

  private sendCancellationNotice(order: Order): void {
    console.log(`  📧 [Email] Notificando cancelamento para ${this.email}`);
    console.log(`     Pedido #${order.id} foi cancelado`);
  }
}

class SMSNotifier implements Observer {
  constructor(private phone: string) {}

  getId(): string {
    return `SMSNotifier(${this.phone})`;
  }

  update(data: any): void {
    if (data.event === 'ORDER_SHIPPED' || data.event === 'ORDER_DELIVERED') {
      console.log(`  📱 [SMS] Enviando para ${this.phone}`);
      console.log(`     Pedido #${data.order.id}: ${data.newStatus}`);
    }
  }
}

class InventoryManager implements Observer {
  private inventory: Map<string, number> = new Map([
    ['PROD-001', 100],
    ['PROD-002', 50]
  ]);

  getId(): string {
    return 'InventoryManager';
  }

  update(data: any): void {
    if (data.event === 'ORDER_CREATED') {
      this.reserveItems(data.order);
    } else if (data.event === 'ORDER_CANCELLED') {
      this.releaseItems(data.order);
    }
  }

  private reserveItems(order: Order): void {
    console.log(`  📦 [Inventory] Reservando items do pedido #${order.id}`);
    // Lógica de reserva de estoque
  }

  private releaseItems(order: Order): void {
    console.log(`  📦 [Inventory] Liberando items do pedido #${order.id}`);
    // Lógica de liberação de estoque
  }
}

class AnalyticsTracker implements Observer {
  private events: any[] = [];

  getId(): string {
    return 'AnalyticsTracker';
  }

  update(data: any): void {
    this.events.push(data);
    console.log(`  📊 [Analytics] Evento registrado: ${data.event}`);
    console.log(`     Total de eventos: ${this.events.length}`);
  }

  getReport(): void {
    console.log('\n📈 Analytics Report:');
    const eventCounts = this.events.reduce((acc, event) => {
      acc[event.event] = (acc[event.event] || 0) + 1;
      return acc;
    }, {});
    
    for (const [event, count] of Object.entries(eventCounts)) {
      console.log(`   ${event}: ${count}`);
    }
  }
}

class SlackIntegration implements Observer {
  constructor(private channel: string) {}

  getId(): string {
    return `SlackIntegration(${this.channel})`;
  }

  update(data: any): void {
    if (data.event === 'ORDER_CREATED' && data.order.total > 1000) {
      console.log(`  💬 [Slack] Postando em ${this.channel}`);
      console.log(`     🎉 Grande venda! Pedido #${data.order.id}: R$ ${data.order.total}`);
    }
  }
}

// Cliente - Demonstração
function demonstrateObserver() {
  console.log('=== Observer Pattern - Order System ===\n');

  const orderSystem = new OrderSystem();

  // Criando observers
  const emailNotifier = new EmailNotifier('customer@example.com');
  const smsNotifier = new SMSNotifier('+55 11 99999-9999');
  const inventoryManager = new InventoryManager();
  const analytics = new AnalyticsTracker();
  const slack = new SlackIntegration('#sales');

  // Inscrevendo observers
  orderSystem.attach(emailNotifier);
  orderSystem.attach(smsNotifier);
  orderSystem.attach(inventoryManager);
  orderSystem.attach(analytics);
  orderSystem.attach(slack);

  // Simulando eventos
  const order1: Order = {
    id: 'ORD-001',
    customerId: 'CUST-123',
    items: ['PROD-001', 'PROD-002'],
    total: 1500,
    status: OrderStatus.PENDING
  };

  orderSystem.createOrder(order1);

  setTimeout(() => {
    orderSystem.updateOrderStatus('ORD-001', OrderStatus.PROCESSING);
  }, 1000);

  setTimeout(() => {
    orderSystem.updateOrderStatus('ORD-001', OrderStatus.SHIPPED);
  }, 2000);

  setTimeout(() => {
    // Criando segundo pedido
    const order2: Order = {
      id: 'ORD-002',
      customerId: 'CUST-456',
      items: ['PROD-003'],
      total: 500,
      status: OrderStatus.PENDING
    };

    orderSystem.createOrder(order2);
    orderSystem.cancelOrder('ORD-002');

    // Removendo observer
    console.log('\n--- Removendo Email Notifier ---\n');
    orderSystem.detach(emailNotifier);

    // Novo evento não notificará email
    const order3: Order = {
      id: 'ORD-003',
      customerId: 'CUST-789',
      items: ['PROD-004'],
      total: 300,
      status: OrderStatus.PENDING
    };

    orderSystem.createOrder(order3);

    // Relatório de analytics
    analytics.getReport();
  }, 3000);
}

demonstrateObserver();
```

#### 2. **Observer para Sistema de Streaming de Dados**

```typescript
// Observer genérico com tipagem
interface DataObserver<T> {
  onNext(data: T): void;
  onError?(error: Error): void;
  onComplete?(): void;
}

// Subject genérico (Observable)
class Observable<T> {
  private observers: Set<DataObserver<T>> = new Set();
  private isCompleted = false;

  subscribe(observer: DataObserver<T>): () => void {
    if (this.isCompleted) {
      observer.onComplete?.();
      return () => {};
    }

    this.observers.add(observer);

    // Retorna função de unsubscribe
    return () => {
      this.observers.delete(observer);
    };
  }

  next(data: T): void {
    if (this.isCompleted) return;

    for (const observer of this.observers) {
      try {
        observer.onNext(data);
      } catch (error) {
        observer.onError?.(error as Error);
      }
    }
  }

  error(error: Error): void {
    if (this.isCompleted) return;

    for (const observer of this.observers) {
      observer.onError?.(error);
    }

    this.complete();
  }

  complete(): void {
    if (this.isCompleted) return;

    this.isCompleted = true;

    for (const observer of this.observers) {
      observer.onComplete?.();
    }

    this.observers.clear();
  }

  // Operadores (como RxJS)
  map<R>(transform: (value: T) => R): Observable<R> {
    const mapped = new Observable<R>();

    this.subscribe({
      onNext: (data) => mapped.next(transform(data)),
      onError: (error) => mapped.error(error),
      onComplete: () => mapped.complete()
    });

    return mapped;
  }

  filter(predicate: (value: T) => boolean): Observable<T> {
    const filtered = new Observable<T>();

    this.subscribe({
      onNext: (data) => {
        if (predicate(data)) {
          filtered.next(data);
        }
      },
      onError: (error) => filtered.error(error),
      onComplete: () => filtered.complete()
    });

    return filtered;
  }
}

// Concrete Observable - Stream de preços de ações
class StockPriceStream extends Observable<StockPrice> {
  private interval: NodeJS.Timeout | null = null;

  constructor(private symbol: string) {
    super();
  }

  start(): void {
    console.log(`📈 Starting price stream for ${this.symbol}...\n`);

    let price = 100;

    this.interval = setInterval(() => {
      // Simula variação de preço
      const change = (Math.random() - 0.5) * 5;
      price += change;

      this.next({
        symbol: this.symbol,
        price: parseFloat(price.toFixed(2)),
        timestamp: new Date(),
        change: parseFloat(change.toFixed(2))
      });
    }, 1000);
  }

  stop(): void {
    if (this.interval) {
      clearInterval(this.interval);
      this.interval = null;
      this.complete();
      console.log(`\n📉 Stopped price stream for ${this.symbol}`);
    }
  }
}

interface StockPrice {
  symbol: string;
  price: number;
  timestamp: Date;
  change: number;
}

// Concrete Observers
class PriceDisplay implements DataObserver<StockPrice> {
  onNext(data: StockPrice): void {
    const arrow = data.change >= 0 ? '🟢 ↑' : '🔴 ↓';
    console.log(
      `${arrow} ${data.symbol}: $${data.price.toFixed(2)} ` +
      `(${data.change >= 0 ? '+' : ''}${data.change.toFixed(2)})`
    );
  }

  onError(error: Error): void {
    console.error('❌ Display error:', error.message);
  }

  onComplete(): void {
    console.log('✅ Display stream completed');
  }
}

class PriceAlert implements DataObserver<StockPrice> {
  constructor(
    private threshold: number,
    private type: 'above' | 'below'
  ) {}

  onNext(data: StockPrice): void {
    const triggered =
      this.type === 'above'
        ? data.price > this.threshold
        : data.price < this.threshold;

    if (triggered) {
      console.log(
        `🔔 ALERT: ${data.symbol} is ${this.type} $${this.threshold}! ` +
        `Current: $${data.price.toFixed(2)}`
      );
    }
  }

  onComplete(): void {
    console.log('✅ Alert stream completed');
  }
}

class PriceLogger implements DataObserver<StockPrice> {
  private logs: StockPrice[] = [];

  onNext(data: StockPrice): void {
    this.logs.push(data);
  }

  onComplete(): void {
    console.log(`\n📝 Logged ${this.logs.length} price updates`);
    
    if (this.logs.length > 0) {
      const avgPrice =
        this.logs.reduce((sum, log) => sum + log.price, 0) / this.logs.length;
      console.log(`   Average price: $${avgPrice.toFixed(2)}`);
    }
  }
}

// Uso
function demonstrateStreaming() {
  console.log('=== Observable Pattern - Stock Price Stream ===\n');

  const priceStream = new StockPriceStream('AAPL');

  // Subscribers
  const display = new PriceDisplay();
  const highAlert = new PriceAlert(105, 'above');
  const lowAlert = new PriceAlert(95, 'below');
  const logger = new PriceLogger();

  // Inscrevendo observers
  priceStream.subscribe(display);
  priceStream.subscribe(highAlert);
  priceStream.subscribe(lowAlert);
  priceStream.subscribe(logger);

  // Stream filtrado - apenas mudanças significativas
  const significantChanges = priceStream.filter(
    (price) => Math.abs(price.change) > 2
  );

  significantChanges.subscribe({
    onNext: (data) => {
      console.log(`⚠️  Significant change: ${data.change.toFixed(2)}`);
    }
  });

  // Inicia stream
  priceStream.start();

  // Para após 10 segundos
  setTimeout(() => {
    priceStream.stop();
  }, 10000);
}

// demonstrateStreaming();
```

### Python

#### 1. **Observer para Sistema de Eventos com Decorators**

```python
from abc import ABC, abstractmethod
from typing import List, Callable, Dict, Any
from datetime import datetime
from enum import Enum

# Observer Interface
class Observer(ABC):
    @abstractmethod
    def update(self, event_type: str, data: Any) -> None:
        pass

# Subject
class EventManager:
    """Subject que gerencia observers por tipo de evento"""
    
    def __init__(self):
        self._observers: Dict[str, List[Observer]] = {}
    
    def subscribe(self, event_type: str, observer: Observer) -> None:
        if event_type not in self._observers:
            self._observers[event_type] = []
        
        self._observers[event_type].append(observer)
        print(f"✅ {observer.__class__.__name__} inscrito em '{event_type}'")
    
    def unsubscribe(self, event_type: str, observer: Observer) -> None:
        if event_type in self._observers:
            self._observers[event_type].remove(observer)
            print(f"❌ {observer.__class__.__name__} removido de '{event_type}'")
    
    def notify(self, event_type: str, data: Any) -> None:
        if event_type in self._observers:
            print(f"\n📢 Notificando evento '{event_type}' para {len(self._observers[event_type])} observers")
            
            for observer in self._observers[event_type]:
                observer.update(event_type, data)

# Concrete Subject - Sistema de Usuários
class UserSystem:
    def __init__(self):
        self.events = EventManager()
        self.users: Dict[str, Dict] = {}
    
    def register_user(self, user_id: str, email: str, name: str) -> None:
        self.users[user_id] = {
            'id': user_id,
            'email': email,
            'name': name,
            'created_at': datetime.now()
        }
        
        print(f"\n👤 Usuário registrado: {name} ({email})")
        
        self.events.notify('user:registered', {
            'user_id': user_id,
            'email': email,
            'name': name
        })
    
    def update_profile(self, user_id: str, **updates) -> None:
        if user_id in self.users:
            self.users[user_id].update(updates)
            
            print(f"\n✏️  Perfil atualizado: {user_id}")
            
            self.events.notify('user:updated', {
                'user_id': user_id,
                'updates': updates
            })
    
    def delete_user(self, user_id: str) -> None:
        if user_id in self.users:
            user = self.users[user_id]
            del self.users[user_id]
            
            print(f"\n🗑️  Usuário deletado: {user_id}")
            
            self.events.notify('user:deleted', {
                'user_id': user_id,
                'user': user
            })

# Concrete Observers
class WelcomeEmailSender(Observer):
    def update(self, event_type: str, data: Any) -> None:
        if event_type == 'user:registered':
            self._send_welcome_email(data['email'], data['name'])
    
    def _send_welcome_email(self, email: str, name: str) -> None:
        print(f"  📧 [Email] Enviando boas-vindas para {email}")
        print(f"     Olá {name}, bem-vindo!")

class AuditLogger(Observer):
    def __init__(self):
        self.logs: List[Dict] = []
    
    def update(self, event_type: str, data: Any) -> None:
        log_entry = {
            'event': event_type,
            'data': data,
            'timestamp': datetime.now()
        }
        
        self.logs.append(log_entry)
        print(f"  📝 [Audit] Evento registrado: {event_type}")
    
    def get_report(self) -> None:
        print(f"\n📊 Audit Report:")
        print(f"   Total events: {len(self.logs)}")
        
        event_counts = {}
        for log in self.logs:
            event = log['event']
            event_counts[event] = event_counts.get(event, 0) + 1
        
        for event, count in event_counts.items():
            print(f"   {event}: {count}")

class CRMIntegration(Observer):
    def update(self, event_type: str, data: Any) -> None:
        if event_type == 'user:registered':
            self._sync_to_crm(data)
    
    def _sync_to_crm(self, user_data: Dict) -> None:
        print(f"  🔄 [CRM] Sincronizando usuário {user_data['user_id']}")
        print(f"     Enviando para CRM: {user_data['name']}")

class NotificationService(Observer):
    def update(self, event_type: str, data: Any) -> None:
        # Notifica todos os eventos
        print(f"  🔔 [Notification] Evento: {event_type}")
        print(f"     Dados: {data}")

class DataCleanupService(Observer):
    def update(self, event_type: str, data: Any) -> None:
        if event_type == 'user:deleted':
            self._cleanup_user_data(data['user_id'])
    
    def _cleanup_user_data(self, user_id: str) -> None:
        print(f"  🧹 [Cleanup] Removendo dados associados: {user_id}")
        print(f"     Limpando cache, sessões, arquivos...")

# Uso
def demonstrate_observer():
    print("=== Observer Pattern - User System ===\n")
    
    user_system = UserSystem()
    
    # Criando observers
    email_sender = WelcomeEmailSender()
    audit_logger = AuditLogger()
    crm = CRMIntegration()
    notifications = NotificationService()
    cleanup = DataCleanupService()
    
    # Inscrevendo em eventos específicos
    user_system.events.subscribe('user:registered', email_sender)
    user_system.events.subscribe('user:registered', crm)
    user_system.events.subscribe('user:registered', audit_logger)
    
    user_system.events.subscribe('user:updated', audit_logger)
    user_system.events.subscribe('user:updated', notifications)
    
    user_system.events.subscribe('user:deleted', cleanup)
    user_system.events.subscribe('user:deleted', audit_logger)
    
    # Simulando eventos
    user_system.register_user('USR-001', 'alice@example.com', 'Alice')
    
    user_system.update_profile('USR-001', phone='+55 11 99999-9999')
    
    user_system.register_user('USR-002', 'bob@example.com', 'Bob')
    
    user_system.delete_user('USR-001')
    
    # Relatório de auditoria
    audit_logger.get_report()

demonstrate_observer()
```

#### 2. **Observer com Property Observers (Pythonic)**

```python
from typing import Callable, List, Any

# Observer baseado em propriedades (Pythonic)
class Observable:
    """Classe base que torna propriedades observáveis"""
    
    def __init__(self):
        self._observers: Dict[str, List[Callable]] = {}
    
    def add_observer(self, property_name: str, callback: Callable) -> None:
        """Adiciona observer para propriedade específica"""
        if property_name not in self._observers:
            self._observers[property_name] = []
        
        self._observers[property_name].append(callback)
    
    def remove_observer(self, property_name: str, callback: Callable) -> None:
        """Remove observer de propriedade"""
        if property_name in self._observers:
            self._observers[property_name].remove(callback)
    
    def _notify_observers(self, property_name: str, old_value: Any, new_value: Any) -> None:
        """Notifica observers quando propriedade muda"""
        if property_name in self._observers:
            for callback in self._observers[property_name]:
                callback(property_name, old_value, new_value)

# Implementação concreta - Produto
class Product(Observable):
    def __init__(self, name: str, price: float, stock: int):
        super().__init__()
        self._name = name
        self._price = price
        self._stock = stock
    
    @property
    def name(self) -> str:
        return self._name
    
    @name.setter
    def name(self, value: str) -> None:
        old_value = self._name
        self._name = value
        self._notify_observers('name', old_value, value)
    
    @property
    def price(self) -> float:
        return self._price
    
    @price.setter
    def price(self, value: float) -> None:
        old_value = self._price
        self._price = value
        self._notify_observers('price', old_value, value)
    
    @property
    def stock(self) -> int:
        return self._stock
    
    @stock.setter
    def stock(self, value: int) -> None:
        old_value = self._stock
        self._stock = value
        self._notify_observers('stock', old_value, value)

# Callbacks (observers)
def price_change_alert(prop: str, old: float, new: float) -> None:
    change_pct = ((new - old) / old) * 100
    symbol = "📈" if new > old else "📉"
    print(f"{symbol} Preço alterado: R$ {old:.2f} → R$ {new:.2f} ({change_pct:+.1f}%)")

def stock_alert(prop: str, old: int, new: int) -> None:
    if new < 10:
        print(f"⚠️  Estoque baixo! Apenas {new} unidades restantes")
    elif new == 0:
        print(f"🚫 Produto esgotado!")

def inventory_update(prop: str, old: int, new: int) -> None:
    diff = new - old
    action = "adicionadas" if diff > 0 else "removidas"
    print(f"📦 {abs(diff)} unidades {action}. Estoque: {new}")

def price_history_logger(prop: str, old: float, new: float) -> None:
    timestamp = datetime.now().strftime('%H:%M:%S')
    print(f"📝 [{timestamp}] Log: Preço R$ {old:.2f} → R$ {new:.2f}")

# Uso
print("=== Property Observer Pattern ===\n")

product = Product("Notebook", 3000.00, 50)

# Registrando observers
product.add_observer('price', price_change_alert)
product.add_observer('price', price_history_logger)
product.add_observer('stock', stock_alert)
product.add_observer('stock', inventory_update)

print("Produto criado:")
print(f"  {product.name}: R$ {product.price:.2f} ({product.stock} unidades)\n")

# Mudanças disparam observers
print("--- Mudando preço ---")
product.price = 2700.00

print("\n--- Vendendo produtos ---")
product.stock = 45
product.stock = 8
product.stock = 0

print("\n--- Aumentando preço ---")
product.price = 3200.00
```

#### 3. **Observer com Context Manager e Decorators**

```python
from contextlib import contextmanager
from functools import wraps
from typing import Generator

# Decorator para métodos observáveis
def observable(func):
    """Decorator que torna método observável"""
    @wraps(func)
    def wrapper(self, *args, **kwargs):
        # Notifica antes da execução
        if hasattr(self, '_notify_before'):
            self._notify_before(func.__name__, args, kwargs)
        
        # Executa método
        result = func(self, *args, **kwargs)
        
        # Notifica depois da execução
        if hasattr(self, '_notify_after'):
            self._notify_after(func.__name__, result)
        
        return result
    
    return wrapper

# Subject com suporte a context manager
class BankAccount:
    def __init__(self, account_number: str, initial_balance: float = 0):
        self.account_number = account_number
        self.balance = initial_balance
        self._observers: List[Callable] = []
        self._transaction_history: List[Dict] = []
    
    def attach(self, observer: Callable) -> None:
        self._observers.append(observer)
    
    def detach(self, observer: Callable) -> None:
        self._observers.remove(observer)
    
    def _notify_before(self, operation: str, args: tuple, kwargs: dict) -> None:
        for observer in self._observers:
            if hasattr(observer, 'before_operation'):
                observer.before_operation(self, operation, args, kwargs)
    
    def _notify_after(self, operation: str, result: Any) -> None:
        for observer in self._observers:
            if hasattr(observer, 'after_operation'):
                observer.after_operation(self, operation, result)
    
    @observable
    def deposit(self, amount: float) -> float:
        """Deposita valor na conta"""
        if
amount <= 0:
            raise ValueError("Amount must be positive")
        
        self.balance += amount
        self._transaction_history.append({
            'type': 'deposit',
            'amount': amount,
            'timestamp': datetime.now(),
            'balance': self.balance
        })
        
        return self.balance
    
    @observable
    def withdraw(self, amount: float) -> float:
        """Saca valor da conta"""
        if amount <= 0:
            raise ValueError("Amount must be positive")
        
        if amount > self.balance:
            raise ValueError("Insufficient funds")
        
        self.balance -= amount
        self._transaction_history.append({
            'type': 'withdraw',
            'amount': amount,
            'timestamp': datetime.now(),
            'balance': self.balance
        })
        
        return self.balance
    
    @observable
    def transfer(self, target_account: 'BankAccount', amount: float) -> float:
        """Transfere valor para outra conta"""
        self.withdraw(amount)
        target_account.deposit(amount)
        return self.balance
    
    @contextmanager
    def transaction_batch(self) -> Generator:
        """Context manager para batch de transações"""
        print(f"\n🏦 Iniciando batch de transações na conta {self.account_number}")
        initial_balance = self.balance
        
        try:
            yield self
            print(f"✅ Batch concluído. Saldo: R$ {initial_balance:.2f} → R$ {self.balance:.2f}")
        except Exception as e:
            print(f"❌ Erro no batch: {e}")
            raise

# Observers especializados
class TransactionLogger:
    """Observer que loga todas as transações"""
    
    def before_operation(self, account: BankAccount, operation: str, args: tuple, kwargs: dict):
        print(f"📝 [Logger] {operation.upper()} iniciado na conta {account.account_number}")
    
    def after_operation(self, account: BankAccount, operation: str, result: Any):
        print(f"📝 [Logger] {operation.upper()} concluído. Novo saldo: R$ {result:.2f}")

class FraudDetector:
    """Observer que detecta atividades suspeitas"""
    
    def __init__(self):
        self.suspicious_operations = []
    
    def before_operation(self, account: BankAccount, operation: str, args: tuple, kwargs: dict):
        if operation == 'withdraw' and args[0] > 5000:
            print(f"⚠️  [Fraud] ALERTA: Saque de R$ {args[0]:.2f} - Verificar identidade")
            self.suspicious_operations.append({
                'account': account.account_number,
                'operation': operation,
                'amount': args[0]
            })
    
    def after_operation(self, account: BankAccount, operation: str, result: Any):
        pass

class EmailNotifier:
    """Observer que envia notificações por email"""
    
    def __init__(self, email: str):
        self.email = email
    
    def before_operation(self, account: BankAccount, operation: str, args: tuple, kwargs: dict):
        pass
    
    def after_operation(self, account: BankAccount, operation: str, result: Any):
        if operation in ['withdraw', 'transfer']:
            print(f"📧 [Email] Notificação enviada para {self.email}")
            print(f"   Operação: {operation.upper()}")
            print(f"   Saldo atual: R$ {result:.2f}")

class BalanceTracker:
    """Observer que rastreia histórico de saldos"""
    
    def __init__(self):
        self.balance_history = []
    
    def before_operation(self, account: BankAccount, operation: str, args: tuple, kwargs: dict):
        pass
    
    def after_operation(self, account: BankAccount, operation: str, result: Any):
        self.balance_history.append({
            'timestamp': datetime.now(),
            'balance': result,
            'operation': operation
        })
    
    def get_summary(self):
        if not self.balance_history:
            print("\n📊 Nenhuma transação registrada")
            return
        
        print("\n📊 Resumo de Saldos:")
        print(f"   Transações: {len(self.balance_history)}")
        print(f"   Saldo mínimo: R$ {min(h['balance'] for h in self.balance_history):.2f}")
        print(f"   Saldo máximo: R$ {max(h['balance'] for h in self.balance_history):.2f}")
        print(f"   Saldo atual: R$ {self.balance_history[-1]['balance']:.2f}")

# Uso
def demonstrate_advanced_observer():
    print("=== Advanced Observer Pattern - Banking System ===\n")
    
    # Criar conta
    account = BankAccount("001-12345", initial_balance=1000.00)
    account2 = BankAccount("002-67890", initial_balance=500.00)
    
    # Criar observers
    logger = TransactionLogger()
    fraud_detector = FraudDetector()
    email_notifier = EmailNotifier("customer@example.com")
    balance_tracker = BalanceTracker()
    
    # Registrar observers
    account.attach(logger)
    account.attach(fraud_detector)
    account.attach(email_notifier)
    account.attach(balance_tracker)
    
    print(f"Conta criada: {account.account_number}")
    print(f"Saldo inicial: R$ {account.balance:.2f}\n")
    
    # Operações individuais
    print("=== Operações Individuais ===")
    account.deposit(500.00)
    
    print()
    account.withdraw(200.00)
    
    print()
    try:
        account.withdraw(6000.00)  # Dispara alerta de fraude
    except ValueError as e:
        print(f"❌ Operação negada: {e}")
    
    # Batch de transações com context manager
    print("\n=== Batch de Transações ===")
    
    with account.transaction_batch():
        account.deposit(1000.00)
        account.withdraw(300.00)
        account.transfer(account2, 500.00)
    
    # Resumo
    balance_tracker.get_summary()
    
    print(f"\n💰 Saldo final conta 1: R$ {account.balance:.2f}")
    print(f"💰 Saldo final conta 2: R$ {account2.balance:.2f}")
    
    if fraud_detector.suspicious_operations:
        print(f"\n⚠️  Operações suspeitas detectadas: {len(fraud_detector.suspicious_operations)}")

demonstrate_advanced_observer()
```

## Quando Usar Observer

### 1. Mudança em Um Objeto Requer Atualizar Outros

```python
# Quando produto muda, notifica carrinho, UI, analytics, etc.
product.update_price(new_price)  # Múltiplos observers reagem
```

### 2. Objetos Precisam Ser Notificados Sem Conhecer Uns aos Outros**

```typescript
// Subject não conhece observers concretos
subject.notify(data);  // EmailService, SMSService, etc. reagem
```

### 3. Sistema de Eventos/Mensagens

```python
# Event-driven architecture
event_bus.emit('user:login', user_data)
# Múltiplos subsistemas reagem ao evento
```

### 4. Broadcast de Mudanças

```typescript
// Um-para-muitos: mudança afeta múltiplos componentes
stockPrice.update(newValue);  // UI, alerts, logs atualizam
```

### 5. Desacoplamento Entre Camadas

```python
# Camada de domínio não conhece camada de apresentação
domain_model.change_state()  # UI observers atualizam automaticamente
```

## Quando EVITAR Observer

### 1. Dependência É Simples e Direta

```python
# DESNECESSÁRIO: Relação 1-para-1 simples
class A:
    def update(self):
        self.b.update()  # Chamada direta é mais clara

# Observer adiciona complexidade sem benefício
```

### 2. Ordem de Notificação É Crítica

```typescript
// PROBLEMÁTICO: Observers são notificados em ordem indefinida
// Se ordem importa, considere Chain of Responsibility
subject.notify();  // Qual observer executa primeiro?
```

### 3. Performance É Crítica

```python
# Observer tem overhead em loops tight
for i in range(1000000):
    observable.set_value(i)  # Notifica observers a cada iteração!

# Melhor: Batch updates ou debounce
```

### 4. Debugging Difícil

```typescript
// RUIM: Difícil rastrear fluxo de execução
subject.notify();  // Quem é notificado? O que fazem?
// Efeitos colaterais ocultos dificultam debug
```

### 5. Memory Leaks com Observers Não Removidos

```python
# CUIDADO: Observers não removidos causam memory leaks
observer = MyObserver()
subject.attach(observer)
# Se observer não for detached, não será coletado pelo GC
```

### 6. Muitos Observers com Lógica Pesada

```typescript
// PROBLEMÁTICO: 100 observers cada um fazendo operações custosas
subject.notify();  // Bloqueia por muito tempo
```

## Observer vs Outros Padrões

### Observer vs Mediator

```python
# Observer: Subject → múltiplos Observers (broadcast)
subject.notify()  # Todos observers reagem

# Mediator: Componentes → Mediator → Componentes (coordenação)
mediator.coordinate(componentA, componentB)
```

### Observer vs Pub/Sub

```typescript
// Observer: Acoplamento (observers conhecem subject)
subject.attach(observer);

// Pub/Sub: Desacoplamento total (via event bus)
eventBus.subscribe('event', handler);
eventBus.publish('event', data);
```

### Observer vs Event Listener

```python
# Conceitualmente similares, diferentes contextos
# Observer: Padrão de design genérico
# Event Listener: Implementação específica (DOM, GUI)
```

## Problemas Comuns e Soluções

### 1. Memory Leaks

```typescript
// Problema: Observer não removido
subject.attach(observer);  // Observer nunca é detached

// Solução: Retornar função de unsubscribe
const unsubscribe = subject.subscribe(observer);
// ... usar observer ...
unsubscribe();  // Limpar quando não necessário
```

### 2. Notificações Excessivas

```python
# Problema: Muitas notificações
for i in range(1000):
    model.set_value(i)  # 1000 notificações!

# Solução: Debounce ou batch updates
with model.batch_updates():
    for i in range(1000):
        model.set_value(i)
# Apenas 1 notificação no final
```

### 3. Ciclos Infinitos

```typescript
// Problema: Observers se notificam mutuamente
observerA.update() { observerB.trigger(); }
observerB.update() { observerA.trigger(); }

// Solução: Flag de notificação em progresso
private isNotifying = false;
notify() {
  if (this.isNotifying) return;
  this.isNotifying = true;
  // ... notificar ...
  this.isNotifying = false;
}
```

### 4. Ordem de Execução

```python
# Problema: Ordem de observers importa mas não é garantida
subject.notify()  # Qual observer executa primeiro?

# Solução: Priority queue ou sequência explícita
subject.attach(observer1, priority=1)
subject.attach(observer2, priority=2)
```

## Observer em Frameworks Modernos

**React (useState, useEffect):**

```typescript
// React usa Observer internamente
const [count, setCount] = useState(0);
// Componente "observa" state, re-renderiza quando muda
```

**RxJS (Reactive Extensions):**

```typescript
const observable = new Observable(subscriber => {
  subscriber.next(1);
  subscriber.next(2);
});

observable.subscribe(value => console.log(value));
```

**Vue (Reactivity System):**

```javascript
// Vue usa Observer para reatividade
data() {
  return { count: 0 }  // Observers internos rastreiam mudanças
}
```

## Resumo

**Observer é ideal para:**

- Sistema de eventos/notificações
- Mudança em um objeto afeta múltiplos outros
- Desacoplamento entre componentes
- Broadcast de informações
- Reactive programming

**Evite Observer para:**

- Relações simples 1-para-1
- Ordem de notificação é crítica
- Performance é crítica (muitas notificações)
- Debugging precisa ser simples
- Risco de memory leaks alto

**Regra de ouro:** Use Observer quando mudança em um objeto precisa ser propagada para múltiplos objetos desconhecidos/independentes. Se relação é simples ou direta, chamada de método normal é mais clara.

**Cuidados essenciais:**

- Sempre remover observers (unsubscribe)
- Considerar debounce para notificações frequentes
- Evitar lógica pesada em observers
- Cuidado com ciclos de notificação
- Documentar efeitos colaterais
