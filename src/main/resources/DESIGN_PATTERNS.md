# Design Patterns in Python
---

## ⚡ Why Design Patterns?

### What Are They?
Design patterns are **proven, reusable solutions** to commonly occurring problems in software design. They're not code — they're templates or blueprints you adapt to your situation.

### Why Should You Care?
Without patterns, every developer reinvents the wheel. Patterns give us a **shared vocabulary**, reduce bugs, make code easier to maintain, and help teams communicate faster. When a senior says *"use a factory here"*, everyone knows exactly what that means.

### When Should You Use Them?
Use patterns when you notice recurring structural problems:
- Too many `if/elif` chains
- Tight coupling between classes
- Hard-to-test code
- Logic that keeps changing in the same place

> ⚠️ **Anti-pattern warning:** Don't force patterns everywhere. Overengineering is as harmful as under-engineering. Apply them when the problem genuinely calls for it.

### Real World
Django uses **Observer** (signals), Flask uses **Decorator** (`@app.route`), SQLAlchemy uses **Factory & Singleton**. You're already using patterns — now learn to use them *intentionally*.

### The Mess Without Patterns

```python
# Without patterns — the mess juniors write
class PaymentProcessor:
    def process(self, method, amount):
        if method == "credit":
            # 50 lines of credit card logic
            pass
        elif method == "paypal":
            # 50 lines of PayPal logic
            pass
        elif method == "crypto":
            # 50 lines of crypto logic
            pass
        # Add new method? Edit this class. Forever. 😱

# Problems:
# 1. Violates Open/Closed Principle
# 2. Hard to test each method in isolation
# 3. One bug can break ALL payment methods
# 4. New team member has to read 200 lines to add a feature
```

---

## ♟ Strategy Pattern
> *Swap algorithms at runtime without changing the client*

### What Is It?
Define a family of algorithms, encapsulate each one, and make them interchangeable. The strategy lets the algorithm vary independently from the clients that use it.

### Why Use It?
Eliminates massive `if/elif` chains. Each algorithm lives in its own class — isolated, testable, replaceable. Adding a new algorithm **never touches existing code**.

### When to Use It ✅
- Multiple ways to do the same operation (sort, compress, pay, validate, export)
- You need to switch behavior at runtime
- You want to test algorithms in isolation
- Different users/configs need different behaviors

### When NOT to Use It ❌
Don't use it when you only have 1–2 strategies that will never change. A simple `if/else` is cleaner then.

### Real World Examples
Payment gateways, sorting algorithms, compression methods, authentication strategies, export formats (PDF/CSV/JSON), shipping cost calculators.

### Python Code

```python
from abc import ABC, abstractmethod
from typing import List

# 1. Define the Strategy Interface
class SortStrategy(ABC):
    @abstractmethod
    def sort(self, data: List[int]) -> List[int]:
        pass

# 2. Concrete Strategies — each algorithm isolated
class BubbleSortStrategy(SortStrategy):
    def sort(self, data: List[int]) -> List[int]:
        arr = data.copy()
        n = len(arr)
        for i in range(n):
            for j in range(0, n-i-1):
                if arr[j] > arr[j+1]:
                    arr[j], arr[j+1] = arr[j+1], arr[j]
        print("Used: Bubble Sort")
        return arr

class QuickSortStrategy(SortStrategy):
    def sort(self, data: List[int]) -> List[int]:
        if len(data) <= 1:
            return data
        pivot = data[len(data) // 2]
        left = [x for x in data if x < pivot]
        mid  = [x for x in data if x == pivot]
        right = [x for x in data if x > pivot]
        print("Used: Quick Sort")
        return self.sort(left) + mid + self.sort(right)

class PythonBuiltinStrategy(SortStrategy):
    def sort(self, data: List[int]) -> List[int]:
        print("Used: Python built-in (Timsort)")
        return sorted(data)

# 3. Context — uses the strategy, doesn't care which one
class Sorter:
    def __init__(self, strategy: SortStrategy):
        self._strategy = strategy

    def set_strategy(self, strategy: SortStrategy):
        """Swap strategy at runtime! 🔥"""
        self._strategy = strategy

    def sort(self, data: List[int]) -> List[int]:
        return self._strategy.sort(data)

# 4. Usage — clean, flexible, extensible
data = [64, 34, 25, 12, 22, 11, 90]

sorter = Sorter(QuickSortStrategy())
print(sorter.sort(data))    # Used: Quick Sort

# Switch strategy without touching Sorter class
sorter.set_strategy(PythonBuiltinStrategy())
print(sorter.sort(data))    # Used: Python built-in

# -------------------------------------------------------
# Real-world: Payment example
# -------------------------------------------------------

class PaymentStrategy(ABC):
    @abstractmethod
    def pay(self, amount: float) -> str:
        pass

class CreditCardPayment(PaymentStrategy):
    def __init__(self, card_number: str):
        self.card_number = card_number

    def pay(self, amount: float) -> str:
        return f"Charged ${amount} to card ending {self.card_number[-4:]}"

class PayPalPayment(PaymentStrategy):
    def __init__(self, email: str):
        self.email = email

    def pay(self, amount: float) -> str:
        return f"Sent ${amount} via PayPal to {self.email}"

class CryptoPayment(PaymentStrategy):
    def pay(self, amount: float) -> str:
        return f"Processed ${amount} in BTC"

class Checkout:
    def __init__(self, strategy: PaymentStrategy):
        self.strategy = strategy

    def complete_purchase(self, amount: float):
        result = self.strategy.pay(amount)
        print(f"✅ {result}")

# Adding new payment method = new class only. Zero changes to Checkout! ✨
checkout = Checkout(CreditCardPayment("1234-5678-9012-3456"))
checkout.complete_purchase(99.99)

checkout.strategy = CryptoPayment()
checkout.complete_purchase(49.99)
```

---

## 🏭 Factory Pattern
> *Delegate object creation to subclasses or factory functions*

### What Is It?
A Factory defines an interface for creating objects but lets subclasses (or a factory function/class) decide which class to instantiate. The client **never uses `new` directly** — it asks the factory.

### Why Use It?
Decouples object creation from usage. Your code doesn't need to know the concrete class — just what it can *do*. Swap implementations without touching client code. Central place to manage object construction logic.

### When to Use It ✅
- You don't know ahead of time which class you need to instantiate
- Object creation involves complex setup logic
- You want to centralize and standardize object creation
- Working with plugins, drivers, or configurable backends

### When NOT to Use It ❌
Don't use it for simple objects where a constructor call is perfectly fine. Factories add indirection — only worth it when creation logic is complex or varies.

### Real World Examples
Database connection factories, UI widget creation, notification senders (Email/SMS/Push), logger factories, ORM model creation, cloud provider adapters.

### Python Code

```python
from abc import ABC, abstractmethod
from typing import Optional

# ===================================================
# SIMPLE FACTORY (most common in Python)
# ===================================================

class Notification(ABC):
    @abstractmethod
    def send(self, message: str) -> str:
        pass

class EmailNotification(Notification):
    def __init__(self, email: str):
        self.email = email

    def send(self, message: str) -> str:
        return f"📧 Email to {self.email}: {message}"

class SMSNotification(Notification):
    def __init__(self, phone: str):
        self.phone = phone

    def send(self, message: str) -> str:
        return f"📱 SMS to {self.phone}: {message}"

class PushNotification(Notification):
    def __init__(self, device_id: str):
        self.device_id = device_id

    def send(self, message: str) -> str:
        return f"🔔 Push to device {self.device_id}: {message}"

# Simple Factory Function — the Pythonic way
def notification_factory(channel: str, target: str) -> Notification:
    factories = {
        "email": EmailNotification,
        "sms":   SMSNotification,
        "push":  PushNotification,
    }
    cls = factories.get(channel)
    if not cls:
        raise ValueError(f"Unknown channel: {channel}. Choose from {list(factories)}")
    return cls(target)

# Client code — never mentions Email/SMS/Push directly
notif = notification_factory("email", "dev@company.com")
print(notif.send("Deploy successful!"))

notif = notification_factory("sms", "+1-555-0100")
print(notif.send("Server is down!"))

# Adding Slack? Create SlackNotification, add to dict. Done. ✅

# ===================================================
# FACTORY METHOD PATTERN (OOP style)
# ===================================================

class DatabaseConnector(ABC):
    """Abstract base — subclasses decide which DB to create"""

    @abstractmethod
    def create_connection(self, host: str, port: int):
        """Factory Method — override this"""
        pass

    def connect_and_ping(self, host: str, port: int):
        """Template method using the factory"""
        conn = self.create_connection(host, port)
        print(f"Connected: {conn}")
        return conn

class PostgreSQLFactory(DatabaseConnector):
    def create_connection(self, host: str, port: int):
        return f"PostgreSQL://{host}:{port} [SSL enabled]"

class MongoDBFactory(DatabaseConnector):
    def create_connection(self, host: str, port: int):
        return f"MongoDB://{host}:{port} [Replica set]"

class RedisFactory(DatabaseConnector):
    def create_connection(self, host: str, port: int):
        return f"Redis://{host}:{port} [Cluster mode]"

# Config-driven factory — very common in Django/Flask apps
DB_FACTORIES = {
    "postgres": PostgreSQLFactory,
    "mongo":    MongoDBFactory,
    "redis":    RedisFactory,
}

def get_db_factory(db_type: str) -> DatabaseConnector:
    cls = DB_FACTORIES.get(db_type)
    if not cls:
        raise ValueError(f"Unsupported DB: {db_type}")
    return cls()

# In production, db_type comes from environment config
factory = get_db_factory("postgres")
factory.connect_and_ping("db.prod.company.com", 5432)
```

---

## 👁 Observer Pattern
> *One event, many reactions — without tight coupling*

### What Is It?
Defines a one-to-many dependency between objects. When one object (Subject/Publisher) changes state, all its dependents (Observers/Subscribers) are notified automatically.

### Why Use It?
Decouples the thing that **generates** events from the things that **react** to them. Adding a new reaction never touches the event source. Django signals, event buses, and reactive frameworks all use this pattern.

### When to Use It ✅
- When one action should trigger multiple independent reactions
- Event-driven systems (user signup → send email + log + notify admin)
- Real-time updates (stock prices, notifications, UI updates)
- When you want to add/remove reactions without changing the trigger

### When NOT to Use It ❌
Don't use when the chain of observers is huge and order matters — debugging becomes a nightmare. Also avoid for simple one-to-one communication.

### Real World Examples
Django signals (`post_save`, `pre_delete`), event systems, GUI frameworks, stock tickers, chat applications, audit logging.

### Python Code

```python
from abc import ABC, abstractmethod
from typing import List

# ===================================================
# MANUAL OBSERVER (understand the pattern)
# ===================================================

class Observer(ABC):
    @abstractmethod
    def update(self, event: str, data: dict):
        pass

class EventEmitter:
    """The Subject/Publisher"""
    def __init__(self):
        self._observers: List[Observer] = []

    def subscribe(self, observer: Observer):
        self._observers.append(observer)
        print(f"✅ {observer.__class__.__name__} subscribed")

    def unsubscribe(self, observer: Observer):
        self._observers.remove(observer)

    def notify(self, event: str, data: dict):
        for observer in self._observers:
            observer.update(event, data)

# Concrete observers — each does ONE thing
class EmailService(Observer):
    def update(self, event: str, data: dict):
        if event == "user_registered":
            print(f"📧 Sending welcome email to {data['email']}")

class AnalyticsService(Observer):
    def update(self, event: str, data: dict):
        print(f"📊 Analytics: Logged event '{event}' for user {data.get('user_id')}")

class AdminNotifier(Observer):
    def update(self, event: str, data: dict):
        if event == "user_registered":
            print(f"🔔 Admin alert: New user {data['email']} signed up!")

class AuditLogger(Observer):
    def update(self, event: str, data: dict):
        print(f"📝 Audit log: [{event}] → {data}")

# The user registration service — doesn't know about email/analytics/etc
class UserService(EventEmitter):
    def register_user(self, email: str, name: str):
        user_id = hash(email) % 10000  # fake ID
        print(f"\n👤 Registering user: {name}")
        self.notify("user_registered", {
            "user_id": user_id,
            "email": email,
            "name": name
        })

# Setup
service = UserService()
service.subscribe(EmailService())
service.subscribe(AnalyticsService())
service.subscribe(AdminNotifier())
service.subscribe(AuditLogger())

# One call, four reactions, zero coupling ✨
service.register_user("alice@example.com", "Alice")

# ===================================================
# PYTHONIC OBSERVER with decorators
# ===================================================

class EventBus:
    def __init__(self):
        self._handlers = {}

    def on(self, event: str):
        """Decorator to register handlers"""
        def decorator(func):
            self._handlers.setdefault(event, []).append(func)
            return func
        return decorator

    def emit(self, event: str, **data):
        for handler in self._handlers.get(event, []):
            handler(**data)

bus = EventBus()

@bus.on("order_placed")
def send_confirmation(order_id, customer_email, **kwargs):
    print(f"📧 Confirmation sent to {customer_email}")

@bus.on("order_placed")
def update_inventory(order_id, items, **kwargs):
    print(f"📦 Inventory updated for order {order_id}")

@bus.on("order_placed")
def notify_warehouse(order_id, **kwargs):
    print(f"🏭 Warehouse notified for order {order_id}")

# Clean, Pythonic, zero boilerplate
bus.emit("order_placed",
    order_id="ORD-001",
    customer_email="bob@shop.com",
    items=["widget", "gadget"]
)
```

---

## 🎨 Decorator Pattern
> *Add behavior to objects without modifying their class*

### What Is It?
Attaches additional responsibilities to an object dynamically. Decorators provide a flexible alternative to subclassing for extending functionality.

### Why Use It?
Avoids class explosion (`LoggedCachedAuthenticatedService` vs separate concerns). Each decorator does **ONE thing**. You can combine them freely. Python has this built into the language with `@` syntax.

### When to Use It ✅
- Adding cross-cutting concerns: logging, caching, auth, retry logic, timing
- You want to combine behaviors flexibly
- Modifying a class would violate Single Responsibility
- The built-in `@decorator` syntax in Python

### When NOT to Use It ❌
Decorator stacks that are 10 levels deep become impossible to debug. Keep it to 3–4 meaningful layers max.

### Real World Examples
`@app.route` in Flask, `@login_required` in Django, `@cache` in functools, `@retry` in tenacity, `@property`, `@staticmethod`, `@classmethod`.

### Python Code

```python
import time
import functools
from typing import Callable

# ===================================================
# PYTHON FUNCTION DECORATORS (most common usage)
# ===================================================

def timer(func: Callable) -> Callable:
    """Measures execution time"""
    @functools.wraps(func)  # preserves original function metadata
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = func(*args, **kwargs)
        elapsed = time.perf_counter() - start
        print(f"⏱  {func.__name__} took {elapsed:.4f}s")
        return result
    return wrapper

def logger(func: Callable) -> Callable:
    """Logs calls and results"""
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        print(f"📝 Calling {func.__name__} with args={args}, kwargs={kwargs}")
        result = func(*args, **kwargs)
        print(f"📝 {func.__name__} returned: {result}")
        return result
    return wrapper

def retry(max_attempts: int = 3, delay: float = 1.0):
    """Retries on failure — parameterized decorator"""
    def decorator(func: Callable) -> Callable:
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(1, max_attempts + 1):
                try:
                    return func(*args, **kwargs)
                except Exception as e:
                    if attempt == max_attempts:
                        raise
                    print(f"⚠️  Attempt {attempt} failed: {e}. Retrying...")
                    time.sleep(delay)
        return wrapper
    return decorator

def cache_result(func: Callable) -> Callable:
    """Simple memoization"""
    _cache = {}
    @functools.wraps(func)
    def wrapper(*args):
        if args not in _cache:
            _cache[args] = func(*args)
            print(f"💾 Cached result for {args}")
        else:
            print(f"⚡ Cache hit for {args}")
        return _cache[args]
    return wrapper

# Stack decorators — each adds ONE responsibility
@timer
@logger
@cache_result
def compute_fibonacci(n: int) -> int:
    if n <= 1:
        return n
    return compute_fibonacci(n - 1) + compute_fibonacci(n - 2)

# First call — computed & cached
result = compute_fibonacci(10)

# Second call — from cache
result = compute_fibonacci(10)

# ===================================================
# CLASS-BASED DECORATOR (OOP approach)
# ===================================================

class RateLimiter:
    """Limits how often a function can be called"""
    def __init__(self, max_calls: int, period: float):
        self.max_calls = max_calls
        self.period = period
        self.calls = []

    def __call__(self, func: Callable) -> Callable:
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            now = time.time()
            self.calls = [t for t in self.calls if now - t < self.period]
            if len(self.calls) >= self.max_calls:
                raise RuntimeError(
                    f"🚫 Rate limit: max {self.max_calls} calls per {self.period}s"
                )
            self.calls.append(now)
            return func(*args, **kwargs)
        return wrapper

@RateLimiter(max_calls=3, period=10.0)
@logger
def call_external_api(endpoint: str) -> dict:
    return {"status": "ok", "endpoint": endpoint}

call_external_api("/users")
call_external_api("/orders")
call_external_api("/products")
# call_external_api("/4th")  # Would raise RateLimiter error
```

---

## 🔒 Singleton Pattern
> *Ensure only one instance of a class exists*

### What Is It?
Ensures a class has **only one instance** and provides a global point of access to it. Any code requesting the class gets the same object.

### Why Use It?
For resources that must be shared and controlled: database connection pools, config managers, loggers, caches. Creating multiple instances wastes resources or causes inconsistencies.

### When to Use It ✅
- Database connection pools
- Application-wide config/settings objects
- Logger instances
- Thread pools, cache managers
- Hardware interface managers (printer, GPU)

### When NOT to Use It ❌
Don't use singletons as a lazy global variable replacement. They make unit testing hard (shared state bleeds between tests). **Prefer dependency injection** when possible.

### Real World Examples
Django's settings object, Python's `logging` module, database connection pools, app-level caches, service locators.

### Python Code

```python
import threading
from typing import Optional, Dict, Any

# ===================================================
# METHOD 1: Classic __new__ override
# ===================================================

class DatabasePool:
    _instance: Optional['DatabasePool'] = None
    _lock = threading.Lock()  # Thread-safe!

    def __new__(cls):
        if cls._instance is None:
            with cls._lock:  # Double-checked locking
                if cls._instance is None:
                    cls._instance = super().__new__(cls)
                    cls._instance._initialized = False
        return cls._instance

    def __init__(self):
        if self._initialized:
            return  # Skip re-initialization!
        self.connections = []
        self.max_connections = 10
        self._initialized = True
        print("🗄️  Database pool created (only once!)")

    def get_connection(self):
        return f"Connection from pool (size: {len(self.connections)})"

# Proof: same object
pool1 = DatabasePool()
pool2 = DatabasePool()
print(pool1 is pool2)  # True ✅

# ===================================================
# METHOD 2: Metaclass (most Pythonic)
# ===================================================

class SingletonMeta(type):
    _instances = {}
    _lock = threading.Lock()

    def __call__(cls, *args, **kwargs):
        with cls._lock:
            if cls not in cls._instances:
                instance = super().__call__(*args, **kwargs)
                cls._instances[cls] = instance
        return cls._instances[cls]

class ConfigManager(metaclass=SingletonMeta):
    def __init__(self):
        self._config: Dict[str, Any] = {
            "DEBUG": False,
            "DB_HOST": "localhost",
            "MAX_WORKERS": 4,
        }
        print("⚙️  ConfigManager initialized")

    def get(self, key: str, default=None) -> Any:
        return self._config.get(key, default)

    def set(self, key: str, value: Any):
        self._config[key] = value

# Usage across different modules — always same instance
config = ConfigManager()
config.set("DB_HOST", "prod.db.company.com")

config2 = ConfigManager()  # Returns same instance
print(config2.get("DB_HOST"))  # "prod.db.company.com" ✅

# ===================================================
# METHOD 3: Module-level singleton (most Pythonic!)
# ===================================================
# Python modules are singletons by nature.
# Just create the instance at module level in config.py:

class _AppLogger:
    def __init__(self):
        import logging
        self.logger = logging.getLogger("app")
        self.logger.setLevel(logging.DEBUG)

    def info(self, msg):  self.logger.info(msg)
    def error(self, msg): self.logger.error(msg)
    def debug(self, msg): self.logger.debug(msg)

# This IS the singleton — Python won't re-run module code
app_logger = _AppLogger()

# In any other file:
# from config import app_logger
# app_logger.info("Server started")  ← always same instance
```

---

## 📋 Quick Reference Summary

| Pattern | Problem It Solves | Key Benefit | Python Keyword |
|---|---|---|---|
| **Strategy** | Too many `if/elif` branches | Swap algorithms at runtime | `ABC`, `abstractmethod` |
| **Factory** | Hard-coded class instantiation | Decouple creation from use | `dict` of classes |
| **Observer** | Tight coupling between event source and handlers | Add reactions without touching the trigger | `@decorator`, `list` |
| **Decorator** | Adding cross-cutting concerns | Compose behaviors freely | `@functools.wraps` |
| **Singleton** | Multiple instances of shared resource | One instance, global access | `__new__`, metaclass |

---

## 🧠 SOLID Principles These Patterns Enforce

- **S** — Single Responsibility: Each class/strategy does ONE thing
- **O** — Open/Closed: Open for extension, closed for modification (Strategy, Factory)
- **L** — Liskov Substitution: Strategies/observers are interchangeable
- **I** — Interface Segregation: Small, focused abstract interfaces
- **D** — Dependency Inversion: Depend on abstractions, not concrete classes

---

*Design Patterns in Python*