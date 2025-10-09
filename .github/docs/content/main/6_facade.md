# Facade Pattern

> [!NOTE]
> [Retornar](../../../../README.md#padrões-estruturais-structural-patterns) a página anterior
>
> [SLIDES](../presentations/) das aulas
>
> [CÓDIDO](../../../../src/e_decorator/) dado pelo professor

## Índice

- [Facade Pattern](#facade-pattern)
  - [Índice](#índice)
  - [Conceito Fundamental](#conceito-fundamental)
  - [Anatomia do Padrão](#anatomia-do-padrão)
  - [Implementações Profissionais](#implementações-profissionais)
    - [TypeScript](#typescript)
      - [1. **Facade para Sistema de E-commerce**](#1-facade-para-sistema-de-e-commerce)
      - [2. **Facade para Sistema Multimídia**](#2-facade-para-sistema-multimídia)
    - [Python](#python)
      - [1. **Facade para Sistema de Machine Learning**](#1-facade-para-sistema-de-machine-learning)
      - [2. **Facade para Sistema de Report Generation**](#2-facade-para-sistema-de-report-generation)
  - [Quando Usar Facade](#quando-usar-facade)
    - [1. Subsistema É Complexo e Tem Muitas Classes](#1-subsistema-é-complexo-e-tem-muitas-classes)
    - [2. Múltiplas Camadas de Abstração](#2-múltiplas-camadas-de-abstração)
    - [3. Desacoplar Cliente de Subsistemas](#3-desacoplar-cliente-de-subsistemas)
    - [4. Casos de Uso Comuns](#4-casos-de-uso-comuns)
  - [Quando EVITAR Facade](#quando-evitar-facade)
    - [1. Subsistema Já É Simples](#1-subsistema-já-é-simples)
    - [2. Clientes Precisam de Controle Fino](#2-clientes-precisam-de-controle-fino)
    - [3. Facade Vira God Object](#3-facade-vira-god-object)
    - [4. Adiciona Camada Desnecessária](#4-adiciona-camada-desnecessária)
  - [Facade vs Outros Padrões](#facade-vs-outros-padrões)
    - [Facade vs Adapter](#facade-vs-adapter)
    - [Facade vs Mediator](#facade-vs-mediator)
    - [Facade vs Proxy](#facade-vs-proxy)
  - [Resumo](#resumo)

## Conceito Fundamental

O **Facade** fornece uma interface **unificada e simplificada** para um conjunto complexo de interfaces em um subsistema. Atua como uma "fachada" que esconde a complexidade interna, oferecendo apenas os métodos essenciais que os clientes realmente precisam.

**Analogia:** Como o atendente de um hotel - você pede "quero fazer check-in", e ele coordena recepção, limpeza, manobrista e sistema de reservas. Você não precisa falar com cada departamento individualmente.

## Anatomia do Padrão

**Elementos essenciais**:

1. **Facade**: Interface simplificada de alto nível
2. **Subsystems**: Classes complexas que fazem o trabalho real
3. **Client**: Usa apenas a Facade, não conhece subsistemas

**Características chave**:

- Simplifica interface complexa
- Reduz acoplamento entre cliente e subsistemas
- Não impede acesso direto aos subsistemas (se necessário)
- Pode haver múltiplas facades para diferentes casos de uso

## Implementações Profissionais

### TypeScript

#### 1. **Facade para Sistema de E-commerce**

```typescript
// Subsistemas complexos
class InventorySystem {
  checkStock(productId: string, quantity: number): boolean {
    console.log(`📦 Checking stock for product ${productId}: ${quantity} units`);
    return true; // Simplificado
  }

  reserveItems(productId: string, quantity: number): string {
    console.log(`📦 Reserving ${quantity} units of ${productId}`);
    return `RES-${Date.now()}`;
  }

  releaseReservation(reservationId: string): void {
    console.log(`📦 Releasing reservation ${reservationId}`);
  }
}

class PaymentGateway {
  validateCard(cardNumber: string): boolean {
    console.log(`💳 Validating card ${cardNumber.slice(-4)}`);
    return true;
  }

  processPayment(amount: number, cardNumber: string): string {
    console.log(`💳 Processing payment of $${amount}`);
    return `PAY-${Date.now()}`;
  }

  refund(transactionId: string, amount: number): boolean {
    console.log(`💳 Refunding $${amount} to transaction ${transactionId}`);
    return true;
  }
}

class ShippingService {
  calculateShipping(address: string, weight: number): number {
    console.log(`🚚 Calculating shipping for ${address}`);
    return 15.00; // Simplificado
  }

  scheduleDelivery(orderId: string, address: string, date: Date): string {
    console.log(`🚚 Scheduling delivery for order ${orderId}`);
    return `SHIP-${Date.now()}`;
  }

  trackShipment(trackingNumber: string): string {
    return `In transit`;
  }
}

class NotificationService {
  sendEmail(email: string, subject: string, body: string): void {
    console.log(`📧 Sending email to ${email}: ${subject}`);
  }

  sendSMS(phone: string, message: string): void {
    console.log(`📱 Sending SMS to ${phone}`);
  }
}

// Facade - Interface simplificada
class OrderFacade {
  private inventory: InventorySystem;
  private payment: PaymentGateway;
  private shipping: ShippingService;
  private notification: NotificationService;

  constructor() {
    this.inventory = new InventorySystem();
    this.payment = new PaymentGateway();
    this.shipping = new ShippingService();
    this.notification = new NotificationService();
  }

  // Método simplificado que coordena múltiplos subsistemas
  placeOrder(order: {
    productId: string;
    quantity: number;
    customerId: string;
    email: string;
    phone: string;
    address: string;
    cardNumber: string;
    amount: number;
  }): OrderResult {
    console.log('\n🛒 Starting order process...\n');

    try {
      // 1. Verifica estoque
      if (!this.inventory.checkStock(order.productId, order.quantity)) {
        return { success: false, message: 'Out of stock' };
      }

      // 2. Reserva itens
      const reservationId = this.inventory.reserveItems(
        order.productId,
        order.quantity
      );

      // 3. Valida e processa pagamento
      if (!this.payment.validateCard(order.cardNumber)) {
        this.inventory.releaseReservation(reservationId);
        return { success: false, message: 'Invalid card' };
      }

      const paymentId = this.payment.processPayment(
        order.amount,
        order.cardNumber
      );

      // 4. Calcula e agenda entrega
      const shippingCost = this.shipping.calculateShipping(
        order.address,
        order.quantity
      );
      
      const trackingNumber = this.shipping.scheduleDelivery(
        `ORD-${Date.now()}`,
        order.address,
        new Date(Date.now() + 86400000) // Tomorrow
      );

      // 5. Envia confirmações
      this.notification.sendEmail(
        order.email,
        'Order Confirmed',
        `Your order has been confirmed. Tracking: ${trackingNumber}`
      );
      
      this.notification.sendSMS(
        order.phone,
        `Order confirmed! Tracking: ${trackingNumber}`
      );

      console.log('\n✅ Order completed successfully!\n');

      return {
        success: true,
        message: 'Order placed successfully',
        orderId: `ORD-${Date.now()}`,
        trackingNumber,
        totalCost: order.amount + shippingCost
      };

    } catch (error) {
      console.error('❌ Order failed:', error);
      return { success: false, message: 'Order processing failed' };
    }
  }

  // Outro método simplificado
  cancelOrder(orderId: string, reason: string): boolean {
    console.log(`\n🚫 Cancelling order ${orderId}...\n`);

    // Coordena múltiplos sistemas para cancelamento
    // (Simplificado)
    console.log('✅ Order cancelled successfully\n');
    return true;
  }

  trackOrder(trackingNumber: string): string {
    return this.shipping.trackShipment(trackingNumber);
  }
}

interface OrderResult {
  success: boolean;
  message: string;
  orderId?: string;
  trackingNumber?: string;
  totalCost?: number;
}

// Cliente - Usa apenas a facade
function clientCode() {
  const orderSystem = new OrderFacade();

  // Cliente não precisa conhecer InventorySystem, PaymentGateway, etc.
  // Apenas chama um método simples
  const result = orderSystem.placeOrder({
    productId: 'PROD-123',
    quantity: 2,
    customerId: 'CUST-456',
    email: 'customer@example.com',
    phone: '+55 11 99999-9999',
    address: 'Rua Example, 123 - São Paulo, SP',
    cardNumber: '1234-5678-9012-3456',
    amount: 199.90
  });

  console.log('Result:', result);
}

clientCode();
```

#### 2. **Facade para Sistema Multimídia**

```typescript
// Subsistemas complexos
class AudioCodec {
  decode(file: string): string {
    console.log(`🎵 Decoding audio: ${file}`);
    return 'decoded_audio_data';
  }
}

class VideoCodec {
  decode(file: string): string {
    console.log(`🎬 Decoding video: ${file}`);
    return 'decoded_video_data';
  }
}

class BitrateReader {
  read(file: string): number {
    console.log(`📊 Reading bitrate from: ${file}`);
    return 128; // kbps
  }

  convert(data: string, bitrate: number): string {
    console.log(`📊 Converting to bitrate: ${bitrate}kbps`);
    return `converted_${bitrate}`;
  }
}

class AudioMixer {
  mix(tracks: string[]): string {
    console.log(`🎚️  Mixing ${tracks.length} audio tracks`);
    return 'mixed_audio';
  }
}

class FileWriter {
  write(data: string, filename: string, format: string): void {
    console.log(`💾 Writing ${format} file: ${filename}`);
  }
}

// Facade - Interface simplificada para conversão de vídeo
class VideoConverterFacade {
  convert(
    filename: string,
    outputFormat: 'mp4' | 'avi' | 'mkv'
  ): boolean {
    console.log(`\n🎬 Converting ${filename} to ${outputFormat}...\n`);

    const audioCodec = new AudioCodec();
    const videoCodec = new VideoCodec();
    const bitrateReader = new BitrateReader();
    const audioMixer = new AudioMixer();
    const fileWriter = new FileWriter();

    try {
      // Processo complexo simplificado em uma chamada
      const audioData = audioCodec.decode(filename);
      const videoData = videoCodec.decode(filename);
      
      const bitrate = bitrateReader.read(filename);
      const convertedAudio = bitrateReader.convert(audioData, bitrate);
      
      const mixedAudio = audioMixer.mix([convertedAudio]);
      
      const outputFile = filename.replace(/\.\w+$/, `.${outputFormat}`);
      fileWriter.write(
        videoData + mixedAudio,
        outputFile,
        outputFormat
      );

      console.log(`\n✅ Conversion complete: ${outputFile}\n`);
      return true;

    } catch (error) {
      console.error('❌ Conversion failed:', error);
      return false;
    }
  }

  extractAudio(videoFile: string): boolean {
    console.log(`\n🎵 Extracting audio from ${videoFile}...\n`);

    const audioCodec = new AudioCodec();
    const fileWriter = new FileWriter();

    const audioData = audioCodec.decode(videoFile);
    const outputFile = videoFile.replace(/\.\w+$/, '.mp3');
    fileWriter.write(audioData, outputFile, 'mp3');

    console.log(`\n✅ Audio extracted: ${outputFile}\n`);
    return true;
  }
}

// Cliente
const converter = new VideoConverterFacade();

// Uma linha de código para operação complexa
converter.convert('movie.avi', 'mp4');
converter.extractAudio('movie.mp4');
```

### Python

#### 1. **Facade para Sistema de Machine Learning**

```python
# Subsistemas complexos
class DataLoader:
    def load_csv(self, filepath: str):
        print(f"📂 Loading CSV: {filepath}")
        return [[1, 2], [3, 4], [5, 6]]  # Simplificado
    
    def load_json(self, filepath: str):
        print(f"📂 Loading JSON: {filepath}")
        return {'data': [[1, 2], [3, 4]]}

class DataPreprocessor:
    def normalize(self, data):
        print("🔧 Normalizing data")
        return data
    
    def handle_missing_values(self, data):
        print("🔧 Handling missing values")
        return data
    
    def split_train_test(self, data, ratio: float = 0.8):
        print(f"🔧 Splitting data: {ratio*100}% train, {(1-ratio)*100}% test")
        split_idx = int(len(data) * ratio)
        return data[:split_idx], data[split_idx:]

class FeatureExtractor:
    def extract_features(self, data):
        print("🎯 Extracting features")
        return data
    
    def select_features(self, data, n_features: int):
        print(f"🎯 Selecting top {n_features} features")
        return data

class ModelTrainer:
    def __init__(self, model_type: str):
        self.model_type = model_type
        print(f"🤖 Initializing {model_type} model")
    
    def train(self, train_data, train_labels):
        print(f"🤖 Training {self.model_type} model")
        return self
    
    def evaluate(self, test_data, test_labels):
        print("📊 Evaluating model")
        return {'accuracy': 0.95, 'f1_score': 0.93}

class ModelPersistence:
    def save_model(self, model, filepath: str):
        print(f"💾 Saving model to: {filepath}")
    
    def load_model(self, filepath: str):
        print(f"📥 Loading model from: {filepath}")
        return ModelTrainer('loaded')

# Facade - Interface simplificada
class MachineLearningFacade:
    def __init__(self):
        self.data_loader = DataLoader()
        self.preprocessor = DataPreprocessor()
        self.feature_extractor = FeatureExtractor()
        self.persistence = ModelPersistence()
    
    def train_model_from_csv(
        self,
        csv_path: str,
        model_type: str = 'random_forest',
        save_path: str = 'model.pkl'
    ) -> dict:
        """
        Pipeline completo de ML em uma chamada.
        Cliente não precisa conhecer cada subsistema.
        """
        print("\n🚀 Starting ML pipeline...\n")
        
        # 1. Carrega dados
        raw_data = self.data_loader.load_csv(csv_path)
        
        # 2. Preprocessa
        data = self.preprocessor.handle_missing_values(raw_data)
        data = self.preprocessor.normalize(data)
        
        # 3. Extrai features
        features = self.feature_extractor.extract_features(data)
        features = self.feature_extractor.select_features(features, n_features=10)
        
        # 4. Split dados
        train_data, test_data = self.preprocessor.split_train_test(features)
        train_labels = [0, 1, 0]  # Simplificado
        test_labels = [1]
        
        # 5. Treina modelo
        trainer = ModelTrainer(model_type)
        model = trainer.train(train_data, train_labels)
        
        # 6. Avalia
        metrics = trainer.evaluate(test_data, test_labels)
        
        # 7. Salva
        self.persistence.save_model(model, save_path)
        
        print("\n✅ ML pipeline completed!\n")
        
        return {
            'success': True,
            'model_path': save_path,
            'metrics': metrics
        }
    
    def predict(self, model_path: str, data):
        """Predição simplificada"""
        print("\n🔮 Making predictions...\n")
        
        model = self.persistence.load_model(model_path)
        preprocessed = self.preprocessor.normalize(data)
        features = self.feature_extractor.extract_features(preprocessed)
        
        print("✅ Predictions complete!\n")
        return [0, 1, 0]  # Simplificado

# Cliente - Usa apenas a facade
ml_system = MachineLearningFacade()

# Uma chamada simples para processo complexo
result = ml_system.train_model_from_csv(
    csv_path='data.csv',
    model_type='neural_network',
    save_path='my_model.pkl'
)

print("Training result:", result)

# Predição também é simples
predictions = ml_system.predict('my_model.pkl', [[1, 2], [3, 4]])
print("Predictions:", predictions)
```

#### 2. **Facade para Sistema de Report Generation**

```python
from datetime import datetime
from typing import Dict, List

# Subsistemas
class DatabaseQuery:
    def fetch_sales_data(self, start_date: str, end_date: str) -> List[Dict]:
        print(f"🗄️  Querying sales from {start_date} to {end_date}")
        return [
            {'date': '2025-01-01', 'amount': 1000, 'product': 'A'},
            {'date': '2025-01-02', 'amount': 1500, 'product': 'B'},
        ]
    
    def fetch_customer_data(self) -> List[Dict]:
        print("🗄️  Querying customer data")
        return [
            {'id': 1, 'name': 'Alice', 'total_spent': 5000},
            {'id': 2, 'name': 'Bob', 'total_spent': 3000}
        ]

class DataAnalyzer:
    def calculate_totals(self, data: List[Dict]) -> Dict:
        print("📊 Calculating totals")
        total = sum(item['amount'] for item in data)
        return {'total_sales': total, 'avg_sale': total / len(data)}
    
    def identify_trends(self, data: List[Dict]) -> Dict:
        print("📈 Identifying trends")
        return {'trend': 'increasing', 'growth_rate': 15.5}
    
    def rank_customers(self, customers: List[Dict]) -> List[Dict]:
        print("🏆 Ranking customers")
        return sorted(customers, key=lambda x: x['total_spent'], reverse=True)

class ChartGenerator:
    def create_bar_chart(self, data: Dict, title: str) -> str:
        print(f"📊 Generating bar chart: {title}")
        return "<BarChart data=...>"
    
    def create_line_chart(self, data: Dict, title: str) -> str:
        print(f"📈 Generating line chart: {title}")
        return "<LineChart data=...>"

class PDFGenerator:
    def create_pdf(self, content: Dict, filename: str):
        print(f"📄 Generating PDF: {filename}")
        print(f"   Sections: {len(content.get('sections', []))}")
        print(f"   Charts: {len(content.get('charts', []))}")

class EmailService:
    def send_report(self, recipient: str, pdf_path: str):
        print(f"📧 Sending report to {recipient}")
        print(f"   Attachment: {pdf_path}")

# Facade
class ReportFacade:
    def __init__(self):
        self.db = DatabaseQuery()
        self.analyzer = DataAnalyzer()
        self.chart_gen = ChartGenerator()
        self.pdf_gen = PDFGenerator()
        self.email = EmailService()
    
    def generate_monthly_report(
        self,
        month: int,
        year: int,
        send_to: str = None
    ) -> str:
        """
        Gera relatório mensal completo coordenando todos os subsistemas.
        """
        print(f"\n📊 Generating monthly report for {month}/{year}...\n")
        
        # 1. Coleta dados
        start_date = f"{year}-{month:02d}-01"
        end_date = f"{year}-{month:02d}-28"
        
        sales_data = self.db.fetch_sales_data(start_date, end_date)
        customer_data = self.db.fetch_customer_data()
        
        # 2. Analisa dados
        totals = self.analyzer.calculate_totals(sales_data)
        trends = self.analyzer.identify_trends(sales_data)
        top_customers = self.analyzer.rank_customers(customer_data)[:5]
        
        # 3. Gera visualizações
        sales_chart = self.chart_gen.create_bar_chart(
            sales_data,
            "Monthly Sales"
        )
        
        trends_chart = self.chart_gen.create_line_chart(
            trends,
            "Sales Trends"
        )
        
        # 4. Monta relatório
        report_content = {
            'title': f'Monthly Report - {month}/{year}',
            'date': datetime.now().isoformat(),
            'sections': [
                {'name': 'Summary', 'data': totals},
                {'name': 'Trends', 'data': trends},
                {'name': 'Top Customers', 'data': top_customers}
            ],
            'charts': [sales_chart, trends_chart]
        }
        
        # 5. Gera PDF
        filename = f"report_{year}_{month:02d}.pdf"
        self.pdf_gen.create_pdf(report_content, filename)
        
        # 6. Envia por email (opcional)
        if send_to:
            self.email.send_report(send_to, filename)
        
        print(f"\n✅ Report generated: {filename}\n")
        return filename
    
    def generate_sales_summary(self, period: str) -> Dict:
        """Relatório simplificado de vendas"""
        print(f"\n💰 Generating sales summary for {period}...\n")
        
        sales_data = self.db.fetch_sales_data('2025-01-01', '2025-01-31')
        totals = self.analyzer.calculate_totals(sales_data)
        trends = self.analyzer.identify_trends(sales_data)
        
        print("✅ Summary complete!\n")
        
        return {**totals, **trends}

# Cliente - Interface extremamente simples
report_system = ReportFacade()

# Uma linha para gerar relatório completo
report_system.generate_monthly_report(
    month=1,
    year=2025,
    send_to='manager@company.com'
)

# Relatório rápido também é simples
summary = report_system.generate_sales_summary('Q1 2025')
print("Summary:", summary)
```

## Quando Usar Facade

### 1. Subsistema É Complexo e Tem Muitas Classes

```python
# Sem facade: cliente precisa conhecer 10+ classes
inventory.check()
payment.validate()
payment.process()
shipping.calculate()
shipping.schedule()
notification.send_email()
notification.send_sms()

# Com facade: uma chamada
order_system.place_order(order_data)
```

### 2. Múltiplas Camadas de Abstração

```typescript
// Facade para camada de API, que usa camada de serviço, que usa camada de dados
const api = new APIFacade();  // Esconde toda complexidade interna
api.createUser(userData);
```

### 3. Desacoplar Cliente de Subsistemas

```python
# Cliente não depende de implementações internas
# Se mudar InventorySystem por WarehouseSystem, cliente não é afetado
```

### 4. Casos de Uso Comuns

```typescript
// Facade para workflows frequentes
videoConverter.convert('movie.avi', 'mp4');  // Processo de 7 passos
```

## Quando EVITAR Facade

### 1. Subsistema Já É Simples

```python
# DESNECESSÁRIO: Facade para classe simples
class CalculatorFacade:
    def add(self, a, b):
        return Calculator().add(a, b)  # Overkill!
```

### 2. Clientes Precisam de Controle Fino

```typescript
// RUIM: Facade esconde opções necessárias
facade.processImage(img);  // E se quiser ajustar parâmetros?

// MELHOR: Acesso direto
imageProcessor.resize(img, { width: 800, quality: 90 });
```

### 3. Facade Vira God Object

```python
# RUIM: Facade com 50 métodos fazendo tudo
class SystemFacade:
    def do_everything(self): pass
    def do_something_else(self): pass
    # ... 48 métodos mais

# MELHOR: Múltiplas facades especializadas
```

### 4. Adiciona Camada Desnecessária

```typescript
// Se subsistema tem 2-3 classes simples, facade é overhead
```

## Facade vs Outros Padrões

### Facade vs Adapter

```python
# Adapter: Converte INTERFACE
adapter = StripeAdapter(stripe_api)  # Stripe → PaymentProcessor

# Facade: Simplifica SUBSISTEMA
facade = OrderFacade()  # Coordena múltiplos sistemas
```

### Facade vs Mediator

```typescript
// Mediator: Coordena comunicação ENTRE objetos
mediator.notify(componentA, 'event');

// Facade: Interface simplificada PARA subsistema
facade.complexOperation();  // Cliente → Facade → Subsistemas
```

### Facade vs Proxy

```python
# Proxy: Controla acesso a UM objeto
proxy = ImageProxy(real_image)  # Lazy loading, cache

# Facade: Simplifica acesso a MUITOS objetos
facade = MultimediaFacade()  # Coordena codec, mixer, writer
```

## Resumo

**Facade é ideal para:**

- Simplificar subsistemas complexos
- Fornecer interface de alto nível para casos de uso comuns
- Desacoplar clientes de implementações internas
- Reduzir dependências entre camadas

**Evite Facade para:**

- Subsistemas já simples (1-2 classes)
- Quando clientes precisam de controle detalhado
- Criar "god object" que faz tudo
- Adicionar camada sem benefício claro

**Regra de ouro:** Use Facade quando tiver um subsistema complexo (5+ classes) e quiser oferecer uma interface simples para os 80% de casos de uso comuns, mantendo acesso direto disponível para os 20% de casos especiais.
