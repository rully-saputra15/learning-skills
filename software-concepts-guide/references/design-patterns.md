# Design Patterns — Analogies & Deep Dives

Blueprints, playbooks, and standard operating procedures. Design patterns are reusable solutions to common problems — they're not code you copy, they're strategies you adapt.

---

## Singleton

**The Simple Version:** A class that only ever creates one instance of itself and gives everyone the same one.

**Think of it like this:** A country has one president at a time. No matter who asks "who is the president?", they all get the same answer pointing to the same person. You don't elect a new president every time someone asks the question — you point to the one that already exists.

**How it actually works:** The first time you request an instance, the class creates one and stores it internally. Every subsequent request checks whether that stored instance already exists. If it does, the class returns the existing one instead of creating a new one. The class itself controls this — callers don't need to know or care.

**Where the analogy breaks down:** A president can be replaced through elections. A Singleton typically lives for the entire lifetime of the application. Also, a president is a person with agency — a Singleton is just an object guarding its own instantiation. The analogy also hides the threading problems: two threads can simultaneously see "no president exists yet" and both try to create one.

**Why it matters:** Some resources genuinely should exist only once — a database connection pool, a configuration manager, a logging service. Without a Singleton, you risk creating duplicate connections, inconsistent config states, or interleaved log streams.

**Quick example:**
```python
class DatabaseConnection:
    _instance = None

    def __new__(cls):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
            cls._instance.connection = "connected to db:5432"
        return cls._instance

# Both variables point to the exact same object
db1 = DatabaseConnection()
db2 = DatabaseConnection()
print(db1 is db2)  # True — same instance
```

**Common confusion:** People think Singleton means "global variable." It is not. A global variable is an access pattern; Singleton is a creation-control pattern. The problem with globals is uncontrolled mutation and hidden dependencies. Singleton shares the access problem but solves the "accidentally creating multiple instances" problem. That said, overusing Singleton often reintroduces the same tight coupling that globals cause.

---

## Factory (Factory Method & Abstract Factory)

**The Simple Version:** Instead of building objects yourself, you ask a factory to build them for you based on what you need.

**Think of it like this:** You walk into a bakery and say "I need a birthday cake." You don't mix flour, crack eggs, or preheat the oven — the baker handles all of that. You specify *what* you want; the bakery decides *how* to make it. A Factory Method is one baker who makes different cakes based on your order. An Abstract Factory is a franchise — "European Bakery" makes croissants and baguettes, "Japanese Bakery" makes mochi and melon pan. You pick the franchise, and everything it produces fits together.

**How it actually works:** A Factory Method defines an interface for creating objects but lets subclasses decide which class to instantiate. The calling code says "give me a thing" and the factory returns the right concrete class. An Abstract Factory goes one level higher: it groups related factories together so you can swap entire families of objects at once. The caller depends only on abstractions, never on concrete classes.

**Where the analogy breaks down:** A real bakery can improvise and make custom items. A software factory only produces the types it was programmed to handle. Also, bakeries are stateful (they run out of ingredients) — factories typically are not. The analogy also understates how factories decouple code: the real value is that the caller never imports or references the concrete classes at all.

**Why it matters:** When object creation is complex (many constructor arguments, conditional logic, setup steps), scattering `new ConcreteClass()` calls everywhere makes changes painful. If you later add a new type, you have to hunt down every creation site. A factory centralizes that decision to one place.

**Quick example:**
```python
# Factory Method
class Notification:
    def send(self, message): raise NotImplementedError

class EmailNotification(Notification):
    def send(self, message): return f"Email: {message}"

class SMSNotification(Notification):
    def send(self, message): return f"SMS: {message}"

def create_notification(channel):  # This is the factory
    factories = {"email": EmailNotification, "sms": SMSNotification}
    return factories[channel]()

alert = create_notification("sms")
print(alert.send("Server is down"))  # "SMS: Server is down"
```

**Common confusion:** People confuse Factory with the Builder pattern. Factory is about *which* object to create. Builder is about *how* to construct a complex object step by step. A factory gives you a finished product in one call; a builder lets you assemble it piece by piece.

---

## Observer

**The Simple Version:** Objects subscribe to events on another object, and get notified automatically when something changes.

**Think of it like this:** You follow a news channel on your phone. You don't call the newsroom every five minutes asking "anything new?" Instead, when something happens, the channel pushes a notification to every subscriber. You opted in once, and now updates find you.

**How it actually works:** The "subject" (the thing being watched) maintains a list of "observers" (the watchers). When the subject's state changes, it iterates through the list and calls a predefined method on each observer — usually something like `update()` or `notify()`. Observers can add or remove themselves at any time. The subject doesn't need to know what the observers do with the information.

**Where the analogy breaks down:** Phone notifications are fire-and-forget — the news channel doesn't wait for you to read the notification before sending the next one. In many Observer implementations, notification is synchronous: the subject calls each observer one by one and waits for each to finish. A slow observer blocks everyone. The analogy also hides the memory leak risk: if an observer subscribes but never unsubscribes (and the subject holds a reference to it), the observer can never be garbage collected.

**Why it matters:** Observer decouples the "thing that changes" from the "things that react to the change." Without it, the subject would need to know about every dependent — and you'd edit the subject's code every time you add a new reactor. With Observer, the subject just says "something happened" and doesn't care who's listening.

**Quick example:**
```javascript
class EventEmitter {
  constructor() { this.listeners = {}; }
  on(event, fn) {
    (this.listeners[event] ||= []).push(fn);
  }
  emit(event, data) {
    (this.listeners[event] || []).forEach(fn => fn(data));
  }
}

const store = new EventEmitter();
store.on("priceChange", p => console.log(`Widget A sees $${p}`));
store.on("priceChange", p => console.log(`Widget B sees $${p}`));
store.emit("priceChange", 29.99);
// Widget A sees $29.99
// Widget B sees $29.99
```

**Common confusion:** Observer and Pub/Sub are often used interchangeably, but they are structurally different. In Observer, the subject knows its observers directly (it holds references to them). In Pub/Sub, a message broker sits in the middle — publishers and subscribers never reference each other. Observer is direct; Pub/Sub is mediated.

---

## Strategy

**The Simple Version:** You define a family of interchangeable algorithms and let the caller pick which one to use at runtime.

**Think of it like this:** You're going from your house to the airport. You can drive, take a taxi, ride the subway, or bike. The destination is the same, but the *strategy* for getting there is different — and you pick the one that fits your situation (budget, time, luggage). The trip-planning app doesn't hardcode "always drive." It accepts any transportation strategy.

**How it actually works:** You define an interface (or a function signature) that all strategies share. Each concrete strategy implements that interface differently. The "context" object holds a reference to one strategy and delegates work to it. To change behavior, you swap the strategy — no conditionals, no if/else chains. The context doesn't know or care which strategy it's using.

**Where the analogy breaks down:** Real transportation strategies have wildly different interfaces — buying a subway ticket is nothing like hailing a taxi. In the pattern, all strategies must conform to the *exact same interface*. That's the whole point: they're interchangeable because they look identical from the outside. The analogy also skips the fact that strategies are usually stateless — they receive input, produce output, and don't remember anything.

**Why it matters:** Without Strategy, you end up with a growing pile of `if/elif/else` blocks every time you add a new algorithm. That's fragile, hard to test, and violates the Open/Closed Principle. Strategy lets you add new behavior by adding a new class — without touching existing code.

**Quick example:**
```python
def price_regular(amount):
    return amount  # no discount

def price_member(amount):
    return amount * 0.9  # 10% off

def price_vip(amount):
    return amount * 0.75  # 25% off

def checkout(amount, pricing_strategy):
    return pricing_strategy(amount)

# Swap strategy without changing checkout logic
print(checkout(100, price_regular))  # 100
print(checkout(100, price_vip))      # 75.0
```

**Common confusion:** People overcomplicate Strategy by thinking it requires classes and interfaces. In languages with first-class functions (Python, JavaScript), a strategy can just be a function you pass in. The pattern is about *swappable behavior*, not about class hierarchies.

---

## Adapter

**The Simple Version:** A wrapper that makes an incompatible interface work where a different interface is expected.

**Think of it like this:** You travel from the US to Europe and bring your laptop charger. The plug doesn't fit the wall socket. You buy a travel adapter — it doesn't change the electricity or your charger. It just reshapes the connection so the two sides can work together. The adapter translates between two things that do the same job but speak different "shapes."

**How it actually works:** You have existing code that expects interface A. You have a library or service that provides interface B. The adapter is a thin class (or function) that implements interface A internally by delegating to interface B. The caller thinks it's talking to interface A; the adaptee has no idea it's being adapted. Neither side changes — only the adapter is new code.

**Where the analogy breaks down:** A power adapter is passive — it reshapes the physical plug but doesn't transform the electricity (ignoring voltage converters). A software adapter can do real work: reformatting data, renaming fields, converting units, combining multiple calls into one. It's often more active than a simple plug reshaper. Also, a power adapter is bidirectional by nature, but software adapters are usually one-directional.

**Why it matters:** You can't always modify third-party code or legacy systems. Adapter lets you integrate incompatible components without rewriting either one. It's the key to working with APIs, libraries, and services you don't control.

**Quick example:**
```python
# Old analytics library you can't modify
class OldAnalytics:
    def track_event(self, event_name, event_data):
        return f"Tracked: {event_name} -> {event_data}"

# Your app expects this interface
class AnalyticsAdapter:
    def __init__(self):
        self._old = OldAnalytics()

    def log(self, action, metadata=None):  # your interface
        return self._old.track_event(action, metadata or {})

tracker = AnalyticsAdapter()
print(tracker.log("click", {"button": "signup"}))
# Tracked: click -> {'button': 'signup'}
```

**Common confusion:** Adapter and Decorator look similar because both wrap another object. The difference is intent: Adapter changes the *interface* without adding behavior. Decorator keeps the *same interface* and adds behavior. If you're making something fit where it didn't, that's Adapter. If you're adding features to something that already fits, that's Decorator.

---

## Decorator

**The Simple Version:** A wrapper that adds new behavior to an object without modifying the object itself or its interface.

**Think of it like this:** You have a plain coffee. You add milk — it's still coffee, but now it's coffee with milk. Add whipped cream — still coffee, still drinkable the same way, but with more on top. Each addition wraps the original without replacing it. You can stack as many additions as you want, and the result is still "a coffee you can drink."

**How it actually works:** A decorator implements the same interface as the object it wraps. It holds a reference to the wrapped object and delegates the core work to it, but adds something before or after — logging, caching, authentication checks, data transformation. Because the decorator shares the same interface, the caller doesn't know (or care) whether it's talking to the original or a decorated version. Decorators can be stacked: each one wraps the previous.

**Where the analogy breaks down:** With real coffee, you can't remove the milk after adding it. In software, decorators can be added and removed (by changing which objects wrap which). Also, real-world additions physically merge with the coffee — in software, the decorator and the wrapped object remain separate instances with a clear boundary between them.

**Why it matters:** Subclassing for every combination of features leads to a class explosion. Want logging? Subclass. Want caching? Subclass. Want logging AND caching? Another subclass. Decorator avoids this by letting you compose behaviors at runtime through wrapping.

**Quick example:**
```python
def log_calls(func):
    def wrapper(*args, **kwargs):
        print(f"Calling {func.__name__} with {args}")
        result = func(*args, **kwargs)
        print(f"{func.__name__} returned {result}")
        return result
    return wrapper

@log_calls  # decorator adds logging without touching the function
def add(a, b):
    return a + b

add(3, 5)
# Calling add with (3, 5)
# add returned 8
```

**Common confusion:** Python's `@decorator` syntax and the Decorator design pattern share a name but aren't identical. Python decorators are a language feature that can implement the Decorator pattern, but they can also do things the pattern doesn't cover (like replacing a function entirely). The design pattern is specifically about wrapping an object while preserving its interface.

---

## Pub/Sub (Publish-Subscribe)

**The Simple Version:** Publishers send messages to named channels; subscribers listen on those channels. Neither side knows the other exists.

**Think of it like this:** A community bulletin board at a coffee shop. Anyone can pin a note under a topic ("Free Furniture," "Lost Pets," "Events"). Anyone can check topics they care about. The person posting a "free couch" flyer doesn't know who will read it. The person scanning "Free Furniture" doesn't know who posted. The bulletin board is the middleman — it holds the messages and matches them to interested readers.

**How it actually works:** A message broker (the middleman) manages named topics or channels. Publishers send messages to a topic without knowing who subscribes. Subscribers register interest in a topic without knowing who publishes. When a message arrives on a topic, the broker delivers it to every active subscriber of that topic. Publishers and subscribers are fully decoupled — they only know about the broker and the topic names.

**Where the analogy breaks down:** A real bulletin board is passive — you have to walk up and check it. In Pub/Sub, the broker actively pushes messages to subscribers. Also, a bulletin board has physical space limits and messages persist until removed. In software Pub/Sub, messages might be ephemeral (lost if no one is listening) or persistent (stored in a queue), depending on the implementation. The analogy also hides delivery guarantees: real bulletin boards don't confirm you've read the note.

**Why it matters:** Pub/Sub enables systems to scale independently. A payment service publishes "order.completed" and doesn't care if one service or fifty services react to it. Adding a new subscriber requires zero changes to the publisher. This is the backbone of event-driven architectures and microservices.

**Quick example:**
```javascript
class MessageBroker {
  constructor() { this.topics = {}; }
  subscribe(topic, fn) {
    (this.topics[topic] ||= []).push(fn);
  }
  publish(topic, message) {
    (this.topics[topic] || []).forEach(fn => fn(message));
  }
}

const broker = new MessageBroker();
broker.subscribe("order.completed", msg => console.log(`Invoice: ${msg.id}`));
broker.subscribe("order.completed", msg => console.log(`Ship: ${msg.id}`));
broker.publish("order.completed", { id: "ORD-42" });
// Invoice: ORD-42
// Ship: ORD-42
```

**Common confusion:** Pub/Sub and Observer solve similar problems but at different scales. Observer is in-process — one object directly notifies others. Pub/Sub adds a broker layer and is typically cross-process or cross-service. If you're wiring components inside one application, Observer is simpler. If you're wiring independent services, Pub/Sub is the right tool.

---

## MVC (Model-View-Controller)

**The Simple Version:** Separate your application into three jobs: data (Model), display (View), and decision-making (Controller).

**Think of it like this:** A restaurant. The kitchen (Model) stores ingredients and prepares food — it knows recipes and inventory but has no idea what the dining room looks like. The dining room (View) presents food on plates and shows the menu — it looks nice but doesn't know how to cook. The waiter (Controller) takes your order, tells the kitchen what to make, and brings the result to your table. The waiter connects the two worlds without either side needing to know about the other's internals.

**How it actually works:** The Model holds data and business logic — validation rules, calculations, database interactions. It doesn't know how it's displayed. The View renders data for the user — HTML templates, UI components, console output. It doesn't know where data comes from. The Controller receives user input (HTTP requests, button clicks), calls the appropriate Model methods, and selects the right View to display the result. Information flows: User -> Controller -> Model -> Controller -> View -> User.

**Where the analogy breaks down:** In a restaurant, the waiter is a passive messenger. In software, the Controller often contains routing logic, input validation, authentication checks, and orchestration. It's more active than a waiter. Also, in many modern frameworks (React, Vue), the View is "smart" — it manages its own state and handles user interaction directly, blurring the Controller line. The clean three-way split is an ideal; real implementations get messy.

**Why it matters:** Without separation, you get "spaghetti" code where business logic, display code, and input handling are tangled together. Changing the UI breaks business logic. Testing requires a running UI. MVC lets teams work independently: designers on Views, backend developers on Models, and integration engineers on Controllers.

**Quick example:**
```python
# Model — pure data and logic, no display knowledge
class TodoModel:
    def __init__(self):
        self.tasks = []
    def add(self, task):
        self.tasks.append({"task": task, "done": False})
    def get_all(self):
        return self.tasks

# View — pure display, no data knowledge
def render(tasks):
    for t in tasks:
        status = "x" if t["done"] else " "
        print(f"[{status}] {t['task']}")

# Controller — connects user input to model and view
model = TodoModel()
model.add("Write docs")
model.add("Fix bug")
render(model.get_all())
# [ ] Write docs
# [ ] Fix bug
```

**Common confusion:** People think MVC means "three files." It doesn't. It means three *responsibilities*. A single file can contain all three (bad idea but possible), and each responsibility can span many files (normal in real projects). The pattern is about separation of concerns, not file structure.

---

## Repository Pattern

**The Simple Version:** A layer that sits between your business logic and your data source, making data access look like an in-memory collection.

**Think of it like this:** A librarian. You don't go into the back room, climb the shelves, and retrieve books yourself. You tell the librarian "I need books about Python" and they handle the retrieval — whether the book is on a shelf, in a storage room, or borrowed from another library. From your perspective, you're just asking and receiving. The librarian abstracts away the storage details.

**How it actually works:** The Repository exposes collection-like methods: `find_by_id()`, `find_all()`, `save()`, `delete()`. Internally, it translates these into database queries, API calls, file reads, or whatever the storage mechanism is. Your business logic calls `repo.find_by_id(42)` and gets back a domain object — it doesn't know whether that came from PostgreSQL, MongoDB, a REST API, or a JSON file. To change storage backends, you swap the repository implementation. Business logic stays untouched.

**Where the analogy breaks down:** A librarian has judgment — they can recommend books, handle ambiguity, and make decisions. A repository is mechanical: it executes exactly the queries you ask for. The analogy also misses the transaction complexity: a librarian doesn't worry about rolling back a checkout if your library card is expired, but repositories often participate in transaction management.

**Why it matters:** Without Repository, SQL queries and API calls leak into business logic. Testing requires a real database. Switching from PostgreSQL to DynamoDB means rewriting business logic. Repository isolates data access, making tests fast (swap in a fake repository), migrations safe (change one class), and code focused on the domain, not plumbing.

**Quick example:**
```python
class UserRepository:
    def __init__(self):
        self._store = {}  # could be a database, API, file, etc.

    def save(self, user):
        self._store[user["id"]] = user

    def find_by_id(self, user_id):
        return self._store.get(user_id)

    def find_all(self):
        return list(self._store.values())

repo = UserRepository()
repo.save({"id": 1, "name": "Alice"})
repo.save({"id": 2, "name": "Bob"})
print(repo.find_by_id(1))  # {'id': 1, 'name': 'Alice'}
print(repo.find_all())     # [{'id': 1, ...}, {'id': 2, ...}]
```

**Common confusion:** People confuse Repository with Data Access Object (DAO). They're similar, but DAO is table-oriented (one DAO per table, methods map to SQL operations), while Repository is domain-oriented (one Repository per aggregate root, methods speak the language of the business). A DAO might have `execute_query(sql)`. A Repository would have `find_active_users_in_region(region)`.

---

## Dependency Injection

**The Simple Version:** Instead of a class creating its own dependencies, you hand them in from the outside.

**Think of it like this:** A chef at a restaurant doesn't raise cattle, grow vegetables, or mill flour. Ingredients are *delivered* to the kitchen by suppliers. The chef specifies what they need (fresh salmon, arborio rice); the restaurant management decides which supplier to use. The chef's skill is cooking, not sourcing. If the salmon supplier changes, the chef's recipes don't change — they still receive salmon, just from a different source.

**How it actually works:** Instead of a class calling `new Database()` inside its constructor, the class declares "I need a database" as a constructor parameter (or method parameter, or property). The caller — or a DI container — provides the concrete implementation. The class depends on an abstraction (an interface), not a specific implementation. This inverts the control: the class doesn't decide *which* database to use; that decision is pushed outward.

**Where the analogy breaks down:** A real chef inspects ingredients and might reject bad ones. In DI, the class trusts whatever is injected — there's no built-in quality check. Also, real supply chains are complex with contracts, logistics, and timing. DI is instantaneous: you pass a reference and it's available immediately. The analogy also skips the "container" concept — in many frameworks, a DI container automatically resolves and wires up the entire dependency graph.

**Why it matters:** Without DI, classes are glued to their dependencies. Testing a class means running its real database, real API, real file system. DI lets you inject fakes, mocks, and stubs for testing. It also lets you swap implementations (switch from MySQL to PostgreSQL, from Stripe to PayPal) without rewriting the classes that use them.

**Quick example:**
```python
class OrderService:
    def __init__(self, payment_gateway):  # dependency is injected
        self.payment = payment_gateway

    def place_order(self, amount):
        return self.payment.charge(amount)

class StripeGateway:
    def charge(self, amount): return f"Stripe charged ${amount}"

class PayPalGateway:
    def charge(self, amount): return f"PayPal charged ${amount}"

# Swap payment provider without touching OrderService
service = OrderService(StripeGateway())
print(service.place_order(50))  # Stripe charged $50

service = OrderService(PayPalGateway())
print(service.place_order(50))  # PayPal charged $50
```

**Common confusion:** People think DI requires a framework or container. It doesn't. Passing a dependency through a constructor is DI. Frameworks like Spring, Guice, or ASP.NET's built-in container automate the wiring, but the pattern itself is just "give me what I need instead of making me create it." Manual DI (constructor injection) is perfectly valid and often clearer.

---

## Middleware

**The Simple Version:** A chain of processing steps that a request passes through before (and after) reaching its final destination.

**Think of it like this:** Airport security. Before you board a plane, you pass through a series of checkpoints: ticket verification, ID check, baggage scan, metal detector, sometimes a secondary screening. Each checkpoint has one job. Each can stop you (reject the request) or let you through to the next. You don't skip checkpoints — you go through all of them in order. After your flight, you pass through customs and baggage claim on the way out — the chain works in both directions.

**How it actually works:** A middleware is a function that receives a request, can inspect or modify it, and then either passes it to the next middleware in the chain or short-circuits the chain (returning early, like a 401 Unauthorized response). Middleware is ordered — execution follows the sequence you define. Each middleware can act before the next handler runs (pre-processing) and after it returns (post-processing). Common uses: logging, authentication, rate limiting, error handling, request parsing.

**Where the analogy breaks down:** Airport checkpoints are strictly linear — you can't skip ahead. Some middleware frameworks allow you to apply middleware selectively to specific routes. The analogy also suggests that each checkpoint is independent, but in software, middleware often depends on what previous middleware has added (e.g., an auth middleware expects a body-parsing middleware to have already run). Order matters in ways that airport checkpoints don't exhibit.

**Why it matters:** Without middleware, cross-cutting concerns (logging, auth, error handling) get copy-pasted into every route handler. Middleware lets you define these concerns once and apply them consistently across your entire application. Adding request logging to 50 endpoints means writing one middleware, not editing 50 handlers.

**Quick example:**
```python
def logging_middleware(request, next_handler):
    print(f"-> {request['method']} {request['path']}")
    response = next_handler(request)  # pass to next in chain
    print(f"<- {response['status']}")
    return response

def auth_middleware(request, next_handler):
    if not request.get("token"):
        return {"status": 401, "body": "Unauthorized"}
    return next_handler(request)

def handler(request):
    return {"status": 200, "body": "OK"}

# Chain: logging -> auth -> handler
req = {"method": "GET", "path": "/api/data", "token": "abc123"}
resp = logging_middleware(req, lambda r: auth_middleware(r, handler))
# -> GET /api/data
# <- 200
```

**Common confusion:** People confuse middleware with hooks or event listeners. Middleware is sequential and blocking — each step must finish (or reject) before the next runs. Hooks and event listeners are often asynchronous and non-blocking. Middleware forms a pipeline; hooks form a notification system.

---

## Builder

**The Simple Version:** Construct a complex object step by step, letting you control exactly which parts get included.

**Think of it like this:** Ordering a custom burrito at a build-your-own restaurant. You start with a base (tortilla or bowl), then choose each layer: rice, beans, protein, salsa, cheese, guacamole. You pick exactly what you want and skip what you don't. At the end, the worker wraps it up and hands you a finished burrito. You didn't need to know the recipe — you just made choices one at a time.

**How it actually works:** The Builder provides methods for setting each part of an object — each method returns the builder itself (enabling method chaining). When you're done, you call a `build()` method that validates the configuration and returns the finished object. This separates construction logic from the object itself. The object doesn't need a constructor with fifteen parameters; the builder provides a readable, step-by-step interface for assembling it.

**Where the analogy breaks down:** At a real burrito place, you can't undo a choice after they've added it ("actually, remove the beans"). Builders in code can overwrite previous settings freely. The analogy also hides the validation step: a Builder can enforce rules like "you must specify a protein" or "you can't combine these two options," which a burrito counter usually doesn't.

**Why it matters:** Without Builder, constructing complex objects means either a constructor with many parameters (hard to read, easy to mix up) or a mutable object with many setter calls (no guarantee it's valid until you try to use it). Builder provides a clear, readable construction API and can enforce that the final object is in a valid state.

**Quick example:**
```python
class QueryBuilder:
    def __init__(self):
        self._table = None
        self._conditions = []
        self._limit = None

    def table(self, name):
        self._table = name
        return self  # return self for chaining

    def where(self, condition):
        self._conditions.append(condition)
        return self

    def limit(self, n):
        self._limit = n
        return self

    def build(self):
        sql = f"SELECT * FROM {self._table}"
        if self._conditions:
            sql += " WHERE " + " AND ".join(self._conditions)
        if self._limit:
            sql += f" LIMIT {self._limit}"
        return sql

query = QueryBuilder().table("users").where("age > 18").where("active = true").limit(10).build()
print(query)  # SELECT * FROM users WHERE age > 18 AND active = true LIMIT 10
```

**Common confusion:** People confuse Builder with Factory. Factory decides *which class* to instantiate and returns it in one call. Builder decides *how to configure* a single class through multiple calls. Use Factory when the challenge is "which type?" Use Builder when the challenge is "which options?"

---

## When to Use a Design Pattern (And When Not To)

Design patterns are tools, not goals. Using a pattern to solve a problem it fits is engineering. Using a pattern because you know the name is over-engineering. Here's how to tell the difference for each pattern.

**Singleton**
- You'll know you need it when: Multiple instances would cause real harm — duplicate database connections, conflicting configuration state, racing log writers.
- You'll know you don't need it when: You just want convenient global access. If the reason is "so I don't have to pass it around," use Dependency Injection instead.

**Factory**
- You'll know you need it when: Object creation logic is conditional (if/else based on type), complex (many setup steps), or likely to change (new types added regularly).
- You'll know you don't need it when: You're only ever creating one type and the constructor is simple. A factory with one branch is just indirection.

**Observer**
- You'll know you need it when: One change should trigger reactions in multiple places, and you don't want the source to know about every reactor.
- You'll know you don't need it when: There's only one thing reacting to the change. A direct method call is simpler and easier to debug.

**Strategy**
- You'll know you need it when: You have multiple algorithms for the same task and need to switch between them at runtime (or based on config/user input).
- You'll know you don't need it when: There's only one algorithm and no realistic chance of adding another. A simple function is fine.

**Adapter**
- You'll know you need it when: You're integrating code you can't modify (third-party libraries, legacy systems) with an interface your code expects.
- You'll know you don't need it when: You control both sides and can change one to match the other directly.

**Decorator**
- You'll know you need it when: You need to add behavior (logging, caching, validation) to objects without modifying their code, especially when combinations of behaviors are needed.
- You'll know you don't need it when: There's only one behavior to add and it's permanent. Just put it in the class.

**Pub/Sub**
- You'll know you need it when: Multiple independent services or components need to react to events, especially across process or network boundaries.
- You'll know you don't need it when: Everything runs in one process and a direct function call or Observer would do the job. Pub/Sub adds infrastructure overhead.

**MVC**
- You'll know you need it when: Your application has a user interface and you want to change the UI without rewriting business logic (or vice versa).
- You'll know you don't need it when: You're writing a script, a CLI tool, or a library with no UI. Separating into three layers adds structure you don't need.

**Repository**
- You'll know you need it when: Your business logic is growing complex and you need to test it without hitting a real database, or you might change storage backends.
- You'll know you don't need it when: Your app is a simple CRUD layer with no meaningful business logic. The repository would just proxy to the ORM with no added value.

**Dependency Injection**
- You'll know you need it when: You need to test a class in isolation, or you want to swap implementations without rewriting the class that uses them.
- You'll know you don't need it when: The dependency is a standard library utility (like `math` or `os.path`) that will never change and never needs mocking.

**Middleware**
- You'll know you need it when: You have cross-cutting concerns (auth, logging, error handling) that apply to many request handlers.
- You'll know you don't need it when: Your application has only a few routes and the logic is simple enough to inline. Middleware adds a layer of indirection that can make debugging harder if overused.

**Builder**
- You'll know you need it when: Object construction involves many optional parameters, conditional configuration, or a specific sequence of steps that should be validated.
- You'll know you don't need it when: The object has a simple constructor with few parameters. A Builder for a class with two fields is ceremony for ceremony's sake.

**The general rule:** If you're reaching for a pattern and the resulting code is longer and harder to read than the "naive" version, the pattern isn't helping — it's performing. Patterns should make code *clearer*, not *more impressive*. Start simple, refactor toward a pattern when the pain point appears, and name the pattern when you apply it so future readers understand why.
