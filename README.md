# Laravel Best Practices Skill

This skill enforces Laravel best practices and conventions for API development in the LMAD project. It ensures all generated code follows SOLID principles, uses proper architecture patterns, and adheres to Laravel 12 standards.

## Overview

This skill runs in an **isolated Explore subagent** and is restricted to **Laravel-specific tools only**, ensuring focused and accurate code generation without polluting the main conversation context.

## Allowed Tools

**MCP Tools:**
- `mcp__laravel-boost__*` - All Laravel Boost tools (application-info, database-*, list-routes, tinker, search-docs, etc.)
- `mcp__lmad__*` - All LMAD API discovery tools (list_api_routes, get_route_details, analyze_endpoint, etc.)
- `mcp__jetbrains__reformat_file` - Laravel Pint code formatting

**Basic File Tools:**
- Read, Write, Edit, Glob, Grep

## Key Principles

### 1. SOLID Compliance

All generated code follows the five SOLID principles:

- **Single Responsibility** - Each class has one reason to change
- **Open/Closed** - Open for extension, closed for modification
- **Liskov Substitution** - Derived types are substitutable for their base types
- **Interface Segregation** - Clients depend only on interfaces they use
- **Dependency Inversion** - Depend on abstractions, not concretions

### 2. Service-Repository Pattern (Primary)

The main architectural pattern used in this project:

```
Controller → Service → Repository → Model
```

**When to use:**
- Complex business logic with multiple operations
- Reusable data access patterns
- Domain-driven design
- Large-scale applications

### 3. Action Classes (Alternative)

Single-purpose classes for simple operations:

```php
// app/Actions/CreateCategory.php
class CreateCategory
{
    public function execute(array $data): Category
    {
        return DB::transaction(function () use ($data) {
            $category = Category::create($data);
            // Additional logic...
            return $category;
        });
    }
}
```

**When to use:**
- Single, self-contained operations
- One-time business logic
- Simple CRUD operations

### 4. Query Objects

Encapsulate complex query logic into reusable classes:

```php
// app/Queries/ActiveUsersQuery.php
class ActiveUsersQuery
{
    public function fetch(): Collection
    {
        return User::where('status', 'active')
            ->whereHas('profile', fn($q) => $q->where('verified', true))
            ->with(['profile', 'posts'])
            ->get();
    }
}
```

### 5. Query Pipes (Laravel 12)

Reusable query transformations:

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

// Usage
$users = User::query()->active()->pipe(new Paginate('name', 'asc', 50));
```

## Code Quality Standards

### PHP 8.4+ Features

- Constructor property promotion
- Readonly properties
- Explicit return type declarations
- Type hints for all parameters

### Laravel 12 Conventions

- Use `casts()` method instead of `$casts` property
- Query pipes for reusable transformations
- Modern PHP syntax

### Naming Conventions

| Type | Convention | Example |
|------|------------|---------|
| Controller | singular, PascalCase | `CategoryController` |
| Model | singular, PascalCase | `User`, `OrderItem` |
| Table | plural, snake_case | `users`, `order_items` |
| Migration | timestamp_table | `2024_01_01_000000_create_users_table` |
| Enum | TitleCase | `UserStatus`, `OrderStatus`, `FavoritePerson` |
| Method | camelCase | `getAllUsers()`, `createUser()` |
| Variable | camelCase | `$activeUsers`, `$totalAmount` |

### Code Style

- Follow PSR-12 standards
- Use descriptive, self-documenting names
- Avoid unnecessary DocBlocks (only for complex logic)
- Use Laravel helpers over facades (`session()`, `config()`, `back()`)

## Testing Best Practices

### Architecture Testing (Pest 4)

Enforce code quality standards through architectural tests:

```php
// tests/ArchTest.php
arch()
    ->expect('App')
    ->toUseStrictTypes()
    ->not->toUse(['die', 'dd', 'dump']);

arch()
    ->expect('App\Models')
    ->toExtend('Illuminate\Database\Eloquent\Model')
    ->toOnlyBeUsedIn('App\Repositories', 'App\Services');

arch()
    ->expect('App\Http\Controllers')
    ->not->toUse('App\Http\Controllers');
```

### Test Sharding

Split large test suites for parallel CI execution:

```bash
./vendor/bin/pest --parallel --shard=1/4
```

### Unit Tests

Test individual methods in isolation:

```php
test('calculates discount correctly', function () {
    $calculator = new DiscountCalculator();
    $discount = $calculator->calculate(100, 10);
    expect($discount)->toBe(10.0);
});
```

### Feature Tests

Test full request lifecycle:

```php
test('user can create order', function () {
    $user = User::factory()->create();
    $this->actingAs($user);

    $response = $this->postJson('/api/orders', [
        'product_id' => 1,
        'quantity' => 2
    ]);

    $response->assertStatus(201)
        ->assertJsonPath('data.product_id', 1);

    $this->assertDatabaseHas('orders', [
        'user_id' => $user->id,
        'product_id' => 1
    ]);
});
```

## Security Best Practices

- **Mass Assignment Protection** - Use `$fillable` whitelist, never `$guarded = []`
- **FormRequest Validation** - All validation in FormRequest classes
- **Environment Variables** - Access via `config()`, never `env()` directly
- **Authorization** - Use Policy classes for authorization logic

## Performance Optimization

- **Prevent N+1 Queries** - Use eager loading (`with()`)
- **Chunk Operations** - Process large datasets in chunks
- **Use Collections** - Prefer collection methods over array manipulation
- **Query Optimization** - Use aggregate functions, select only needed columns

## Project Structure

```
app/
├── Http/
│   ├── Controllers/
│   │   └── Admin/
│   ├── Requests/
│   │   └── Admin/
│   └── Resources/
├── Models/
├── Repositories/
│   └── Admin/
├── Services/
│   └── Admin/
├── Actions/
├── Queries/
└── Scopes/
```

## Benefits

- **Isolated Context** - Research tasks run in clean Explore agent
- **Laravel-Focused** - Only Laravel-related tools available
- **No Permission Prompts** - Laravel MCP tools pre-approved
- **Consistent Code** - All generated code follows the same patterns
- **Testable** - Built with testing in mind
- **Maintainable** - Clean architecture, easy to understand
- **Scalable** - Follows SOLID principles

## Quick Reference

- **Architecture:** Service-Repository (primary), Action Classes (alternative)
- **Testing:** Pest 4 with Architecture Tests and Sharding
- **PHP:** 8.4+ with constructor property promotion and readonly properties
- **Laravel:** 12 with modern conventions (casts() method, query pipes)
- **Code Style:** PSR-12 with Laravel Pint formatting
- **Naming:** TitleCase for Enums, PascalCase for classes, snake_case for tables

## Summary

All code generated with this skill will be:

1. ✅ SOLID compliant
2. ✅ Service-Repository pattern (primary), Action Classes (alternative)
3. ✅ FormRequest validation
4. ✅ Fat models, skinny controllers
5. ✅ Eager loading (prevents N+1)
6. ✅ Proper naming conventions
7. ✅ Type-safe PHP 8.4+
8. ✅ Security best practices
9. ✅ Test-friendly
10. ✅ Laravel 12 conventions
11. ✅ Modern casts() method
12. ✅ Query pipes pattern
13. ✅ Query objects
14. ✅ Architecture testing (Pest 4)
15. ✅ Test sharding support

**Result:** Clean, testable, maintainable, and scalable code.
