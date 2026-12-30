# 🐍 Python + FastAPI: Interview-Ready Guide

> Simple explanations, small examples, and a ready **🎤 interview answer** for every topic.
> Built from `python.md`, `short-python.md` and `short2.md`.

---

## 📖 How to use this guide

Each topic has 4 parts:

| Part | What it gives you |
|---|---|
| 💡 **Idea** | the concept in one or two simple lines |
| 🧪 **Example** | the smallest code that shows it |
| 🎤 **Say this** | an answer you can speak in an interview (20–40 seconds) |
| ⚠️ **Trap** | the mistake interviewers love to ask about |

### 🧩 The answer formula (use it for EVERY question)

> **What it is → how it works (key word) → tiny example → where I used it**

Example, for "What is `yield`?":
> *What:* it gives back a value and pauses. → *Key word:* it makes a **generator**. → *Example:* `yield db` in `get_db`. → *Used:* "In our FastAPI project, to close the DB session after every request."

🎯 Always end with **"where I used it"**. That's what separates you from someone who only read a book.

---

## 🗺️ Contents

0. [Tech Words: What & Why ⭐](#-part-0--tech-words-what--why-) ← read first
1. [Python Core](#-part-1--python-core)
2. [OOP: Classes](#-part-2--oop-classes)
3. [Advanced Python](#-part-3--advanced-python)
4. [FastAPI](#-part-4--fastapi)
5. [Pydantic](#-part-5--pydantic)
6. [SQL](#-part-6--sql)
7. [SQLAlchemy + Alembic](#-part-7--sqlalchemy--alembic)
8. [Security](#-part-8--security)
9. [Redis + Celery](#-part-9--redis--celery)
10. [Testing + Tools](#-part-10--testing--tools)
11. [My Project Story](#-part-11--my-project-story-)
12. [Rapid-Fire Q&A](#-part-12--rapid-fire-qa)

---

# 📚 Part 0 · Tech Words: What & Why ⭐

> Read this first. Interviewers love asking **"Why did you use X?"**
> For every word: **what it is** (simple) → **why we use it** → **what goes wrong without it**.

## 🧩 The big picture: one request through the whole stack

```
 Client (browser / app)
    │  HTTP request + JWT token
    ▼
 uvicorn  (server: listens on port 8000)
    ▼
 FastAPI  (routes)  ──► Pydantic (checks the input)
    │
    ├──► Redis (cache)   fast copy? → return it
    │
    ├──► SQLAlchemy (ORM) ──► MySQL (database)
    │                            ▲
    │                     Alembic (changes the table structure)
    │
    └──► Celery task .delay() ──► Redis (queue) ──► Worker (does slow jobs)
```

---

## 🛠️ Setup & running

| Word | What it is (simple) | Why we use it | Without it 😱 |
|---|---|---|---|
| **Poetry** | a package manager: installs libraries and locks versions | everyone gets the **same versions** (`poetry.lock`) | "works on my machine", broken by version clashes |
| **Virtual env (.venv)** | a private folder of packages for one project | Project A and Project B can need different versions | installing globally breaks other projects |
| **pyproject.toml** | the project's config file | lists dependencies + tool settings (black, flake8) | settings scattered everywhere |
| **uvicorn** | the **server** that listens on a port | FastAPI can't open a port by itself | your API can't receive any request |
| **ASGI** | the standard "plug" between server and app | lets uvicorn talk to FastAPI, and supports async | — |
| **`--reload`** | restarts the server when you save | fast development | restart by hand after every change |

---

## ⚡ API layer

| Word | What it is (simple) | Why we use it | Without it 😱 |
|---|---|---|---|
| **API** | a door other programs use to ask your app for data | the frontend/mobile app talks to the backend | — |
| **REST** | a style: URL = noun, method = action | predictable, standard URLs (`GET /drivers/5`) | messy URLs like `/getDriverById` |
| **Endpoint / route** | one URL + method (`POST /drivers`) | each action has its own address | — |
| **FastAPI** | a Python framework for APIs | auto-validation, auto `/docs`, `Depends`, fast | write validation and docs by hand |
| **Swagger / OpenAPI** | the auto-generated `/docs` page | test and share the API without extra tools | write API docs by hand |
| **Pydantic** | checks and converts input data | bad input → a clean 422 instead of a crash | wrong data reaches the DB and causes 500 errors |
| **Schema** | the shape of the data (which fields, which types) | a clear contract between frontend and backend | guessing which fields exist |
| **Serialize / deserialize** | Python object ↔ JSON text | data must be text to travel over HTTP or into Redis | you can't send objects over the network |
| **Dependency Injection (`Depends`)** | FastAPI gives a route what it needs (DB session, user) | reusable, clean routes, easy to test | the same setup code copied into every route |
| **Middleware** | code that runs around **every** request | logging, timing, CORS in one place | the same code repeated in every route |
| **CORS** | browser rule: which websites may call your API | lets your React site (another domain) call the API safely | the browser blocks frontend requests |
| **Status code** | a number that says how it went (200, 404, 500) | the client knows instantly what happened | the client must read text to guess |
| **Idempotent** | doing it twice = the same result as once | safe retries: GET, PUT and DELETE are idempotent; POST is not | a retried POST creates duplicate orders |

---

## 🗄️ Database layer

| Word | What it is (simple) | Why we use it | Without it 😱 |
|---|---|---|---|
| **MySQL** | a relational database: tables + rows | stores data permanently, with relations and rules | data is lost on restart |
| **ORM** | tables ↔ Python classes, rows ↔ objects | write Python instead of SQL, and stay safe from SQL injection | raw SQL strings everywhere, open to injection |
| **SQLAlchemy** | Python's most popular ORM | models, queries, sessions, relationships | — |
| **Model** | a Python class = one table | defines columns in code | — |
| **Engine** | the connection pool to the DB (**1 per app**) | reuses connections, which is fast | opening a new connection every time is slow |
| **Session** | one unit of work (**1 per request**), like a shopping cart | collects changes, then `commit` saves them all together | half-saved data, leaked connections |
| **`get_db`** | opens a session per request and **always closes** it | no connection leaks | the DB runs out of connections → the app freezes |
| **Commit / Rollback** | save everything / undo everything | all or nothing | half-finished, broken data |
| **Transaction** | a group of changes that succeed or fail **together** | money moved = taken from A **and** added to B | money disappears |
| **Index** | a "book index" for a column | very fast searches on big tables | full table scans = slow queries |
| **Foreign key** | a column pointing to another table's id | links data (order → driver) and blocks invalid links | orders pointing to drivers that don't exist |
| **N+1 problem** | 1 query + 1 extra query per item | — (it's a bug to avoid) | 101 queries instead of 1 → slow page |
| **Eager loading (`joinedload`)** | load related data in the **same** query | fixes N+1 | slow, chatty DB calls |
| **Soft delete** | mark `is_deleted = 1` instead of deleting | can undo, keeps history and audits | data gone forever |
| **Multi-tenant (`client_id`)** | one app serves many companies; each sees only its own data | data privacy between clients | Client A sees Client B's orders 🚨 |

---

## 🔄 Migrations: Alembic ⭐

| Word | What it is (simple) | Why we use it | Without it 😱 |
|---|---|---|---|
| **Migration** | a **file** describing one change to the DB structure ("add email column") | every change is recorded, ordered and repeatable | people run ALTER by hand, and every DB ends up different |
| **Alembic** | the tool that creates and runs migrations for SQLAlchemy | **git for your database structure** | no history, no undo, no team sync |
| **autogenerate** | Alembic compares your models with the DB and writes the migration | saves writing ALTER by hand | — |
| **upgrade head** | apply all migrations up to the latest | bring any DB up to date with one command | — |
| **downgrade** | undo a migration | roll back a bad change | stuck with a broken schema |
| **head** | the latest migration | — | — |

**🎬 Story:** your team has 5 laptops + staging + production = 7 databases. You add an `email` column.
- ❌ Without Alembic: you message everyone "please run this ALTER". Someone forgets → production crashes.
- ✅ With Alembic: you commit the migration file, and everyone runs `alembic upgrade head`. All 7 DBs match ✅

🎤 **Why Alembic?**
> "Changing a SQLAlchemy model doesn't change the database. Alembic generates a migration file for each schema change, which goes into git like code. Every developer and server applies the same changes in the same order with `upgrade head`, and we can roll back with `downgrade`. `create_all` can only create new tables; it can't alter existing ones."

---

## ⚡ Cache: Redis

| Word | What it is (simple) | Why we use it | Without it 😱 |
|---|---|---|---|
| **Cache** | a fast **copy** of data you read often (the technique) | avoid repeating slow DB queries | every request hits the DB → slow, heavy load |
| **Redis** | an in-memory key-value store (the tool) | super fast (memory, not disk); also used as Celery's queue | — |
| **Cache HIT / MISS** | found in the cache / not found | HIT = fast; MISS = go to the DB once, then save | — |
| **TTL** | an expiry time on a cache key (`ex=300` = 5 min) | old data cleans itself up | stale data stays forever |
| **Cache invalidation** | delete the cache key after the data changes | users see fresh data | the user updates something but still sees the old value |

---

## 🥬 Background jobs: Celery ⭐

| Word | What it is (simple) | Why we use it | Without it 😱 |
|---|---|---|---|
| **Celery** | a tool that runs **slow jobs in the background** | the API answers instantly; slow work happens separately | the user waits 5–10 s for an SMS/email to send |
| **Task** | one background job, a function marked `@celery.task` | defines **what** work to do | — |
| **`.delay()`** | "put this task in the queue" | runs it in the background instead of now | calling `task()` directly blocks the request |
| **Broker** | the **queue** where tasks wait (Redis db 1) | holds the "tickets" until a worker is free | — |
| **Worker** | a separate process that picks up tasks and runs them | does the slow work outside the API | tasks just wait forever |
| **Result backend** | where task results are stored (Redis db 2) | check whether a task finished and what it returned | — |
| **Celery Beat** | a scheduler: drops tasks on a timer | daily reports, cleanup jobs (`crontab(hour=6, minute=0)`) | someone has to trigger jobs by hand |
| **Retry** | run the task again if it fails | SMS provider down for 1 min → retry, and it works | a failed SMS is lost forever |

**🎬 Story:** a restaurant 🍽️
- **API** = the cashier · **Task** = the order ticket 🎫 · **Broker (Redis)** = the ticket rail · **Worker** = the kitchen 👨‍🍳 · **Beat** = an alarm clock that creates tickets at fixed times ⏰
- The cashier doesn't cook. They write a ticket and serve the next customer.

🎤 **Why Celery?**
> "Some work is slow or unreliable, like sending SMS or emails, calling partner APIs, or generating reports. If the API did it inline, the user would wait, and a failure would break the request. With Celery, the API calls `.delay()` to put a task on a Redis queue and responds immediately, and a separate worker process runs the task, with retries if it fails. Celery Beat handles scheduled jobs."

🎤 **When NOT to use Celery?**
> "For fast work the user needs in the response, like a simple DB read. Celery adds complexity, so I use it only for slow, retryable or scheduled work."

---

## 🔐 Security

| Word | What it is (simple) | Why we use it | Without it 😱 |
|---|---|---|---|
| **Authentication** | proving **who** you are (login) | — | anyone can call the API |
| **Authorization** | checking **what** you're allowed to do | drivers can't delete clients | everyone can do everything |
| **JWT** | a signed token sent with each request | the server knows who you are without a session lookup | log in on every request |
| **Hashing (argon2)** | a one-way scramble of a password | a DB leak doesn't reveal passwords | passwords exposed in a leak 🚨 |
| **Permission decorator** | `@check_permission("...")` on a route | access rules in one line per route | permission code copied everywhere |
| **SQL injection** | an attacker puts SQL inside input | — (an attack to prevent: use the ORM or parameters) | an attacker reads or deletes your DB |

---

## 🧪 Quality & delivery

| Word | What it is (simple) | Why we use it | Without it 😱 |
|---|---|---|---|
| **pytest** | a testing framework | catch bugs before users do | every change might break something silently |
| **Fixture** | reusable test setup (a client, a fake DB) | no repeated setup code in tests | — |
| **Mock / patch** | a fake replacement for an external thing (SMS, Redis) | tests are fast and don't send real SMS | tests spam real users and are slow and flaky |
| **Lint (flake8)** | checks style + simple bugs | clean, consistent code; catches unused imports | messy code, more bugs in review |
| **black / isort** | auto-formats code / sorts imports | no style arguments in reviews | — |
| **mypy** | checks type hints | catches type bugs before running | — |
| **pre-commit** | runs the checks automatically before each commit | bad code never gets committed | forgetting to run lint |
| **Docker** | packs the app + its environment into an image | runs the same on every machine | "works on my machine" |
| **docker-compose** | starts many containers together | API + MySQL + Redis + worker with one command | starting 4 things by hand |
| **CI** | automatic checks on every push/PR | broken code is caught before merge | bugs reach production |
| **Env vars (.env)** | config outside the code (DB URL, secrets) | different settings per environment; secrets stay out of git | passwords committed to git 🚨 |
| **S3** | cloud file storage | store photos and PDFs cheaply; the DB keeps only the file key | huge files bloating the DB |
| **Presigned URL** | a temporary private download link | share private files safely for a limited time | files public forever |
| **Kafka** | an event stream: "this happened", many services listen | services react to events independently | services tightly coupled |

---

## ⏱️ Async words

| Word | What it is (simple) | Why it matters |
|---|---|---|
| **Sync (blocking)** | wait until each step finishes | simple, but idle while waiting |
| **Async** | while waiting on I/O, handle other work | one server handles many requests at once |
| **Coroutine** | what an `async def` function returns; it runs only when awaited | forgot `await` → it never runs |
| **Event loop** | the "waiter" that switches between async tasks | blocking it (`time.sleep`) freezes everything |
| **Thread pool** | where FastAPI runs plain `def` routes | blocking code is safe there |

---

# 🟦 Part 1 · Python Core

## 1.1 What is Python?

💡 **Idea:** A simple, readable, **interpreted**, **dynamically typed** language. Blocks are made with **indentation**, not `{ }`.

🧪 **Example**
```python
name = "Sam"          # no type needed: Python figures it out
if name:
    print("Hi", name) # the 4 spaces ARE the block
```

🎤 **Say this**
> "Python is an interpreted, dynamically typed language. Dynamic means a variable's type is decided at runtime, so I don't declare types. It uses indentation for blocks, which keeps the code clean. I use it for backend APIs with FastAPI."

**Interpreted** = Python reads and runs your file **line by line, top to bottom**, with no separate compile step. It works like a cook following a recipe one line at a time 👨‍🍳
**Used for:** backend APIs, automation scripts, data work, AI. Files end in `.py`.

🎤 **Interpreted vs compiled?**
> "A compiled language, like C or Go, is turned into machine code before running. Python is interpreted: the interpreter runs the code directly. Technically it first compiles to bytecode (`.pyc`), which the Python virtual machine then runs. That makes development fast, but raw execution is slower than compiled languages."

---

## 1.1a Installing & running Python

```bash
python3 --version     # Python 3.12.3
which python3         # where it's installed → /usr/bin/python3
python3               # opens the REPL (>>> prompt); type exit() to leave
python3 app.py        # run a file
```

| Task | Command |
|---|---|
| Check the version | `python3 --version` |
| Try code quickly | `python3` → the REPL |
| Run a file | `python3 app.py` |
| Install a package | `pip install x` / `poetry add x` |
| Project config file | `pyproject.toml` |
| Isolated packages | virtual env (`.venv/`) |
| Switch Python versions | `pyenv` |

💡 **REPL** = **R**ead, **E**val, **P**rint, **L**oop: type a line and see the result straight away.

⚠️ **Why `python3`, not `python`, on Ubuntu?** Older Linux systems used `python` for **Python 2**, which is outdated and incompatible. Ubuntu names the modern one `python3` (and `pip3`). Inside a virtual env, or with `poetry run`, plain `python` works.

🎤 "Python 2 reached end of life in 2020. Everything new is Python 3."

---

## 1.1b Comments, `print()` & variables

**Comments**
```python
# single-line comment

"""
Multi-line string. Used as a docstring
or a multi-line comment.
"""
```

**print()**
```python
print("Job", 5001, "assigned")    # Job 5001 assigned  (commas add a space)
print("a", "b", sep="-")          # a-b        sep = what goes BETWEEN the values
print("Loading", end="...")       # Loading... end = what goes at the END (default: new line)
```

**Variables** = a **name that points to a value** (a label on a box 📦)
```python
job_id = 5001
driver_name = "Ravi"
driver_name = "Amit"          # reassign anytime
job_id = "five"               # can even change type (dynamic typing)

x, y = 10, 20                 # several at once
x, y = y, x                   # swap in one line ✨
a = b = 0                     # the same value for both
MAX_QTY = 10                  # ALL_CAPS = "treat as a constant" (a convention, not enforced)
```

**Naming rules** (breaking these = an error)
| Rule | ✅ OK | ❌ Error |
|---|---|---|
| letters, digits, `_` only | `order_id` | `order-id` (read as minus!) |
| can't start with a digit | `driver_2` | `2nd_driver` |
| no spaces | `job_id` | `job id` |
| not a keyword | `class_name` | `class`, `if`, `None` |
| case-sensitive | `name` ≠ `Name` | a common bug |

**Naming style (PEP 8)** 🏢
| What | Style | Example |
|---|---|---|
| variables, functions | `snake_case` | `order_id`, `get_db()` |
| classes | `PascalCase` | `DriverCreate` |
| constants | `UPPER_CASE` | `CLIENT_ID` |
| internal/private | starts with `_` | `_helper()` |

🎤 **What is PEP 8?**
> "PEP 8 is Python's official style guide: snake_case names, 4-space indentation, sensible line lengths. Tools like black and flake8 enforce it automatically."

⚠️ **Traps**
- Python has **no `const`**. Anything can be reassigned; ALL_CAPS is only a signal.
- `x, y = 1, 2, 3` → ❌ ValueError: too many values to unpack.

---

## 1.2 Data types & operators

💡 **Idea:** The main types are `int`, `float`, `str`, `bool` and `None`.

| Operator | Meaning | Example |
|---|---|---|
| `/` | division, **always a float** | `10 / 2` → `5.0` |
| `//` | whole-number division | `7 // 2` → `3` |
| `%` | remainder | `7 % 2` → `1` |
| `**` | power | `2 ** 3` → `8` |

🧪 **Example**
```python
int("5")      # 5       text → number
str(5)        # "5"     number → text
float("3.5")  # 3.5
```

⚠️ **Traps**
- `"5" + 1` → ❌ **TypeError**. Python never converts types automatically.
- `"5" * 3` → `"555"`, because text gets repeated.
- `int("3.5")` → ❌ **ValueError**. Use `float()`.
- `input()` **always returns text** → `age = int(input("Age: "))`

---

## 1.3 Truthy & falsy

💡 **Idea:** In an `if`, "empty" values count as **False**.

**Falsy:** `0`, `""`, `[]`, `{}`, `set()`, `None`, `False`
**Everything else is truthy**, even `"0"`, `" "` and `[0]`.

🧪 **Example**
```python
orders = []
if not orders:
    print("No orders")   # ✅ prints
```

🎤 **Say this**
> "Empty collections, zero, empty strings and `None` are falsy, so I can write `if not items:` instead of `if len(items) == 0:`."

---

## 1.4 `is` vs `==`

💡 **Idea:**
- `==` asks: **same value?**
- `is` asks: **the very same object in memory?**

🧪 **Example**
```python
a = [1, 2]
b = [1, 2]
a == b     # True  (same value)
a is b     # False (two different lists)

x = None
x is None  # ✅ always use `is` for None
```

🎤 **Say this**
> "`==` compares values and `is` compares identity. I use `is` only for `None`, `True` and `False`, for example `if user is None:`."

---

## 1.5 f-strings

🧪 **Example**
```python
name, total = "Sam", 1250.5
print(f"Hi {name}, total is {total:.2f}")   # Hi Sam, total is 1250.50
```

⚠️ **Trap:** if you forget the `f`, `"Hi {name}"` prints `{name}` literally.

---

## 1.6 List · Tuple · Dict · Set ⭐

| Type | Looks like | Ordered? | Changeable? | Duplicates? | Use for |
|---|---|---|---|---|---|
| **list** | `[1, 2, 2]` | ✅ | ✅ | ✅ | a collection that grows or changes |
| **tuple** | `(1, 2)` | ✅ | ❌ | ✅ | fixed data, e.g. `(lat, lng)` |
| **dict** | `{"id": 1}` | ✅ (insertion order) | ✅ | keys unique | key → value lookup |
| **set** | `{1, 2}` | ❌ | ✅ | ❌ | unique items, fast `in` check |

🧪 **Example**
```python
items = ["box", "bag"]
items.append("pen")          # list can change
items[-1]                    # "pen"  (last item)
items[0:2]                   # ["box", "bag"]  (end not included)

point = (28.6, 77.2)         # tuple: can't change

driver = {"id": 1, "name": "Sam"}
driver.get("email", "N/A")   # "N/A"  safe read, no crash

ids = {1, 2, 2, 3}           # {1, 2, 3}  duplicates removed
```

🎤 **Say this: list vs tuple**
> "A list is **mutable**: I can add, change and remove items. A tuple is **immutable**, so once created it can't change. I use tuples for fixed data like coordinates, or when a function returns several values like `return a, b`. Tuples can also be dict keys, because they are hashable; lists can't."

🎤 **Say this: when to use a set**
> "A set holds unique items. I use it to remove duplicates, or for fast membership checks, because `x in my_set` is O(1), while on a list it's O(n)."

⚠️ **Traps**
- `x.sort()` returns **None** (it sorts in place). `sorted(x)` returns a **new** list.
- `d["missing"]` → ❌ **KeyError**. Use `d.get("missing")`.
- `{}` is an empty **dict**. An empty set is `set()`.
- `("x")` is just a string. A one-item tuple needs a comma: `("x",)`
- `b = a` does **not** copy. Both names point to the same list → use `a.copy()`

---

## 1.7 Loops

🧪 **Example**
```python
for i in range(1, 4):              # 1, 2, 3  (end not included)
    print(i)

for i, name in enumerate(["A", "B"], start=1):
    print(i, name)                  # 1 A, 2 B   → index + value

for key, value in driver.items():   # loop a dict
    print(key, value)

names = ["Sam", "Ravi"]
vans  = ["VAN-1", "VAN-2"]
for n, v in zip(names, vans):       # 2 lists together
    print(n, v)
```

**`while`, `break`, `continue`, loop `else`**
```python
n = 0
while n < 5:
    n += 1
    if n == 2:
        continue            # skip the rest of this round
    if n == 4:
        break               # stop the loop completely
    print(n)                # 1, 3

for d in drivers:
    if d["id"] == 7:
        print("found")
        break
else:                       # runs ONLY if the loop did NOT break
    print("not found")
```

**Useful built-ins**
```python
nums = [3, 8, 1]
sum(nums), min(nums), max(nums), len(nums)   # 12, 1, 8, 3
any(n > 5 for n in nums)    # True  → at least one is > 5
all(n > 0 for n in nums)    # True  → every one is > 0
```

⚠️ **Traps**
- There's no `i++` in Python → write `i += 1`.
- `zip` stops at the **shortest** list.
- Don't add or remove dict keys while looping over that dict.
- A `while` loop whose condition never changes → an infinite loop.

---

## 1.8 Comprehensions

💡 **Idea:** Build a list in one line: **[ what  for item in list  if condition ]**

🧪 **Example**
```python
nums = [3, -1, 5]
[x * 2 for x in nums if x > 0]          # [6, 10]
{n: len(n) for n in ["ab", "abc"]}      # dict: {'ab': 2, 'abc': 3}
{x % 3 for x in range(10)}              # set:  {0, 1, 2}
```

🎤 **Say this**
> "A comprehension builds a list, dict or set in one readable line, combining a loop, a transform and an optional filter. If the logic gets complex, I switch back to a normal loop for readability."

⚠️ **Trap:** with a plain filter, `if` goes at the **end**. When you choose a value with `if/else`, it goes at the **front**:
`[x if x > 0 else 0 for x in nums]`

---

## 1.9 Functions ⭐

🧪 **Example**
```python
def fee(total, rate=0.1):        # default values go LAST
    return total * rate

fee(1000)                        # 100.0
fee(rate=0.2, total=1000)        # 200.0  keyword args, any order

def stats(nums):
    return min(nums), max(nums)  # returns ONE tuple

low, high = stats([4, 9, 1])     # unpack → 1, 9
```

- A function with no `return` gives back **`None`**
- `return a, b` gives back a **tuple** `(a, b)`

**Docstrings: explain what a function does**
```python
def fee(total: float, rate: float = 0.1) -> float:
    """Return the delivery fee for an order total."""
    return total * rate

help(fee)        # shows the docstring
```
🎤 "I keep functions small, doing one job each, with clear names, type hints and a docstring when the purpose isn't obvious."

---

## 1.10 `*args` and `**kwargs` ⭐

💡 **Idea:**
- `*args` collects **extra positional** values into a **tuple**
- `**kwargs` collects **extra named** values into a **dict**

🧪 **Example**
```python
def f(a, *args, **kwargs):
    print(a, args, kwargs)

f(1, 2, 3, x=4, y=5)
# 1 (2, 3) {'x': 4, 'y': 5}

# The reverse: unpack when calling
nums = [1, 2, 3]
print(*nums)                  # same as print(1, 2, 3)
data = {"name": "Sam"}
Driver(**data)                # same as Driver(name="Sam")
```

🎤 **Say this**
> "`*args` collects any number of positional arguments into a **tuple**, and `**kwargs` collects keyword arguments into a **dict**. The order is: normal parameters, then `*args`, then `**kwargs`. I mostly use them in **decorators**, where the wrapper has to accept whatever the original function takes. I also use `**` to unpack a dict, like `Driver(**body.model_dump())`."

---

## 1.11 Lambda

💡 **Idea:** A tiny function with no name and **one expression**.

🧪 **Example**
```python
orders = [{"id": 1, "qty": 5}, {"id": 2, "qty": 2}]
sorted(orders, key=lambda o: o["qty"])            # sort by qty
sorted(orders, key=lambda o: o["qty"], reverse=True)
```

🎤 **Say this**
> "A lambda is a small anonymous function with one expression. I use it as a quick `key` for `sorted`, `max` or `min`. For anything bigger, I write a normal `def`."

---

## 1.12 Mutable default argument ⭐ (classic interview question)

💡 **Idea:** A default value is created **once**, when the function is defined, and not on every call.

🧪 **Example**
```python
def add(item, items=[]):          # ❌
    items.append(item)
    return items

add("a")   # ['a']
add("b")   # ['a', 'b']   😱 the same list is reused!

def add(item, items=None):        # ✅
    if items is None:
        items = []
    items.append(item)
    return items
```

🎤 **Say this**
> "Default values are evaluated only once, when the function is defined. So a mutable default like `[]` is **shared across all calls**, and data leaks between them. The fix is to default to `None` and create a new list inside the function."

---

## 1.13 Scope

💡 **Idea:** Only **functions** (and classes/modules) create a new scope. `if` and `for` blocks don't.

🧪 **Example**
```python
for i in range(3):
    last = i
print(i, last)      # 2 2  ← still exists after the loop

def f():
    secret = 1
print(secret)       # ❌ NameError: it only lived inside f
```

⚠️ **Trap:** a variable that's only set inside an `if` might not exist. Give it a starting value before the `if`.

---

## 1.14 Errors & exceptions ⭐

🧪 **Example**
```python
try:
    qty = int(text)
except ValueError as e:
    print("Not a number:", e)
else:
    print("Runs only if NO error")
finally:
    print("ALWAYS runs (cleanup)")
```

```python
raise ValueError("qty must be positive")       # raise your own

class OrderNotFound(Exception):                # custom exception
    pass
```

| Error | Usually means |
|---|---|
| `NameError` | typo / variable not defined |
| `TypeError` | wrong type (`"5" + 1`) |
| `ValueError` | right type, bad value (`int("abc")`) |
| `KeyError` | missing dict key |
| `IndexError` | list index out of range |
| `AttributeError` | object has no such attribute |

🎤 **Say this**
> "I wrap risky code in `try`, catch **specific** exceptions in `except`, use `else` for code that should run only on success, and `finally` for cleanup that must always happen, like closing a DB session. I avoid a bare `except:` because it hides real bugs."

⚠️ **Traps**
- A bare `except:` catches everything, even typos and Ctrl+C. Always name the exception.
- To debug a traceback, read the **last line** first.

---

## 1.15 Modules, packages & environments

💡 **Idea:**
- **Module** = one `.py` file
- **Package** = a folder with `__init__.py`
- **Virtual environment** = each project gets its own package versions

🧪 **Example**
```python
import json
from datetime import datetime
from app.services.order.models import Orders    # absolute import

if __name__ == "__main__":     # runs only when you run THIS file directly
    main()
```

```bash
poetry install          # install all dependencies
poetry add redis        # add a package
poetry run pytest       # run a tool inside the env
```

🎤 **Say this: what is `if __name__ == "__main__"`?**
> "Every file has a `__name__`. When you run the file directly, it's `"__main__"`. When it's imported, it's the module name. So code under that check runs only when the file is executed directly, not when it's imported."

🎤 **Say this: why a virtual env / Poetry?**
> "Each project needs its own package versions. Poetry manages dependencies in `pyproject.toml`, locks exact versions in `poetry.lock`, and creates an isolated environment, so every developer gets the same setup."

⚠️ **Traps**
- **Circular import:** A imports B and B imports A → ImportError.
- Avoid `from x import *`.

---

## 1.16 Files & JSON

🧪 **Example**
```python
import json

with open("data.json") as f:        # `with` closes the file automatically
    data = json.load(f)             # file → Python

with open("out.json", "w") as f:
    json.dump(data, f, indent=2)    # Python → file

text = json.dumps({"qty": 5})       # Python → string
obj  = json.loads(text)             # string → Python
```

| Remember | |
|---|---|
| **s = string** | `loads` / `dumps` |
| **no s = file** | `load` / `dump` |
| `"r"` | read |
| `"w"` | write (⚠️ **erases** the file first) |
| `"a"` | append to the end |

⚠️ **Trap:** `json.dumps(datetime.now())` → ❌ TypeError. Use `default=str`, or Pydantic's `model_dump(mode="json")`.

⭐ **Group-by pattern (very common):**
```python
totals = {}
for o in orders:
    totals[o["city"]] = totals.get(o["city"], 0) + o["qty"]
```

---

# 🟪 Part 2 · OOP: Classes

## 2.1 Class, object, `self`, `__init__`

💡 **Idea:** A class is a **cookie cutter** 🍪 and an object is a **cookie** made from it.

🧪 **Example**
```python
class Driver:
    def __init__(self, name):       # runs when the object is created
        self.name = name            # data stored ON this object

    def hello(self):                # a method (an action)
        return f"Hi {self.name}"

d = Driver("Sam")                   # no `new` keyword
d.hello()                           # "Hi Sam"
```

🎤 **Say this: what is `self`?**
> "`self` is the current object. When I call `d.hello()`, Python actually calls `Driver.hello(d)`, so `self` is `d`. It's how a method reaches that object's own data."

🎤 **Say this: what is `__init__`?**
> "It's the initializer: it runs automatically when an object is created and sets up its attributes."

---

## 2.2 Inheritance & `super()`

🧪 **Example**
```python
class Vehicle:
    def __init__(self, plate):
        self.plate = plate

class Van(Vehicle):                     # Van IS A Vehicle
    def __init__(self, plate, cargo):
        super().__init__(plate)         # let the parent set up `plate`
        self.cargo = cargo
```

🎤 **Say this**
> "Inheritance lets a child class reuse the parent's code. I call `super().__init__()` so the parent's setup also runs. Python supports **multiple inheritance**. In our project, models inherit from a `TimestampMixin` and a base class, so every table automatically gets audit columns like `created_at` and `updated_at`."

---

## 2.3 The 4 pillars of OOP

| Pillar | Simple meaning | Python example |
|---|---|---|
| **Encapsulation** | keep data + methods together, hide the inside details | `self._balance` (the `_` means "internal") |
| **Inheritance** | a child reuses the parent | `class Van(Vehicle)` |
| **Polymorphism** | same method name, different behaviour | `Car.move()` vs `Bike.move()` |
| **Abstraction** | show only what's needed | a base class that defines `send()`, with subclasses for SMS/email |

---

## 2.4 `@property`, `@classmethod`, `@staticmethod`

🧪 **Example**
```python
class Order:
    def __init__(self, price, qty):
        self.price, self.qty = price, qty

    @property
    def total(self):                    # use like a value: o.total
        return self.price * self.qty

    @classmethod
    def from_dict(cls, d):              # another way to create an object
        return cls(d["price"], d["qty"])

    @staticmethod
    def is_valid_qty(q):                # a plain helper: no self, no cls
        return q > 0

o = Order.from_dict({"price": 10, "qty": 3})
o.total            # 30  ← no brackets!
```

| | Gets | Used for |
|---|---|---|
| normal method | `self` (the object) | work on one object |
| `@classmethod` | `cls` (the class) | alternative constructors |
| `@staticmethod` | nothing | a helper that belongs with the class |
| `@property` | `self` | a computed value read like an attribute |

---

## 2.5 Dunder (magic) methods

🧪 **Example**
```python
class Driver:
    def __init__(self, name):
        self.name = name

    def __repr__(self):                 # how it prints when debugging
        return f"Driver({self.name!r})"

    def __eq__(self, other):            # what == means
        return self.name == other.name
```
Common ones: `__init__`, `__repr__`, `__str__`, `__eq__`, `__len__`

---

## 2.6 Different ways to make a class

| Style | Who writes `__init__` | Use for |
|---|---|---|
| plain class | **you** | classes with logic |
| `@dataclass` | Python | simple data holders |
| Pydantic `BaseModel` | Pydantic | API input/output + validation |
| SQLAlchemy model | the SQLAlchemy base | database tables |

🧪 **Example**
```python
from dataclasses import dataclass

@dataclass
class Point:
    x: float
    y: float          # __init__, __repr__ and __eq__ are written for you
```

⚠️ **Traps**
- Forgot `self` in a method → TypeError ("takes 0 positional arguments but 1 was given").
- A **list as a class attribute** is shared by all objects → create it in `__init__` instead.

---

# 🟧 Part 3 · Advanced Python

## 3.1 Type hints

💡 **Idea:** Labels that say what type to expect. **Plain Python doesn't enforce them**, but FastAPI, Pydantic and mypy **use** them.

🧪 **Example**
```python
def fee(total: float) -> int: ...
name: str | None = None              # optional
ids: list[int] = [1, 2]
stock: dict[str, int] = {"box": 5}
```

🎤 **Say this**
> "Type hints document the expected types. Python itself doesn't check them at runtime, but tools do: mypy catches mistakes before running, and FastAPI uses the hints to **validate** input, **convert** types and generate the **/docs** page."

**More hint types**
```python
from typing import Any, Callable

def run(fn: Callable[[int], str]) -> None: ...   # a function that takes int, returns str
data: dict[str, Any] = {}                         # Any = any type (use rarely)
DriverId = int                                    # a type alias, for readability
```

⚠️ **Trap:** `Optional[str]` with no default is still **required**. Add `= None`.

---

## 3.2 Decorators ⭐⭐ (asked very often)

💡 **Idea:** A function that **wraps** another function to add work **before/after**, without changing the original code.

🧪 **Example**
```python
import functools

def log(fn):
    @functools.wraps(fn)              # keep fn's name + signature
    def wrapper(*args, **kwargs):
        print("before")
        result = fn(*args, **kwargs)
        print("after")
        return result                 # ⚠️ don't forget!
    return wrapper

@log                                  # same as: make_tea = log(make_tea)
def make_tea():
    print("tea")
```

**A decorator that takes arguments** (like `check_permission("...")`) adds one more layer:
```python
def check_permission(perm):
    def decorator(fn):
        @functools.wraps(fn)
        def wrapper(*args, **kwargs):
            # check the user has `perm`, else raise 403
            return fn(*args, **kwargs)
        return wrapper
    return decorator
```

🎤 **Say this**
> "A decorator is a function that takes a function and returns a wrapped version, adding behaviour before or after it without changing its code. `@log` above a function is the same as `f = log(f)`. In our FastAPI project every route uses them: `@router.get` registers the route, `@jwt_required` checks the token and `@check_permission` checks access. The order matters: `@router.get` must be on **top**, because decorators apply bottom-up. I always use `functools.wraps` so FastAPI can still see the real function's parameters."

⚠️ **Traps**
- Forgot `return result` → the function returns `None`.
- Forgot `@functools.wraps` → the name and signature are lost, and FastAPI routes break.
- `@router.get` not on top → the auth decorators above it never run 🚨

---

## 3.3 Closures

💡 **Idea:** An inner function **remembers** variables from the outer function, even after the outer one has finished.

🧪 **Example**
```python
def multiplier(n):
    def inner(x):
        return x * n          # remembers n
    return inner

double = multiplier(2)
double(5)                     # 10
```
🎤 "Decorators work because of closures: the wrapper remembers `fn`."

---

## 3.3a Iterables & iterators

💡 **Idea:**
- **Iterable** = anything you can loop over (list, str, dict, file)
- **Iterator** = the object that hands out items **one at a time** with `next()`

🧪 **Example**
```python
nums = [1, 2]
it = iter(nums)     # get an iterator
next(it)            # 1
next(it)            # 2
next(it)            # ❌ StopIteration → that's how a `for` loop knows to stop
```
🎤 "A `for` loop calls `iter()` on the iterable, then `next()` repeatedly until it gets `StopIteration`. Generators are an easy way to write iterators."

---

## 3.4 Generators & `yield` ⭐

💡 **Idea:**
- `return` gives a value and **ends** the function
- `yield` gives a value and **pauses**, and can resume later

🧪 **Example**
```python
def count():
    yield 1
    yield 2

for n in count():
    print(n)                  # 1, 2

[x * 2 for x in rows]         # list: everything in memory now
(x * 2 for x in rows)         # generator: one item at a time (low memory)
```

**⭐ The real one, `get_db`:**
```python
def get_db():
    db = SessionLocal()       # open a session
    try:
        yield db              # the route runs here
    finally:
        db.close()            # always closes, even on error
```

🎤 **Say this**
> "`return` ends the function; `yield` pauses it and makes it a **generator**. Generators produce items lazily, so they save memory on big data. In FastAPI we use `yield` in `get_db`: it opens a session, yields it to the route, and after the response it resumes and closes the session in `finally`. With `return` there'd be no cleanup step, and we'd leak DB connections."

⚠️ **Trap:** a generator can only be used **once**. After one loop it's empty.

---

## 3.5 Context managers (`with`)

💡 **Idea:** Setup + **guaranteed cleanup**, even if an error happens.

🧪 **Example**
```python
with open("a.txt") as f:      # opens
    data = f.read()
# closed automatically here ✅

from contextlib import contextmanager

@contextmanager
def timer():
    start = time.time()
    yield
    print("took", time.time() - start)
```

🎤 "`with` guarantees cleanup: closing files, DB sessions and locks, even when there's an exception."

---

## 3.6 Async / await ⭐

💡 **Idea:** While waiting on slow I/O (network, DB), let the server **handle other requests** instead of sitting idle. It works like a waiter serving other tables while the kitchen cooks 🍽️

🧪 **Example**
```python
import asyncio

async def fetch():
    await asyncio.sleep(1)    # waits without blocking others
    return "data"

async def main():
    a, b = await asyncio.gather(fetch(), fetch())   # both run together (~1s)

asyncio.run(main())
```

🎤 **Say this: `def` vs `async def` in FastAPI?**
> "FastAPI runs a plain `def` route in a **thread pool**, so blocking code like a normal SQLAlchemy session is fine there. An `async def` route runs on the **event loop**, so everything inside must be awaitable. A blocking call like `time.sleep` or a sync DB call would freeze the whole server. Our project uses plain `def`, because the DB layer is synchronous."

⚠️ **Traps**
- Forgot `await` → you get a coroutine object, and the code **never runs**.
- `time.sleep()` inside `async def` freezes the whole server → use `await asyncio.sleep()`.

---

## 3.7 Dates, money, enums, logging

```python
from datetime import datetime, timezone
datetime.now(timezone.utc)            # ✅ timezone-aware; store UTC

from decimal import Decimal
Decimal("0.1") + Decimal("0.2")       # Decimal('0.3') ✅ exact
0.1 + 0.2                             # 0.30000000000000004 ❌

from enum import Enum
class Status(Enum):
    ACTIVE = "Active"
Status.ACTIVE.value                   # "Active"

import logging
logger = logging.getLogger(__name__)
try:
    risky()
except Exception:
    logger.exception("failed")        # message + full traceback
```

🎤 **Say this: why Decimal for money?**
> "Floats are stored in binary and can't represent many decimals exactly, so `0.1 + 0.2` isn't exactly `0.3`. For money I use `Decimal`, created from a **string**, and `DECIMAL(10,2)` in MySQL."

⚠️ **Traps**
- `Decimal(0.1)` copies the float's error → use `Decimal("0.1")`.
- `datetime.now()` has no timezone. Always pass `timezone.utc`.
- Use `logger` instead of `print` in real code: you get levels, the file name, and output you can switch off.

---

# 🟩 Part 4 · FastAPI

## 4.1 What is FastAPI, and why uvicorn? ⭐

💡 **Idea:**
- **FastAPI** = the framework where you write routes
- **uvicorn** = the **ASGI server** that listens on a port and passes requests to FastAPI

🧪 **Example**
```python
from fastapi import FastAPI
app = FastAPI()

@app.get("/health")
def health():
    return {"status": "ok"}
```
```bash
poetry run uvicorn app.main:app --reload     # dev: restarts on save
# open http://127.0.0.1:8000/docs
```

🎤 **Say this: why FastAPI?**
> "FastAPI is a modern Python framework for APIs. It's fast, it uses **type hints** to validate and convert input automatically through Pydantic, and it generates interactive **Swagger docs** at `/docs` for free. It also has built-in dependency injection with `Depends`."

🎤 **Say this: why uvicorn?**
> "FastAPI is just the application. It can't open a port by itself. Uvicorn is an ASGI server: it listens on the port, passes each request to the FastAPI app and sends the response back. In development I use `--reload`. In production it's often gunicorn running several uvicorn workers."

---

## 4.2 HTTP methods & status codes ⭐

| Method | Action | Example |
|---|---|---|
| GET | read | `GET /drivers` |
| POST | create | `POST /drivers` |
| PUT | replace all fields | `PUT /drivers/5` |
| PATCH | update some fields | `PATCH /drivers/5` |
| DELETE | delete | `DELETE /drivers/5` |

| Code | Meaning |
|---|---|
| **200** | OK |
| **201** | Created |
| **400** | Bad request (breaks a business rule) |
| **401** | Unauthorized: *who are you?* (no or bad token) |
| **403** | Forbidden: *I know you, but you're not allowed* |
| **404** | Not found |
| **422** | Validation error (FastAPI sends it automatically) |
| **500** | Server error (our bug) |

🎤 **Say this: 401 vs 403**
> "401 means we don't know who you are: the token is missing or invalid. 403 means we know who you are, but you don't have permission."

**REST rules:** the URL is a **noun** and the method is the **action**.
✅ `GET /drivers/5` ❌ `GET /getDriver?id=5`

---

## 4.3 Path, query and body parameters ⭐

💡 **Idea:** FastAPI decides where each parameter comes from:

| If the parameter is... | It comes from |
|---|---|
| in the URL path `{id}` | **path** |
| a Pydantic model | the **body** (JSON) |
| anything else | the **query** string `?page=2` |

🧪 **Example**
```python
@app.get("/drivers/{driver_id}")
def get_driver(driver_id: int, active: bool = True):
    ...
# GET /drivers/5?active=false
# driver_id = 5 (path), active = False (query)

@app.post("/drivers", status_code=201)
def create(body: DriverCreate):        # body = JSON
    ...
```

⚠️ **Traps**
- A query param with **no default** is **required**.
- Route order: put `/drivers/stats` **before** `/drivers/{id}`, or "stats" gets read as an id → 422.

---

## 4.4 APIRouter

🧪 **Example**
```python
# routers/drivers.py
router = APIRouter(prefix="/drivers", tags=["Drivers"])

@router.get("/")
def list_drivers(): ...

# main.py
app.include_router(router)
```
🎤 "Routers split the routes into files by feature, each with its own prefix and tag, and then `include_router` plugs them into the app."

---

## 4.5 Dependency Injection: `Depends` ⭐

💡 **Idea:** Tell FastAPI *"before running this route, run this function and give me its result."*

🧪 **Example**
```python
@router.get("/drivers")
def list_drivers(db: Session = Depends(get_db)):
    return db.query(Driver).all()
```

🎤 **Say this**
> "`Depends` is FastAPI's dependency injection. I declare what a route needs, like a DB session or the current user, and FastAPI runs that function and passes in the result. It keeps routes clean, the logic reusable, and testing easy, because in tests I can swap a dependency with `app.dependency_overrides[get_db] = fake_db`."

⚠️ **Trap:** `Depends(get_db)` ✅, not `Depends(get_db())` ❌. Pass the function, don't call it.

---

## 4.6 `response_model`

🧪 **Example**
```python
@router.get("/users/{id}", response_model=UserOut)
def get_user(id: int): ...
```
🎤 "`response_model` filters and validates the output, so fields that aren't in `UserOut`, like `password_hash`, are never sent to the client."

---

## 4.7 Raising errors

🧪 **Example**
```python
from fastapi import HTTPException

driver = db.query(Driver).filter(Driver.id == id).first()
if not driver:
    raise HTTPException(status_code=404, detail="Driver not found")
```
- An uncaught exception → **500**
- Wrong input type → **422**, automatically

---

## 4.8 Middleware

💡 **Idea:** Code that runs **around every request**, for things like logging, CORS and timing.

🧪 **Example**
```python
@app.middleware("http")
async def timer(request, call_next):
    start = time.time()
    response = await call_next(request)
    response.headers["X-Time"] = str(time.time() - start)
    return response
```
⚠️ The middleware added **last** runs **first**.

---

## 4.9a Request & Response objects + parts of a request

**Parts of an HTTP request:**
| Part | Example |
|---|---|
| Method | `POST` |
| URL + path | `/drivers/5` |
| Query | `?page=2&limit=10` |
| Headers | `Authorization: Bearer <token>`, `Content-Type: application/json` |
| Body | `{"name": "Sam"}` |

🧪 **Example**
```python
from fastapi import Request, Response

@router.get("/drivers/{id}")
def get_driver(id: int, request: Request, response: Response):
    token = request.headers.get("Authorization")
    client_id = request.state.client_id          # 🏢 set by the auth decorator
    if not found:
        response.status_code = 404               # set the code without raising
        return {"message": "Not found"}
```

🏢 **Standard response shape in dms-backend:** every route returns `CustomResponseSchema(message, code, error, data)`, so the frontend always gets the same structure.

---

## 4.9 The request flow (great for "explain how a request works")

```
Client → uvicorn → middleware → route decorators (@jwt_required, @check_permission)
       → Depends (get_db) → Pydantic validates body → route function
       → DB / cache → response_model filters → JSON response → client
```

---

# 🟨 Part 5 · Pydantic

## 5.1 BaseModel, validation, Field

💡 **Idea:** Describe the data shape with type hints. Pydantic **validates and converts** it.

🧪 **Example**
```python
from pydantic import BaseModel, Field

class DriverCreate(BaseModel):
    name: str = Field(..., min_length=2)     # ... = required
    age: int = Field(18, ge=18, le=70)       # default 18, between 18 and 70
    phone: str | None = None                 # optional

DriverCreate(name="Sam", age="25")   # ✅ "25" → 25
DriverCreate(name="S", age="abc")    # ❌ ValidationError → 422 in FastAPI
```

🎤 **Say this**
> "Pydantic validates data using type hints. It converts compatible values, like `"25"` to `25`, and raises a clear error for invalid ones, which FastAPI turns into a 422. I use `Field` for rules like min length or value ranges."

---

## 5.1a Nested models & custom validators

```python
class Item(BaseModel):
    sku: str
    qty: int

class OrderCreate(BaseModel):
    customer: str
    items: list[Item]                 # a list of nested models

    @field_validator("customer")
    @classmethod
    def not_blank(cls, v):
        if not v.strip():
            raise ValueError("customer is required")
        return v
```
🎤 "Pydantic validates nested JSON automatically. For custom rules I use `field_validator` for one field, or `model_validator` for rules across several fields."

---

## 5.2 Create · Update · Response schemas ⭐

| Schema | Purpose | Example fields |
|---|---|---|
| **Create** | what the client sends to create | `name`, `email` (required) |
| **Update** | partial update | all fields optional |
| **Response** | what we send back | `id`, `name`, `created_at` (no password!) |

```python
class DriverOut(BaseModel):
    id: int
    name: str
    model_config = ConfigDict(from_attributes=True)   # read from an ORM object
```

**⭐ PATCH: update only the fields that were sent**
```python
data = body.model_dump(exclude_unset=True)
for key, value in data.items():
    setattr(driver, key, value)
db.commit()
```

🎤 **Say this: why separate schemas?**
> "Each direction needs different fields. Create has the required inputs, Update makes everything optional for PATCH, and Response controls what we expose, so sensitive fields like passwords never leave the API."

| Pydantic v2 method | Does |
|---|---|
| `model_dump()` | object → dict |
| `model_dump(mode="json")` | dict that's safe for JSON (dates → strings) |
| `model_dump(exclude_unset=True)` | only the fields the client sent |
| `model_validate(obj)` | dict/ORM → model |

⚠️ **Traps**
- `Optional[str]` without `= None` is still required.
- A `model_validator(mode="after")` must `return self`.

---

# 🟫 Part 6 · SQL

## 6.1 Basics

| Term | Meaning |
|---|---|
| Database | a folder of tables |
| Table | like a sheet |
| Row | one record |
| Column | one field |
| **Primary key** | a unique id for each row |
| **Foreign key** | a column pointing to another table's primary key |

**Common data types:** `INT`, `VARCHAR(100)`, `DATE`, `DATETIME`/`TIMESTAMP`, `BOOLEAN` (stored as 1/0), `DECIMAL(10,2)` (money), `ENUM(...)`

**Constraints:** `PRIMARY KEY`, `AUTO_INCREMENT`, `NOT NULL`, `UNIQUE`, `DEFAULT`, `CHECK`, `FOREIGN KEY`

---

## 6.1a DDL: create & change tables, users & permissions

```sql
CREATE DATABASE IF NOT EXISTS mini_dms;
USE mini_dms;                                  -- forgot this → ERROR 1046 "No database selected"

CREATE TABLE drivers (
  id         INT AUTO_INCREMENT PRIMARY KEY,
  name       VARCHAR(100) NOT NULL,
  email      VARCHAR(100) UNIQUE,
  salary     DECIMAL(10, 2),
  is_deleted BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

ALTER TABLE drivers ADD COLUMN phone VARCHAR(20);
ALTER TABLE drivers DROP COLUMN phone;
ALTER TABLE drivers MODIFY COLUMN name VARCHAR(150) NOT NULL;   -- change the type
ALTER TABLE drivers CHANGE COLUMN city location VARCHAR(150);   -- rename + type
DESCRIBE drivers;
```
| | DDL | DML | DQL |
|---|---|---|---|
| Changes | the **structure** | the **data** | nothing (only reads) |
| Commands | CREATE, ALTER, DROP, TRUNCATE | INSERT, UPDATE, DELETE | SELECT |

⚠️ `MODIFY` replaces the **whole** column definition, so repeat `NOT NULL` or you'll lose it.

**Users & permissions (least privilege)**
```sql
CREATE USER 'mini_user'@'localhost' IDENTIFIED BY '...';
GRANT ALL PRIVILEGES ON mini_dms.* TO 'mini_user'@'localhost';   -- ONE database only
SHOW GRANTS FOR 'mini_user'@'localhost';
```
🎤 "App users get only the access they need, on their own database. `*.*` with grant option is admin-level and shouldn't be used for apps."

**Backup & restore**
```bash
mysqldump -u mini_user -p mini_dms > backup.sql     # save structure + data
mysql     -u mini_user -p mini_dms < backup.sql     # restore
```

---

## 6.2 The SELECT order ⭐

```sql
SELECT city, COUNT(*) AS total     -- 5. pick columns
FROM orders                        -- 1. which table
WHERE status = 'D'                 -- 2. filter rows
GROUP BY city                      -- 3. make groups
HAVING COUNT(*) > 5                -- 4. filter groups
ORDER BY total DESC                -- 6. sort
LIMIT 10 OFFSET 20;                -- 7. paginate
```
**Writing order:** SELECT → FROM → WHERE → GROUP BY → HAVING → ORDER BY → LIMIT

**Pagination:** `OFFSET = (page − 1) × limit`

**Filters:**
```sql
WHERE name LIKE 'A%'                -- starts with A  (% = any, _ = one char)
WHERE id IN (1, 2, 3)
WHERE salary BETWEEN 50000 AND 70000   -- both ends included
WHERE email IS NULL                 -- ✅ never `= NULL`
```

---

## 6.3 CRUD + DELETE vs TRUNCATE vs DROP

```sql
INSERT INTO drivers (name, email) VALUES ('Sam', 's@x.com');
UPDATE drivers SET name = 'Ram' WHERE id = 5;
DELETE FROM drivers WHERE id = 5;
```

| Command | Removes | Table stays? | Undo? | Auto-increment |
|---|---|---|---|---|
| `DELETE` | chosen rows (WHERE) | ✅ | ✅ inside a transaction | keeps counting |
| `TRUNCATE` | all rows, fast | ✅ empty | ❌ | resets to 1 |
| `DROP` | the whole table | ❌ | ❌ | gone |

🎤 "TRUNCATE empties the table but keeps its structure. DROP removes the table completely."

🏢 **Soft delete:** `UPDATE drivers SET is_deleted = 1 WHERE id = 5;`, then every query filters on `is_deleted = 0`. You can undo it, and history is kept.

⚠️ **UPDATE/DELETE without WHERE** changes **every row** 😱

---

## 6.4 JOINs ⭐

```
drivers              orders
id | name            id | driver_id
1  | Sam             10 | 1
2  | Ravi            11 | NULL
```

| JOIN | Returns |
|---|---|
| **INNER JOIN** | only rows that match on **both** sides |
| **LEFT JOIN** | **all** rows from the left table, with NULLs where there's no match |

```sql
SELECT o.id, d.name
FROM orders o
LEFT JOIN drivers d ON d.id = o.driver_id;
-- 10 | Sam
-- 11 | NULL   ← kept because it's a LEFT JOIN
```

🎤 **Say this**
> "An INNER JOIN returns only rows that match in both tables. A LEFT JOIN returns every row from the left table and fills NULL when there's no match. I'd use LEFT JOIN for something like 'all orders, with the driver name if one is assigned'."

⚠️ Forget the `ON` and you get every combination (a cartesian product).

---

## 6.5 GROUP BY, WHERE vs HAVING ⭐

```sql
SELECT city, SUM(qty) AS total
FROM orders
WHERE status != 'C'          -- filter ROWS before grouping
GROUP BY city
HAVING SUM(qty) > 100;       -- filter GROUPS after grouping
```

🎤 **Say this**
> "WHERE filters individual rows **before** grouping. HAVING filters groups **after** aggregation. So a condition like `COUNT(*) > 5` must go in HAVING."

---

## 6.6 Index, transaction, ACID ⭐

**Index** = the index at the back of a book 📖: jump straight to the page instead of reading everything.
- ✅ much faster reads (WHERE, JOIN, ORDER BY)
- ❌ slightly slower writes, and more storage
- Add one on columns you filter or join on often (`client_id`, `driver_id`)

**Transaction** = **all or nothing**
```sql
START TRANSACTION;
UPDATE accounts SET bal = bal - 100 WHERE id = 1;
UPDATE accounts SET bal = bal + 100 WHERE id = 2;
COMMIT;          -- or ROLLBACK if anything failed
```

**ACID**
| Letter | Meaning |
|---|---|
| **A**tomicity | all or nothing |
| **C**onsistency | the data always follows the rules |
| **I**solation | transactions don't interfere with each other |
| **D**urability | once committed, it survives a crash |

🎤 "An index speeds up reads at the cost of writes. A transaction makes a group of changes all-or-nothing. In SQLAlchemy, that's `commit()` or `rollback()`."

---

## 6.7 SQL injection

```python
# ❌ NEVER
db.execute(f"SELECT * FROM users WHERE name = '{name}'")
# name = "x' OR '1'='1"  → returns every user 😱

# ✅ use the ORM or bound parameters
db.query(User).filter(User.name == name).first()
db.execute(text("SELECT * FROM users WHERE name = :n"), {"n": name})
```
🎤 "Never build SQL with f-strings. Use the ORM or parameterized queries, so user input is treated as data, not code."

---

# 🟥 Part 7 · SQLAlchemy + Alembic

## 7.1 What is an ORM?

🎤 **Say this**
> "An ORM maps database tables to Python classes and rows to objects, so I write Python instead of raw SQL. SQLAlchemy is the most popular Python ORM. It also protects against SQL injection, because it uses bound parameters."

---

## 7.2 Engine, Session, Model

🧪 **Example**
```python
engine = create_engine("mysql+pymysql://user:pass@localhost:3306/mini_dms")
SessionLocal = sessionmaker(bind=engine)
Base = declarative_base()

class Driver(Base):
    __tablename__ = "drivers"
    id = Column(Integer, primary_key=True)
    name = Column(String(100), nullable=False)
    van_id = Column(Integer, ForeignKey("vans.id"))
    van = relationship("Van")          # d.van → the Van object
```

| Piece | Simple meaning | How many |
|---|---|---|
| **Engine** | the connection pool to the DB | **1 per app** |
| **Session** | one unit of work (a "shopping cart") | **1 per request** |
| **Model** | a class = a table | one per table |

**URL breakdown:** `mysql+pymysql://user:password@host:port/database`

⚠️ Columns are **nullable by default** → write `nullable=False` where needed.

---

## 7.3 Queries ⭐

```python
db.query(Driver).filter(Driver.id == 5).first()          # object or None
db.query(Driver).filter(Driver.active == True).all()     # list or []
db.query(Driver).filter(or_(Driver.a == 1, Driver.b == 2))
db.query(Driver).filter(Driver.id.in_([1, 2]))
db.query(Driver).filter(Driver.email.is_(None))
db.query(Driver).order_by(Driver.id.desc()).offset(10).limit(10)

# save
driver = Driver(name="Sam")
db.add(driver)
db.commit()           # actually saves
db.refresh(driver)    # reload (now it has an id)

# on error
db.rollback()

# update
driver.name = "Ram"
db.commit()

# soft delete (🏢 dms style)
driver.is_deleted = True
db.commit()

# hard delete (rare)
db.delete(driver)
db.commit()
```

🏢 **dms model pattern:** `class Orders(TimestampMixin, Module)`. The mixin adds `created_at/by`, `updated_at/by` and `client_id`. Every query adds `client_id == ...` and `is_deleted.isnot(True)`.

⚠️ **Traps**
- Python `or` / `in` / `and` inside `.filter()` → silently wrong. Use `or_()`, `.in_()` and `and_()`.
- `db.add()` alone doesn't save → you need `commit()`.
- `.first()` can return `None` → check it and raise a 404.

---

## 7.4 N+1 problem ⭐

💡 **Idea:** 1 query to load 100 orders, then **100 more** queries to load each order's driver = **101 queries** 🐢

```python
# ❌ N+1
orders = db.query(Order).all()
for o in orders:
    print(o.driver.name)          # a new query every time!

# ✅ one query with a JOIN
orders = db.query(Order).options(joinedload(Order.driver)).all()
```

🎤 **Say this**
> "N+1 happens when I load a list and then lazily load a relationship for each item, so one query becomes N+1. I fix it with eager loading: `joinedload` for many-to-one, or `selectinload` for one-to-many collections."

---

## 7.5 Alembic (migrations) ⭐

💡 **Idea:** **Version control for your database structure.** Changing a model does **not** change MySQL. Alembic does that.

```bash
alembic revision --autogenerate -m "add email"   # create a migration file
alembic upgrade head                             # apply it
alembic downgrade -1                             # undo the last one
alembic current                                  # which version am I on?
alembic merge heads                              # two branches → merge
```

**Workflow:** edit the model → autogenerate → **read the file** → upgrade

🎤 **Say this**
> "Alembic is the migration tool for SQLAlchemy. When I change a model, I autogenerate a migration, review it, and run `upgrade head`. Every schema change is a file in git, so every developer and every server applies the same changes in the same order, and I can roll back with `downgrade`."

⚠️ **Traps**
- Always **read** the generated file. A rename can show up as drop + add, and that loses data.
- New `NOT NULL` column on a table with rows → add a `server_default`.
- Never edit a migration that's already been applied → create a new one.
- Don't mix `Base.metadata.create_all()` with Alembic.

---

# 🔐 Part 8 · Security

## 8.1 Authentication vs Authorization ⭐

| | Question | Fails with |
|---|---|---|
| **Authentication** | *Who are you?* | **401** |
| **Authorization** | *Are you allowed?* | **403** |

## 8.2 Passwords

```python
from passlib.hash import argon2
hashed = argon2.hash("secret")
argon2.verify("secret", hashed)      # True
```
🎤 "Never store plain passwords. Store a slow, salted hash like argon2 or bcrypt, and verify by hashing the input."

## 8.3 JWT ⭐

💡 **Idea:** A signed token: `header.payload.signature`. The server signs it at login, and the client sends it on every request:
`Authorization: Bearer <token>`

```python
token = jwt.encode({"sub": user_id, "exp": expiry}, SECRET, algorithm="HS256")
data  = jwt.decode(token, SECRET, algorithms=["HS256"])
```

🎤 **Say this**
> "A JWT is a signed token with a header, a payload and a signature. The server signs it with a secret at login, and the client sends it in the `Authorization: Bearer` header. The server verifies the signature, so nobody can tamper with it. But the payload is only Base64-encoded, not encrypted, so anyone can **read** it. I never put secrets in it, and I always set an expiry."

## 8.4 The secure route pattern 🏢

```python
@router.get("/orders")                        # 1. top: registers the route
@jwt_required                                 # 2. who are you? → 401
@check_permission("dms.order.view.read")      # 3. allowed? → 403
def list_orders(request: Request, db: Session = Depends(get_db)):
    return db.query(Orders).filter(
        Orders.client_id == request.state.client_id,   # 4. only your client's data
        Orders.is_deleted.isnot(True),                 # 5. hide soft-deleted rows
    ).all()
```

🎤 "Even with the right permission, I always filter by `client_id`. A permission says *what* you can do; the filter controls *whose data* you see. That's multi-tenant safety."

---

# ⚡ Part 9 · Redis + Celery

## 9.1 Caching with Redis ⭐

💡 **Idea:** Caching is the **technique**, and Redis is the **tool**. Redis keeps data **in memory**, so reads are much faster than hitting the DB.

**Cache-aside pattern:**
```python
data = r.get(key)
if data:                                   # HIT ⚡
    return json.loads(data)
result = load_from_db()                    # MISS 🐢
r.set(key, json.dumps(result), ex=300)     # save for 5 minutes
return result
```
After any update: `db.commit()` → `r.delete(key)`

🎤 **Say this**
> "I use Redis for caching with the cache-aside pattern: check Redis first; on a hit, return the cached value; on a miss, query the DB and store the result with a TTL. Redis stores strings, so I `json.dumps` and `json.loads` the data. After any write, I delete the key so users don't see stale data. In my project, the driver list went from about 10 ms on a miss to about 1 ms on a hit."

## 9.2 Celery (background jobs) ⭐

💡 **Idea:** Slow work (SMS, email, reports) shouldn't make the user wait. The API drops a **ticket** 🎫 in a queue (Redis), and a separate **worker** does the job.

```python
@celery.task
def send_welcome(driver_id):
    db = SessionLocal()
    try:
        driver = db.get(Driver, driver_id)
        ...            # send the SMS
        db.commit()
    finally:
        db.close()

# in the route
db.commit()
send_welcome.delay(driver.id)     # queued → the API answers instantly
```

| Call | Runs |
|---|---|
| `send_welcome(5)` | **now**, inside the request (the user waits) |
| `send_welcome.delay(5)` | in the **background**, on the worker |

**Celery Beat** = a scheduler for periodic tasks: `crontab(hour=6, minute=0)`

🎤 **Say this**
> "Celery runs tasks in the background. The API calls `.delay()`, which puts a message on a broker like Redis, and a separate worker process picks it up. That keeps the API fast. Celery Beat schedules periodic tasks. My rules are: pass IDs rather than objects, call `.delay()` only after `commit()`, and have the task open and close its own DB session."

⚠️ **Traps**
- Pass the **id**, not the object (objects can't be serialized, and they go stale).
- `commit()` **before** `.delay()`, otherwise the worker can't find the row yet.
- No worker running → tasks just sit in the queue.
- `crontab(hour=3)` alone = every minute of 3am → add `minute=0`.
- Changed `tasks.py`? **Restart the worker**.

🎤 **Celery vs Kafka:** "Celery is for *'do this job'* (a task queue). Kafka is for *'this happened'* (an event stream that many services can read)."

---

# 🧪 Part 10 · Testing + Tools

## 10.1 pytest

```python
def test_fee():
    assert fee(1000) == 100

def test_bad_qty():
    with pytest.raises(ValueError):
        set_qty(0)

@pytest.fixture
def client():
    return TestClient(app)

def test_health(client):            # the fixture is passed in by name
    assert client.get("/health").status_code == 200
```

**Fake the DB in API tests:**
```python
app.dependency_overrides[get_db] = override_get_db   # SQLite in memory
```

**Mock an external call:**
```python
with patch("app.routers.drivers.send_sms") as fake:   # patch where it's USED
    ...
    fake.assert_called_once()
```

🎤 **Say this**
> "I use pytest. Test files and functions start with `test_`. Fixtures provide setup like a test client and go in `conftest.py` to be shared. For API tests, I override `get_db` with an in-memory SQLite DB, and I mock external services like SMS, Redis and Celery, so tests are fast and don't touch real systems."

⚠️ Patch where the function is **used**, not where it's defined. Compare floats with `pytest.approx(0.3)`.

## 10.2 Calling other APIs

```python
res = requests.get(url, timeout=10)    # ⚠️ always set a timeout
res.raise_for_status()                 # requests does NOT raise on 404/500 by itself
data = res.json()
```
Inside `async def`, use `httpx.AsyncClient`.

**Retries with `tenacity`**: retry only **temporary** errors (timeout, 503), never a 400:
```python
from tenacity import retry, stop_after_attempt, wait_exponential

@retry(stop=stop_after_attempt(3), wait=wait_exponential(min=1, max=10))
def call_partner():
    res = requests.get(url, timeout=10)
    res.raise_for_status()
    return res.json()
```
🎤 "I retry with exponential backoff (wait 1s, 2s, 4s...) so a struggling service isn't hammered."

## 10.2a AWS S3 (file storage)

```python
import boto3
s3 = boto3.client("s3")
s3.upload_file("pod.jpg", "my-bucket", "pods/123.jpg")       # upload

url = s3.generate_presigned_url(                              # temporary private link
    "get_object",
    Params={"Bucket": "my-bucket", "Key": "pods/123.jpg"},
    ExpiresIn=3600,                                           # valid for 1 hour
)
```
🎤 "Files like proof-of-delivery photos go to S3, not the DB. The DB stores only the file key. For private files I return a **presigned URL**, a temporary link that expires."

## 10.2b Kafka (overview)

🎤 "Kafka is an event-streaming platform. A service **publishes** an event like *'order delivered'*, and many other services can **consume** it independently. Celery means *'do this job once'*; Kafka means *'this happened, whoever cares can react'*."

## 10.3 Environment variables

```python
TIMEOUT = int(os.getenv("TIMEOUT", "60"))   # env vars are ALWAYS strings
```
⚠️ `bool("False")` is **True** (a non-empty string). Never commit `.env`.

## 10.4 Code quality

| Tool | Job |
|---|---|
| **black** | auto-formats the code |
| **isort** | sorts imports |
| **flake8** | lint: style + simple bugs |
| **mypy** | checks type hints |

**pre-commit** runs these tools automatically before every `git commit`, so bad code never gets committed. 🏢 dms limits: flake8 line length **90**.

## 10.4a Docker & docker-compose

💡 **Idea:** Docker packs your app + its exact environment into an **image**, so it runs the same on every machine ("works on my machine" solved). docker-compose starts **several containers together** (API + MySQL + Redis + worker).

```dockerfile
# Dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY pyproject.toml poetry.lock ./
RUN pip install poetry && poetry install --no-root
COPY . .
CMD ["poetry", "run", "uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```
```yaml
# docker-compose.yml
services:
  api:    { build: ., ports: ["8000:8000"], depends_on: [mysql, redis] }
  worker: { build: ., command: poetry run celery -A app.celery_app worker }
  mysql:  { image: mysql:8 }
  redis:  { image: redis:7 }
```
⚠️ Inside compose, the DB host is the **service name** (`mysql`, `redis`), not `localhost`.

🎤 "Docker gives every environment the same setup. With compose, one command, `docker compose up`, starts the API, the worker, MySQL and Redis together."

## 10.4b CI (Continuous Integration)

🎤 "CI automatically runs checks on every push or PR: build the image, run lint and tests. 🏢 In our Bitbucket pipeline, CI mainly checks that the image builds, so I run lint and tests locally before opening a PR."

## 10.5 Git & PR checklist 🏢

- Branch: `BJS-12345-short-desc` · Commit: `BJS-12345: add notes field`
- Before a PR:
  - [ ] up to date with `development`
  - [ ] `isort . && black .` + `flake8` clean
  - [ ] tests pass
  - [ ] migration added + **read**
  - [ ] `@check_permission` + `client_id` filter
  - [ ] no `print`, no secrets

---

# 🚐 Part 11 · My Project Story ⭐

> The **#1 interview question:** *"Tell me about a project you built."*
> Practise this until you can say it smoothly in about 1 minute.

## 🎤 1-minute version

> "I built a **Mini Delivery Management System** backend to practise production patterns.
>
> It's a **FastAPI** REST API with **MySQL** through **SQLAlchemy**, and the schema is managed with **Alembic** migrations. It has full CRUD for drivers with **Pydantic** validation and soft delete.
>
> To make reads fast, I added a **Redis cache** using cache-aside: the driver list goes from about 10 milliseconds on a miss to about 1 on a hit, and I clear the cache after every write so data is never stale.
>
> When a driver is created, a welcome SMS has to be sent. That's slow, so I moved it to a **Celery** background worker, with Redis as the broker. The API responds instantly, and the worker sends the message and updates a `welcome_sent_at` column.
>
> I wrote **pytest** tests that replace MySQL with in-memory SQLite and fake Redis and Celery, so the tests are fast and isolated. I also used black, isort and flake8 for code quality.
>
> The same patterns are used in our company's backend: JWT auth, permission decorators, `client_id` filtering and soft delete."

## 🗺️ Architecture (draw this if they give you a whiteboard)

```
GET  /drivers → Redis? HIT → return
                       MISS → MySQL → save in Redis (TTL) → return

POST /drivers → validate (Pydantic) → INSERT → commit → clear cache
              → send_welcome.delay(id) → 201 Created (instantly)
                         │
                  Redis queue (db 1)
                         │
                  Celery worker → SMS → UPDATE welcome_sent_at → clear cache
```

## ❓ Follow-ups they may ask, with answers

| They ask | You say |
|---|---|
| *Why Redis?* | "The driver list is read often and changes rarely, so caching cuts DB load and latency." |
| *How do you avoid stale cache?* | "I delete the cache key right after every commit, plus a TTL as a safety net." |
| *Why Celery and not just a function call?* | "SMS is slow and can fail. Celery keeps the API fast, and a failed task can retry without affecting the user." |
| *Why pass the id to the task?* | "Objects can't be serialized safely, and the worker should load fresh data from the DB." |
| *Why Alembic instead of `create_all`?* | "`create_all` can't alter existing tables. Alembic versions every change and can roll back." |
| *How did you test it?* | "I overrode `get_db` with SQLite in memory, and monkeypatched Redis and Celery with fakes." |
| *What was hard?* | "Getting cache invalidation right, and remembering to restart the Celery worker after changing tasks. I also hit a datetime JSON error and fixed it with `model_dump(mode='json')`." |
| *What would you improve?* | "Add JWT auth and permissions, Docker Compose for one-command setup, and retries with backoff on the task." |

---

# ⚡ Part 12 · Rapid-Fire Q&A

> Cover the right column and answer out loud. ✅ = got it right.

### 🐍 Python

| # | Question | Short answer |
|---|---|---|
| 1 | List vs tuple? | list is mutable; tuple is immutable (fixed data, can be a dict key) |
| 2 | What does `10 / 2` give? | `5.0` (always a float) |
| 3 | `is` vs `==`? | identity vs value; use `is` for `None` |
| 4 | Falsy values? | `0`, `""`, `[]`, `{}`, `None`, `False` |
| 5 | `*args` / `**kwargs` types? | tuple / dict |
| 6 | Problem with `def f(x=[])`? | the default is created once and shared → use `None` |
| 7 | `sort()` vs `sorted()`? | sorts in place and returns None / returns a new list |
| 8 | `d["k"]` vs `d.get("k")`? | KeyError vs `None` (or a default) |
| 9 | What does `return a, b` return? | a tuple |
| 10 | No `return` gives? | `None` |
| 11 | What is a decorator? | wraps a function to add behaviour; `@d` = `f = d(f)` |
| 12 | Why `functools.wraps`? | keeps the name and signature (FastAPI needs them) |
| 13 | `yield` vs `return`? | pauses (generator) vs ends |
| 14 | What is a closure? | an inner function remembers outer variables |
| 15 | What does `with` do? | setup + guaranteed cleanup |
| 16 | What is `self`? | the current object |
| 17 | `@classmethod` vs `@staticmethod`? | gets `cls` (alternative constructor) / gets nothing (helper) |
| 18 | `@property`? | a method used like an attribute, no `()` |
| 19 | `__name__ == "__main__"`? | true only when the file is run directly |
| 20 | Why `Decimal`? | floats aren't exact; build it from a string |
| 21 | Forgot `await`? | coroutine object, the code never runs |
| 22 | Are type hints enforced? | not by Python; FastAPI/Pydantic/mypy use them |
| 23 | Shallow copy trap? | `b = a` is the same list → `a.copy()` |
| 24 | Generator vs list? | lazy, low memory, one-time use / everything in memory |
| 24a | Interpreted means? | runs line by line, no separate compile step (bytecode → Python VM) |
| 24b | Dynamic typing? | the type is decided at runtime; a variable can change type |
| 24c | What is PEP 8? | the official style guide (snake_case, 4 spaces) |
| 24d | Why `python3` on Ubuntu? | `python` used to mean the outdated Python 2 |
| 24e | Swap two variables? | `x, y = y, x` |

### ⚡ FastAPI + Pydantic

| # | Question | Short answer |
|---|---|---|
| 25 | Why FastAPI? | fast, type-hint validation, auto `/docs`, `Depends` |
| 26 | Why uvicorn? | the ASGI server that listens on the port; FastAPI can't |
| 27 | 401 vs 403? | not authenticated vs not allowed |
| 28 | What is 422? | validation error (wrong input) |
| 29 | Path vs query vs body? | `{id}` in the URL / everything else / a Pydantic model |
| 30 | What is `Depends`? | dependency injection: FastAPI runs it and passes the result |
| 31 | `Depends(get_db())`? | ❌ no brackets |
| 32 | `response_model`? | filters and validates the output (hides passwords) |
| 33 | `def` vs `async def`? | thread pool, blocking is OK / event loop, must await everything |
| 34 | Update only the sent fields? | `model_dump(exclude_unset=True)` |
| 35 | Read from an ORM object? | `ConfigDict(from_attributes=True)` |
| 36 | Swap the DB in tests? | `app.dependency_overrides[get_db]` |
| 37 | Route order trap? | `/x/stats` before `/x/{id}` |

### 🗄️ DB

| # | Question | Short answer |
|---|---|---|
| 38 | INNER vs LEFT JOIN? | only matches / all left rows + NULLs |
| 39 | WHERE vs HAVING? | filters rows before grouping / filters groups after |
| 40 | What is an index? | faster reads, slower writes |
| 41 | What is a transaction? | all or nothing (commit / rollback) |
| 42 | ACID? | Atomicity, Consistency, Isolation, Durability |
| 43 | TRUNCATE vs DROP? | empties the table / deletes the table |
| 44 | `= NULL`? | ❌ use `IS NULL` |
| 45 | What is an ORM? | tables ↔ classes, rows ↔ objects |
| 46 | Engine vs Session? | 1 per app (pool) / 1 per request (unit of work) |
| 47 | `.first()` vs `.all()` when empty? | `None` / `[]` |
| 48 | N+1 fix? | `joinedload` / `selectinload` |
| 49 | `or` inside `.filter()`? | ❌ use `or_()` |
| 50 | What is Alembic? | version control for the DB schema |
| 51 | SQL injection fix? | ORM / bound parameters, never f-strings |
| 52 | Soft delete? | `is_deleted = 1` instead of DELETE |

### 🔐 Security + ⚡ Redis/Celery + 🧪 Tests

| # | Question | Short answer |
|---|---|---|
| 53 | Can anyone read a JWT? | yes, the payload isn't encrypted → no secrets in it |
| 54 | How to store passwords? | argon2/bcrypt hash, never plain text |
| 55 | Why filter by `client_id`? | multi-tenant: clients only see their own data |
| 56 | Cache HIT vs MISS? | found in Redis / go to the DB and save a copy |
| 57 | Stale cache fix? | delete the key after commit + TTL |
| 58 | `task()` vs `task.delay()`? | runs now / runs in the background |
| 59 | What to pass to a task? | the id, not the object |
| 60 | Celery vs Kafka? | "do this job" / "this happened" |
| 61 | How does pytest find tests? | `test_*` files and functions |
| 62 | Where to patch? | where the function is **used** |
| 63 | Why a timeout on requests? | otherwise it can wait forever |
| 64 | `bool("False")`? | `True` |

---

## 🏁 Final tips for the interview day

1. 🧩 Use the **formula**: what → how → example → where I used it.
2. 🏢 **Mention your project** in every answer you can.
3. 🗣️ Say the **key words**: *mutable, immutable, generator, dependency injection, cache-aside, migration, idempotent, multi-tenant*.
4. 🤔 Don't know? Say: *"I haven't used that directly, but I think it works like... In my project I used X, which is similar."* Honest + thinking out loud beats silence.
5. ✍️ If they ask you to code, **talk while you type**: say what you're doing and why.
6. ⏱️ Keep answers to **20–40 seconds**, then stop. Let them ask follow-ups.

**Good luck! 🍀 You've built real things. Now just say them clearly.**
