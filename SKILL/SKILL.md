---
name: laravel-best-practices
description: Laravel code generation skill enforcing best practices and conventions
user-invocable: false
allowed-tools:
  - mcp__laravel-boost__*
  - mcp__lmad__*
  - mcp__jetbrains__reformat_file
  - Read
  - Write
  - Edit
  - Glob
  - Grep
context: fork
agent: Explore
---

## Laravel Best Practices Skill

This skill ensures that all generated code follows Laravel best practices and project conventions.

### Skill Configuration

This skill runs in an **isolated Explore subagent** (`context: fork`) and is restricted to **Laravel-specific tools** only:

**Allowed MCP Tools:**
- `mcp__laravel-boost__*` - All Laravel Boost tools (application-info, database-*, list-routes, tinker, etc.)
- `mcp__lmad__*` - All LMAD API discovery tools (list_api_routes, get_route_details, analyze_endpoint, etc.)
- `mcp__jetbrains__reformat_file` - Laravel Pint code formatting
- Basic file tools: Read, Write, Edit, Glob, Grep

**Benefits:**
- 🚀 **Isolated Context** - Research tasks run in clean Explore agent without conversation history pollution
- 🔧 **Laravel-Focused** - Only Laravel-related tools available, prevents accidental use of unrelated commands
- ⚡ **No Permission Prompts** - Laravel MCP tools pre-approved for seamless workflow

**Key Principles:**

### 1. SOLID Principles

#### 1.1 Single Responsibility Principle (SRP)

A class should have only one responsibility.

**BAD:** Controller doing validation, business logic, DB operations, notifications, and logging

```php
public function update(Request $request): string
{
    // Validation in controller
    $validated = $request->validate([
        'title' => 'required|max:255',
        'events' => 'required|array:date,type'
    ]);

    // Business logic in controller
    foreach ($request->events as $event) {
        $date = $this->carbon->parse($event['date'])->toString();
    }

    // Database operation in controller
    $this->event->updateGeneralEvent($request->validated());

    // Logging in controller
    $this->logger->log('Update event ' . $date);

    // Notification in controller
    Notification::send($users, new EventUpdatedNotification());

    return back();
}
```

**GOOD:** Controller delegates, each layer handles its responsibility

```php
public function update(UpdateRequest $request, Event $event): RedirectResponse
{
    $this->eventService->update($event, $request->validated());

    return back()->with('success', 'Event updated successfully');
}

// EventService coordinates business logic
class EventService
{
    public function __construct(
        private readonly EventRepository $repository,
        private readonly LogService $logService,
        private readonly NotificationService $notificationService
    ) {}

    public function update(Event $event, array $data): Event
    {
        $event = $this->repository->update($event, $data);

        $this->logService->logEventUpdate($event);
        $this->notificationService->notifyEventUpdated($event);

        return $event;
    }
}

// EventRepository handles data access
class EventRepository
{
    public function update(Event $event, array $data): Event
    {
        $event->update($data);
        return $event;
    }
}
```

**Why this is better:**
- Each class has a single responsibility
- Easier to test
- Lower maintenance cost
- Higher reusability

#### 1.2 Open/Closed Principle (OCP)

Classes should be open for extension but closed for modification.

**BAD:** Adding if/else for each new payment type

```php
class PaymentProcessor
{
    public function process(string $type, float $amount): bool
    {
        if ($type === 'stripe') {
            return $this->processStripe($amount);
        } elseif ($type === 'paypal') {
            return $this->processPaypal($amount);
        } elseif ($type === 'razorpay') {
            return $this->processRazorpay($amount);
        }

        throw new Exception('Unsupported payment type');
    }
}
```

**GOOD:** Using interfaces, extendable without modifying existing code

```php
// Payment gateway interface
interface PaymentGateway
{
    public function process(float $amount): PaymentResult;
    public function refund(string $transactionId): RefundResult;
}

// Concrete implementations
class StripeGateway implements PaymentGateway
{
    public function process(float $amount): PaymentResult
    {
        // Stripe implementation
    }

    public function refund(string $transactionId): RefundResult
    {
        // Stripe refund implementation
    }
}

class RazorpayGateway implements PaymentGateway
{
    public function process(float $amount): PaymentResult
    {
        // Razorpay implementation
    }

    public function refund(string $transactionId): RefundResult
    {
        // Razorpay refund implementation
    }
}

// PaymentProcessor works with any gateway
class PaymentProcessor
{
    public function __construct(
        private readonly PaymentGateway $gateway
    ) {}

    public function process(float $amount): PaymentResult
    {
        return $this->gateway->process($amount);
    }
}

// Service Provider binding
// $this->app->bind(PaymentGateway::class, StripeGateway::class);
```

**Why this is better:**
- New payment methods can be added without changing existing code
- Each payment provider is independently testable
- Runtime provider switching via dependency injection

#### 1.3 Liskov Substitution Principle (LSP)

Derived classes should be substitutable for their base classes.

**BAD:** Penguin extends Bird but throws exception for fly()

```php
abstract class Bird
{
    abstract public function fly(): void;
}

class Penguin extends Bird
{
    public function fly(): void
    {
        throw new Exception("Penguins can't fly!");
    }
}

// This will crash at runtime
function makeBirdFly(Bird $bird): void
{
    $bird->fly(); // Exception for Penguin!
}
```

**GOOD:** Proper interface segregation

```php
// Interface for birds that can fly
interface Flyable
{
    public function fly(): void;
}

// Interface for birds that can swim
interface Swimmable
{
    public function swim(): void;
}

// Eagle can fly
class Eagle implements Flyable
{
    public function fly(): void
    {
        // Eagle flight implementation
    }
}

// Penguin can swim but cannot fly
class Penguin implements Swimmable
{
    public function swim(): void
    {
        // Penguin swimming implementation
    }
}

// Now makeBirdFly only accepts Flyable birds
function makeBirdFly(Flyable $bird): void
{
    $bird->fly(); // Safe!
}
```

**Why this is better:**
- Interfaces correctly define behavior
- No runtime surprises
- Type system safety

#### 1.4 Interface Segregation Principle (ISP)

Clients should not depend on interfaces they don't use.

**BAD:** Fat UserRepository with unwanted methods

```php
interface UserRepository
{
    public function find(int $id): ?User;
    public function create(array $data): User;
    public function update(int $id, array $data): User;
    public function delete(int $id): bool;
    public function sendEmail(User $user, string $message): void; // Why here?
    public function logActivity(User $user, string $activity): void; // Why here?
    public function generateReport(array $users): PdfReport; // Why here?
}

// Code that only needs to save users must implement all methods
class SimpleUserRepository implements UserRepository
{
    public function find(int $id): ?User { /* ... */ }
    public function create(array $data): User { /* ... */ }
    public function update(int $id, array $data): User { /* ... */ }
    public function delete(int $id): bool { /* ... */ }

    // Forced to implement these!
    public function sendEmail(User $user, string $message): void
    {
        throw new Exception('Not supported');
    }

    public function logActivity(User $user, string $activity): void
    {
        throw new Exception('Not supported');
    }

    public function generateReport(array $users): PdfReport
    {
        throw new Exception('Not supported');
    }
}
```

**GOOD:** Focused, single-purpose interfaces

```php
// Repository only handles database operations
interface UserRepository
{
    public function find(int $id): ?User;
    public function create(array $data): User;
    public function update(int $id, array $data): User;
    public function delete(int $id): bool;
}

// Notification is a separate interface
interface Notifiable
{
    public function sendEmail(User $user, string $message): void;
    public function sendSms(User $user, string $message): void;
}

// Logging is a separate interface
interface Loggable
{
    public function logActivity(User $user, string $activity): void;
}

// Reporting is a separate interface
interface Reportable
{
    public function generateReport(array $users): PdfReport;
}

// Clients only depend on interfaces they need
class UserService
{
    public function __construct(
        private readonly UserRepository $repository,
        private readonly Notifiable $notifier
    ) {}

    public function registerUser(array $data): User
    {
        $user = $this->repository->create($data);
        $this->notifier->sendEmail($user, 'Welcome!');
        return $user;
    }
}
```

**Why this is better:**
- Each interface serves a single purpose
- Clients depend only on what they need
- Minimizes code changes
- Easier testing

#### 1.5 Dependency Inversion Principle (DIP)

High-level modules should not depend on low-level modules. Both should depend on abstractions.

**BAD:** OrderController directly instantiates concrete classes

```php
class OrderController extends Controller
{
    public function store(Request $request): JsonResponse
    {
        // Direct coupling - tight coupling
        $order = new Order();
        $order->product_id = $request->product_id;
        $order->quantity = $request->quantity;
        $order->save();

        // Direct coupling - tight coupling
        $paymentProcessor = new StripePaymentProcessor();
        $paymentProcessor->process($order->total);

        // Direct coupling - tight coupling
        $emailService = new GmailEmailService();
        $emailService->sendOrderConfirmation($order);

        return response()->json($order, 201);
    }
}
```

**GOOD:** Constructor injection with abstractions

```php
class OrderController extends Controller
{
    public function __construct(
        private readonly OrderService $orderService
    ) {}

    public function store(StoreOrderRequest $request): JsonResponse
    {
        $order = $this->orderService->createOrder($request->validated());

        return response()->json($order, 201);
    }
}

class OrderService
{
    public function __construct(
        private readonly OrderRepository $orderRepository,
        private readonly PaymentGateway $paymentGateway, // Interface!
        private readonly EmailService $emailService // Interface!
    ) {}

    public function createOrder(array $data): Order
    {
        $order = $this->orderRepository->create($data);

        $this->paymentGateway->process($order->total);
        $this->emailService->sendOrderConfirmation($order);

        return $order;
    }
}

// Interfaces
interface PaymentGateway
{
    public function process(float $amount): PaymentResult;
}

interface EmailService
{
    public function sendOrderConfirmation(Order $order): void;
}
```

**Why this is better:**
- Loose coupling
- Easy to test (mocking)
- Swappable implementations at runtime
- Independent development of layers

### 2. Performance & Optimization

#### 2.1 Chunk Data for Heavy Operations

Process large datasets in chunks instead of loading everything into memory.

**BAD:** Loading all users into memory

```php
// Load all 100,000 users into memory
$users = User::all();

foreach ($users as $user) {
    // Process each user
    $this->processUser($user);
}

// Memory usage: ~500MB-1GB
```

**GOOD:** Processing in chunks

```php
// Process 100 users at a time
User::chunk(100, function ($users) {
    foreach ($users as $user) {
        $this->processUser($user);
    }
});

// Memory usage: ~5-10MB (constant)

// Or use lazy collection (Laravel 6+)
User::each(function ($user) {
    $this->processUser($user);
});

// Or use cursor (Laravel 8+)
foreach (User::cursor() as $user) {
    $this->processUser($user);
}
```

**Why this is better:**
- Constant memory usage
- Safe for large datasets
- Minimizes server crash risk

#### 2.2 Prevent N+1 Queries with Eager Loading

Minimize database queries by using eager loading.

**BAD:** N+1 problem - executing 101 queries

```php
// 1 query: get all users
$users = User::all();

foreach ($users as $user) {
    // 1 additional query per user = 100 more queries
    echo $user->profile->name;
    echo $user->posts->count();
}

// Total: 1 + 100 = 101 queries!
```

**GOOD:** Eager loading - only 2 queries

```php
// Eager load profile and posts relationships
$users = User::with('profile', 'posts')->get();

foreach ($users as $user) {
    // No additional queries, data is ready
    echo $user->profile->name;
    echo $user->posts->count();
}

// Total: 2 queries (or 3 for nested)

// Nested eager loading
$users = User::with(['posts.comments', 'profile'])->get();

// Conditional eager loading
$users = User::with(['posts' => function ($query) {
    $query->where('published', true);
}])->get();

// Lazy eager loading (load later if needed)
$users = User::all();
$users->load('profile'); // Load later
```

**Why this is better:**
- Reduced database load
- Faster response times
- Conserved server resources

#### 2.3 Use Collections Over Arrays

Use collection methods instead of manual array operations.

**BAD:** Manual array manipulation

```php
$users = User::all()->toArray(); // Convert collection to array

// Filter active users
$activeUsers = [];
foreach ($users as $user) {
    if ($user['status'] === 'active') {
        $activeUsers[] = $user;
    }
}

// Group by email domain
$grouped = [];
foreach ($activeUsers as $user) {
    $domain = substr(strrchr($user['email'], "@"), 1);
    $grouped[$domain][] = $user;
}

// Sort by name
usort($grouped['gmail.com'], function ($a, $b) {
    return strcmp($a['name'], $b['name']);
});
```

**GOOD:** Fluent collection API

```php
$users = User::all();

// Filter active users
$activeUsers = $users->filter(fn ($user) => $user->status === 'active');

// Group by email domain
$grouped = $activeUsers->groupBy(fn ($user) => Str::after($user->email, '@'));

// Sort by name
$sorted = $grouped->get('gmail.com')->sortBy('name');

// Chain in one line
$result = User::all()
    ->filter(fn ($user) => $user->status === 'active')
    ->groupBy(fn ($user) => Str::after($user->email, '@'))
    ->map(fn ($group) => $group->sortBy('name'))
    ->toArray();

// Collection methods: pluck, map, each, flatten, flip, keys, values, etc.
$names = $users->pluck('name');
$ids = $users->modelKeys();
```

**Why this is better:**
- Higher readability
- Functional programming paradigm
- Chainable
- Immutable operations
- Built-in utility methods

#### 2.4 Query Optimization

Optimize select queries for better performance.

**BAD:** Using SELECT *

```php
// Fetch all columns (too much data)
$users = User::select('*')->get();

// Fetch all records just to count
$count = User::get()->count(); // Loads all users into memory

// Unnecessary queries
$activeCount = User::where('status', 'active')->get()->count();
$inactiveCount = User::where('status', 'inactive')->get()->count();
```

**GOOD:** Optimized queries

```php
// Select only needed columns
$users = User::select(['id', 'name', 'email'])->get();

// Use aggregate functions
$count = User::count(); // Single COUNT query

// Use aggregate functions
$counts = User::query()
    ->selectRaw('status, COUNT(*) as count')
    ->groupBy('status')
    ->pluck('count', 'status');

// Or
$activeCount = User::where('status', 'active')->count();
$inactiveCount = User::where('status', 'inactive')->count();

// Pluck single column
$emails = User::pluck('email'); // ['user1@example.com', 'user2@example.com']

// Value for single value
$firstUserName = User::value('name'); // "John"
```

**Why this is better:**
- Minimizes data transfer
- Reduces memory usage
- Conserves network bandwidth
- Decreases query execution time

### 3. Testing Best Practices

#### 3.1 Use In-Memory SQLite Database

Use in-memory SQLite for faster tests.

**BAD:** Testing with production database

```php
// phpunit.xml - wrong configuration
<php>
    <env name="DB_CONNECTION" value="mysql"/>
    <env name="DB_DATABASE" value="myapp_test"/>
</php>

// Affects real database every time tests run
test('creates user', function () {
    User::create(['name' => 'Test']); // Writes to real MySQL
    $this->assertDatabaseHas('users', ['name' => 'Test']);
});
```

**GOOD:** In-memory SQLite

```php
// phpunit.xml - correct configuration
<php>
    <env name="DB_CONNECTION" value="sqlite"/>
    <env name="DB_DATABASE" value=":memory:"/>
</php>

// Fresh database for each test
uses(RefreshDatabase::class);

test('creates user', function () {
    // SQLite in memory, very fast
    $user = User::factory()->create([
        'name' => 'Test User'
    ]);

    expect($user->name)->toBe('Test User');
    $this->assertDatabaseHas('users', ['name' => 'Test User']);
});
```

**Why this is better:**
- Much faster test execution (10x-100x)
- Clean database for each test
- No production data risk
- Parallel test execution possible

#### 3.2 Use Model Factories and Seeders

Use factories and seeders in tests.

**BAD:** Manual data creation

```php
test('orders can be filtered', function () {
    // Manual data creation - lots of code
    $user = User::create([
        'name' => 'Test User',
        'email' => 'test@example.com',
        'password' => bcrypt('password'),
        'status' => 'active'
    ]);

    $product = Product::create([
        'name' => 'Test Product',
        'price' => 100,
        'stock' => 10
    ]);

    $order1 = Order::create([
        'user_id' => $user->id,
        'product_id' => $product->id,
        'quantity' => 2,
        'status' => 'pending'
    ]);

    // ... more manual data
});
```

**GOOD:** Using factories with relationships

```php
test('orders can be filtered', function () {
    // Automatic data with factory
    $user = User::factory()->active()->create();

    // With relationships
    $orders = Order::factory()
        ->for($user)
        ->count(3)
        ->pending()
        ->create();

    // Nested relationships
    Order::factory()
        ->for(User::factory()->verified())
        ->has(Item::factory()->count(3)->for(
            Product::factory()->published()
        ))
        ->create();

    // Using states
    $completedOrder = Order::factory()->completed()->create();

    $response = $this->getJson('/api/orders?status=pending');

    $response->assertStatus(200)
        ->assertJsonCount(3, 'data');
});

// Factory definition
class OrderFactory extends Factory
{
    protected $model = Order::class;

    public function definition(): array
    {
        return [
            'user_id' => User::factory(),
            'total' => $this->faker->randomFloat(2, 10, 1000),
            'status' => 'pending',
            'created_at' => now(),
        ];
    }

    public function pending(): self
    {
        return $this->state(fn (array $attributes) => [
            'status' => 'pending'
        ]);
    }

    public function completed(): self
    {
        return $this->state(fn (array $attributes) => [
            'status' => 'completed',
            'completed_at' => now(),
        ]);
    }
}
```

**Why this is better:**
- Less code to write
- Consistent test data
- Easy relationship management
- Simple state management
- Automatic random/fake data

#### 3.3 Mock External Services

Mock external service calls in tests.

**BAD:** Real API calls

```php
test('sends welcome email', function () {
    // Connects to real SMTP server!
    $user = User::factory()->create();
    $user->sendWelcomeEmail();
    // How to test email was sent?
});
```

**GOOD:** Mock with fake calls

```php
test('sends welcome email', function () {
    // Fake email
    Notification::fake();

    $user = User::factory()->create();
    $user->sendWelcomeEmail();

    // Assert email was sent
    Notification::assertSentTo(
        $user,
        WelcomeEmail::class
    );
});

test('charges payment', function () {
    // HTTP fake
    Http::fake([
        'api.stripe.com/*' => Http::response(['id' => 'txn_123'], 200),
    ]);

    $result = $this->paymentService->charge(100);

    expect($result['id'])->toBe('txn_123');

    // Assert HTTP call was made
    Http::assertSent(function ($request) {
        return $request->url() === 'https://api.stripe.com/charges' &&
               $request->data()['amount'] === 100;
    });
});

test('creates user in CRM', function () {
    // Mock CRM service
    $this->mock(CrmService::class, function ($mock) {
        $mock->shouldReceive('createCustomer')
            ->once()
            ->with(['name' => 'John'])
            ->andReturn(['crm_id' => 'CRM-123']);
    });

    $user = User::factory()->create(['name' => 'John']);
    expect($user->crm_id)->toBe('CRM-123');
});
```

**Why this is better:**
- Tests run independently
- No external API rate limits
- Faster test execution
- No cost (for paid APIs)
- Deterministic results

#### 3.4 Integration vs Unit Tests

Choose the right test type.

**Unit Test:** Tests individual methods/functions in isolation

```php
// Unit test - isolated
test('calculates discount correctly', function () {
    $calculator = new DiscountCalculator();

    $discount = $calculator->calculate(100, 10); // 10% discount

    expect($discount)->toBe(10.0);
});

test('user is verified if email verified', function () {
    $user = new User(['email_verified_at' => now()]);

    expect($user->isVerified())->toBeTrue();
});
```

**Integration (Feature) Test:** Tests full request lifecycle

```php
// Integration test - full request
test('user can create order', function () {
    // Authentication
    $user = User::factory()->create();
    $this->actingAs($user);

    // Request
    $response = $this->postJson('/api/orders', [
        'product_id' => 1,
        'quantity' => 2
    ]);

    // Assertions
    $response->assertStatus(201)
        ->assertJsonPath('data.product_id', 1)
        ->assertJsonPath('data.quantity', 2);

    // Database
    $this->assertDatabaseHas('orders', [
        'user_id' => $user->id,
        'product_id' => 1,
        'quantity' => 2
    ]);
});
```

### 4. Security

#### 4.1 Mass Assignment Protection

Protect against mass assignment vulnerabilities.

**BAD:** $guarded = [] leaves everything open

```php
class User extends Model
{
    // DANGER: All fields open to mass assignment
    protected $guarded = [];

    // User can send:
    // POST /users { name: "Hacker", is_admin: true, role: "superadmin" }
    // and become admin!
}
```

**GOOD:** Use $fillable whitelist

```php
class User extends Model
{
    // Only these fields can be mass assigned
    protected $fillable = [
        'name',
        'email',
        'password',
    ];

    // Or use $guarded as blacklist (more risky)
    protected $guarded = [
        'id',
        'is_admin',
        'role',
        'email_verified_at',
    ];
}

// Use validated data in controller
public function store(StoreUserRequest $request): JsonResponse
{
    // Safe - only fillable fields are assigned
    $user = User::create($request->validated());

    return response()->json($user, 201);
}
```

**Why this is better:**
- Prevents privilege escalation
- Blocks unexpected data injection
- Explicit data whitelisting

#### 4.2 Environment Variable Rules

Don't read from .env file directly in code.

**BAD:** Using env() in code

```php
class StripeService
{
    public function charge(int $amount): PaymentResult
    {
        $apiKey = env('STRIPE_SECRET_KEY'); // No cache, no config
        $webhookSecret = env('STRIPE_WEBHOOK_SECRET');

        // .env read on every request (performance issue)
        // Config cache won't work
        // Hard to test
    }
}
```

**GOOD:** Access through config

```php
// config/services.php
return [
    'stripe' => [
        'secret_key' => env('STRIPE_SECRET_KEY'),
        'webhook_secret' => env('STRIPE_WEBHOOK_SECRET'),
        'publishable_key' => env('STRIPE_PUBLISHABLE_KEY'),
    ],
];

class StripeService
{
    public function charge(int $amount): PaymentResult
    {
        $apiKey = config('services.stripe.secret_key');
        // Cached, testable, overridable
    }
}

// Override in tests
test('charges with test key', function () {
    Config::set('services.stripe.secret_key', 'test_key');

    $result = $this->stripeService->charge(100);

    // Works with test key
});
```

**Why this is better:**
- Config caching works
- Easy to override in tests
- Centralized configuration
- Type safety (config files)

#### 4.3 FormRequest Validation

Validation and authorization belong in FormRequest.

**BAD:** Validation in controller

```php
class UserController extends Controller
{
    public function store(Request $request): JsonResponse
    {
        // Validation in controller
        $validated = $request->validate([
            'name' => 'required|string|max:255',
            'email' => 'required|email|unique:users',
            'password' => 'required|min:8',
        ]);

        // Authorization in controller
        if (!auth()->user()->can('create', User::class)) {
            return response()->json(['error' => 'Forbidden'], 403);
        }

        $user = User::create($validated);

        return response()->json($user, 201);
    }
}
```

**GOOD:** Separated FormRequest

```php
// StoreUserRequest.php
class StoreUserRequest extends FormRequest
{
    public function authorize(): bool
    {
        // Authorization logic here
        return auth()->user()?->can('create', User::class) ?? false;
    }

    public function rules(): array
    {
        // Validation rules here
        return [
            'name' => 'required|string|max:255',
            'email' => 'required|email|unique:users',
            'password' => 'required|min:8|confirmed',
        ];
    }

    public function messages(): array
    {
        return [
            'email.unique' => 'This email is already registered.',
            'password.confirmed' => 'Passwords do not match.',
        ];
    }
}

// Controller
class UserController extends Controller
{
    public function store(StoreUserRequest $request): JsonResponse
    {
        // Validation and authorization already done
        $user = User::create($request->validated());

        return response()->json($user, 201);
    }
}
```

**Why this is better:**
- Controller stays thin
- Validation is reusable
- Authorization centralized
- Customizable error messages
- Better testability

#### 4.4 Authentication & Authorization Policies

Authorization logic belongs in policy classes.

**BAD:** Authorization logic in controller

```php
class PostController extends Controller
{
    public function update(Request $request, Post $post): JsonResponse
    {
        // Authorization in controller
        if (auth()->id() !== $post->user_id) {
            if (!auth()->user()->is_admin) {
                return response()->json(['error' => 'Forbidden'], 403);
            }
        }

        if ($post->published && !auth()->user()->is_editor) {
            return response()->json(['error' => 'Cannot edit published posts'], 403);
        }

        $post->update($request->validated());

        return response()->json($post);
    }
}
```

**GOOD:** Using policy classes

```php
// PostPolicy.php
class PostPolicy
{
    public function update(User $user, Post $post): bool
    {
        // Own post or admin
        return $user->id === $post->user_id || $user->is_admin;
    }

    public function publish(User $user, Post $post): bool
    {
        // Only editors can publish
        return $user->is_editor;
    }

    public function delete(User $user, Post $post): bool
    {
        // Admin or own post within 24 hours
        return $user->is_admin ||
               ($user->id === $post->user_id && $post->created_at->gt(now()->subHours(24)));
    }
}

// Controller - with policy middleware
class PostController extends Controller
{
    public function __construct()
    {
        // Automatic authorization check
        $this->authorizeResource(Post::class, 'post');
    }

    public function update(UpdatePostRequest $request, Post $post): JsonResponse
    {
        // Policy check already done (via middleware)
        // Or manually: $this->authorize('update', $post);

        $post->update($request->validated());

        return response()->json($post);
    }

    public function publish(Post $post): JsonResponse
    {
        $this->authorize('publish', $post);

        $post->update(['published' => true]);

        return response()->json($post);
    }
}

// In Blade templates
@can('update', $post)
    <button>Edit</button>
@endcan

@cannot('delete', $post)
    <p>Cannot delete</p>
@endcannot
```

**Why this is better:**
- Authorization logic centralized
- Controller stays clean
- Easy to use in Blade
- Reusable across app
- Easy to test

### 5. Reference Tables

#### 5.1 Standard Laravel Tools vs 3rd Party

| Task | Standard Tool | 3rd Party (Avoid) |
|------|--------------|-------------------|
| Authorization | Policies, Gates | Entrust, Sentinel, Spatie Permission |
| API Authentication | Sanctum, Passport | JWT packages, Tymon\JWT |
| Form Validation | FormRequest | Loki, Vue-formable |
| API Resources | JsonResource | Fractal, League\Fractal |
| Templates | Blade | Twig, Volt |
| Asset Compilation | Vite, Mix | Grunt, Gulp, Webpack manual |
| Testing | PHPUnit, Pest, Dusk | Codeception, Behat |
| Database | Eloquent | Doctrine, SQL |
| Development | Sail, Herd | Docker manual, Homestead, Valet |
| Deployment | Forge, Vapor | Deployer, Envoyer, Bash scripts |
| Scheduling | Task Scheduler | Cron jobs, Supervisord |
| Queues | Laravel Queue | Beanstalkd, RabbitMQ manual |
| Notifications | Notification channels | SendGrid API, Mailgun API |
| File Storage | Storage facade | Local file system, S3 API |
| Localization | Lang files | Translation packages |
| Events/Listeners | Event system | Observer pattern manual |

#### 5.2 Helper Functions vs Facades

| Facade | Helper | Preferred |
|--------|--------|-----------|
| `Session::get('key')` | `session('key')` | Helper |
| `Request::get('key')` | `request('key')` | Helper |
| `Response::json($data)` | `response()->json($data)` | Helper |
| `Redirect::back()` | `back()` | Helper |
| `Redirect::route('name')` | `to_route('name')` | Helper |
| `View::make('view')` | `view('view')` | Helper |
| `Config::get('app.name')` | `config('app.name')` | Helper |
| `App::make('class')` | `app('class')` | Helper |
| `App::environment()` | `app()->environment()` | Helper |
| `App::path()` | `app_path()` | Helper |
| `Auth::check()` | `auth()->check()` | Helper |
| `Auth::user()` | `auth()->user()` | Helper |
| `Auth::id()` | `auth()->id()` | Helper |
| `Cache::get('key')` | `cache('key')` | Helper |
| `Cache::put('key', $val)` | `cache(['key' => $val])` | Helper |
| `DB::transaction(...)` | `DB::transaction(...)` | Facade |
| `Hash::make($pass)` | `Hash::make($pass)` | Facade |
| `Crypt::encrypt($val)` | `Crypt::encrypt($val)` | Facade |
| `Storage::get()` | `Storage::get()` | Facade |
| `Log::info()` | `info()` | Helper |
| `Logger::info()` | `logger()->info()` | Helper |

#### 5.3 Naming Conventions (Good vs Bad)

| Type | Good | Bad |
|------|------|-----|
| **Controller** | `ArticleController` | `ArticlesController`, `articlecontroller` |
| **Model** | `User`, `Article`, `OrderItem` | `Users`, `Articles`, `order_items` |
| **Table** | `users`, `article_comments`, `order_items` | `user`, `articleComment`, `OrderItem` |
| **Migration** | `2024_01_01_000000_create_users_table` | `create_users_table`, `users` |
| **Foreign Key** | `user_id`, `article_id`, `order_item_id` | `User_id`, `userId`, `id_article` |
| **Primary Key** | `id` | `custom_id`, `user_id` |
| **Pivot Table** | `article_user`, `role_user` | `user_article`, `articles_users` |
| **Route URL** | `/articles/1`, `/users/5` | `/article/1`, `/User/5` |
| **Route Name** | `users.show_active`, `articles.index` | `users.show-active`, `showActiveUsers` |
| **Method** | `getAllUsers()`, `createUser()` | `get_all_users()`, `CreateUser()` |
| **Variable** | `$activeUsers`, `$totalAmount` | `$ActiveUsers`, `$total_amount`, `$data` |
| **Collection** | `$users` (plural) | `$user`, `$data`, `$items` |
| **Object** | `$user` (singular) | `$users`, `$obj`, `$item` |
| **View** | `show-profile.blade.php`, `dashboard/index.blade.php` | `showProfile.blade.php`, `show_profile.blade.php` |
| **Config File** | `google_calendar.php`, `services.php` | `GoogleCalendar.php`, `google-calendar.php` |
| **Trait** | `Notifiable`, `HasRoles`, `Filterable` | `NotificationTrait`, `RolesTrait`, `filterable` |
| **Interface** | `PaymentGateway`, `Authenticatable`, `Cacheable` | `IPayment`, `PaymentInterface`, `ICache` |
| **Enum** | `UserStatus`, `OrderStatus`, `FavoritePerson`, `BestLake`, `Monthly` | `UserStatuses`, `OrderState`, `favorite_person`, `BEST_MONTH` |
| **FormRequest** | `UpdateUserRequest`, `StoreArticleRequest` | `UserRequest`, `ArticleFormRequest`, `UserFormRequest` |
| **Resource** | `UserResource`, `ArticleCollection` | `UsersResource`, `ArticleJson`, `UserJsonResource` |
| **Seeder** | `UserSeeder`, `PermissionSeeder` | `UsersSeeder`, `PermissionTableSeeder` |
| **Factory** | `UserFactory` | `UserFactory`, `UsersFactory` |
| **Middleware** | `CheckUserRole`, `LogRequests` | `checkuserrole`, `log_requests` |
| **Event** | `OrderPlaced`, `UserRegistered` | `orderPlaced`, `user_registered_event` |
| **Listener** | `SendOrderEmail`, `NotifyAdmin` | `send_order_email`, `NotifyAdminListener` |
| **Job** | `ProcessPayment`, `SendNewsletter` | `process_payment_job`, `NewsletterJob` |
| **Command** | `send:emails`, `cache:clear` | `sendEmails`, `CacheClear` |
| **Service** | `UserService`, `PaymentService` | `UserManager`, `PaymentManager`, `PaymentHelper` |
| **Repository** | `UserRepository`, `OrderRepository` | `UserRepo`, `UsersRepository` |
| **Scope** | `Active`, `Published`, `Verified` | `activeUsers`, `isPublished`, `verifiedUsers` |
| **Constant** | `MAX_LOGIN_ATTEMPTS`, `DEFAULT_PAGE_SIZE` | `max_login_attempts`, `MAXATTEMPTS` |

### 6. Enhanced Code Examples

#### 6.1 Fat Models, Skinny Controllers

**BAD:** Complex query logic in controller

```php
class UserController extends Controller
{
    public function index(): JsonResponse
    {
        // Complex query logic in controller
        $users = User::select('users.*')
            ->join('profiles', 'users.id', '=', 'profiles.user_id')
            ->where('profiles.verified', true)
            ->where('users.status', 'active')
            ->where('users.created_at', '>=', now()->subMonth())
            ->with(['posts' => function ($q) {
                $q->where('published', true)
                  ->where('created_at', '>=', now()->subWeek());
            }])
            ->withCount(['comments', 'likes'])
            ->orderBy('users.created_at', 'desc')
            ->get();

        return response()->json($users);
    }
}
```

**GOOD:** Model scope with descriptive name

```php
// User Model
class User extends Model
{
    // Active users scope
    public function scopeActive($query)
    {
        return $query->where('status', 'active');
    }

    // Recently created scope
    public function scopeRecent($query)
    {
        return $query->where('created_at', '>=', now()->subMonth());
    }

    // With verified profile scope
    public function scopeWithVerifiedProfile($query)
    {
        return $query->whereHas('profile', function ($q) {
            $q->where('verified', true);
        });
    }

    // Load recent published posts
    public function scopeWithRecentPosts($query)
    {
        return $query->with(['posts' => function ($q) {
            $q->published()->recent();
        }]);
    }

    // With engagement counts
    public function scopeWithEngagementCounts($query)
    {
        return $query->withCount(['comments', 'likes']);
    }

    // Comprehensive active users query
    public function scopeActiveWithEngagement($query)
    {
        return $query->active()
            ->recent()
            ->withVerifiedProfile()
            ->withRecentPosts()
            ->withEngagementCounts()
            ->latest();
    }
}

// Controller - clean and readable
class UserController extends Controller
{
    public function index(): JsonResponse
    {
        $users = User::activeWithEngagement()->get();

        return response()->json($users);
    }
}
```

#### 6.2 DRY Principle

**BAD:** Repeated query conditions

```php
class ReportService
{
    public function getDailySales(): Collection
    {
        return Order::where('status', 'completed')
            ->where('payment_status', 'paid')
            ->whereNotNull('paid_at')
            ->whereBetween('created_at', [now()->today(), now()->tomorrow()])
            ->get();
    }

    public function getWeeklySales(): Collection
    {
        return Order::where('status', 'completed')
            ->where('payment_status', 'paid')
            ->whereNotNull('paid_at')
            ->whereBetween('created_at', [now()->startOfWeek(), now()->endOfWeek()])
            ->get();
    }

    public function getMonthlySales(): Collection
    {
        return Order::where('status', 'completed')
            ->where('payment_status', 'paid')
            ->whereNotNull('paid_at')
            ->whereBetween('created_at', [now()->startOfMonth(), now()->endOfMonth()])
            ->get();
    }
}
```

**GOOD:** Reusable scope

```php
// Order Model
class Order extends Model
{
    public function scopeCompleted($query)
    {
        return $query->where('status', 'completed')
            ->where('payment_status', 'paid')
            ->whereNotNull('paid_at');
    }

    public function scopeForPeriod($query, Carbon $start, Carbon $end)
    {
        return $query->whereBetween('created_at', [$start, $end]);
    }
}

// ReportService - DRY
class ReportService
{
    public function getDailySales(): Collection
    {
        return Order::completed()
            ->forPeriod(now()->today(), now()->tomorrow())
            ->get();
    }

    public function getWeeklySales(): Collection
    {
        return Order::completed()
            ->forPeriod(now()->startOfWeek(), now()->endOfWeek())
            ->get();
    }

    public function getMonthlySales(): Collection
    {
        return Order::completed()
            ->forPeriod(now()->startOfMonth(), now()->endOfMonth())
            ->get();
    }

    public function getCustomSales(Carbon $start, Carbon $end): Collection
    {
        return Order::completed()
            ->forPeriod($start, $end)
            ->get();
    }
}
```

### 7. Project Structure: Service-Repository Pattern

This project uses a layered architecture with Controller → Service → Repository → Model flow.

#### 7.1 Directory Structure

```
app/
├── Http/
│   ├── Controllers/
│   │   ├── Admin/                    # Admin controllers
│   │   │   └── CategoryController.php
│   ├── Requests/
│   │   └── Admin/
│   │       └── Category/
│   │           ├── StoreRequest.php  # Validation + authorization
│   │           └── UpdateRequest.php
│   └── Resources/
│       └── Admin/
│           └── CategoryResource.php  # API response transformation
├── Models/
│   └── Category.php                  # Eloquent model with relationships
├── Repositories/
│   └── Admin/
│       └── CategoryRepository.php    # Data access layer
├── Services/
│   └── Admin/
│       └── CategoryService.php       # Business logic layer
└── Traits/
    ├── Filterable.php                # Reusable filtering logic
    └── Translatable.php              # Multilingual support
```

#### 7.2 Complete Example: Category CRUD

**Model** (`app/Models/Category.php`)
```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\HasMany;
use Illuminate\Database\Eloquent\Relations\BelongsTo;
use Illuminate\Database\Eloquent\SoftDeletes;

class Category extends Model
{
    use HasFactory, SoftDeletes;

    protected $fillable = [
        'parent_id',
        'order',
        'is_active',
    ];

    protected $casts = [
        'is_active' => 'boolean',
        'order' => 'integer',
    ];

    public function parent(): BelongsTo
    {
        return $this->belongsTo(Category::class, 'parent_id');
    }

    public function children(): HasMany
    {
        return $this->hasMany(Category::class, 'parent_id');
    }

    public function translations(): HasMany
    {
        return $this->hasMany(CategoryTranslation::class);
    }

    public function translation(): HasMany
    {
        return $this->translations()->current();
    }

    public function scopeActive($query)
    {
        return $query->where('is_active', true);
    }

    public function scopeOrdered($query)
    {
        return $query->orderBy('order');
    }
}
```

**Repository** (`app/Repositories/Admin/CategoryRepository.php`)
```php
<?php

namespace App\Repositories\Admin;

use App\Models\Category;
use App\Traits\Filterable;
use Illuminate\Contracts\Pagination\LengthAwarePaginator;
use Illuminate\Database\Eloquent\Collection;

class CategoryRepository
{
    use Filterable;

    public function __construct(
        protected readonly Category $category
    ) {}

    public function all(): Collection
    {
        return $this->category->newQuery()
            ->with('translation')
            ->active()
            ->ordered()
            ->get();
    }

    public function paginate(array $filters = []): LengthAwarePaginator
    {
        $filters = array_merge([
            'searchable' => ['name'],
            'sortable' => ['order', 'created_at', 'id'],
            'filterable' => ['parent_id', 'is_active'],
        ], $filters);

        return $this->filter(
            $this->category->newQuery()->with(['parent', 'translation']),
            $filters
        );
    }

    public function find(string $id): Category
    {
        return $this->category->newQuery()
            ->with(['translations', 'parent', 'children'])
            ->findOrFail($id);
    }

    public function store(array $data): Category
    {
        return $this->category->create($data);
    }

    public function update(array $data, Category $category): Category
    {
        $category->update($data);
        return $category;
    }

    public function destroy(Category $category): bool
    {
        return $category->delete();
    }
}
```

**Service (app/Services/Admin/CategoryService.php)**
```php
<?php

namespace App\Services\Admin;

use App\Models\Category;
use App\Repositories\Admin\CategoryRepository;
use App\Repositories\Admin\CategoryTranslationRepository;
use App\Http\Resources\Admin\CategoryResource;
use Illuminate\Support\Facades\DB;

class CategoryService
{
    public function __construct(
        protected readonly CategoryRepository $categoryRepository,
        protected readonly CategoryTranslationRepository $translationRepository
    ) {}

    public function all(): Collection
    {
        return $this->categoryRepository->all();
    }

    public function paginate(array $filters = []): LengthAwarePaginator
    {
        return $this->categoryRepository->paginate($filters);
    }

    public function find(string $id): CategoryResource
    {
        return new CategoryResource(
            $this->categoryRepository->find($id)
        );
    }

    public function store(array $data): CategoryResource
    {
        return DB::transaction(function () use ($data) {
            $translations = $data['translations'] ?? [];
            unset($data['translations']);

            $category = $this->categoryRepository->store($data);

            foreach ($translations as $languageId => $translation) {
                $this->translationRepository->store([
                    'category_id' => $category->id,
                    'language_id' => $languageId,
                    ...$translation,
                ]);
            }

            return new CategoryResource($category->fresh(['translations']));
        });
    }

    public function update(array $data, Category $category): CategoryResource
    {
        return DB::transaction(function () use ($data, $category) {
            $translations = $data['translations'] ?? [];
            unset($data['translations']);

            $category = $this->categoryRepository->update($data, $category);

            foreach ($translations as $languageId => $translation) {
                $this->translationRepository->updateOrCreate(
                    [
                        'category_id' => $category->id,
                        'language_id' => $languageId,
                    ],
                    $translation
                );
            }

            return new CategoryResource($category->fresh(['translations']));
        });
    }

    public function destroy(Category $category): bool
    {
        return $this->categoryRepository->destroy($category);
    }
}
```

**Controller (app/Http/Controllers/Admin/CategoryController.php)**
```php
<?php

namespace App\Http\Controllers\Admin;

use App\Http\Controllers\Controller;
use App\Http\Requests\Admin\Category\StoreRequest;
use App\Http\Requests\Admin\Category\UpdateRequest;
use App\Models\Category;
use App\Services\Admin\CategoryService;
use Illuminate\Http\JsonResponse;
use Illuminate\Http\Resources\Json\AnonymousResourceCollection;

class CategoryController extends Controller
{
    public function __construct(
        protected readonly CategoryService $service
    ) {}

    public function index(): AnonymousResourceCollection
    {
        return CategoryResource::collection($this->service->all());
    }

    public function paginate(): JsonResponse
    {
        return response()->json($this->service->paginate(request()->all()));
    }

    public function store(StoreRequest $request): JsonResponse
    {
        return response()->json($this->service->store($request->validated()), 201);
    }

    public function show(Category $category): JsonResponse
    {
        return response()->json($this->service->find($category->id));
    }

    public function update(UpdateRequest $request, Category $category): JsonResponse
    {
        return response()->json($this->service->update($request->validated(), $category));
    }

    public function destroy(Category $category): JsonResponse
    {
        return response()->json(['deleted' => $this->service->destroy($category)]);
    }
}
```

**FormRequest (app/Http/Requests/Admin/Category/StoreRequest.php)**
```php
<?php

namespace App\Http\Requests\Admin\Category;

use Illuminate\Foundation\Http\FormRequest;
use Illuminate\Contracts\Validation\Validator;
use Illuminate\Http\Exceptions\HttpResponseException;

class StoreRequest extends FormRequest
{
    public function authorize(): bool
    {
        return auth('admin')->check();
    }

    public function rules(): array
    {
        return [
            'parent_id' => ['nullable', 'uuid', 'exists:categories,id'],
            'order' => ['required', 'integer', 'min:0', 'max:255'],
            'is_active' => ['required', 'boolean'],
            'translations' => ['required', 'array', 'min:1'],
            'translations.*.language_id' => ['required', 'uuid', 'exists:languages,id'],
            'translations.*.name' => ['required', 'string', 'max:255'],
            'translations.*.slug' => ['required', 'string', 'max:255', 'unique:category_translations,slug'],
            'translations.*.description' => ['nullable', 'string'],
        ];
    }

    public function messages(): array
    {
        return trans('category/request.messages');
    }

    public function attributes(): array
    {
        return trans('category/request.attributes');
    }

    protected function failedValidation(Validator $validator)
    {
        throw new HttpResponseException(
            response()->json([
                'message' => 'Validation failed',
                'errors' => $validator->errors(),
            ], 422)
        );
    }
}
```

**Resource (app/Http/Resources/Admin/CategoryResource.php)**
```php
<?php

namespace App\Http\Resources\Admin;

use Illuminate\Http\Request;
use Illuminate\Http\Resources\Json\JsonResource;

class CategoryResource extends JsonResource
{
    public function toArray(Request $request): array
    {
        return [
            'id' => $this->id,
            'parent_id' => $this->parent_id,
            'order' => $this->order,
            'is_active' => $this->is_active,
            'translation' => new CategoryTranslationResource($this->whenLoaded('translation')),
            'translations' => CategoryTranslationResource::collection($this->whenLoaded('translations')),
            'parent' => new CategoryResource($this->whenLoaded('parent')),
            'children' => CategoryResource::collection($this->whenLoaded('children')),
            'created_at' => $this->created_at->diffForHumans(),
            'updated_at' => $this->updated_at->diffForHumans(),
        ];
    }
}
```

**Traits (app/Traits/Filterable.php)**
```php
<?php

namespace App\Traits;

use Illuminate\Contracts\Pagination\LengthAwarePaginator;
use Illuminate\Database\Eloquent\Builder;

trait Filterable
{
    public function filter(Builder $query, array $filters): LengthAwarePaginator
    {
        $searchable = $filters['searchable'] ?? [];
        $sortable = $filters['sortable'] ?? [];
        $filterable = $filters['filterable'] ?? [];

        // Search
        if (!empty($filters['search']) && !empty($searchable)) {
            $query->where(function ($q) use ($filters, $searchable) {
                foreach ($searchable as $field) {
                    $q->orWhere($field, 'like', '%' . $filters['search'] . '%');
                }
            });
        }

        // Filter by fields
        foreach ($filterable as $field) {
            if (isset($filters[$field])) {
                $query->where($field, $filters[$field]);
            }
        }

        // Sort
        $sortBy = $filters['sort_by'] ?? 'created_at';
        $sortOrder = $filters['sort_order'] ?? 'desc';

        if (in_array($sortBy, $sortable)) {
            $query->orderBy($sortBy, $sortOrder);
        }

        // Paginate
        $perPage = $filters['per_page'] ?? 15;

        return $query->paginate($perPage);
    }
}
```

#### 7.3 Key Architectural Decisions

1. **UUID Primary Keys**: Using `HasUuids` trait for all models
2. **Multilingual Support**: `Translatable` trait with translation models
3. **Centralized Filtering**: `Filterable` trait across all repositories
4. **Domain Organization**: Separate Admin folders for controllers, services, repositories
5. **Resource Transformation**: Consistent use of JsonResource for API responses
6. **Transaction Management**: Services wrap multi-step operations in transactions

#### 7.4 Naming Conventions Used

| Component | Convention | Example |
|-----------|------------|---------|
| Controllers | Singular, PascalCase | `CategoryController` |
| Services | Singular, PascalCase | `CategoryService` |
| Repositories | Singular, PascalCase | `CategoryRepository` |
| Models | Singular, PascalCase | `Category` |
| Requests | PascalCase with context | `Category\StoreRequest` |
| Resources | PascalCase | `CategoryResource` |
| Directories | PascalCase | `Admin`, `Services` |
| Database tables | Plural, snake_case | `categories` |

### 8. Alternative Architecture Patterns

#### 8.1 Action Classes (Laravel 12)

Action classes are single-purpose classes that handle one specific task. They are an alternative to the Service-Repository pattern for simpler operations.

**BAD:** Complex logic in controller

```php
class CategoryController extends Controller
{
    public function store(StoreRequest $request): JsonResponse
    {
        // Too much logic in controller
        DB::transaction(function () use ($request) {
            $category = Category::create($request->validated());

            foreach ($request->translations as $languageId => $translation) {
                $category->translations()->create([
                    'language_id' => $languageId,
                    ...$translation,
                ]);
            }

            Cache::forget('categories.tree');
            event(new CategoryCreated($category));
        });

        return response()->json($category, 201);
    }
}
```

**GOOD:** Single action class

```php
// app/Actions/CreateCategory.php
class CreateCategory
{
    public function execute(array $data): Category
    {
        return DB::transaction(function () use ($data) {
            $translations = $data['translations'] ?? [];
            unset($data['translations']);

            $category = Category::create($data);

            foreach ($translations as $languageId => $translation) {
                $category->translations()->create([
                    'language_id' => $languageId,
                    ...$translation,
                ]);
            }

            Cache::forget('categories.tree');
            event(new CategoryCreated($category));

            return $category;
        });
    }
}

// Usage in controller
class CategoryController extends Controller
{
    public function store(StoreRequest $request): JsonResponse
    {
        $category = app(CreateCategory::class)->execute($request->validated());

        return response()->json($category, 201);
    }
}
```

**When to use Action Classes:**
- Single, self-contained operations
- One-time business logic
- Simple CRUD operations
- When you don't need full Service-Repository layer

**When to use Service-Repository:**
- Complex business logic with multiple operations
- Reusable data access patterns
- Domain-driven design
- Large-scale applications

#### 8.2 Query Objects

Query objects encapsulate complex query logic into reusable classes.

**BAD:** Repeated query logic

```php
class UserController extends Controller
{
    public function index(): JsonResponse
    {
        // Repeated in multiple methods
        $users = User::where('status', 'active')
            ->whereHas('profile', fn($q) => $q->where('verified', true))
            ->has('posts')
            ->with(['profile', 'posts' => fn($q) => $q->latest()->limit(5)])
            ->get();

        return response()->json($users);
    }

    public function active(): JsonResponse
    {
        // Same query repeated
        $users = User::where('status', 'active')
            ->whereHas('profile', fn($q) => $q->where('verified', true))
            ->has('posts')
            ->with(['profile', 'posts' => fn($q) => $q->latest()->limit(5)])
            ->get();

        return response()->json($users);
    }
}
```

**GOOD:** Reusable query object

```php
// app/Queries/ActiveUsersQuery.php
class ActiveUsersQuery
{
    public function fetch(): Collection
    {
        return User::where('status', 'active')
            ->whereHas('profile', fn($q) => $q->where('verified', true))
            ->has('posts')
            ->with(['profile', 'posts' => fn($q) => $q->latest()->limit(5)])
            ->get();
    }

    public function paginate(int $perPage = 25): LengthAwarePaginator
    {
        return User::where('status', 'active')
            ->whereHas('profile', fn($q) => $q->where('verified', true))
            ->has('posts')
            ->with(['profile', 'posts' => fn($q) => $q->latest()->limit(5)])
            ->paginate($perPage);
    }
}

// Usage in controller
class UserController extends Controller
{
    public function index(): JsonResponse
    {
        $users = app(ActiveUsersQuery::class)->fetch();

        return response()->json($users);
    }

    public function paginated(): JsonResponse
    {
        $users = app(ActiveUsersQuery::class)->paginate(50);

        return response()->json($users);
    }
}
```

#### 8.3 Query Pipes (Laravel 12)

Query pipes allow you to pipe query builders through reusable transformations.

**BAD:** Repeated pagination logic

```php
class UserController extends Controller
{
    public function index(): JsonResponse
    {
        $query = User::query()->active();

        // Repeated in multiple methods
        $sortBy = request('sort_by', 'created_at');
        $sortDirection = request('sort_direction', 'desc');
        $perPage = request('per_page', 25);

        return response()->json(
            $query->orderBy($sortBy, $sortDirection)
                ->paginate($perPage, pageName: 'p')
        );
    }

    public function verified(): JsonResponse
    {
        $query = User::query()->verified();

        // Same pagination logic repeated
        $sortBy = request('sort_by', 'created_at');
        $sortDirection = request('sort_direction', 'desc');
        $perPage = request('per_page', 25);

        return response()->json(
            $query->orderBy($sortBy, $sortDirection)
                ->paginate($perPage, pageName: 'p')
        );
    }
}
```

**GOOD:** Shared pagination pipe

```php
// app/Scopes/Paginate.php
class Paginate
{
    public function __construct(
        private readonly string $sortBy = 'created_at',
        private readonly string $sortDirection = 'desc',
        private readonly int $perPage = 25,
    ) {}

    public function __invoke(Builder $query): LengthAwarePaginator
    {
        return $query->orderBy($this->sortBy, $this->sortDirection)
            ->paginate($this->perPage, pageName: 'p');
    }
}

// Usage in controller
class UserController extends Controller
{
    public function index(): JsonResponse
    {
        $users = User::query()
            ->active()
            ->pipe(new Paginate('name', 'asc', 50));

        return response()->json($users);
    }

    public function verified(): JsonResponse
    {
        $users = User::query()
            ->verified()
            ->pipe(new Paginate('created_at', 'desc', 25));

        return response()->json($users);
    }
}
```

**Benefits of Query Pipes:**
- Reusable query transformations
- Composable query logic
- Type-safe parameters
- Clear intent

### 9. Architecture Testing with Pest 4

Pest 4 provides powerful architectural testing to enforce code quality standards.

#### 9.1 Basic Architecture Tests

```php
// tests/ArchTest.php
arch()
    ->expect('App')
    ->toUseStrictTypes()
    ->not->toUse(['die', 'dd', 'dump']);

arch()
    ->expect('App\Models')
    ->toBeClasses()
    ->toExtend('Illuminate\Database\Eloquent\Model')
    ->toOnlyBeUsedIn('App\Repositories', 'App\Services')
    ->ignoring('App\Models\User');

arch()
    ->expect('App\Services')
    ->toBeClasses()
    ->toOnlyBeUsedIn('App\Http\Controllers');

arch()
    ->expect('App\*\Traits')
    ->toBeTraits();
```

#### 9.2 Layer Constraints

```php
// Controllers should not use other controllers
arch()
    ->expect('App\Http\Controllers')
    ->not->toUse('App\Http\Controllers');

// Services should only be used by controllers and other services
arch()
    ->expect('App\Services')
    ->toOnlyBeUsedIn('App\Http\Controllers', 'App\Services');

// Repositories should only be used by services
arch()
    ->expect('App\Repositories')
    ->toOnlyBeUsedIn('App\Services');

// Models should not use services or repositories
arch()
    ->expect('App\Models')
    ->not->toUse('App\Services', 'App\Repositories');
```

#### 9.3 Documentation and Quality

```php
// Ensure all public methods are documented
arch()
    ->expect('App\Services')
    ->toHaveMethodsDocumented()
    ->toHavePropertiesDocumented();

// Use strict equality (===)
arch()
    ->expect('App')
    ->toUseStrictEquality();

// Limit file size
arch()
    ->expect('App\Http\Controllers')
    ->toHaveLineCountLessThan(300);

// Ensure classes are final unless intended for inheritance
arch()
    ->expect('App\Http\Controllers')
    ->toBeFinal();

// Ensure enums are used instead of string constants
arch()
    ->expect('App')
    ->toUseEnums();
```

#### 9.4 Presets

```php
// Use built-in PHP preset
arch()->preset()->php();

// Use security preset (ignore specific functions)
arch()->preset()->security()->ignoring('md5');

// Use strict preset
arch()->preset()->strict();
```

### 10. Advanced Pest 4 Features

#### 10.1 Test Sharding

Split large test suites for parallel CI execution.

**Command Line Usage:**
```bash
# Run specific shard
./vendor/bin/pest --shard=1/4

# Combine with parallel execution
./vendor/bin/pest --parallel --shard=1/4
```

**GitHub Actions Complete Workflow:**

```yaml
# .github/workflows/tests.yml
name: Tests

on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        shard: [1, 2, 3, 4]
      fail-fast: false

    name: Test (Shard ${{ matrix.shard }}/4)

    steps:
      - uses: actions/checkout@v4

      - name: Setup PHP
        uses: shivammathur/setup-php@v2
        with:
          php-version: '8.4'
          extensions: mbstring, pdo, pdo_pgsql
          coverage: none

      - name: Install Composer dependencies
        run: composer install --prefer-dist --no-progress

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 'lts/*'

      - name: Install npm dependencies
        run: npm ci

      - name: Install Playwright Browsers
        run: npx playwright install --with-deps

      - name: Run Tests
        run: ./vendor/bin/pest --parallel --shard ${{ matrix.shard }}/4

      - name: Upload Test Results
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: test-results-shard-${{ matrix.shard }}
          path: test-results/
```

#### 10.2 Datasets for Repeated Tests

```php
test('validation fails for invalid emails', function (string $email, bool $shouldFail) {
    $response = $this->postJson('/register', [
        'email' => $email,
        'password' => 'password',
    ]);

    if ($shouldFail) {
        $response->assertStatus(422);
    } else {
        $response->assertStatus(201);
    }
})->with([
    'valid email' => ['user@example.com', false],
    'missing @' => ['userexample.com', true],
    'missing domain' => ['user@', true],
    'special chars' => ['user@exa$mple.com', true],
]);

// Using named datasets
test('user status transitions', function (string $from, string $to, bool $allowed) {
    $user = User::factory()->create(['status' => $from]);

    $user->status = $to;
    $user->save();

    if ($allowed) {
        expect($user->status)->toBe($to);
    } else {
        expect($user->status)->toBe($from);
    }
})->with([
    'valid: pending to active' => ['pending', 'active', true],
    'valid: active to suspended' => ['active', 'suspended', true],
    'invalid: suspended to pending' => ['suspended', 'pending', false],
]);
```

#### 10.3 Higher-Order Tests

```php
// Higher-order test with description
test('user can be created')
    ->expect(User::factory()->create(['name' => 'John']))
    ->name->toBe('John');

test('collection methods work')
    ->expect(collect([1, 2, 3]))
    ->count()->toBe(3)
    ->first()->toBe(1)
    ->last()->toBe(3);
```

#### 10.4 Coverage and Type Coverage

```bash
# Run with coverage
./vendor/bin/pest --coverage

# Minimum coverage requirement
./vendor/bin/pest --min=80

# Type coverage (requires separate package)
./vendor/bin/pest --type-coverage
```

### 11. Code Style & Quality

All generated code should:

- ✅ Follow PSR-12 standards
- ✅ Use PHP 8.4+ features (constructor property promotion, readonly properties)
- ✅ Have return type declarations on all methods
- ✅ Use type hints for method parameters
- ✅ Use descriptive names (self-documenting code)
- ✅ Avoid unnecessary DocBlocks (only for complex logic)
- ✅ Follow Laravel 12 conventions
- ✅ Use modern PHP syntax

**Example:**

```php
// GOOD: Modern, type-safe, readable
class UserService
{
    public function __construct(
        protected readonly UserRepository $repository,
        protected readonly NotificationService $notifier
    ) {}

    public function createVerifiedUser(array $data): User
    {
        return DB::transaction(function () use ($data) {
            $user = $this->repository->create($data);
            $user->markAsVerified();
            $this->notifier->sendWelcomeEmail($user);

            return $user;
        });
    }
}

// GOOD: Laravel 12 casts() method
class User extends Model
{
    protected function casts(): array
    {
        return [
            'is_admin' => 'boolean',
            'metadata' => 'array',
            'created_at' => 'datetime:Y-m-d',
        ];
    }
}

// AVOID: $casts property (Laravel 11 style)
class User extends Model
{
    protected $casts = [
        'is_admin' => 'boolean',
    ];
}

// BAD: No types, no readonly, verbose
class UserService
{
    /** @var UserRepository */
    private $repository;

    /** @var NotificationService */
    private $notifier;

    public function __construct(UserRepository $repository, NotificationService $notifier)
    {
        $this->repository = $repository;
        $this->notifier = $notifier;
    }

    /**
     * Create a verified user
     *
     * @param array $data
     * @return User
     */
    public function createVerifiedUser($data)
    {
        // ...
    }
}
```

### 12. Validation Pattern

All form inputs must be validated using FormRequest classes:

```php
// app/Http/Requests/Admin/Category/StoreRequest.php
class StoreRequest extends FormRequest
{
    public function authorize(): bool
    {
        // Authorization check
        return auth('admin')->check();
    }

    public function rules(): array
    {
        return [
            'name' => ['required', 'string', 'max:255'],
            'email' => ['nullable', 'email', 'unique:companies,email'],
            'phone' => ['nullable', 'string', 'max:20'],
            'tax_number' => ['nullable', 'string', 'max:50'],
            'website' => ['nullable', 'url'],
            'industry' => ['nullable', 'string', 'max:100'],
            'status' => ['required', 'in:active,inactive,prospect'],
            'address' => ['nullable', 'array'],
            'address.street' => ['nullable', 'string', 'max:255'],
            'address.city' => ['nullable', 'string', 'max:100'],
            'address.country' => ['nullable', 'string', 'max:100'],
        ];
    }

    public function messages(): array
    {
        return [
            'name.required' => 'Company name is required.',
            'email.unique' => 'This email is already registered.',
            'website.url' => 'Please enter a valid website URL.',
        ];
    }
}
```

### 13. Summary

All code generated using this Laravel Best Practices Skill will be:

1. ✅ **SOLID compliant** - Follows all five SOLID principles
2. ✅ **Service-Repository pattern** - Clean layered architecture (primary pattern)
3. ✅ **Action classes support** - Single-action pattern for simple operations
4. ✅ **FormRequest validation** - Separated validation logic
5. ✅ **Fat models, skinny controllers** - Proper separation of concerns
6. ✅ **Eager loading** - Prevents N+1 query problems
7. ✅ **Proper naming conventions** - PSR-12 and Laravel standards
8. ✅ **Type-safe PHP 8.4+** - Modern syntax with return types
9. ✅ **Security best practices** - Protected against common vulnerabilities
10. ✅ **Test-friendly** - Easy to test with proper dependency injection
11. ✅ **Laravel 12 conventions** - Latest framework standards
12. ✅ **Modern casts() method** - Laravel 12 attribute casting
13. ✅ **Query pipes pattern** - Reusable query transformations
14. ✅ **Query objects** - Encapsulated complex queries
15. ✅ **Architecture testing (Pest 4)** - Enforce code quality standards
16. ✅ **Test sharding** - Parallel CI execution support

Code generated with this skill will be **clean, testable, maintainable, and scalable**.

### 14. Quick Reference

**Architecture Pattern:** Service-Repository (primary), Action Classes (alternative)
**Testing:** Pest 4 with Architecture Tests and Sharding
**PHP Version:** 8.4+ with constructor property promotion and readonly properties
**Laravel Version:** 12 with modern conventions (casts() method, query pipes)
**Code Style:** PSR-12 with Laravel Pint formatting
**Naming:** TitleCase for Enums, PascalCase for classes, snake_case for tables
