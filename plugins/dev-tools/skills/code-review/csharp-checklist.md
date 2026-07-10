# C# Code Review Checklist

A comprehensive reference guide for C# best practices and common antipatterns to avoid.

## Naming Conventions

### Naming Standards (C# Coding Conventions)
- **Classes**: `PascalCase` - `public class UserRepository { }`
- **Methods**: `PascalCase` - `public void GetUserData() { }`
- **Properties**: `PascalCase` - `public string FirstName { get; set; }`
- **Local variables**: `camelCase` - `var userName = "John";`
- **Parameters**: `camelCase` - `public void ProcessUser(string userName) { }`
- **Constants**: `PascalCase` or `UPPER_SNAKE_CASE` - `const int MaxRetries = 3;`
- **Private fields**: `_camelCase` - `private string _internalValue;`
- **Interfaces**: `IPascalCase` - `public interface IUserRepository { }`
- **Enums**: `PascalCase` - `public enum UserStatus { Active, Inactive }`
- **Async methods**: `[Verb]Async` - `public Task<User> GetUserAsync() { }`

### Antipatterns
❌ `public class userRepository` - Classes should be PascalCase
❌ `public var UserName = "John"` - Local variables should be camelCase
❌ `public async Task<User> GetUser()` - Async methods should end with Async suffix
❌ `public interface IUserRepositorty` - Typos in type names

## Null Safety & Nullable Reference Types

### Best Practices
✅ Enable nullable reference types: `#nullable enable`
✅ Use null coalescing: `var value = obj?.Property ?? defaultValue;`
✅ Check before dereferencing: `if (user != null) { var name = user.Name; }`
✅ Use nullable operators: `string? nullableName = GetName();`
✅ Validate at boundaries: Check user input and external API responses

### Antipatterns
❌ Ignoring null reference warnings with `#nullable disable`
❌ Excessive use of `null!` suppression operator
❌ No null checks before property access
❌ Not declaring nullable reference types when needed
❌ Using `string.IsNullOrEmpty()` with nullable refs without checks

## Async/Await Patterns

### Best Practices
✅ Always use `async Task` for non-void async methods
✅ Use `await` on async operations, don't return Task directly
✅ Use `ConfigureAwait(false)` in library code
✅ Avoid async void (except event handlers)
✅ Don't block on async code: Avoid `.Result`, `.Wait()`

### Antipatterns
❌ `public async void MyMethod()` - except for event handlers
❌ `return Task.FromResult(value);` instead of `return value;` in async methods
❌ `var result = myAsync().Result;` - Deadlock potential
❌ `Task.Run()` in library code - forces thread pool usage
❌ Not using `await` in async method - defeats purpose
❌ `async Task<T>` method with `return someTask;` instead of `return await someTask;`

### Common Issues
```csharp
// ❌ Wrong: Blocking on async code
var user = GetUserAsync().Result;

// ✅ Right: Properly awaiting
var user = await GetUserAsync();

// ❌ Wrong: Async void
public async void LoadData() { }

// ✅ Right: Async Task
public async Task LoadDataAsync() { }

// ❌ Wrong: Missing ConfigureAwait in library
await someAsyncOperation();

// ✅ Right: ConfigureAwait in library code
await someAsyncOperation().ConfigureAwait(false);
```

## LINQ Best Practices

### Best Practices
✅ Use deferred execution understanding (lazy evaluation)
✅ Call `.ToList()` or `.ToArray()` at appropriate points
✅ Avoid multiple enumerations of the same collection
✅ Use `.Where()` before `.Select()` for performance
✅ Use query expressions for complex queries
✅ Use method syntax for simple chains

### Antipatterns
❌ Multiple enumerations: `if (items.Any()) { foreach(var item in items) }`
❌ Applying operations multiple times: `list.Where(...).Where(...).Where(...)`
❌ Using LINQ on every collection access without caching
❌ Materializing large collections with `.ToList()` unnecessarily
❌ Complex LINQ queries that are hard to read

### Common Issues
```csharp
// ❌ Wrong: Multiple enumerations
if (items.Any()) {
    foreach (var item in items) { }
    var count = items.Count();
}

// ✅ Right: Cache the result
var itemList = items.ToList();
if (itemList.Any()) {
    foreach (var item in itemList) { }
    var count = itemList.Count;
}

// ❌ Wrong: N+1 query problem in EF
var users = context.Users.ToList();
var posts = users.SelectMany(u => u.Posts); // Separate query for each user

// ✅ Right: Use Include
var users = context.Users.Include(u => u.Posts).ToList();
```

## Exception Handling

### Best Practices
✅ Catch specific exception types
✅ Provide meaningful exception messages
✅ Use `throw;` to preserve stack trace
✅ Log exceptions with context information
✅ Validate input at system boundaries

### Antipatterns
❌ `catch (Exception ex) { }` - Empty catch blocks or overly broad
❌ `throw ex;` - Loses original stack trace
❌ `catch { }` - Silently swallowing exceptions
❌ Generic `Exception` throws - Use specific exception types
❌ Not logging exceptions

### Common Issues
```csharp
// ❌ Wrong: Swallowing exception
try {
    DoSomething();
} catch (Exception ex) { }

// ✅ Right: Handle or log
try {
    DoSomething();
} catch (ArgumentException ex) {
    logger.LogError("Invalid argument provided", ex);
    throw;
}

// ❌ Wrong: Re-throwing loses stack trace
catch (Exception ex) {
    throw ex;
}

// ✅ Right: Preserve stack trace
catch (Exception ex) {
    throw;
}

// ❌ Wrong: Generic exception
throw new Exception("Something went wrong");

// ✅ Right: Specific exception type
throw new ArgumentNullException(nameof(user));
```

## Memory Management & IDisposable

### Best Practices
✅ Implement `IDisposable` for unmanaged resources
✅ Use `using` statements
✅ Implement `Dispose(bool)` pattern correctly
✅ Consider `IAsyncDisposable` for async cleanup

### Antipatterns
❌ Not implementing `IDisposable` when holding resources
❌ Forgetting `using` statements
❌ Finalizers for cleanup (modern .NET doesn't need them)
❌ Not calling base.Dispose() in derived classes

### Proper IDisposable Pattern
```csharp
// ✅ Correct implementation
public class MyResource : IDisposable
{
    private bool _disposed = false;
    private IntPtr _unmanagedResource;

    public void Dispose()
    {
        Dispose(true);
        GC.SuppressFinalize(this);
    }

    protected virtual void Dispose(bool disposing)
    {
        if (_disposed) return;

        if (disposing)
        {
            // Clean up managed resources
        }

        // Clean up unmanaged resources
        if (_unmanagedResource != IntPtr.Zero)
        {
            // Free unmanaged resource
            _unmanagedResource = IntPtr.Zero;
        }

        _disposed = true;
    }

    ~MyResource()
    {
        Dispose(false);
    }
}

// ✅ Usage with using
using (var resource = new MyResource())
{
    resource.Use();
} // Dispose called automatically
```

## Performance Issues

### String Handling
```csharp
// ❌ Wrong: Concatenation in loop (creates new string each iteration)
var result = "";
for (int i = 0; i < 1000; i++) {
    result += i.ToString();
}

// ✅ Right: Use StringBuilder
var sb = new StringBuilder();
for (int i = 0; i < 1000; i++) {
    sb.Append(i.ToString());
}
var result = sb.ToString();

// ✅ Also good: String interpolation (more efficient than concatenation)
var name = "John";
var message = $"Hello, {name}!"; // Better than "Hello, " + name + "!"
```

### Boxing Prevention
```csharp
// ❌ Wrong: Boxing
int value = 5;
object obj = value; // Boxed
int result = (int)obj; // Unboxed

// ✅ Right: Avoid boxing with generics
var list = new List<int>();
list.Add(5); // No boxing
```

### Collection Initialization
```csharp
// ❌ Wrong: Multiple additions
var list = new List<string>();
list.Add("item1");
list.Add("item2");
list.Add("item3");

// ✅ Right: Collection initializer
var list = new List<string> { "item1", "item2", "item3" };
```

## Security Vulnerabilities

### SQL Injection
```csharp
// ❌ Wrong: String concatenation
string query = "SELECT * FROM Users WHERE Username = '" + username + "'";

// ✅ Right: Parameterized queries
string query = "SELECT * FROM Users WHERE Username = @Username";
using (var cmd = new SqlCommand(query, connection)) {
    cmd.Parameters.AddWithValue("@Username", username);
}

// ✅ Best: Entity Framework with parameterized queries
var user = await context.Users
    .FirstOrDefaultAsync(u => u.Username == username);
```

### Hardcoded Secrets
```csharp
// ❌ Wrong: Hardcoded credentials
private const string ApiKey = "sk-1234567890abcdef";
private const string DbPassword = "MySecretPassword";

// ✅ Right: Configuration/environment
var apiKey = configuration["ApiKey"];
var dbPassword = Environment.GetEnvironmentVariable("DB_PASSWORD");
```

### Input Validation
```csharp
// ❌ Wrong: No validation
public void ProcessUser(string name) {
    database.Insert(name);
}

// ✅ Right: Validate input
public void ProcessUser(string name) {
    if (string.IsNullOrWhiteSpace(name)) {
        throw new ArgumentException("Name cannot be empty", nameof(name));
    }
    database.Insert(name);
}
```

## SOLID Principles

### Single Responsibility Principle (SRP)
```csharp
// ❌ Wrong: Class doing too much
public class UserManager {
    public void CreateUser(User user) { /* DB logic */ }
    public void SendEmail(string email) { /* Email logic */ }
    public void LogActivity(string activity) { /* Logging */ }
}

// ✅ Right: Separate concerns
public class UserService {
    public void CreateUser(User user) { }
}
public class EmailService {
    public void SendEmail(string email) { }
}
public class ActivityLogger {
    public void LogActivity(string activity) { }
}
```

### Dependency Injection
```csharp
// ❌ Wrong: Hard dependency
public class UserService {
    private readonly SqlDatabase _db = new SqlDatabase();
    public User GetUser(int id) => _db.GetUser(id);
}

// ✅ Right: Injected dependency
public interface IUserRepository {
    User GetUser(int id);
}

public class UserService {
    private readonly IUserRepository _repository;
    public UserService(IUserRepository repository) {
        _repository = repository;
    }
    public User GetUser(int id) => _repository.GetUser(id);
}
```

## Entity Framework Core Best Practices

### DbContext Management
```csharp
// ✅ Right: Using statement
using (var context = new ApplicationDbContext()) {
    var user = await context.Users.FirstOrDefaultAsync(u => u.Id == id);
}

// ✅ Right: Dependency injection in ASP.NET Core
public class UserService {
    private readonly ApplicationDbContext _context;
    public UserService(ApplicationDbContext context) {
        _context = context;
    }
}
```

### N+1 Query Problem
```csharp
// ❌ Wrong: Separate query for each user's posts
var users = await context.Users.ToListAsync();
foreach (var user in users) {
    var posts = await context.Posts
        .Where(p => p.UserId == user.Id)
        .ToListAsync();
    user.Posts = posts;
}

// ✅ Right: Single query with Include
var users = await context.Users
    .Include(u => u.Posts)
    .ToListAsync();
```

### Change Tracking
```csharp
// ✅ Right: Disable tracking for read-only queries
var users = await context.Users
    .AsNoTracking()
    .ToListAsync();

// ✅ Right: Keep tracking for updates
var user = await context.Users.FirstOrDefaultAsync(u => u.Id == id);
user.Email = "new@example.com";
await context.SaveChangesAsync(); // Changes tracked and saved
```

## Code Duplication (DRY Principle)

```csharp
// ❌ Wrong: Repeated validation logic
public void CreateUser(string email) {
    if (string.IsNullOrWhiteSpace(email)) throw new ArgumentException();
    // ...
}

public void UpdateUser(string email) {
    if (string.IsNullOrWhiteSpace(email)) throw new ArgumentException();
    // ...
}

// ✅ Right: Extract to helper method
private void ValidateEmail(string email) {
    if (string.IsNullOrWhiteSpace(email)) throw new ArgumentException();
}

public void CreateUser(string email) {
    ValidateEmail(email);
    // ...
}

public void UpdateUser(string email) {
    ValidateEmail(email);
    // ...
}
```

## Complexity Management

```csharp
// ❌ Wrong: High cyclomatic complexity
public void ProcessOrder(Order order) {
    if (order != null) {
        if (order.Items.Count > 0) {
            if (order.Customer != null) {
                if (order.Customer.IsActive) {
                    if (order.Total > 0) {
                        if (ValidateCreditCard(order.Payment)) {
                            // Process order
                        }
                    }
                }
            }
        }
    }
}

// ✅ Right: Guard clauses (early returns)
public void ProcessOrder(Order order) {
    if (order == null || order.Items.Count == 0) return;
    if (order.Customer?.IsActive != true) return;
    if (order.Total <= 0) return;
    if (!ValidateCreditCard(order.Payment)) return;

    // Process order
}
```

## Common C# Gotchas

### Structs vs Classes
- Structs are value types (stack), Classes are reference types (heap)
- Structs should be immutable and small
- Avoid passing large structs by value

### ValueTask vs Task
- Use `ValueTask<T>` only when the operation usually completes synchronously
- `Task<T>` is safer for most scenarios

### LINQ Deferred Execution
- Query results are evaluated when enumerated, not when defined
- Cache results if you need to enumerate multiple times

### DateTime vs DateTimeOffset
- Use `DateTimeOffset` for storing timezone information
- Use `DateTime` only when timezone doesn't matter

---

**Last Updated**: 2025
**C# Version**: .NET 6.0+
