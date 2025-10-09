# Strategy Pattern

> [!NOTE]
> [Retornar](../../../../README.md#padrões-comportamentais-behavioral-patterns) a página anterior
>
> [SLIDES](../presentations/8_strategy.pdf) das aulas
>
> [CÓDIDO](../../../../src/h_strategy/) dado pelo professor

## Índice

- [Strategy Pattern](#strategy-pattern)
  - [Índice](#índice)
  - [Conceito Fundamental](#conceito-fundamental)
  - [Anatomia do Padrão](#anatomia-do-padrão)
  - [Implementações Profissionais](#implementações-profissionais)
    - [TypeScript](#typescript)
      - [1. **Strategy para Sistema de Pagamento**](#1-strategy-para-sistema-de-pagamento)
      - [2. **Strategy para Compressão de Arquivos**](#2-strategy-para-compressão-de-arquivos)
    - [Python](#python)
      - [1. **Strategy para Validação de Dados**](#1-strategy-para-validação-de-dados)
      - [2. **Strategy para Ordenação e Busca**](#2-strategy-para-ordenação-e-busca)
  - [Quando USAR Strategy](#quando-usar-strategy)
    - [1. Múltiplos Algoritmos para Mesma Tarefa](#1-múltiplos-algoritmos-para-mesma-tarefa)
    - [2. Eliminar Condicionais Complexas](#2-eliminar-condicionais-complexas)
    - [3. Comportamento Configurável em Runtime](#3-comportamento-configurável-em-runtime)
    - [4. Variações de Algoritmo Isoladas](#4-variações-de-algoritmo-isoladas)
  - [Quando EVITAR Strategy](#quando-evitar-strategy)
    - [1. Apenas Um Algoritmo](#1-apenas-um-algoritmo)
    - [2. Algoritmos São Triviais\*\*](#2-algoritmos-são-triviais)
    - [3. Clientes Precisam Conhecer Diferenças](#3-clientes-precisam-conhecer-diferenças)
    - [4. Muitas Estratégias com Estado Compartilhado](#4-muitas-estratégias-com-estado-compartilhado)
  - [Strategy vs Outros Padrões](#strategy-vs-outros-padrões)
    - [Strategy vs State](#strategy-vs-state)
    - [Strategy vs Template Method](#strategy-vs-template-method)
    - [Strategy vs Command](#strategy-vs-command)
  - [Resumo](#resumo)

## Conceito Fundamental

O **Strategy** define uma família de algoritmos, encapsula cada um deles e os torna **intercambiáveis**. Permite que o algoritmo varie **independentemente** dos clientes que o utilizam, promovendo o princípio "prefira composição sobre herança".

**Analogia:** Como escolher meio de transporte para ir ao trabalho - carro, ônibus, bicicleta ou a pé. Você pode trocar a estratégia (meio de transporte) sem mudar seu objetivo (chegar ao trabalho). Cada estratégia tem implementação diferente, mas todas cumprem o mesmo propósito.

## Anatomia do Padrão

**Elementos essenciais**:

1. **Strategy (Interface)**: Define interface comum para todos os algoritmos
2. **Concrete Strategies**: Implementações específicas de cada algoritmo
3. **Context**: Mantém referência à Strategy e a chama quando necessário
4. **Client**: Configura Context com Strategy desejada

**Características chave**:

- Elimina condicionais (`if/switch`) para escolher algoritmo
- Facilita adição de novos algoritmos (Open/Closed)
- Algoritmos podem ser trocados em runtime
- Encapsula lógica complexa em classes separadas

## Implementações Profissionais

### TypeScript

#### 1. **Strategy para Sistema de Pagamento**

```typescript
// Strategy Interface
interface PaymentStrategy {
  pay(amount: number): PaymentResult;
  validate(): boolean;
  getTransactionFee(amount: number): number;
}

interface PaymentResult {
  success: boolean;
  transactionId?: string;
  message: string;
  fee: number;
}

// Concrete Strategy 1 - Cartão de Crédito
class CreditCardStrategy implements PaymentStrategy {
  constructor(
    private cardNumber: string,
    private cvv: string,
    private expiryDate: string
  ) {}

  validate(): boolean {
    console.log("💳 Validating credit card...");
    // Validações reais: Luhn algorithm, CVV, expiry
    return this.cardNumber.length === 16 && this.cvv.length === 3;
  }

  getTransactionFee(amount: number): number {
    return amount * 0.029 + 0.30; // 2.9% + $0.30
  }

  pay(amount: number): PaymentResult {
    if (!this.validate()) {
      return {
        success: false,
        message: "Invalid card details",
        fee: 0
      };
    }

    const fee = this.getTransactionFee(amount);
    console.log(`💳 Processing credit card payment: $${amount} + $${fee.toFixed(2)} fee`);

    return {
      success: true,
      transactionId: `CC-${Date.now()}`,
      message: "Credit card payment successful",
      fee
    };
  }
}

// Concrete Strategy 2 - PayPal
class PayPalStrategy implements PaymentStrategy {
  constructor(
    private email: string,
    private password: string
  ) {}

  validate(): boolean {
    console.log("💰 Validating PayPal account...");
    return this.email.includes('@') && this.password.length >= 6;
  }

  getTransactionFee(amount: number): number {
    return amount * 0.034 + 0.30; // 3.4% + $0.30
  }

  pay(amount: number): PaymentResult {
    if (!this.validate()) {
      return {
        success: false,
        message: "Invalid PayPal credentials",
        fee: 0
      };
    }

    const fee = this.getTransactionFee(amount);
    console.log(`💰 Processing PayPal payment: $${amount} + $${fee.toFixed(2)} fee`);

    return {
      success: true,
      transactionId: `PP-${Date.now()}`,
      message: "PayPal payment successful",
      fee
    };
  }
}

// Concrete Strategy 3 - Criptomoeda
class CryptoStrategy implements PaymentStrategy {
  constructor(
    private walletAddress: string,
    private cryptoType: 'BTC' | 'ETH'
  ) {}

  validate(): boolean {
    console.log(`₿ Validating ${this.cryptoType} wallet...`);
    return this.walletAddress.length >= 26;
  }

  getTransactionFee(amount: number): number {
    return amount * 0.01; // 1% fee
  }

  pay(amount: number): PaymentResult {
    if (!this.validate()) {
      return {
        success: false,
        message: "Invalid wallet address",
        fee: 0
      };
    }

    const fee = this.getTransactionFee(amount);
    console.log(`₿ Processing ${this.cryptoType} payment: $${amount} + $${fee.toFixed(2)} fee`);

    return {
      success: true,
      transactionId: `${this.cryptoType}-${Date.now()}`,
      message: `${this.cryptoType} payment successful`,
      fee
    };
  }
}

// Concrete Strategy 4 - Pix
class PixStrategy implements PaymentStrategy {
  constructor(private pixKey: string) {}

  validate(): boolean {
    console.log("🇧🇷 Validating PIX key...");
    return this.pixKey.length > 0;
  }

  getTransactionFee(amount: number): number {
    return 0; // PIX é gratuito!
  }

  pay(amount: number): PaymentResult {
    if (!this.validate()) {
      return {
        success: false,
        message: "Invalid PIX key",
        fee: 0
      };
    }

    console.log(`🇧🇷 Processing PIX payment: R$${amount} (no fees!)`);

    return {
      success: true,
      transactionId: `PIX-${Date.now()}`,
      message: "PIX payment successful",
      fee: 0
    };
  }
}

// Context - Gerencia estratégia atual
class PaymentProcessor {
  private strategy: PaymentStrategy | null = null;

  setStrategy(strategy: PaymentStrategy): void {
    this.strategy = strategy;
  }

  processPayment(amount: number): PaymentResult {
    if (!this.strategy) {
      return {
        success: false,
        message: "No payment strategy selected",
        fee: 0
      };
    }

    console.log(`\n💰 Processing payment of $${amount}...`);
    const result = this.strategy.pay(amount);
    
    if (result.success) {
      console.log(`✅ ${result.message}`);
      console.log(`   Transaction ID: ${result.transactionId}`);
      console.log(`   Total: $${(amount + result.fee).toFixed(2)}\n`);
    } else {
      console.log(`❌ ${result.message}\n`);
    }

    return result;
  }

  // Método auxiliar para comparar custos
  compareStrategies(amount: number, strategies: PaymentStrategy[]): void {
    console.log(`\n📊 Comparing payment methods for $${amount}:\n`);

    for (const strategy of strategies) {
      const fee = strategy.getTransactionFee(amount);
      const total = amount + fee;
      console.log(`   ${strategy.constructor.name}: $${total.toFixed(2)} (fee: $${fee.toFixed(2)})`);
    }
    console.log();
  }
}

// Cliente - Troca estratégias facilmente
function demonstrateStrategies() {
  const processor = new PaymentProcessor();
  const amount = 100;

  // Usando diferentes estratégias
  console.log("=== Payment Strategy Pattern Demo ===");

  processor.setStrategy(
    new CreditCardStrategy("1234567890123456", "123", "12/25")
  );
  processor.processPayment(amount);

  processor.setStrategy(
    new PayPalStrategy("user@example.com", "password123")
  );
  processor.processPayment(amount);

  processor.setStrategy(
    new CryptoStrategy("1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa", "BTC")
  );
  processor.processPayment(amount);

  processor.setStrategy(
    new PixStrategy("user@bank.com")
  );
  processor.processPayment(amount);

  // Comparando custos
  processor.compareStrategies(amount, [
    new CreditCardStrategy("", "", ""),
    new PayPalStrategy("", ""),
    new CryptoStrategy("", "BTC"),
    new PixStrategy("")
  ]);
}

demonstrateStrategies();
```

#### 2. **Strategy para Compressão de Arquivos**

```typescript
// Strategy Interface
interface CompressionStrategy {
  compress(data: string): CompressedData;
  decompress(compressed: CompressedData): string;
  getCompressionRatio(original: string, compressed: CompressedData): number;
}

interface CompressedData {
  data: string;
  algorithm: string;
  originalSize: number;
  compressedSize: number;
}

// Concrete Strategies
class ZipStrategy implements CompressionStrategy {
  compress(data: string): CompressedData {
    console.log("📦 Compressing with ZIP...");
    // Simulação (em produção usaria biblioteca real)
    const compressed = `ZIP(${data.substring(0, 20)}...)`;
    
    return {
      data: compressed,
      algorithm: "ZIP",
      originalSize: data.length,
      compressedSize: Math.floor(data.length * 0.6)
    };
  }

  decompress(compressed: CompressedData): string {
    console.log("📦 Decompressing ZIP...");
    return compressed.data.replace("ZIP(", "").replace(")", "");
  }

  getCompressionRatio(original: string, compressed: CompressedData): number {
    return (1 - compressed.compressedSize / compressed.originalSize) * 100;
  }
}

class GzipStrategy implements CompressionStrategy {
  compress(data: string): CompressedData {
    console.log("🗜️  Compressing with GZIP...");
    const compressed = `GZIP(${data.substring(0, 15)}...)`;
    
    return {
      data: compressed,
      algorithm: "GZIP",
      originalSize: data.length,
      compressedSize: Math.floor(data.length * 0.5)
    };
  }

  decompress(compressed: CompressedData): string {
    console.log("🗜️  Decompressing GZIP...");
    return compressed.data.replace("GZIP(", "").replace(")", "");
  }

  getCompressionRatio(original: string, compressed: CompressedData): number {
    return (1 - compressed.compressedSize / compressed.originalSize) * 100;
  }
}

class BrotliStrategy implements CompressionStrategy {
  compress(data: string): CompressedData {
    console.log("⚡ Compressing with Brotli...");
    const compressed = `BR(${data.substring(0, 10)}...)`;
    
    return {
      data: compressed,
      algorithm: "Brotli",
      originalSize: data.length,
      compressedSize: Math.floor(data.length * 0.4)
    };
  }

  decompress(compressed: CompressedData): string {
    console.log("⚡ Decompressing Brotli...");
    return compressed.data.replace("BR(", "").replace(")", "");
  }

  getCompressionRatio(original: string, compressed: CompressedData): number {
    return (1 - compressed.compressedSize / compressed.originalSize) * 100;
  }
}

// Context
class FileCompressor {
  constructor(private strategy: CompressionStrategy) {}

  setStrategy(strategy: CompressionStrategy): void {
    this.strategy = strategy;
  }

  compressFile(filename: string, content: string): void {
    console.log(`\n📁 Compressing ${filename} (${content.length} bytes)...`);
    
    const compressed = this.strategy.compress(content);
    const ratio = this.strategy.getCompressionRatio(content, compressed);
    
    console.log(`✅ Compressed with ${compressed.algorithm}`);
    console.log(`   Original: ${compressed.originalSize} bytes`);
    console.log(`   Compressed: ${compressed.compressedSize} bytes`);
    console.log(`   Ratio: ${ratio.toFixed(1)}% reduction\n`);
  }

  // Auto-seleciona melhor estratégia
  compressWithBestRatio(filename: string, content: string): void {
    const strategies = [
      new ZipStrategy(),
      new GzipStrategy(),
      new BrotliStrategy()
    ];

    let bestStrategy = strategies[0];
    let bestRatio = 0;

    console.log(`\n🔍 Finding best compression for ${filename}...\n`);

    for (const strategy of strategies) {
      const compressed = strategy.compress(content);
      const ratio = strategy.getCompressionRatio(content, compressed);
      
      console.log(`   ${compressed.algorithm}: ${ratio.toFixed(1)}% reduction`);
      
      if (ratio > bestRatio) {
        bestRatio = ratio;
        bestStrategy = strategy;
      }
    }

    console.log(`\n✨ Best: ${bestStrategy.constructor.name} (${bestRatio.toFixed(1)}% reduction)`);
    this.setStrategy(bestStrategy);
    this.compressFile(filename, content);
  }
}

// Uso
const data = "Lorem ipsum dolor sit amet, consectetur adipiscing elit. ".repeat(10);

const compressor = new FileCompressor(new ZipStrategy());
compressor.compressFile("document.txt", data);

compressor.setStrategy(new GzipStrategy());
compressor.compressFile("document.txt", data);

compressor.setStrategy(new BrotliStrategy());
compressor.compressFile("document.txt", data);

// Auto-select
compressor.compressWithBestRatio("important.txt", data);
```

### Python

#### 1. **Strategy para Validação de Dados**

```python
from abc import ABC, abstractmethod
from typing import List, Dict, Any
import re

# Strategy Interface
class ValidationStrategy(ABC):
    @abstractmethod
    def validate(self, value: Any) -> tuple[bool, str]:
        """Retorna (is_valid, error_message)"""
        pass

# Concrete Strategies
class EmailValidationStrategy(ValidationStrategy):
    def validate(self, value: str) -> tuple[bool, str]:
        pattern = r'^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$'
        
        if not isinstance(value, str):
            return False, "Email must be a string"
        
        if re.match(pattern, value):
            return True, ""
        
        return False, "Invalid email format"

class PasswordValidationStrategy(ValidationStrategy):
    def __init__(self, min_length: int = 8, require_special: bool = True):
        self.min_length = min_length
        self.require_special = require_special
    
    def validate(self, value: str) -> tuple[bool, str]:
        if not isinstance(value, str):
            return False, "Password must be a string"
        
        if len(value) < self.min_length:
            return False, f"Password must be at least {self.min_length} characters"
        
        if not any(c.isupper() for c in value):
            return False, "Password must contain uppercase letter"
        
        if not any(c.islower() for c in value):
            return False, "Password must contain lowercase letter"
        
        if not any(c.isdigit() for c in value):
            return False, "Password must contain number"
        
        if self.require_special and not any(c in '!@#$%^&*()' for c in value):
            return False, "Password must contain special character"
        
        return True, ""

class PhoneValidationStrategy(ValidationStrategy):
    def validate(self, value: str) -> tuple[bool, str]:
        # Remove caracteres não numéricos
        digits = re.sub(r'\D', '', value)
        
        # Brasil: 11 dígitos (DDD + número)
        if len(digits) == 11:
            return True, ""
        
        return False, "Invalid phone number (expected format: +55 11 99999-9999)"

class CPFValidationStrategy(ValidationStrategy):
    def validate(self, value: str) -> tuple[bool, str]:
        # Remove caracteres não numéricos
        cpf = re.sub(r'\D', '', value)
        
        if len(cpf) != 11:
            return False, "CPF must have 11 digits"
        
        # Verifica se todos dígitos são iguais
        if cpf == cpf[0] * 11:
            return False, "Invalid CPF"
        
        # Validação dos dígitos verificadores (simplificada)
        # Em produção, implementaria algoritmo completo
        return True, ""

class AgeValidationStrategy(ValidationStrategy):
    def __init__(self, min_age: int = 18, max_age: int = 120):
        self.min_age = min_age
        self.max_age = max_age
    
    def validate(self, value: Any) -> tuple[bool, str]:
        try:
            age = int(value)
        except (ValueError, TypeError):
            return False, "Age must be a number"
        
        if age < self.min_age:
            return False, f"Must be at least {self.min_age} years old"
        
        if age > self.max_age:
            return False, f"Age cannot exceed {self.max_age}"
        
        return True, ""

# Context - Validador de campos
class FieldValidator:
    def __init__(self, strategy: ValidationStrategy):
        self.strategy = strategy
    
    def set_strategy(self, strategy: ValidationStrategy):
        self.strategy = strategy
    
    def validate(self, value: Any) -> tuple[bool, str]:
        return self.strategy.validate(value)

# Context mais complexo - Validador de formulários
class FormValidator:
    def __init__(self):
        self.field_strategies: Dict[str, ValidationStrategy] = {}
    
    def add_field(self, field_name: str, strategy: ValidationStrategy):
        self.field_strategies[field_name] = strategy
    
    def validate_form(self, form_data: Dict[str, Any]) -> tuple[bool, Dict[str, str]]:
        """Retorna (is_valid, errors_dict)"""
        errors = {}
        
        for field_name, strategy in self.field_strategies.items():
            if field_name not in form_data:
                errors[field_name] = "Field is required"
                continue
            
            is_valid, error_message = strategy.validate(form_data[field_name])
            
            if not is_valid:
                errors[field_name] = error_message
        
        return len(errors) == 0, errors

# Uso
print("=== Single Field Validation ===\n")

email_validator = FieldValidator(EmailValidationStrategy())

test_emails = [
    "user@example.com",
    "invalid-email",
    "another@test.co.uk"
]

for email in test_emails:
    is_valid, error = email_validator.validate(email)
    status = "✅" if is_valid else "❌"
    print(f"{status} {email}: {error if error else 'Valid'}")

print("\n=== Password Validation ===\n")

password_validator = FieldValidator(PasswordValidationStrategy(min_length=10))

test_passwords = [
    "Pass123!",
    "StrongP@ssw0rd",
    "weak"
]

for pwd in test_passwords:
    is_valid, error = password_validator.validate(pwd)
    status = "✅" if is_valid else "❌"
    print(f"{status} '{pwd}': {error if error else 'Valid'}")

print("\n=== Form Validation ===\n")

# Configura validação do formulário
form_validator = FormValidator()
form_validator.add_field('email', EmailValidationStrategy())
form_validator.add_field('password', PasswordValidationStrategy())
form_validator.add_field('phone', PhoneValidationStrategy())
form_validator.add_field('cpf', CPFValidationStrategy())
form_validator.add_field('age', AgeValidationStrategy(min_age=18))

# Dados do formulário
form_data = {
    'email': 'user@example.com',
    'password': 'StrongP@ss123',
    'phone': '+55 11 98765-4321',
    'cpf': '123.456.789-00',
    'age': 25
}

is_valid, errors = form_validator.validate_form(form_data)

if is_valid:
    print("✅ Form is valid!")
else:
    print("❌ Form has errors:")
    for field, error in errors.items():
        print(f"   {field}: {error}")

# Testando com dados inválidos
print("\n=== Invalid Form ===\n")

invalid_data = {
    'email': 'not-an-email',
    'password': 'weak',
    'phone': '123',
    'cpf': '000.000.000-00',
    'age': 15
}

is_valid, errors = form_validator.validate_form(invalid_data)

for field, error in errors.items():
    print(f"❌ {field}: {error}")
```

#### 2. **Strategy para Ordenação e Busca**

```python
from abc import ABC, abstractmethod
from typing import List, Any, Callable
import time

# Strategy Interface
class SortStrategy(ABC):
    @abstractmethod
    def sort(self, data: List[Any]) -> List[Any]:
        pass
    
    @abstractmethod
    def get_name(self) -> str:
        pass

# Concrete Strategies
class BubbleSortStrategy(SortStrategy):
    def sort(self, data: List[Any]) -> List[Any]:
        arr = data.copy()
        n = len(arr)
        
        for i in range(n):
            for j in range(0, n - i - 1):
                if arr[j] > arr[j + 1]:
                    arr[j], arr[j + 1] = arr[j + 1], arr[j]
        
        return arr
    
    def get_name(self) -> str:
        return "Bubble Sort"

class QuickSortStrategy(SortStrategy):
    def sort(self, data: List[Any]) -> List[Any]:
        if len(data) <= 1:
            return data
        
        pivot = data[len(data) // 2]
        left = [x for x in data if x < pivot]
        middle = [x for x in data if x == pivot]
        right = [x for x in data if x > pivot]
        
        return self.sort(left) + middle + self.sort(right)
    
    def get_name(self) -> str:
        return "Quick Sort"

class MergeSortStrategy(SortStrategy):
    def sort(self, data: List[Any]) -> List[Any]:
        if len(data) <= 1:
            return data
        
        mid = len(data) // 2
        left = self.sort(data[:mid])
        right = self.sort(data[mid:])
        
        return self._merge(left, right)
    
    def _merge(self, left: List[Any], right: List[Any]) -> List[Any]:
        result = []
        i = j = 0
        
        while i < len(left) and j < len(right):
            if left[i] <= right[j]:
                result.append(left[i])
                i += 1
            else:
                result.append(right[j])
                j += 1
        
        result.extend(left[i:])
        result.extend(right[j:])
        return result
    
    def get_name(self) -> str:
        return "Merge Sort"

class PythonSortStrategy(SortStrategy):
    def sort(self, data: List[Any]) -> List[Any]:
        return sorted(data)
    
    def get_name(self) -> str:
        return "Python Built-in (Timsort)"

# Context - Sorter com estratégia configurável
class DataSorter:
    def __init__(self, strategy: SortStrategy):
        self.strategy = strategy
    
    def set_strategy(self, strategy: SortStrategy):
        self.strategy = strategy
    
    def sort(self, data: List[Any]) -> List[Any]:
        print(f"🔄 Sorting with {self.strategy.get_name()}...")
        start = time.time()
        
        result = self.strategy.sort(data)
        
        duration = time.time() - start
        print(f"✅ Sorted {len(data)} items in {duration*1000:.2f}ms\n")
        
        return result
    
    def benchmark_strategies(
        self,
        data: List[Any],
        strategies: List[SortStrategy]
    ):
        """Compara performance de diferentes estratégias"""
        print(f"📊 Benchmarking {len(strategies)} strategies on {len(data)} items...\n")
        
        results = []
        
        for strategy in strategies:
            self.set_strategy(strategy)
            start = time.time()
            self.strategy.sort(data)
            duration = time.time() - start
            
            results.append({
                'name': strategy.get_name(),
                'time': duration * 1000
            })
        
        # Ordena por tempo
        results.sort(key=lambda x: x['time'])
        
        print("Results (fastest to slowest):")
        for i, result in enumerate(results, 1):
            print(f"   {i}. {result['name']}: {result['time']:.2f}ms")
        
        print()

# Uso
print("=== Sorting Strategy Pattern ===\n")

# Dados de teste
data = [64, 34, 25, 12, 22, 11, 90, 88, 45, 50, 33, 17, 28, 19, 73]

sorter = DataSorter(BubbleSortStrategy())

# Testando diferentes estratégias
strategies = [
    BubbleSortStrategy(),
    QuickSortStrategy(),
    MergeSortStrategy(),
    PythonSortStrategy()
]

for strategy in strategies:
    sorter.set_strategy(strategy)
    result = sorter.sort(data.copy())
    print(f"Result: {result[:5]}... {result[-5:]}\n")

# Benchmark
print("=== Performance Comparison ===\n")
large_data = list(range(1000, 0, -1))  # 1000 items reversed
sorter.benchmark_strategies(large_data, strategies)
```

## Quando USAR Strategy

### 1. Múltiplos Algoritmos para Mesma Tarefa

```python
# Diferentes formas de calcular frete
shipping.set_strategy(StandardShipping())
shipping.set_strategy(ExpressShipping())
shipping.set_strategy(InternationalShipping())
```

### 2. Eliminar Condicionais Complexas

```typescript
// RUIM: Switch gigante
switch(paymentType) {
  case 'credit': /* 50 linhas */ break;
  case 'paypal': /* 50 linhas */ break;
  // ...
}

// BOM: Strategy
processor.setStrategy(strategies[paymentType]);
processor.pay(amount);
```

### 3. Comportamento Configurável em Runtime

```python
# Usuário escolhe algoritmo
if user.preference == 'fast':
    compressor.set_strategy(FastCompression())
else:
    compressor.set_strategy(BestCompression())
```

### 4. Variações de Algoritmo Isoladas

```typescript
// Cada estratégia é testável independentemente
class TaxCalculatorBR implements TaxStrategy { }
class TaxCalculatorUS implements TaxStrategy { }
```

## Quando EVITAR Strategy

### 1. Apenas Um Algoritmo

```python
# DESNECESSÁRIO: Só existe uma forma
class OnlyOneWay(Strategy):
    def execute(self): pass  # Overkill!
```

### 2. Algoritmos São Triviais**

```typescript
// RUIM: Strategy para operação simples
class AddStrategy { add(a, b) { return a + b; } }

// MELHOR: Função
const add = (a, b) => a + b;
```

### 3. Clientes Precisam Conhecer Diferenças

```python
# Se cliente precisa saber detalhes de cada estratégia,
# abstraçã está vazando
if isinstance(strategy, ComplexStrategy):
    # Cliente não deveria precisar saber isso
    strategy.configure_complex_stuff()
```

### 4. Muitas Estratégias com Estado Compartilhado

```typescript
// PROBLEMÁTICO: Estratégias precisam compartilhar muito estado
class Strategy1 { constructor(shared1, shared2, shared3) {} }
// Considere outro padrão
```

## Strategy vs Outros Padrões

### Strategy vs State

```python
# Strategy: Cliente ESCOLHE comportamento
processor.set_strategy(CreditCardStrategy())

# State: Objeto MUDA comportamento baseado em estado interno
order.process()  # Comportamento depende de order.state
```

### Strategy vs Template Method

```typescript
// Strategy: Composição, troca algoritmo inteiro
context.setStrategy(new AlgorithmB());

// Template Method: Herança, sobrescreve partes do algoritmo
class ConcreteAlgorithm extends AbstractAlgorithm {
  step2() { /* customiza passo */ }
}
```

### Strategy vs Command

```python
# Strategy: Família de algoritmos intercambiáveis
sorter.set_strategy(QuickSort())

# Command: Encapsula requisição como objeto
button.set_command(SaveCommand())
```

## Resumo

**Strategy é ideal para:**

- Múltiplos algoritmos para mesma tarefa
- Eliminar condicionais complexas
- Trocar comportamento em runtime
- Isolar variações de algoritmos

**Evite Strategy para:**

- Apenas um algoritmo possível
- Operações triviais (use funções)
- Cliente precisa conhecer detalhes internos
- Overhead injustificado

**Regra de ouro:** Use Strategy quando tiver família de algoritmos intercambiáveis e quiser que cliente possa escolher ou trocar facilmente. Se algoritmo não muda ou é trivial, Strategy adiciona complexidade desnecessária.
