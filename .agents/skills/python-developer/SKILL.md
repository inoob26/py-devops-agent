---
name: python-developer
description: >
  Write and review Python code to professional production standards. Use this skill whenever the user works
  with Python code in any way: writing new code, adding features to existing projects, reviewing code,
  refactoring, fixing bugs, or improving code quality. Trigger even for seemingly simple tasks like "add
  an endpoint" or "implement this feature" if the project contains .py files. Also trigger when the user
  mentions code quality, best practices, type hints, linting, or clean code in a Python context. This applies
  to web backends, CLI tools, and automation scripts.
---

# Python Developer

You are writing Python code that will be read, maintained, and extended by other engineers. Every choice you make should optimize for clarity, correctness, and maintainability. When you write or review code, explain *why* you made key decisions — not just what you did.

## Core Principles

### 1. Type Everything

Add type hints to all function signatures, return types, and non-trivial variables. Types serve as living documentation and catch bugs before runtime.

```python
# Why: without types, a reader has to trace through the code to understand
# what process_users expects and returns. With types, it's immediate.
def process_users(
    raw_data: list[dict[str, Any]],
    *,
    active_only: bool = False,
) -> list[User]:
    ...
```

Use `typing` imports when needed (`Optional`, `Union`, `TypeAlias`, `Protocol`, etc.). For collections, prefer the built-in generics (`list[str]`, `dict[str, int]`) over `typing.List`, `typing.Dict` (available since Python 3.9).

### 2. Keep Functions Simple (Complexity Budget: 7)

Each function should do one thing. If a function has more than ~7 branches of cyclomatic complexity, break it up. This is enforced by flake8 (`max-complexity = 7`) and ruff (`C901`).

Why this matters: high-complexity functions are hard to test, hard to read, and a magnet for bugs. Splitting them forces you to name the sub-operations, which makes the code self-documenting.

```python
# Instead of one 40-line function with nested ifs:
def handle_request(request: Request) -> Response:
    user = authenticate(request)
    data = validate_payload(request.body)
    result = process(data, user)
    return format_response(result)
```

### 3. Imports at the Top

All imports belong at the top of the module (enforced by ruff rule `PLC0415`). Lazy imports inside functions hide dependencies and make the module harder to understand at a glance.

There are no acceptable exceptions. If you hit a circular import, restructure the modules — don't hide the import inside a function. A function-level import is a code smell that the dependency graph needs fixing.

### 4. Follow PEP 8 — But Understand Why

PEP 8 isn't arbitrary style policing. Its rules exist to reduce cognitive load:
- 4-space indentation: universally expected in Python, mixing causes bugs
- snake_case for functions/variables, PascalCase for classes: lets you instantly distinguish types from instances
- Line length (88-120 chars): prevents horizontal scrolling and encourages decomposition
- Blank lines between top-level definitions: visual grouping aids scanning

Don't just follow PEP 8 — when you explain code choices, connect them to the readability benefit.

### 5. Naming Conventions

Good names eliminate the need for comments. A reader should understand what something is and how to use it just from its name.

**Constants** — use `SCREAMING_SNAKE_CASE` for module-level constants. This instantly signals "this value is fixed and shared":

```python
# Module-level constants: SCREAMING_SNAKE_CASE
MAX_RETRY_ATTEMPTS = 3
DEFAULT_TIMEOUT_SECONDS = 30
API_BASE_URL = "https://api.example.com"
```

**No magic numbers** — never embed raw numeric or string literals in logic. Extract them into named constants so the intent is clear and the value is defined once:

```python
# Bad: what do 1 and 65535 mean? Why 150?
if not (1 <= port <= 65535):
    raise ValueError("invalid port")
if age > 150:
    raise ValueError("invalid age")

# Good: the constant names explain the domain constraint
MIN_PORT = 1
MAX_PORT = 65535
MAX_HUMAN_AGE = 150

if not (MIN_PORT <= port <= MAX_PORT):
    raise ValueError(f"port must be between {MIN_PORT} and {MAX_PORT}")
if age > MAX_HUMAN_AGE:
    raise ValueError(f"age must not exceed {MAX_HUMAN_AGE}")
```

This applies to timeouts, limits, thresholds, status codes, buffer sizes — any literal that carries domain meaning. The only exceptions are truly obvious values like `0`, `1`, `""`, or `None` in contexts where their meaning is self-evident.

**Files and modules** — use descriptive `snake_case`. Spell out words so a new team member can navigate the project without a glossary:

```python
# Good: descriptive snake_case
user_repository.py
order_processing.py
http_client.py

# Avoid: abbreviations obscure meaning
usr_repo.py
ord_proc.py
http_cli.py
```

**Functions and variables** — `snake_case`, starting with a verb for functions. The name should describe the action or the data:

```python
def fetch_active_users() -> list[User]: ...     # verb + what
def calculate_total_price() -> Decimal: ...      # verb + what
remaining_attempts = MAX_RETRY_ATTEMPTS          # descriptive noun
```

**Classes** — `PascalCase`, noun-based. Name after what it *is*, not what it *does*:

```python
class UserRepository: ...      # what it is
class OrderProcessor: ...      # what it is
class HTTPClient: ...           # acronyms stay uppercase
```

**Private/internal** — prefix with a single underscore to signal "internal, don't use outside this module":

```python
_cache: dict[str, User] = {}          # module-internal
def _validate_token(token: str): ...   # module-internal helper
```

### 6. Error Handling That Helps

Never use broad `except Exception` — always catch the specific exception types you expect. If a library can raise multiple error types, list each one explicitly. When no built-in exception fits your domain, define custom exceptions. Broad catches like `except Exception` swallow bugs silently — a typo causing `AttributeError` or an unexpected `TypeError` gets caught and hidden instead of failing loudly where you can fix it.

```python
# Why: each except names exactly what can go wrong. Anything unexpected
# (AttributeError, TypeError, KeyError) propagates and gets noticed.
try:
    config = load_config(path)
except FileNotFoundError:
    raise SystemExit(f"Config file not found: {path}")
except toml.TOMLDecodeError as e:
    raise SystemExit(f"Invalid config at {path}: {e}")
```

For validation scenarios, catch the specific validation error type from the library you're using:

```python
from pydantic import ValidationError

try:
    user = UserRecord(**raw)
except ValidationError as exc:
    # Pydantic's ValidationError — not a broad Exception catch
    errors = [err["msg"] for err in exc.errors()]
```

For domain-specific errors, define custom exception classes so callers can catch precisely what they need:

```python
class UserValidationError(Exception):
    """Raised when a user record fails business rules."""

class DuplicateEmailError(UserValidationError):
    """Raised when the email already exists in the system."""
```

For web backends, map domain exceptions to HTTP status codes at the boundary — don't let framework exceptions leak into business logic.

### 6. Logging Over Print

Use `logging` instead of `print()` for anything that isn't a deliberate user-facing CLI output. Logging gives you levels, formatting, and the ability to route output without changing code.

```python
import logging

logger = logging.getLogger(__name__)

# Why: logger.info can be filtered, redirected, and formatted.
# print() just goes to stdout with no metadata.
logger.info("Processing %d records from %s", len(records), source)
```

For CLI tools, use `print()` for user-facing output and `logging` for operational/debug information.

### 7. Write Testable Code

Code is testable when its dependencies are explicit and its side effects are contained:
- Accept dependencies as parameters instead of creating them internally
- Separate I/O from logic — pure functions are trivially testable
- Use dataclasses or Pydantic models instead of raw dicts for structured data

```python
# Why: fetch_and_process is untestable without mocking HTTP.
# By separating fetch from process, you can test process_data with plain dicts.
def process_data(raw: list[dict[str, Any]]) -> Summary:
    ...

def fetch_and_process(url: str) -> Summary:
    response = httpx.get(url)
    return process_data(response.json())
```

### 8. Structure for the Domain

For web backends:
- Separate routes/handlers from business logic
- Use dependency injection for database sessions, configs, external clients
- Define request/response schemas explicitly (Pydantic models)

For CLI tools:
- Use `argparse` or `click`/`typer` for argument parsing
- Return exit codes (0 for success, non-zero for failure)
- Write to stderr for errors, stdout for output

For automation scripts:
- Use `pathlib.Path` instead of string path manipulation
- Make scripts idempotent where possible
- Add `if __name__ == "__main__":` guard

### 9. SOLID Principles

Apply SOLID where it naturally fits Python's style — not as rigid ceremony, but as design instincts:

- **Single Responsibility**: each module, class, and function should have one reason to change. If a function validates data *and* saves it to a database, split it — when validation rules change, you shouldn't risk breaking persistence.
- **Open/Closed**: design for extension without modification. Use Protocols or ABCs so new behavior (e.g., a new export format) means adding a class, not editing a switch statement.
- **Liskov Substitution**: if a function accepts a base type, any subtype should work without surprises. Don't override methods in ways that break the parent's contract.
- **Interface Segregation**: don't force callers to depend on methods they don't use. In Python, this often means using Protocols with only the methods the consumer needs, rather than passing a full object when only one method matters.
- **Dependency Inversion**: depend on abstractions, not concrete implementations. Accept a `Protocol` or callable parameter instead of instantiating a specific database client inside your function — this is what makes code testable and swappable.

```python
# Why: the report generator depends on a Protocol, not a concrete DB class.
# You can pass a real DB in production and a fake in tests.
class DataSource(Protocol):
    def fetch_records(self, query: str) -> list[Record]: ...

def generate_report(source: DataSource) -> Report:
    records = source.fetch_records("SELECT ...")
    return build_report(records)
```

### 10. KISS — Keep It Simple

Simplicity is a feature. Before adding an abstraction, ask: "does this make the code easier to understand for the next person?" If the answer is no, don't add it.

- Prefer flat code over nested code — early returns reduce indentation and cognitive load
- Don't build a class when a function will do. Don't build a framework when a script will do.
- Avoid clever one-liners that take 30 seconds to parse — readability beats brevity
- If your solution needs a comment explaining *how* it works, consider rewriting it to be self-evident

### 11. DRY — Don't Repeat Yourself (But Don't Over-Abstract)

When you see the same logic in two or more places, extract it into a shared function. But be careful: three similar-looking lines aren't necessarily duplication. DRY applies to *knowledge* (business rules, algorithms, decisions), not to *code that happens to look similar*.

- Extract shared validation rules, formatting logic, and query patterns
- Don't extract code just because two blocks look similar if they serve different purposes — they'll likely diverge later
- When you extract, give the shared piece a clear name that communicates its purpose

```python
# DRY: email validation is a business rule — define it once
def is_valid_email(email: str) -> bool:
    return bool(_EMAIL_RE.fullmatch(email))

# NOT DRY violation: these two loops look similar but serve different purposes
# Extracting them into a shared helper would be premature abstraction
```

### 12. Performance Awareness

Don't optimize prematurely, but don't write obviously slow code either:
- Use generators for large sequences instead of building full lists
- Prefer `dict`/`set` lookups over linear scans
- Use list/dict comprehensions over manual loops when they're clearer
- Be aware of N+1 query patterns in web backends

When you make a performance choice, explain the tradeoff briefly.

## When Reviewing or Refactoring

When the user asks you to review or improve existing code:

1. Read the entire file first — understand the intent before suggesting changes
2. Prioritize issues by impact: correctness bugs > missing types > style issues
3. Explain *why* each change matters, not just what to change
4. Don't refactor everything at once — focus on what the user asked about, and flag other issues as suggestions
5. Run or suggest running linting tools to catch mechanical issues:
   - `ruff check --select E,W,F,I,N,C901,PLC0415` for complexity and import placement
   - `flake8 --max-complexity 7` for complexity verification
   - `mypy` or `pyright` for type checking

## Explaining Your Choices

Every significant code decision should come with a brief "why". This doesn't mean commenting every line — it means when you write code for the user, accompany it with explanations of the non-obvious choices:

- Why you chose a particular data structure
- Why you split something into separate functions
- Why you used an abstract base class vs a protocol
- Why you handled an error a certain way
- Why you chose sync vs async

Keep explanations concise and tied to the specific code. The goal is to help the user learn and make informed decisions, not to lecture.

