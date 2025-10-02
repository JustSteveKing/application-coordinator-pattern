# Architecture Documentation

## Overview

This project uses a **coordinated command architecture** designed for monolithic Laravel applications that need clarity without ceremony.

The system draws inspiration from Domain-Driven Design, Functional Programming, and a simple metaphor: **the human body**.

- **Application Coordinator** → brain of the application
- **Command Bus** → nerve pathways, dispatching intent
- **Handlers** → reflex arcs, performing business logic
- **Domain Events** → hormonal broadcasts, side effects emitted asynchronously
- **Result Object** → explicit success/failure signaling (railway-oriented programming)

This architecture prioritizes **clarity, consistency, testability, and scalability**. Complex workflows remain manageable. Spaghetti controllers become extinct. Logic duplication disappears.

---

## Philosophy: Why This Exists

I built this pattern after years of watching Laravel projects collapse under their own weight. You start with clean controllers. Then requirements get complex. You add a transaction here, an event there, some cache invalidation. Six months later, your controller is 200 lines and nobody wants to touch it.

So you refactor. Create service classes. But then where do transactions live? Who dispatches events? Can services call other services? What happens when you need the same workflow from three different contexts?

**This pattern answers those questions once and consistently.**

The key insight: **orchestration is its own concern and needs a single, predictable home.** That home is the Application Coordinator.

---

## Core Components

| Component | Responsibility | Location |
|-----------|---------------|----------|
| **Command** | Immutable DTO expressing intent | `App\Domain\{Domain}\Commands\` |
| **Handler** | Executes business logic for a Command | `App\Domain\{Domain}\Handlers\` |
| **Command Bus** | Routes Commands to correct Handler | `App\Infrastructure\Bus\` |
| **Application Coordinator** | Orchestrates execution, transactions, events | `App\Infrastructure\Coordinator\` |
| **Domain Coordinator** | Domain-specific workflow API | `App\Domain\{Domain}\Coordinators\` |
| **Domain Event** | Represents a side effect that occurred | `App\Domain\{Domain}\Events\` |
| **Result Object** | Encapsulates success/failure state | Via `juststeveking/result` package |

---

## Architecture Flow

```
┌──────────────┐
│  Controller  │  ← Validates HTTP input
└──────┬───────┘
       │
       ▼
┌──────────────────────┐
│  Domain Coordinator  │  ← Provides clean API
└──────┬───────────────┘
       │
       ▼
┌─────────────────────────┐
│ Application Coordinator │  ← Orchestrates everything
└──────┬──────────────────┘
       │
       ├─► Starts transaction
       │
       ▼
┌──────────────┐
│  Command Bus │  ← Routes command
└──────┬───────┘
       │
       ▼
┌──────────────┐
│   Handler    │  ← Executes business logic
└──────┬───────┘
       │
       ├─► Returns Result (Ok/Err)
       │
       ▼
┌─────────────────────────┐
│ Application Coordinator │
└──────┬──────────────────┘
       │
       ├─► Commits transaction
       ├─► Dispatches events
       │
       ▼
┌──────────────┐
│    Result    │  ← Returns to controller
└──────────────┘
```

---

## The Rules

These aren't suggestions. These are the boundaries that make the pattern work.

### 1. Commands Must Be Immutable DTOs

**Rule:** Commands carry only the data needed for a specific action. No logic. No behavior.

**Naming:** `VerbNounCommand` (e.g., `RegisterUserCommand`, `UpdateInvoiceCommand`)

**Example:**
```php
final class RegisterUserCommand
{
    public function __construct(
        public readonly string $email,
        public readonly string $name,
        public readonly string $password
    ) {}
}
```

**Why:** Commands are messages, not objects. They express intent. Intent shouldn't have behavior.

**Anti-pattern:**
```php
// ❌ Don't do this
final class RegisterUserCommand
{
    public function validate(): bool { ... }
    public function getHashedPassword(): string { ... }
}
```

---

### 2. Each Command Has Exactly One Handler

**Rule:** One-to-one mapping. No command without a handler. No handler serving multiple commands.

**Naming:** `VerbNounHandler` (matches the command name)

**Example:**
```php
final class RegisterUserHandler
{
    public function handle(RegisterUserCommand $command): Result
    {
        if (User::where('email', $command->email)->exists()) {
            return new Err('Email already exists');
        }

        $user = User::create([
            'email' => $command->email,
            'name' => $command->name,
            'password' => bcrypt($command->password),
        ]);

        // Collect events—don't dispatch them
        $user->recordEvent(new UserRegistered($user));

        return new Ok($user);
    }
}
```

**What Handlers Do:**
- ✅ Business logic and validation
- ✅ Database operations (Eloquent is fine)
- ✅ Collect domain events on entities
- ✅ Return Result objects

**What Handlers Don't Do:**
- ❌ Start/commit transactions (Coordinator handles this)
- ❌ Dispatch events directly (Coordinator handles this)
- ❌ Handle HTTP responses (Controller handles this)
- ❌ Call other handlers directly (use Command Bus)

**Why:** Single responsibility. Handlers do work. Coordinators orchestrate. Keep these concerns separate.

---

### 3. Never Call Handlers Directly

**Rule:** All command execution goes through the Command Bus.

**Correct:**
```php
// ✅ Through the bus
$result = $this->bus->dispatch(new RegisterUserCommand(...));
```

**Wrong:**
```php
// ❌ Never do this
$handler = new RegisterUserHandler();
$result = $handler->handle(new RegisterUserCommand(...));
```

**Why:** The bus gives you middleware, logging, monitoring, and a single choke point for cross-cutting concerns. Bypass it and you lose all that.

---

### 4. Application Coordinator Owns Orchestration

**Rule:** Every command runs through the Application Coordinator. Period.

**Responsibilities:**
1. Wrap execution in a database transaction
2. Dispatch command via Command Bus
3. Handle Result return
4. Emit queued domain events after transaction commit
5. Return standardized Result object

**Implementation:**
```php
final class ApplicationCoordinator
{
    public function __construct(
        private readonly CommandBus $bus
    ) {}

    public function run(object $command): Result
    {
        return DB::transaction(function () use ($command) {
            $result = $this->bus->dispatch($command);

            // Early return on failure
            if ($result instanceof Err) {
                return $result;
            }

            // Release events after commit
            $value = $result->unwrap();
            if (method_exists($value, 'releaseEvents')) {
                DB::afterCommit(fn() => 
                    collect($value->releaseEvents())
                        ->each(fn($event) => Event::dispatch($event))
                );
            }

            return $result;
        });
    }
}
```

**Why:** Consistency. Every command gets transaction safety. Every command gets event handling. No variance. No forgotten edge cases.

---

### 5. Domain Coordinators Provide Clean APIs

**Rule:** Controllers don't call Application Coordinator directly. They call Domain Coordinators.

**Structure:**
```php
final class UserCoordinator
{
    public function __construct(
        private readonly ApplicationCoordinator $app
    ) {}

    public function register(string $email, string $name, string $password): Result
    {
        return $this->app->run(
            new RegisterUserCommand($email, $name, $password)
        );
    }

    public function updateProfile(int $userId, array $data): Result
    {
        return $this->app->run(
            new UpdateUserProfileCommand($userId, $data)
        );
    }

    public function changePassword(int $userId, string $oldPassword, string $newPassword): Result
    {
        return $this->app->run(
            new ChangeUserPasswordCommand($userId, $oldPassword, $newPassword)
        );
    }
}
```

**Benefits:**
- Type-safe API for each domain
- Discoverability via IDE autocomplete
- Encapsulation of command creation
- Testable boundary between controller and business logic

**Why:** Your controller shouldn't know about commands. It should talk to a clean domain API. Domain Coordinators are that API.

---

### 6. Result Objects Replace Exceptions for Flow Control

**Rule:** Use `juststeveking/result` package. Return `Ok` for success, `Err` for expected failures.

**Installation:**
```bash
composer require juststeveking/result
```

**Success:**
```php
return new Ok($user);
```

**Failure:**
```php
return new Err('Email already exists');
```

**Unwrapping:**
```php
// In controller
return match (true) {
    $result instanceof Ok  => response()->json($result->unwrap(), 201),
    $result instanceof Err => response()->json(['error' => $result->unwrapErr()], 422),
};
```

**Chaining (Railway-Oriented Programming):**
```php
$result = $users->register($email, $name, $password);

if ($result instanceof Ok) {
    $user = $result->unwrap();
    // Continue with next operation
    $result = $emails->sendWelcomeEmail($user);
}

return $result;
```

**Why:** Exceptions for flow control are expensive, unclear, and easy to forget. Result objects make success/failure explicit, type-safe, and composable.

---

### 7. Domain Events Are Side Effects Only

**Rule:** Events represent "something happened." They trigger side effects. They don't contain core business logic.

**Collection Pattern:**
```php
// In your entity/model
protected array $events = [];

public function recordEvent(object $event): void
{
    $this->events[] = $event;
}

public function releaseEvents(): array
{
    $events = $this->events;
    $this->events = [];
    return $events;
}
```

**In Handler:**
```php
$user = User::create([...]);
$user->recordEvent(new UserRegistered($user));
return new Ok($user);
```

**Event Structure:**
```php
final class UserRegistered
{
    public function __construct(
        public readonly User $user,
        public readonly Carbon $occurredAt = new Carbon(),
    ) {}
}
```

**Listeners:**
```php
final class SendWelcomeEmail
{
    public function handle(UserRegistered $event): void
    {
        Mail::to($event->user->email)
            ->send(new WelcomeEmail($event->user));
    }
}
```

**Why:** Events are collected during execution, released after transaction commit. You can't accidentally dispatch before commit. You can't forget to dispatch. The pattern enforces correctness.

---

### 8. Controllers Are Thin Translators

**Rule:** Controllers validate HTTP input, call Domain Coordinators, translate Results to HTTP responses. Nothing more.

**Correct Controller:**
```php
final class UserController extends Controller
{
    public function store(
        RegisterUserRequest $request,
        UserCoordinator $users
    ): JsonResponse {
        $result = $users->register(
            email: $request->input('email'),
            name: $request->input('name'),
            password: $request->input('password')
        );

        return match (true) {
            $result instanceof Ok  => response()->json(
                $result->unwrap(),
                201
            ),
            $result instanceof Err => response()->json(
                ['error' => $result->unwrapErr()],
                422
            ),
        };
    }
}
```

**What Controllers Do:**
- ✅ HTTP concerns (request/response)
- ✅ Input validation (via FormRequests)
- ✅ Authorization (via policies/gates)
- ✅ Result → HTTP translation

**What Controllers Don't Do:**
- ❌ Business logic
- ❌ Database queries
- ❌ Event dispatching
- ❌ Transaction management

---

### 9. Testing Follows the Boundaries

**Handler Unit Tests:**
```php
public function test_registers_user_successfully(): void
{
    $handler = new RegisterUserHandler();
    
    $result = $handler->handle(new RegisterUserCommand(
        email: 'test@example.com',
        name: 'Test User',
        password: 'password123'
    ));

    $this->assertInstanceOf(Ok::class, $result);
    $this->assertInstanceOf(User::class, $result->unwrap());
}
```

**Coordinator Integration Tests:**
```php
public function test_coordinator_commits_on_success(): void
{
    $result = $this->coordinator->run(new RegisterUserCommand(
        email: 'test@example.com',
        name: 'Test User',
        password: 'password123'
    ));

    $this->assertInstanceOf(Ok::class, $result);
    $this->assertDatabaseHas('users', ['email' => 'test@example.com']);
}
```

**Controller Feature Tests:**
```php
public function test_register_endpoint_returns_created(): void
{
    $response = $this->postJson('/api/users', [
        'email' => 'test@example.com',
        'name' => 'Test User',
        'password' => 'password123',
    ]);

    $response->assertCreated();
}
```

**Event Tests:**
```php
public function test_registration_dispatches_event(): void
{
    Event::fake();

    $this->coordinator->run(new RegisterUserCommand(...));

    Event::assertDispatched(UserRegistered::class);
}
```

---

## Common Patterns

### Cross-Domain Workflows

When a command needs to trigger work in another domain:

```php
final class PlaceOrderHandler
{
    public function __construct(
        private readonly CommandBus $bus
    ) {}

    public function handle(PlaceOrderCommand $command): Result
    {
        $order = Order::create([...]);
        
        // Trigger inventory reservation in another domain
        $inventoryResult = $this->bus->dispatch(
            new ReserveInventoryCommand($order->items)
        );

        if ($inventoryResult instanceof Err) {
            return $inventoryResult; // Propagate failure
        }

        return new Ok($order);
    }
}
```

### Conditional Event Dispatch

```php
$user = User::create([...]);

if ($requiresVerification) {
    $user->recordEvent(new UserRequiresVerification($user));
} else {
    $user->recordEvent(new UserRegistered($user));
}

return new Ok($user);
```

### Enriching Results

```php
return new Ok([
    'user' => $user,
    'token' => $user->createToken('api')->plainTextToken,
]);
```

### Handling External API Failures

```php
try {
    $response = Http::post('https://api.example.com', [...]);
    
    if ($response->failed()) {
        return new Err('Payment gateway error: ' . $response->body());
    }
    
    return new Ok($response->json());
} catch (Exception $e) {
    return new Err('Network error: ' . $e->getMessage());
}
```

---

## Anti-Patterns to Avoid

### ❌ Fat Handlers

```php
// Don't let handlers grow to 200+ lines
// Split into multiple commands if needed
```

### ❌ Handlers Calling Handlers

```php
// ❌ Don't do this
$handler = new SomeOtherHandler();
$result = $handler->handle(...);

// ✅ Do this instead
$result = $this->bus->dispatch(new SomeCommand(...));
```

### ❌ Business Logic in Domain Coordinators

```php
// ❌ Wrong
public function register(...): Result
{
    if (User::where('email', $email)->exists()) {
        return new Err('Email exists');
    }
    return $this->app->run(...);
}

// ✅ Correct - logic stays in handler
public function register(...): Result
{
    return $this->app->run(new RegisterUserCommand(...));
}
```

### ❌ Dispatching Events in Handlers

```php
// ❌ Wrong
Event::dispatch(new UserRegistered($user));

// ✅ Correct
$user->recordEvent(new UserRegistered($user));
```

---

## FAQ

**Q: Isn't this just CQRS?**  
A: Commands are inspired by CQRS, but we're not enforcing strict read/write separation or event sourcing. This is CQRS-lite for Laravel.

**Q: What about the Repository pattern?**  
A: Eloquent is already excellent. Use it directly in handlers. Don't wrap it unless you have a specific reason.

**Q: Can handlers call multiple commands?**  
A: Yes, via the Command Bus. That's cross-domain orchestration.

**Q: What about validation?**  
A: HTTP validation in FormRequests. Business validation in handlers. Return `Err` for business rule violations.

**Q: Do I need Domain Coordinators for simple apps?**  
A: No. For simple apps, call Application Coordinator directly from controllers. Add Domain Coordinators when complexity warrants.

**Q: Can I use this with Livewire/Inertia?**  
A: Absolutely. The pattern works with any Laravel frontend.

**Q: What about queued jobs?**  
A: Jobs can call Domain Coordinators or dispatch commands directly via Command Bus.

---

## Key Takeaways

- **Single Brain:** Application Coordinator centralizes orchestration
- **Explicit Flow:** Commands → Handlers → Result → Events
- **Domain APIs:** Domain Coordinators provide clean, typed interfaces
- **Railway-Oriented:** Result objects ensure predictable success/failure
- **Testable:** Each layer tests independently
- **Scalable:** Complexity grows linearly with business logic, not architecture

---

## Learning Resources

- Explore the example domains in `app/Domain/`
- Read the test suite—it demonstrates the benefits clearly
- Try modifying an existing command
- Add your own command following the pattern

The pattern is straightforward once you see it in action. Start small. Build confidence. Scale naturally.

---

*This architecture emerged from building real Laravel applications. It's pragmatic, not dogmatic. Use what works. Skip what doesn't.*