# Singleton: O Padrão Mais Controverso

> [!NOTE]
> [Retornar](../../../../README.md#padrões-criacionais-creational-patterns) a página anterior
>
> [SLIDES](../presentations/6_facade.pdf) das aulas
>
> [CÓDIDO](../../../../src/f_facade/) dado pelo professor

## Índice

- [Singleton: O Padrão Mais Controverso](#singleton-o-padrão-mais-controverso)
  - [Índice](#índice)
  - [Conceito Fundamental](#conceito-fundamental)
  - [Anatomia do Padrão](#anatomia-do-padrão)
  - [Implementações Profissionais](#implementações-profissionais)
    - [TypeScript: Múltiplas Abordagens](#typescript-múltiplas-abordagens)
      - [1. **Singleton Clássico (Thread-Unsafe)**](#1-singleton-clássico-thread-unsafe)
      - [2. **Singleton com Eager Initialization**](#2-singleton-com-eager-initialization)
      - [3. **Singleton Moderno com Module Pattern (ES6+)**](#3-singleton-moderno-com-module-pattern-es6)
      - [4. **Singleton Thread-Safe para Ambientes Concorrentes**](#4-singleton-thread-safe-para-ambientes-concorrentes)
    - [Python: Múltiplas Abordagens](#python-múltiplas-abordagens)
      - [1. **Singleton Clássico com Metaclass**](#1-singleton-clássico-com-metaclass)
      - [2. **Singleton com Decorator**](#2-singleton-com-decorator)
      - [3. **Singleton com `__new__` (Pythonic)**](#3-singleton-com-__new__-pythonic)
      - [4. **Singleton com Module Pattern (Mais Pythonic)**](#4-singleton-com-module-pattern-mais-pythonic)
  - [Quando Usar Singleton](#quando-usar-singleton)
    - [✅ **Casos de Uso Legítimos**](#-casos-de-uso-legítimos)
      - [1. Gerenciamento de Recursos Compartilhados](#1-gerenciamento-de-recursos-compartilhados)
      - [2. Gerenciadores de Configuração](#2-gerenciadores-de-configuração)
      - [3. Caches e Registries](#3-caches-e-registries)
      - [4. Logging e Monitoramento](#4-logging-e-monitoramento)
      - [5. Coordenação de Estado Global](#5-coordenação-de-estado-global)
    - [❌ **Quando EVITAR Singleton**](#-quando-evitar-singleton)
      - [1. Testabilidade Comprometida](#1-testabilidade-comprometida)
      - [2. Estado Global Oculto](#2-estado-global-oculto)
      - [3. Violação do Single Responsibility Principle](#3-violação-do-single-responsibility-principle)
      - [4. Problemas em Ambientes Distribuídos](#4-problemas-em-ambientes-distribuídos)
      - [5. Dificuldade com Herança e Polimorfismo](#5-dificuldade-com-herança-e-polimorfismo)
      - [6. Threading e Concorrência](#6-threading-e-concorrência)
      - [7. Lifecycle Management Complexo](#7-lifecycle-management-complexo)
  - [Alternativas Melhores ao Singleton](#alternativas-melhores-ao-singleton)
    - [1. **Dependency Injection (DI)**](#1-dependency-injection-di)
    - [2. **Module Pattern (JavaScript/TypeScript)**](#2-module-pattern-javascripttypescript)
    - [3. **Context Managers (Python)**](#3-context-managers-python)
    - [4. **Factory Pattern com Registry**](#4-factory-pattern-com-registry)
    - [5. **Service Locator com Escopo**](#5-service-locator-com-escopo)
  - [Críticas e Controvérsias do Singleton](#críticas-e-controvérsias-do-singleton)
    - [**"Singleton é um Anti-Pattern"**](#singleton-é-um-anti-pattern)
      - [1. Estado Global Disfarçado](#1-estado-global-disfarçado)
      - [2. Viola Princípios SOLID](#2-viola-princípios-solid)
      - [3. Testes se Tornam Pesadelo](#3-testes-se-tornam-pesadelo)
      - [4. Acoplamento Implícito](#4-acoplamento-implícito)
  - [Singleton em Frameworks Modernos](#singleton-em-frameworks-modernos)
    - [**Como Frameworks Lidam com Singleton**](#como-frameworks-lidam-com-singleton)
      - [\*\*Spring Framework (Java)](#spring-framework-java)
      - [\*\*Angular (TypeScript)](#angular-typescript)
      - [Django (Python)](#django-python)
      - [NestJS (TypeScript)](#nestjs-typescript)
  - [Padrões de Singleton Específicos por Linguagem](#padrões-de-singleton-específicos-por-linguagem)
    - [**Python: Borg Pattern (Estado Compartilhado)**](#python-borg-pattern-estado-compartilhado)
    - [**JavaScript: WeakMap para Privacidade**](#javascript-weakmap-para-privacidade)
  - [Checklist: Devo Usar Singleton?](#checklist-devo-usar-singleton)
    - [✅ **Use Singleton SE:**](#-use-singleton-se)
    - [❌ **NÃO Use Singleton SE:**](#-não-use-singleton-se)
  - [Exemplo Completo: Refatorando Singleton para DI](#exemplo-completo-refatorando-singleton-para-di)
    - [**Antes (Singleton Problemático)**](#antes-singleton-problemático)
    - [**Depois (Dependency Injection)**](#depois-dependency-injection)
  - [Conclusão: O Paradoxo do Singleton](#conclusão-o-paradoxo-do-singleton)
    - [**Regra de Ouro**](#regra-de-ouro)
    - [**Quando Realmente Usar**](#quando-realmente-usar)

## Conceito Fundamental

O **Singleton** garante que uma classe tenha **apenas uma instância** e fornece um **ponto global de acesso** a ela. É frequentemente o primeiro padrão que desenvolvedores aprendem, mas paradoxalmente, um dos mais mal utilizados e criticados.

## Anatomia do Padrão

**Elementos essenciais**:

1. **Construtor privado**: Impede instanciação externa
2. **Instância estática privada**: Armazena a única instância
3. **Método público estático**: Fornece acesso à instância
4. **Lazy initialization** (opcional): Cria instância apenas quando necessária

**Garantias**:

- Uma única instância durante toda a vida da aplicação
- Acesso global controlado
- Inicialização sob demanda (lazy) ou antecipada (eager)

## Implementações Profissionais

### TypeScript: Múltiplas Abordagens

#### 1. **Singleton Clássico (Thread-Unsafe)**

```typescript
class DatabaseConnection {
  private static instance: DatabaseConnection;
  private connectionPool: any[];
  private readonly maxConnections: number = 10;

  // Construtor privado impede new DatabaseConnection()
  private constructor() {
    console.log('Initializing database connection pool...');
    this.connectionPool = this.initializePool();
  }

  // Método estático que controla acesso à instância
  public static getInstance(): DatabaseConnection {
    if (!DatabaseConnection.instance) {
      DatabaseConnection.instance = new DatabaseConnection();
    }
    return DatabaseConnection.instance;
  }

  private initializePool(): any[] {
    // Simulação de criação de pool de conexões
    return Array(this.maxConnections).fill(null).map((_, i) => ({
      id: i,
      status: 'idle',
      connection: `Connection-${i}`
    }));
  }

  public getConnection(): any {
    const available = this.connectionPool.find(conn => conn.status === 'idle');
    if (available) {
      available.status = 'busy';
      return available;
    }
    throw new Error('No connections available');
  }

  public releaseConnection(connectionId: number): void {
    const conn = this.connectionPool.find(c => c.id === connectionId);
    if (conn) {
      conn.status = 'idle';
    }
  }

  public getPoolStatus(): object {
    return {
      total: this.maxConnections,
      idle: this.connectionPool.filter(c => c.status === 'idle').length,
      busy: this.connectionPool.filter(c => c.status === 'busy').length
    };
  }
}

// Uso
const db1 = DatabaseConnection.getInstance();
const db2 = DatabaseConnection.getInstance();

console.log(db1 === db2); // true - mesma instância

const conn = db1.getConnection();
console.log(db1.getPoolStatus()); // { total: 10, idle: 9, busy: 1 }
```

#### 2. **Singleton com Eager Initialization**

```typescript
class ConfigurationManager {
  // Instância criada imediatamente
  private static readonly instance: ConfigurationManager = new ConfigurationManager();
  
  private config: Map<string, any>;
  private readonly environment: string;

  private constructor() {
    this.environment = process.env.NODE_ENV || 'development';
    this.config = new Map();
    this.loadConfiguration();
  }

  public static getInstance(): ConfigurationManager {
    return ConfigurationManager.instance;
  }

  private loadConfiguration(): void {
    // Simula carregamento de configurações
    this.config.set('database.host', process.env.DB_HOST || 'localhost');
    this.config.set('database.port', process.env.DB_PORT || 5432);
    this.config.set('api.timeout', 30000);
    this.config.set('cache.ttl', 3600);
    
    console.log(`Configuration loaded for ${this.environment} environment`);
  }

  public get<T>(key: string): T | undefined {
    return this.config.get(key) as T;
  }

  public set(key: string, value: any): void {
    this.config.set(key, value);
  }

  public has(key: string): boolean {
    return this.config.has(key);
  }

  public getEnvironment(): string {
    return this.environment;
  }

  public getAllConfigs(): Record<string, any> {
    return Object.fromEntries(this.config);
  }
}

// Uso
const config = ConfigurationManager.getInstance();
const dbHost = config.get<string>('database.host');
console.log(`Database host: ${dbHost}`);
```

#### 3. **Singleton Moderno com Module Pattern (ES6+)**

```typescript
// logger.singleton.ts
class Logger {
  private logs: Array<{ timestamp: Date; level: string; message: string }> = [];
  private logLevel: 'DEBUG' | 'INFO' | 'WARN' | 'ERROR' = 'INFO';

  constructor() {
    console.log('Logger initialized');
  }

  public setLogLevel(level: 'DEBUG' | 'INFO' | 'WARN' | 'ERROR'): void {
    this.logLevel = level;
  }

  private shouldLog(level: string): boolean {
    const levels = ['DEBUG', 'INFO', 'WARN', 'ERROR'];
    return levels.indexOf(level) >= levels.indexOf(this.logLevel);
  }

  public debug(message: string): void {
    if (this.shouldLog('DEBUG')) {
      this.log('DEBUG', message);
    }
  }

  public info(message: string): void {
    if (this.shouldLog('INFO')) {
      this.log('INFO', message);
    }
  }

  public warn(message: string): void {
    if (this.shouldLog('WARN')) {
      this.log('WARN', message);
    }
  }

  public error(message: string): void {
    if (this.shouldLog('ERROR')) {
      this.log('ERROR', message);
    }
  }

  private log(level: string, message: string): void {
    const entry = {
      timestamp: new Date(),
      level,
      message
    };
    this.logs.push(entry);
    console.log(`[${entry.timestamp.toISOString()}] ${level}: ${message}`);
  }

  public getLogs(level?: string): Array<any> {
    if (level) {
      return this.logs.filter(log => log.level === level);
    }
    return [...this.logs];
  }

  public clearLogs(): void {
    this.logs = [];
  }
}

// Export única instância - Module Singleton Pattern
export const logger = new Logger();

// Uso em outros arquivos
// import { logger } from './logger.singleton';
// logger.info('Application started');
```

#### 4. **Singleton Thread-Safe para Ambientes Concorrentes**

```typescript
class CacheManager {
  private static instance: CacheManager | null = null;
  private static lock: Promise<void> = Promise.resolve();
  
  private cache: Map<string, { value: any; expiry: number }>;
  private readonly defaultTTL: number = 3600000; // 1 hora

  private constructor() {
    this.cache = new Map();
    this.startCleanupJob();
  }

  public static async getInstance(): Promise<CacheManager> {
    if (!CacheManager.instance) {
      // Simula lock para garantir thread-safety
      await CacheManager.lock;
      
      if (!CacheManager.instance) {
        CacheManager.lock = new Promise((resolve) => {
          CacheManager.instance = new CacheManager();
          resolve();
        });
        await CacheManager.lock;
      }
    }
    return CacheManager.instance;
  }

  public set(key: string, value: any, ttl?: number): void {
    const expiry = Date.now() + (ttl || this.defaultTTL);
    this.cache.set(key, { value, expiry });
  }

  public get<T>(key: string): T | null {
    const item = this.cache.get(key);
    
    if (!item) {
      return null;
    }

    if (Date.now() > item.expiry) {
      this.cache.delete(key);
      return null;
    }

    return item.value as T;
  }

  public delete(key: string): boolean {
    return this.cache.delete(key);
  }

  public has(key: string): boolean {
    const item = this.cache.get(key);
    if (!item) return false;
    
    if (Date.now() > item.expiry) {
      this.cache.delete(key);
      return false;
    }
    
    return true;
  }

  public clear(): void {
    this.cache.clear();
  }

  public getSize(): number {
    return this.cache.size;
  }

  private startCleanupJob(): void {
    // Limpa cache expirado a cada 5 minutos
    setInterval(() => {
      const now = Date.now();
      for (const [key, item] of this.cache.entries()) {
        if (now > item.expiry) {
          this.cache.delete(key);
        }
      }
    }, 300000);
  }
}

// Uso assíncrono
async function example() {
  const cache = await CacheManager.getInstance();
  cache.set('user:123', { name: 'John', role: 'admin' }, 60000);
  
  const user = cache.get<{ name: string; role: string }>('user:123');
  console.log(user); // { name: 'John', role: 'admin' }
}
```

### Python: Múltiplas Abordagens

#### 1. **Singleton Clássico com Metaclass**

```python
from typing import Any, Dict, Optional
from threading import Lock
import time


class SingletonMeta(type):
    """
    Metaclass thread-safe para implementar Singleton.
    Garante que apenas uma instância seja criada mesmo em ambientes multi-threaded.
    """
    _instances: Dict[type, Any] = {}
    _lock: Lock = Lock()

    def __call__(cls, *args, **kwargs):
        # Double-checked locking para performance
        if cls not in cls._instances:
            with cls._lock:
                if cls not in cls._instances:
                    instance = super().__call__(*args, **kwargs)
                    cls._instances[cls] = instance
        return cls._instances[cls]


class DatabaseConnection(metaclass=SingletonMeta):
    """
    Gerenciador de conexões com banco de dados.
    Mantém pool de conexões reutilizáveis.
    """
    
    def __init__(self):
        if hasattr(self, '_initialized'):
            return
        
        self._initialized = True
        self._max_connections = 10
        self._connection_pool = []
        self._initialize_pool()
        print("Database connection pool initialized")

    def _initialize_pool(self) -> None:
        """Cria pool inicial de conexões."""
        for i in range(self._max_connections):
            self._connection_pool.append({
                'id': i,
                'status': 'idle',
                'connection': f'Connection-{i}',
                'created_at': time.time()
            })

    def get_connection(self) -> Optional[Dict[str, Any]]:
        """Obtém conexão disponível do pool."""
        available = next(
            (conn for conn in self._connection_pool if conn['status'] == 'idle'),
            None
        )
        
        if available:
            available['status'] = 'busy'
            available['last_used'] = time.time()
            return available
        
        raise ConnectionError("No connections available in pool")

    def release_connection(self, connection_id: int) -> None:
        """Libera conexão de volta para o pool."""
        for conn in self._connection_pool:
            if conn['id'] == connection_id:
                conn['status'] = 'idle'
                return
        raise ValueError(f"Connection {connection_id} not found")

    def get_pool_status(self) -> Dict[str, int]:
        """Retorna estatísticas do pool."""
        idle = sum(1 for conn in self._connection_pool if conn['status'] == 'idle')
        busy = sum(1 for conn in self._connection_pool if conn['status'] == 'busy')
        
        return {
            'total': self._max_connections,
            'idle': idle,
            'busy': busy
        }

    def close_all(self) -> None:
        """Fecha todas as conexões do pool."""
        for conn in self._connection_pool:
            conn['status'] = 'closed'
        print("All connections closed")


# Uso
if __name__ == "__main__":
    db1 = DatabaseConnection()
    db2 = DatabaseConnection()
    
    print(f"Same instance: {db1 is db2}")  # True
    
    conn = db1.get_connection()
    print(f"Pool status: {db1.get_pool_status()}")
    # Output: {'total': 10, 'idle': 9, 'busy': 1}
```

#### 2. **Singleton com Decorator**

```python
from functools import wraps
from threading import Lock
from typing import Any, Callable, Dict, Optional
import os


def singleton(cls):
    """
    Decorator que transforma classe em Singleton thread-safe.
    """
    instances = {}
    lock = Lock()

    @wraps(cls)
    def get_instance(*args, **kwargs):
        if cls not in instances:
            with lock:
                if cls not in instances:
                    instances[cls] = cls(*args, **kwargs)
        return instances[cls]

    return get_instance


@singleton
class ConfigurationManager:
    """
    Gerenciador centralizado de configurações da aplicação.
    Carrega configurações de variáveis de ambiente e arquivos.
    """
    
    def __init__(self):
        self._config: Dict[str, Any] = {}
        self._environment = os.getenv('ENV', 'development')
        self._load_configuration()

    def _load_configuration(self) -> None:
        """Carrega configurações baseadas no ambiente."""
        # Configurações de banco de dados
        self._config['database'] = {
            'host': os.getenv('DB_HOST', 'localhost'),
            'port': int(os.getenv('DB_PORT', '5432')),
            'name': os.getenv('DB_NAME', 'myapp'),
            'user': os.getenv('DB_USER', 'admin'),
            'pool_size': int(os.getenv('DB_POOL_SIZE', '10'))
        }
        
        # Configurações de API
        self._config['api'] = {
            'timeout': int(os.getenv('API_TIMEOUT', '30')),
            'retry_attempts': int(os.getenv('API_RETRY', '3')),
            'base_url': os.getenv('API_BASE_URL', 'http://localhost:8000')
        }
        
        # Configurações de cache
        self._config['cache'] = {
            'enabled': os.getenv('CACHE_ENABLED', 'true').lower() == 'true',
            'ttl': int(os.getenv('CACHE_TTL', '3600')),
            'max_size': int(os.getenv('CACHE_MAX_SIZE', '1000'))
        }
        
        print(f"Configuration loaded for '{self._environment}' environment")

    def get(self, key: str, default: Any = None) -> Any:
        """
        Obtém valor de configuração usando notação de ponto.
        Exemplo: get('database.host')
        """
        keys = key.split('.')
        value = self._config
        
        for k in keys:
            if isinstance(value, dict):
                value = value.get(k)
            else:
                return default
        
        return value if value is not None else default

    def set(self, key: str, value: Any) -> None:
        """
        Define valor de configuração usando notação de ponto.
        """
        keys = key.split('.')
        config = self._config
        
        for k in keys[:-1]:
            if k not in config:
                config[k] = {}
            config = config[k]
        
        config[keys[-1]] = value

    def get_all(self) -> Dict[str, Any]:
        """Retorna todas as configurações."""
        return self._config.copy()

    def get_environment(self) -> str:
        """Retorna ambiente atual."""
        return self._environment

    def reload(self) -> None:
        """Recarrega configurações."""
        self._config.clear()
        self._load_configuration()


# Uso
config1 = ConfigurationManager()
config2 = ConfigurationManager()

print(f"Same instance: {config1 is config2}")  # True
print(f"DB Host: {config1.get('database.host')}")
print(f"API Timeout: {config1.get('api.timeout')}")
```

#### 3. **Singleton com `__new__` (Pythonic)**

```python
from typing import Any, Dict, List, Optional
from datetime import datetime
from enum import Enum
import sys


class LogLevel(Enum):
    DEBUG = 0
    INFO = 1
    WARN = 2
    ERROR = 3
    CRITICAL = 4


class Logger:
    """
    Sistema de logging centralizado com níveis e formatação.
    Implementa Singleton usando __new__.
    """
    
    _instance: Optional['Logger'] = None
    _initialized: bool = False

    def __new__(cls) -> 'Logger':
        if cls._instance is None:
            cls._instance = super().__new__(cls)
        return cls._instance

    def __init__(self):
        # Evita reinicialização
        if Logger._initialized:
            return
        
        Logger._initialized = True
        self._log_level = LogLevel.INFO
        self._logs: List[Dict[str, Any]] = []
        self._output_file: Optional[str] = None
        self._max_logs = 10000
        
        print("Logger initialized")

    def set_log_level(self, level: LogLevel) -> None:
        """Define nível mínimo de log."""
        self._log_level = level

    def set_output_file(self, filepath: str) -> None:
        """Define arquivo de saída para logs."""
        self._output_file = filepath

    def _should_log(self, level: LogLevel) -> bool:
        """Verifica se mensagem deve ser logada."""
        return level.value >= self._log_level.value

    def _format_message(self, level: LogLevel, message: str) -> str:
        """Formata mensagem de log."""
        timestamp = datetime.now().isoformat()
        return f"[{timestamp}] {level.name}: {message}"

    def _write_log(self, formatted_message: str, level: LogLevel) -> None:
        """Escreve log em memória e arquivo."""
        log_entry = {
            'timestamp': datetime.now(),
            'level': level.name,
            'message': formatted_message
        }
        
        # Gerencia tamanho máximo de logs em memória
        if len(self._logs) >= self._max_logs:
            self._logs.pop(0)
        
        self._logs.append(log_entry)
        
        # Console output
        print(formatted_message, file=sys.stderr if level.value >= LogLevel.ERROR.value else sys.stdout)
        
        # File output
        if self._output_file:
            try:
                with open(self._output_file, 'a', encoding='utf-8') as f:
                    f.write(formatted_message + '\n')
            except IOError as e:
                print(f"Error writing to log file: {e}", file=sys.stderr)

    def debug(self, message: str) -> None:
        """Log de debug."""
        if self._should_log(LogLevel.DEBUG):
            self._write_log(self._format_message(LogLevel.DEBUG, message), LogLevel.DEBUG)

    def info(self, message: str) -> None:
        """Log informativo."""
        if self._should_log(LogLevel.INFO):
            self._write_log(self._format_message(LogLevel.INFO, message), LogLevel.INFO)

    def warn(self, message: str) -> None:
        """Log de aviso."""
        if self._should_log(LogLevel.WARN):
            self._write_log(self._format_message(LogLevel.WARN, message), LogLevel.WARN)

    def error(self, message: str) -> None:
        """Log de erro."""
        if self._should_log(LogLevel.ERROR):
            self._write_log(self._format_message(LogLevel.ERROR, message), LogLevel.ERROR)

    def critical(self, message: str) -> None:
        """Log crítico."""
        if self._should_log(LogLevel.CRITICAL):
            self._write_log(self._format_message(LogLevel.CRITICAL, message), LogLevel.CRITICAL)

    def get_logs(self, level: Optional[LogLevel] = None) -> List[Dict[str, Any]]:
        """Retorna logs filtrados por nível."""
        if level:
            return [log for log in self._logs if log['level'] == level.name]
        return self._logs.copy()

    def clear_logs(self) -> None:
        """Limpa logs em memória."""
        self._logs.clear()

    def get_stats(self) -> Dict[str, int]:
        """Retorna estatísticas de logs."""
        stats = {level.name: 0 for level in LogLevel}
        for log in self._logs:
            stats[log['level']] += 1
        return stats


# Uso
logger1 = Logger()
logger2 = Logger()

print(f"Same instance: {logger1 is logger2}")  # True

logger1.set_log_level(LogLevel.DEBUG)
logger1.info("Application started")
logger1.debug("Debug information")
logger1.error("An error occurred")

print(f"\nLog stats: {logger1.get_stats()}")
```

#### 4. **Singleton com Module Pattern (Mais Pythonic)**

```python
# cache_manager.py
"""
Singleton usando padrão de módulo Python.
O módulo em si garante instância única.
"""

from typing import Any, Dict, Optional, Tuple
import time
from threading import RLock


class _CacheManager:
    """
    Implementação interna do gerenciador de cache.
    Não deve ser instanciada diretamente.
    """
    
    def __init__(self):
        self._cache: Dict[str, Tuple[Any, float]] = {}
        self._default_ttl = 3600  # 1 hora em segundos
        self._lock = RLock()
        self._hits = 0
        self._misses = 0
        self._start_cleanup_job()

    def set(self, key: str, value: Any, ttl: Optional[int] = None) -> None:
        """Adiciona item ao cache com TTL."""
        expiry = time.time() + (ttl or self._default_ttl)
        
        with self._lock:
            self._cache[key] = (value, expiry)

    def get(self, key: str) -> Optional[Any]:
        """Obtém item do cache."""
        with self._lock:
            if key not in self._cache:
                self._misses += 1
                return None

            value, expiry = self._cache[key]

            if time.time() > expiry:
                del self._cache[key]
                self._misses += 1
                return None

            self._hits += 1
            return value

    def delete(self, key: str) -> bool:
        """Remove item do cache."""
        with self._lock:
            if key in self._cache:
                del self._cache[key]
                return True
            return False

    def has(self, key: str) -> bool:
        """Verifica se chave existe e está válida."""
        with self._lock:
            if key not in self._cache:
                return False

            _, expiry = self._cache[key]
            if time.time() > expiry:
                del self._cache[key]
                return False

            return True

    def clear(self) -> None:
        """Limpa todo o cache."""
        with self._lock:
            self._cache.clear()
            self._hits = 0
            self._misses = 0

    def size(self) -> int:
        """Retorna número de itens no cache."""
        with self._lock:
            return len(self._cache)

    def get_stats(self) -> Dict[str, Any]:
        """Retorna estatísticas do cache."""
        total_requests = self._hits + self._misses
        hit_rate = (self._hits / total_requests * 100) if total_requests > 0 else 0

        return {
            'size': len(self._cache),
            'hits': self._hits,
            'misses': self._misses,
            'hit_rate': f"{hit_rate:.2f}%"
        }

    def _cleanup_expired(self) -> int:
        """Remove itens expirados do cache."""
        now = time.time()
        removed = 0

        with self._lock:
            expired_keys = [
                key for key, (_, expiry) in self._cache.items()
                if now > expiry
            ]

            for key in expired_keys:
                del self._cache[key]
                removed += 1

        return removed

    def _start_cleanup_job(self) -> None:
        """
        Inicia job de limpeza periódica.
        Em produção, usar scheduler adequado (APScheduler, Celery, etc.)
        """
        import threading
        
        def cleanup():
            while True:
                time.sleep(300)  # 5 minutos
                removed = self._cleanup_expired()
                if removed > 0:
                    print(f"Cache cleanup: {removed} expired items removed")
        
        thread = threading.Thread(target=cleanup, daemon=True)
        thread.start()


# Exporta instância única
cache_manager = _CacheManager()


# Funções de conveniência (opcional)
def set_cache(key: str, value: Any, ttl: Optional[int] = None) -> None:
    cache_manager.set(key, value, ttl)


def get_cache(key: str) -> Optional[Any]:
    return cache_manager.get(key)


def delete_cache(key: str) -> bool:
    return cache_manager.delete(key)


def clear_cache() -> None:
    cache_manager.clear()


# Uso em outros módulos
# from cache_manager import cache_manager, set_cache, get_cache
# 
# set_cache('user:123', {'name': 'John', 'role': 'admin'}, ttl=300)
# user = get_cache('user:123')
```

## Quando Usar Singleton

### ✅ **Casos de Uso Legítimos**

#### 1. Gerenciamento de Recursos Compartilhados

- **Pool de conexões** com banco de dados
- **Pool de threads** para processamento
- **Drivers de hardware** (impressoras, dispositivos)
- **File handles** para logs centralizados

```python
# Exemplo: Evita múltiplas conexões custosas
db = DatabaseConnection.getInstance()
```

#### 2. Gerenciadores de Configuração

- Configurações carregadas uma única vez
- Variáveis de ambiente centralizadas
- Feature flags e configurações remotas

```typescript
// Evita recarregar configurações repetidamente
const config = ConfigurationManager.getInstance();
```

#### 3. Caches e Registries

- Cache em memória compartilhado
- Service locators
- Registros de objetos globais

#### 4. Logging e Monitoramento

- Sistema de logs centralizado
- Métricas e telemetria
- Event tracking

#### 5. Coordenação de Estado Global

- Gerenciador de sessão do usuário
- Estado da aplicação
- Controle de licenças

### ❌ **Quando EVITAR Singleton**

#### 1. Testabilidade Comprometida

```python
# RUIM: Singleton dificulta testes isolados
class UserService:
    def get_user(self, user_id):
        db = DatabaseConnection.getInstance()  # Acoplamento forte
        return db.query(f"SELECT * FROM users WHERE id = {user_id}")

# BOM: Injeção de dependência
class UserService:
    def __init__(self, db_connection):
        self.db = db_connection
    
    def get_user(self, user_id):
        return self.db.query(f"SELECT * FROM users WHERE id = {user_id}")

# Teste fica fácil
def test_get_user():
    mock_db = MockDatabase()
    service = UserService(mock_db)
    user = service.get_user(123)
    assert user is not None
```

#### 2. Estado Global Oculto

Singleton cria **dependências ocultas** que não aparecem na assinatura de funções/construtores:

```typescript
// RUIM: Dependência oculta
class OrderProcessor {
  processOrder(order: Order) {
    const config = ConfigurationManager.getInstance(); // Surpresa!
    const logger = Logger.getInstance(); // Mais surpresas!
    const cache = CacheManager.getInstance(); // E mais!
    // ...
  }
}

// BOM: Dependências explícitas
class OrderProcessor {
  constructor(
    private config: ConfigurationManager,
    private logger: Logger,
    private cache: CacheManager
  ) {}
  
  processOrder(order: Order) {
    // Dependências claras
  }
}
```

#### 3. Violação do Single Responsibility Principle

Singleton mistura duas responsabilidades:

- Lógica de negócio da classe
- Controle de instanciação

#### 4. Problemas em Ambientes Distribuídos

```python
# RUIM: Singleton não funciona em múltiplos processos/servidores
cache = CacheManager.getInstance()  # Cada processo tem sua instância!

# BOM: Use Redis, Memcached, ou outro cache distribuído
import redis
cache = redis.Redis(host='cache-server', port=6379)
```

#### 5. Dificuldade com Herança e Polimorfismo

```typescript
// RUIM: Complicado estender Singleton
class DatabaseConnection {
  private static instance: DatabaseConnection;
  
  static getInstance(): DatabaseConnection {
    // Como retornar PostgresConnection ou MySQLConnection?
  }
}

// BOM: Factory Pattern
interface DatabaseConnection {
  query(sql: string): any;
}

class DatabaseFactory {
  static createConnection(type: string): DatabaseConnection {
    switch(type) {
      case 'postgres': return new PostgresConnection();
      case 'mysql': return new MySQLConnection();
    }
  }
}
```

#### 6. Threading e Concorrência

Singletons em ambientes multi-threaded exigem sincronização cuidadosa:

```python
# RUIM: Race condition
class Singleton:
    _instance = None
    
    @classmethod
    def get_instance(cls):
        if cls._instance is None:  # Thread A e B chegam aqui simultaneamente
            cls._instance = cls()   # Duas instâncias criadas!
        return cls._instance

# BOM: Thread-safe com lock
from threading import Lock

class Singleton:
    _instance = None

    _lock = Lock()
    
    @classmethod
    def get_instance(cls):
        if cls._instance is None:
            with cls._lock:
                if cls._instance is None:  # Double-checked locking
                    cls._instance = cls()
        return cls._instance
```

#### 7. Lifecycle Management Complexo

```python
# RUIM: Singleton vive para sempre
class DatabaseConnection:
    _instance = None
    
    @classmethod
    def get_instance(cls):
        if cls._instance is None:
            cls._instance = cls()
        return cls._instance
    
    # Como resetar para testes? Como liberar recursos?

# BOM: Gerenciamento explícito de lifecycle
class DatabaseConnection:
    def __init__(self, config):
        self.config = config
        self.connect()
    
    def connect(self):
        # Conecta ao banco
        pass
    
    def disconnect(self):
        # Libera recursos
        pass
    
    def __enter__(self):
        return self
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        self.disconnect()

# Uso com context manager
with DatabaseConnection(config) as db:
    db.query("SELECT * FROM users")
# Conexão fechada automaticamente
```

## Alternativas Melhores ao Singleton

### 1. **Dependency Injection (DI)**

```typescript
// Container de DI
class DIContainer {
  private services = new Map<string, any>();
  
  register<T>(name: string, instance: T): void {
    this.services.set(name, instance);
  }
  
  resolve<T>(name: string): T {
    return this.services.get(name);
  }
}

// Configuração
const container = new DIContainer();
container.register('database', new DatabaseConnection());
container.register('logger', new Logger());
container.register('cache', new CacheManager());

// Uso
class UserService {
  constructor(
    private db: DatabaseConnection,
    private logger: Logger
  ) {}
  
  getUser(id: number) {
    this.logger.info(`Fetching user ${id}`);
    return this.db.query(`SELECT * FROM users WHERE id = ${id}`);
  }
}

// Injeta dependências
const userService = new UserService(
  container.resolve('database'),
  container.resolve('logger')
);
```

### 2. **Module Pattern (JavaScript/TypeScript)**

```typescript
// database.ts - Módulo exporta instância única naturalmente
class DatabaseConnection {
  private pool: any[];
  
  constructor() {
    this.pool = this.createPool();
  }
  
  private createPool() {
    return Array(10).fill(null).map((_, i) => ({
      id: i,
      available: true
    }));
  }
  
  getConnection() {
    return this.pool.find(conn => conn.available);
  }
}

// Exporta instância única
export const database = new DatabaseConnection();

// Uso em outros módulos
import { database } from './database';
database.getConnection();
```

### 3. **Context Managers (Python)**

```python
from contextlib import contextmanager
from typing import Generator

class DatabaseConnection:
    def __init__(self, config: dict):
        self.config = config
        self.connection = None
    
    def connect(self):
        print(f"Connecting to {self.config['host']}")
        self.connection = f"Connection to {self.config['host']}"
        return self.connection
    
    def disconnect(self):
        print("Closing connection")
        self.connection = None
    
    def __enter__(self):
        self.connect()
        return self
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        self.disconnect()
        return False

# Uso
config = {'host': 'localhost', 'port': 5432}

with DatabaseConnection(config) as db:
    # Usa conexão
    result = db.connection
    print(result)
# Conexão fechada automaticamente

# Ou como context manager function
@contextmanager
def get_database_connection(config: dict) -> Generator[DatabaseConnection, None, None]:
    db = DatabaseConnection(config)
    db.connect()
    try:
        yield db
    finally:
        db.disconnect()

with get_database_connection(config) as db:
    print(db.connection)
```

### 4. **Factory Pattern com Registry**

```python
from typing import Dict, Type, Any

class ConnectionRegistry:
    """Registry que gerencia instâncias sem ser Singleton"""
    
    def __init__(self):
        self._connections: Dict[str, Any] = {}
    
    def register(self, name: str, connection: Any) -> None:
        if name in self._connections:
            raise ValueError(f"Connection '{name}' already registered")
        self._connections[name] = connection
    
    def get(self, name: str) -> Any:
        if name not in self._connections:
            raise ValueError(f"Connection '{name}' not found")
        return self._connections[name]
    
    def unregister(self, name: str) -> None:
        if name in self._connections:
            del self._connections[name]
    
    def clear(self) -> None:
        self._connections.clear()

# Uso
registry = ConnectionRegistry()
registry.register('postgres', DatabaseConnection({'type': 'postgres'}))
registry.register('redis', CacheConnection({'type': 'redis'}))

# Passa registry onde necessário (DI)
class UserService:
    def __init__(self, registry: ConnectionRegistry):
        self.db = registry.get('postgres')
    
    def get_user(self, user_id: int):
        return self.db.query(f"SELECT * FROM users WHERE id = {user_id}")
```

### 5. **Service Locator com Escopo**

```typescript
class ScopedServiceLocator {
  private services = new Map<string, any>();
  private parent?: ScopedServiceLocator;
  
  constructor(parent?: ScopedServiceLocator) {
    this.parent = parent;
  }
  
  register<T>(name: string, instance: T): void {
    this.services.set(name, instance);
  }
  
  resolve<T>(name: string): T {
    if (this.services.has(name)) {
      return this.services.get(name);
    }
    
    if (this.parent) {
      return this.parent.resolve<T>(name);
    }
    
    throw new Error(`Service '${name}' not found`);
  }
  
  createScope(): ScopedServiceLocator {
    return new ScopedServiceLocator(this);
  }
}

// Uso
const rootLocator = new ScopedServiceLocator();
rootLocator.register('config', new ConfigurationManager());

// Cria escopo para request
const requestLocator = rootLocator.createScope();
requestLocator.register('session', new UserSession());

// Session só existe neste escopo, config vem do pai
const session = requestLocator.resolve('session');
const config = requestLocator.resolve('config');
```

## Críticas e Controvérsias do Singleton

### **"Singleton é um Anti-Pattern"**

Muitos desenvolvedores experientes consideram Singleton um **anti-pattern** pelos seguintes motivos:

#### 1. Estado Global Disfarçado

```python
# Singleton é apenas estado global com melhor marketing
GLOBAL_DATABASE = DatabaseConnection()  # Honesto sobre ser global

class DatabaseConnection:  # Finge não ser global
    _instance = None
    @classmethod
    def get_instance(cls):
        if cls._instance is None:
            cls._instance = cls()
        return cls._instance
```

#### 2. Viola Princípios SOLID

- **Single Responsibility**: Classe faz duas coisas (lógica + controle de instanciação)
- **Open/Closed**: Difícil estender sem modificar
- **Dependency Inversion**: Dependências concretas em vez de abstrações

#### 3. Testes se Tornam Pesadelo

```python
# Problema: Testes interferem uns nos outros
class TestUserService:
    def test_get_user(self):
        # Singleton mantém estado entre testes!
        cache = CacheManager.get_instance()
        cache.set('user:1', {'name': 'Test'})
        # ...
    
    def test_delete_user(self):
        # Cache ainda tem dados do teste anterior!
        cache = CacheManager.get_instance()
        # Precisa limpar manualmente
        cache.clear()  # Código de teste vazando para produção

# Solução: Injeção de dependência
class TestUserService:
    def test_get_user(self):
        # Cada teste tem sua própria instância
        cache = CacheManager()
        service = UserService(cache)
        # Testes isolados!
```

#### 4. Acoplamento Implícito

```typescript
// RUIM: Dependências ocultas por toda parte
class OrderService {
  processOrder(order: Order) {
    const db = Database.getInstance();
    const logger = Logger.getInstance();
    const cache = Cache.getInstance();
    const mailer = Mailer.getInstance();
    // Impossível saber dependências sem ler código
  }
}

// BOM: Dependências explícitas
class OrderService {
  constructor(
    private db: Database,
    private logger: Logger,
    private cache: Cache,
    private mailer: Mailer
  ) {
    // Dependências óbvias na assinatura
  }
}
```

## Singleton em Frameworks Modernos

### **Como Frameworks Lidam com Singleton**

#### **Spring Framework (Java)

```java
// Spring gerencia singletons automaticamente
@Component
@Scope("singleton")  // Padrão
public class UserService {
    // Spring garante instância única
}

// Você não chama getInstance(), Spring injeta
@Autowired
private UserService userService;
```

#### **Angular (TypeScript)

```typescript
// Services são singleton por padrão no root injector
@Injectable({
  providedIn: 'root'  // Singleton em toda aplicação
})
export class UserService {
  // Angular gerencia lifecycle
}

// Injeção automática
constructor(private userService: UserService) {}
```

#### Django (Python)

```python
# Django usa módulos como singletons naturalmente
# settings.py é efetivamente singleton
from django.conf import settings

# Cada módulo carrega uma vez
from myapp.cache import cache_manager  # Instância única
```

#### NestJS (TypeScript)

```typescript
// Providers são singleton por padrão
@Injectable()
export class DatabaseService {
  // NestJS garante instância única por módulo
}

// Pode definir escopo explicitamente
@Injectable({ scope: Scope.REQUEST })  // Nova instância por request
export class RequestScopedService {}
```

## Padrões de Singleton Específicos por Linguagem

### **Python: Borg Pattern (Estado Compartilhado)**

```python
class Borg:
    """
    Alternativa ao Singleton: múltiplas instâncias, mesmo estado.
    Mais Pythonic que Singleton tradicional.
    """
    _shared_state = {}
    
    def __init__(self):
        self.__dict__ = self._shared_state

class ConfigurationManager(Borg):
    def __init__(self):
        super().__init__()
        if not hasattr(self, '_initialized'):
            self._initialized = True
            self.config = {}
            self._load_config()
    
    def _load_config(self):
        self.config['app_name'] = 'MyApp'
        self.config['version'] = '1.0.0'
    
    def get(self, key):
        return self.config.get(key)

# Uso: Instâncias diferentes, mesmo estado
config1 = ConfigurationManager()
config2 = ConfigurationManager()

print(config1 is config2)  # False - instâncias diferentes
print(config1.get('app_name') == config2.get('app_name'))  # True - mesmo estado

config1.config['new_key'] = 'value'
print(config2.get('new_key'))  # 'value' - estado compartilhado
```

### **JavaScript: WeakMap para Privacidade**

```typescript
// Singleton com verdadeira privacidade usando WeakMap
const instances = new WeakMap();

class DatabaseConnection {
  constructor() {
    if (instances.has(DatabaseConnection)) {
      return instances.get(DatabaseConnection);
    }
    
    // Estado privado
    const privateState = {
      connections: [],
      maxConnections: 10
    };
    
    instances.set(DatabaseConnection, this);
    instances.set(this, privateState);
    
    this.initialize();
  }
  
  private initialize(): void {
    const state = instances.get(this);
    state.connections = Array(state.maxConnections)
      .fill(null)
      .map((_, i) => ({ id: i, available: true }));
  }
  
  getConnection() {
    const state = instances.get(this);
    return state.connections.find(c => c.available);
  }
  
  static getInstance(): DatabaseConnection {
    if (!instances.has(DatabaseConnection)) {
      new DatabaseConnection();
    }
    return instances.get(DatabaseConnection);
  }
}

// Uso
const db = DatabaseConnection.getInstance();
```

## Checklist: Devo Usar Singleton?

Antes de implementar Singleton, pergunte-se:

### ✅ **Use Singleton SE:**

1. ☑️ Precisa de **exatamente uma instância** por razões técnicas (não só conveniência)
2. ☑️ A instância gerencia **recurso verdadeiramente global** (hardware, sistema operacional)
3. ☑️ Não há **estado mutável** ou estado é thread-safe
4. ☑️ Testabilidade **não é** prioridade (aplicações legadas, scripts)
5. ☑️ Você entende **todos os trade-offs** e aceita as consequências

### ❌ **NÃO Use Singleton SE:**

1. ☒ Você quer apenas **evitar passar parâmetros**
2. ☒ Está usando por **"conveniência"** ou **"simplicidade"**
3. ☒ A classe tem **estado mutável complexo**
4. ☒ Você precisa **testar** o código adequadamente
5. ☒ A aplicação é **distribuída** (múltiplos processos/servidores)
6. ☒ Você pode usar **DI** ou **module pattern** em vez disso
7. ☒ A "instância única" é por **design**, não requisito técnico

## Exemplo Completo: Refatorando Singleton para DI

### **Antes (Singleton Problemático)**

```typescript
// logger.ts - Singleton ruim
class Logger {
  private static instance: Logger;
  private logs: string[] = [];
  
  private constructor() {}
  
  static getInstance(): Logger {
    if (!Logger.instance) {
      Logger.instance = new Logger();
    }
    return Logger.instance;
  }
  
  log(message: string): void {
    this.logs.push(message);
    console.log(message);
  }
}

// user-service.ts - Acoplamento forte
class UserService {
  getUser(id: number) {
    const logger = Logger.getInstance();  // Dependência oculta
    logger.log(`Fetching user ${id}`);
    // ...
  }
}

// Teste impossível de isolar
describe('UserService', () => {
  it('should get user', () => {
    const service = new UserService();
    service.getUser(1);
    // Como verificar se log foi chamado?
    // Logger está acoplado globalmente!
  });
});
```

### **Depois (Dependency Injection)**

```typescript
// logger.interface.ts - Abstração
interface ILogger {
  log(message: string): void;
  error(message: string): void;
}

// logger.ts - Implementação concreta
class ConsoleLogger implements ILogger {
  private logs: string[] = [];
  
  log(message: string): void {
    this.logs.push(message);
    console.log(`[INFO] ${message}`);
  }
  
  error(message: string): void {
    this.logs.push(message);
    console.error(`[ERROR] ${message}`);
  }
  
  getLogs(): string[] {
    return [...this.logs];
  }
}

// user-service.ts - Desacoplado
class UserService {
  constructor(private logger: ILogger) {}  // Dependência explícita
  
  getUser(id: number) {
    this.logger.log(`Fetching user ${id}`);
    // ...
  }
}

// app.ts - Configuração centralizada
class Application {
  private logger: ILogger;
  private userService: UserService;
  
  constructor() {
    // Single point of configuration
    this.logger = new ConsoleLogger();
    this.userService = new UserService(this.logger);
  }
  
  start() {
    this.userService.getUser(1);
  }
}

// test/user-service.spec.ts - Teste isolado
class MockLogger implements ILogger {
  public calls: string[] = [];
  
  log(message: string): void {
    this.calls.push(message);
  }
  
  error(message: string): void {
    this.calls.push(`ERROR: ${message}`);
  }
}

describe('UserService', () => {
  it('should log when fetching user', () => {
    const mockLogger = new MockLogger();
    const service = new UserService(mockLogger);
    
    service.getUser(123);
    
    expect(mockLogger.calls).toContain('Fetching user 123');
  });
});
```

## Conclusão: O Paradoxo do Singleton

O Singleton é simultaneamente:

- 📚 **O mais simples** de entender
- ⚠️ **O mais perigoso** de usar incorretamente
- 🎯 **Raramente necessário** na prática moderna
- 🔧 **Facilmente substituível** por alternativas melhores

### **Regra de Ouro**

> **"Se você acha que precisa de Singleton, provavelmente precisa de Dependency Injection."**

### **Quando Realmente Usar**

Use Singleton apenas quando:

1. Há limitação **física/técnica** de uma instância (driver de hardware, acesso exclusivo a recurso)
2. Você controla todo o código e aceita os trade-offs
3. Não precisa testar (scripts, protótipos)

Para 95% dos casos, prefira:

- **Dependency Injection** para gerenciamento de dependências
- **Module Pattern** para instâncias únicas naturais
- **Service Locator** para descoberta de serviços
- **Factory Pattern** para criação controlada

O Singleton tem seu lugar na história da engenharia de software, mas a evolução das práticas de desenvolvimento nos deu ferramentas melhores. Use-o com sabedoria e parcimônia.
