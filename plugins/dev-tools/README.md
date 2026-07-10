# Dev Tools Plugin for Claude Code

A comprehensive suite of developer productivity tools for Claude Code, including intelligent code review capabilities.

## Features

### Code Review Skill
An expert-level code reviewer specialized in analyzing C# code for:
- **Best practices** - Naming conventions, code organization, design patterns
- **Performance issues** - Inefficient algorithms, memory leaks, unnecessary allocations
- **Security vulnerabilities** - SQL injection, XSS, hardcoded secrets, authentication issues
- **Code quality** - SOLID principles, DRY, complexity management, maintainability
- **Common antipatterns** - Async/await issues, null reference problems, LINQ misuse

## Installation

### From Local Directory

```bash
cd /path/to/claude-mkt
claude plugin install ./dev-tools
```

### Verification

After installation, verify the plugin is recognized:

```bash
claude plugin list
```

You should see `dev-tools` listed with the code-review skill.

## Usage

### Review a Specific File

```bash
/dev-tools:code-review Controllers/UserController.cs
```

### Review a Directory

```bash
/dev-tools:code-review Services/
```

### Review Recent Git Changes

```bash
/dev-tools:code-review $(git diff HEAD)
```

### Review Staged Changes

```bash
/dev-tools:code-review $(git diff --cached)
```

## What Gets Reviewed

### C# Specific Analysis

The code-review skill provides specialized analysis for C# code including:

#### 1. Naming Conventions
- PascalCase for classes, methods, properties
- camelCase for local variables and parameters
- Async method naming (ending with "Async")
- Interface naming (starting with "I")
- Private field conventions

#### 2. Null Safety
- Nullable reference type usage
- Null coalescing operators (`??`, `?.`)
- Potential null reference exceptions
- Proper null checks and guards

#### 3. Async/Await Patterns
- Correct Task/Task<T> usage
- ConfigureAwait in library code
- Avoiding sync-over-async antipatterns
- Deadlock prevention

#### 4. LINQ Best Practices
- Deferred execution understanding
- Proper materialization strategies (.ToList(), .ToArray())
- Performance optimization
- Avoiding N+1 query problems in Entity Framework

#### 5. Exception Handling
- Specific exception types
- Proper exception messages
- Stack trace preservation
- Avoiding swallowed exceptions

#### 6. Memory Management
- IDisposable pattern implementation
- Using statements
- Resource leak detection
- Unmanaged resource cleanup

#### 7. Performance Optimization
- String concatenation and StringBuilder
- Boxing prevention
- Collection initialization
- Inefficient data structures

#### 8. Security Issues
- SQL injection vulnerabilities
- Cross-site scripting (XSS) risks
- Hardcoded credentials and secrets
- Authentication and authorization checks
- Input validation and sanitization

#### 9. Code Quality & SOLID
- Single Responsibility Principle
- Dependency Injection patterns
- Code duplication (DRY principle)
- Complexity management
- Proper abstractions

#### 10. Entity Framework Core
- DbContext usage and disposal
- Eager loading with .Include()
- Lazy vs explicit loading
- Change tracking
- Asynchronous operations

## Review Output Format

Reviews are organized by severity level:

### Critical Issues ⚠️
Issues that may cause crashes, data loss, or security vulnerabilities. Must be fixed.

### Important Issues
Issues affecting code quality, performance, or maintainability. Should be fixed.

### Minor Issues
Issues affecting code style or conventions. Nice to fix.

Each finding includes:
- **Location**: File path and line number(s)
- **Issue**: What the problem is
- **Why it matters**: Impact and consequences
- **Suggested fix**: Specific recommendation with code examples

## Example Output

```
## Critical Issues

**Location**: Controllers/UserController.cs:42
**Issue**: SQL injection vulnerability detected
**Why it matters**: Unsanitized user input is directly concatenated into SQL queries, allowing attackers to execute arbitrary SQL commands.
**Suggested fix**: Use parameterized queries or LINQ to prevent SQL injection:

```csharp
// ❌ Wrong
string query = "SELECT * FROM Users WHERE Email = '" + email + "'";

// ✅ Right
var user = await context.Users
    .FirstOrDefaultAsync(u => u.Email == email);
```

## Important Issues

**Location**: Services/UserService.cs:15-20
**Issue**: Sync-over-async antipattern detected
**Why it matters**: Blocking on async operations with `.Result` or `.Wait()` can cause deadlocks and thread pool exhaustion.
**Suggested fix**: Use `await` instead:

```csharp
// ❌ Wrong
var user = GetUserAsync().Result;

// ✅ Right
var user = await GetUserAsync();
```
```

## Configuration

The code-review skill supports the following options:

- **File paths**: Individual files or directories to review
- **Git diff output**: Pipe git diff output to review only changed code
- **Severity filter**: (Future) Option to show only critical/important issues

## Advanced Usage

### Review with Line Numbers

All output includes line numbers for easy navigation in your editor.

### Review Across Multiple Files

You can specify multiple files or directories:

```bash
/dev-tools:code-review Controllers/ Services/ Models/
```

### Combine with Git for PR Review

Review changes on your current branch compared to main:

```bash
/dev-tools:code-review $(git diff main)
```

## Best Practices for Using Code Review

1. **Fix critical issues first** - These can cause runtime problems or security issues
2. **Address important issues next** - These affect maintainability and performance
3. **Learn from the feedback** - The skill provides explanations to help you improve
4. **Run before submitting PRs** - Catch issues early in development
5. **Use in team settings** - Share reviews with teammates for knowledge sharing

## Skill Permissions

The code-review skill has access to:
- **Read**: Examine source files
- **Grep**: Search for patterns and related code
- **Bash**: Run git commands for context

No file modifications or destructive operations are performed.

## Troubleshooting

### Skill Not Found

If you get "Skill not found" error:
1. Verify installation: `claude plugin list`
2. Reinstall: `claude plugin uninstall dev-tools && claude plugin install ./dev-tools`
3. Check plugin.json is valid JSON

### No Issues Found

The skill found no issues - your code is well-written! Review output will be a success message.

### Partial Analysis

For large directories, the review focuses on files with issues. All analyzed files are listed in the output.

## Support

For issues or feature requests related to the plugin:
- Check the plugin.json for version information
- Review the SKILL.md file for detailed capability documentation
- Refer to csharp-checklist.md for C# best practices reference

## Plugin Structure

```
dev-tools/
├── .claude-plugin/
│   └── plugin.json                          # Plugin metadata
├── skills/
│   └── code-review/
│       ├── SKILL.md                         # Skill definition and instructions
│       └── csharp-checklist.md              # C# best practices reference
└── README.md                                # This file
```

## License

MIT

## Version

1.0.0

---

**Happy coding! Let Claude review your code.**
