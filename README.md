# Application Coordinator Pattern

> **A reference implementation you can learn from, not a package you install.**

This Laravel application demonstrates the **Application Coordinator Pattern**—an architecture that gives your app a single "brain" for orchestrating commands, transactions, events, and results.

## The Problem

Let me be honest: most Laravel applications become architectural nightmares by year two. Controllers balloon to 150+ lines. Service classes call other service classes. Nobody knows where transactions should live or who should dispatch events. You've tried fat controllers, action classes, service layers, full DDD—and somehow ended up more confused than when you started.

I built this pattern because I was tired of fighting Laravel instead of working with it.

## The Solution

The Application Coordinator Pattern introduces a clear, consistent architecture:

```php
// Your controller stays thin
public function store(RegisterRequest $request, UserCoordinator $users)
{
    $result = $users->register(
        email: $request->input('email'),
        name: $request->input('name'),
        password: $request->input('password')
    );

    return match (true) {
        $result instanceof Ok  => response()->json($result->unwrap(), 201),
        $result instanceof Err => response()->json(['error' => $result->unwrapErr()], 422),
    };
}
```

Behind that simple interface:
- ✅ Automatic transaction wrapping
- ✅ Command bus routing
- ✅ Event emission after commit
- ✅ Railway-oriented programming with Result objects
- ✅ Zero duplication across HTTP/CLI/Queue/Tests

## Architecture at a Glance

```
Controller → Domain Coordinator → Application Coordinator → Command Bus → Handler
                                          ↓
                                    Domain Events
                                          ↓
                                    Result (Ok/Err)
```

**Think of it like the human body:**
- **Application Coordinator** → brain (orchestration)
- **Command Bus** → nervous system (routing)
- **Handlers** → muscles (work execution)
- **Domain Events** → hormones (async side effects)
- **Result objects** → sensory feedback (success/failure)

## What's Included

This repository contains a working Laravel application with complete examples of:

### User Domain
- User registration with validation
- Profile updates
- Password changes
- Email verification

### Invoice Domain  
- Invoice creation
- Payment processing
- PDF generation
- Status transitions

### Order Domain
- Order placement
- Inventory management
- Order fulfillment
- Cancellation handling

Each domain demonstrates:
- Multiple commands and handlers
- Cross-domain interactions
- Event chains
- Error handling patterns
- Transaction rollbacks
- Complete test coverage

## Quick Start

```bash
# Clone the repository
git clone https://github.com/juststeveking/application-coordinator-pattern.git
cd application-coordinator-pattern

# Install dependencies
composer install

# Set up your environment
cp .env.example .env
php artisan key:generate

# Run migrations
php artisan migrate

# Run the test suite to see it all in action
php artisan test
```

## Key Concepts

### Commands
Immutable DTOs expressing intent:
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

### Handlers
Pure business logic returning Result objects:
```php
final class RegisterUserHandler
{
    public function handle(RegisterUserCommand $command): Result
    {
        // Business logic here
        return new Ok($user);
    }
}
```

### Application Coordinator
The brain—handles transactions, events, and orchestration:
```php
$result = $coordinator->run(new RegisterUserCommand(...));
```

### Domain Coordinators
Clean, typed APIs for each domain:
```php
$result = $users->register($email, $name, $password);
```

### Result Objects
Explicit success/failure (no exceptions for flow control):
```php
return match (true) {
    $result instanceof Ok  => $result->unwrap(),
    $result instanceof Err => throw new DomainException($result->unwrapErr()),
};
```

## Learning Path

1. **Start with [ARCHITECTURE.md](ARCHITECTURE.md)** - Understand the why and how
2. **Explore `app/Domain/User`** - See a complete domain implementation
3. **Read the tests** - They show the pattern's benefits clearly
4. **Try modifying an example** - Change a handler, add validation
5. **Build your own command** - Follow the pattern in your own project

## This Isn't a Package

This is a **reference implementation**. You're meant to:
- Explore the code
- Understand the patterns
- Copy what you need
- Adapt it to your context

Don't try to extract this into a package. The value is in seeing how the pieces fit together in a real application.

## What This Pattern Avoids

**No dogma.** We're not enforcing:
- ❌ Strict CQRS with event sourcing
- ❌ Full DDD with aggregates and value objects
- ❌ Repository pattern wrapping Eloquent
- ❌ Hexagonal architecture ports and adapters

We take the good ideas and leave the ceremony. This is pragmatic architecture for Laravel developers who want clarity without complexity.

## When to Use This Pattern

✅ **Use it when:**
- Your application has complex workflows
- You need consistency across HTTP/CLI/Queue contexts
- You want explicit success/failure handling
- You're building something that needs to last years
- You value testability and maintainability

❌ **Skip it when:**
- You're building a simple CRUD app
- You have 5 models and basic validation
- The default Laravel structure works fine

Don't over-engineer. This pattern shines when complexity is real, not imagined.

## Contributing

Found an issue? Have a suggestion? Open an issue or PR. This is a learning resource—improvements benefit everyone.

## Philosophy

> "Architecture should make your life easier, not harder. If a pattern fights the framework, you're doing it wrong."

This pattern emerged from building real Laravel applications, not from academic theory. It's opinionated where it needs to be and flexible where it doesn't.

## Questions?

Read the [ARCHITECTURE.md](ARCHITECTURE.md) for comprehensive documentation. Still confused? Open an issue—if you're confused, others probably are too.

## License

MIT License - use it, learn from it, adapt it, share it.

---

Built with ❤️ by [Steve McDougall](https://github.com/JustSteveKing)