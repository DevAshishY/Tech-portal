# ⚡ Python Revision: short & simple

> One page per day. Read it top to bottom in about 1 hour.
> Need more detail? Open `short.md`.

**How to use each day**
1. ❓ **Ask yourself.** Answer from memory first.
2. ✅ **Remember.** Check your answers.
3. ⚠️ **Traps.** The mistakes people make most.
4. 🤔 **Why.** Say it out loud in your own words.

🏢 = dms-backend · ⭐ = very important

---

## 🗺️ The big picture

| Job | Tool |
|---|---|
| Packages | Poetry (`pyproject.toml`) |
| Server | uvicorn |
| API | FastAPI |
| Validation | Pydantic |
| Database | MySQL |
| ORM | SQLAlchemy |
| DB changes | Alembic |
| Login | JWT + argon2 |
| Cache | Redis |
| Background jobs | Celery |
| Tests | pytest |
| Code style | black · isort · flake8 · mypy |

---

## 📌 Day 1 · Basics

❓ **Ask yourself**
- What is `10 / 2`?
- What is `"5" + 1`?
- Is `[]` True or False?

✅ **Remember**
- `/` always gives a float → `10 / 2` = `5.0`
- `//` whole number → `7 // 2` = `3`
- `%` remainder → `7 % 2` = `1`
- `**` power → `2 ** 3` = `8`
- `input()` always gives **text** → use `int(input())`
- Empty value = `None`
- Use `elif`, `and`, `or`, `not`
- Falsy: `0` · `""` · `[]` · `{}` · `None` · `False`

⚠️ **Traps**
- `"5" + 1` → ❌ TypeError (no auto-convert)
- `"5" * 2` → `"55"`
- `int("3.5")` → ❌ ValueError
- Forgot the `f` → `"Hi {name}"` prints `{name}`

🔎 **Error?** Read the **last line**.
- NameError = typo
- TypeError = mixing types
- ValueError = bad value
- SyntaxError = missing `:` or bracket

🤔 **Why**
- ⭐ **uvicorn?** FastAPI can't open a port by itself. Uvicorn is the server: it listens on port 8000, passes each request to `app` and sends back the response. `--reload` restarts on save.
- **.venv?** Each project keeps its own package versions.

---

## 📌 Day 2 · List, Dict, Tuple, Set

❓ **Ask yourself**
- What does `x.sort()` return?
- `d["missing"]` vs `d.get("missing")`?
- How do you make an empty set?

✅ **Remember**
- **List** `[1, 2, 3]` → ordered, can change
  - `x[-1]` last item
  - `x[1:3]` items 1 and 2 (end not included)
- **Dict** `{"id": 1}` → key: value
  - `d.get("x", 0)` safe read
- **Tuple** `(1, 2)` → cannot change
- **Set** `{1, 2}` → unique items, no order

⚠️ **Traps**
- `x.sort()` returns **None** → use `sorted(x)` for a new list
- `d["missing"]` → ❌ KeyError
- `{}` is an empty **dict** → empty set is `set()`
- `("x")` is a string → `("x",)` is a tuple
- `b = a` is the **same** list → use `a.copy()`

🤔 **Why**
- **`.get()`?** API data often has missing keys. `.get()` won't crash.

---

## 📌 Day 3 · Loops

❓ **Ask yourself**
- What does `range(1, 6)` give?
- How do you get the index in a loop?
- Does Python have `i++`?

✅ **Remember**
- `for x in items:` → gives each value
- `range(1, 6)` → 1, 2, 3, 4, 5
- `for i, x in enumerate(items):` → index + value
- `for k, v in d.items():` → dict keys + values
- `zip(a, b)` → loop over 2 lists together
- Comprehension: `[x * 2 for x in nums if x > 0]`
- Useful: `sum()` `min()` `max()` `any()` `all()`
- Sort: `sorted(orders, key=lambda o: o["qty"])`

⚠️ **Traps**
- No `i++` → write `i += 1`
- Don't add or delete dict keys while looping it

---

## 📌 Day 4 · Functions

❓ **Ask yourself**
- What does a function return without `return`?
- What's wrong with `def f(items=[])`?
- What are `*args` and `**kwargs`?

✅ **Remember**
- No `return` → returns `None`
- `return a, b` → returns a tuple
- Default values go **last**: `def f(name, qty=1)`
- Call with names in any order: `f(qty=2, name="Sara")`
- `*args` → a tuple of extra values
- `**kwargs` → a dict of extra named values
- `lambda x: x * 2` → a tiny one-line function

⚠️ **Traps**
- `def f(items=[])` → the **same list** is shared by every call
  - ✅ Fix: `def f(items=None)`, then `if items is None: items = []`
- A variable made inside `if` or `for` still exists after it

🤔 **Why**
- **Why is `[]` a bad default?** Python creates it only once.

---

## 📌 Day 5 · Errors

❓ **Ask yourself**
- When do `else` and `finally` run?
- How do you raise your own error?
- How does FastAPI send a 404?

✅ **Remember**
```python
try:
    qty = int(text)
except ValueError as e:
    print("bad number")
else:
    print("no error")      # only if no error
finally:
    print("always runs")
```
- Raise: `raise ValueError("qty must be positive")`
- Custom: `class OrderNotFound(Exception): pass`
- FastAPI: `raise HTTPException(status_code=404, detail="Not found")`
- Uncaught error → **500**

⚠️ **Traps**
- Don't write a bare `except:` → it hides real bugs
- When searching a list, `raise` **after** the loop, not inside it

---

## 📌 Day 6 · Imports & Packages

❓ **Ask yourself**
- What makes a folder a package?
- What does `if __name__ == "__main__":` do?

✅ **Remember**
- `import json` · `from datetime import datetime`
- Package = folder + `__init__.py`
- 🏢 Absolute imports: `from app.services.order.models import Orders`
- `if __name__ == "__main__":` → runs only when you run the file directly
- Poetry:
  - `poetry install` → install everything
  - `poetry add x` → add a package
  - `poetry run pytest` → run a tool

⚠️ **Traps**
- Avoid `from x import *`
- A imports B, B imports A → circular import error
- Never `sudo pip install`

---

## 📌 Day 7 · Files & JSON

❓ **Ask yourself**
- What does mode `"w"` do to an existing file?
- `json.load` vs `json.loads`?

✅ **Remember**
```python
with open("data.json") as f:     # closes automatically
    data = json.load(f)
```
- `"r"` read · `"w"` write · `"a"` append
- **s = string**: `json.loads(text)` · `json.dumps(obj)`
- **no s = file**: `json.load(f)` · `json.dump(obj, f)`
- Paths: `Path("data") / "orders.json"`
- ⭐ Group-by: `totals[city] = totals.get(city, 0) + qty`

⚠️ **Traps**
- `"w"` **erases** the file first
- `json.dumps(datetime)` → error → use `default=str`

---

## 📌 Day 8 · Classes

❓ **Ask yourself**
- What is `self`?
- How does a child call the parent's `__init__`?
- `@property`: do you call it with `()`?

✅ **Remember**
```python
class Driver:
    def __init__(self, name):
        self.name = name

    def hello(self):
        return f"Hi {self.name}"

d = Driver("Sam")        # no "new"
```
- Inheritance: `class Van(Vehicle):` + `super().__init__(...)`
- `__repr__` → how the object prints
- `@property` → use without `()`: `o.total`
- `@classmethod` → another way to create an object
- 🏢 `class Orders(TimestampMixin, Module)` → adds audit columns

⚠️ **Traps**
- Forgot `self` → TypeError
- A list as a class attribute is **shared** by all objects → put it in `__init__`

---

## 📌 Day 9 · Type Hints

❓ **Ask yourself**
- Does Python stop `x: int = "hi"`?
- What does FastAPI do with hints?

✅ **Remember**
- `def fee(total: float) -> int:`
- `name: str | None = None` → can be None
- `list[int]` · `dict[str, int]` · `tuple[float, float]`
- ⭐ FastAPI uses hints to **validate**, **convert** and build **/docs**

⚠️ **Traps**
- Plain Python does **not** check hints
- `Optional[str]` alone is still required → add `= None`

---

## 📌 Day 10 · Decorators ⭐

❓ **Ask yourself**
- Can you write a decorator from memory?
- `@log` above `def f` means what?

✅ **Remember**
```python
import functools

def log(fn):
    @functools.wraps(fn)
    def wrapper(*args, **kwargs):
        print("before")
        result = fn(*args, **kwargs)
        print("after")
        return result
    return wrapper

@log                 # same as: make_tea = log(make_tea)
def make_tea():
    print("tea")
```
- `f` = the function · `f()` = run it
- Closure = an inner function remembers outer variables

⚠️ **Traps**
- Forgot `return result` → returns `None`
- Forgot `@functools.wraps` → FastAPI routes break
- 🏢 `@router.get` must be on **top**, or the permission check never runs

---

## 📌 Day 11 · Generators & `with`

❓ **Ask yourself**
- `yield` vs `return`?
- What does `get_db` do?

✅ **Remember**
- `yield` → pause and give one value
- `(x for x in rows)` → generator (low memory)
- `[x for x in rows]` → full list in memory
- ⭐ `get_db`:
```python
def get_db():
    db = SessionLocal()
    try:
        yield db        # route runs here
    finally:
        db.close()      # always runs
```
- `with` → setup + guaranteed cleanup

---

## 📌 Day 12 · Async, Dates, Money, Logs

❓ **Ask yourself**
- What happens if you forget `await`?
- `def` or `async def` for a FastAPI route?
- Why use Decimal for money?

✅ **Remember**
- `async def` + `await` · start with `asyncio.run(main())`
- Run together: `await asyncio.gather(a(), b())`
- Time: `datetime.now(timezone.utc)`
- Money: `Decimal("12.50")` (from a string!)
- Enum: `Status.ACTIVE.value` → `"Active"`
- Logs: `logger = logging.getLogger(__name__)`
- Inside `except`: `logger.exception("failed")` → full traceback

⚠️ **Traps**
- Forgot `await` → the code **never runs**
- `time.sleep()` inside `async def` → freezes the whole server
- Not sure? Use plain `def` (🏢 dms does)
- `datetime.now()` has no timezone ❌
- `Decimal(0.1)` ❌ → `Decimal("0.1")` ✅

---

## 📌 Day 13 · HTTP & REST

❓ **Ask yourself**
- 401 vs 403?
- What is 422?

✅ **Remember**
| Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 400 | Bad request (business rule) |
| 401 | Who are you? (no/bad token) |
| 403 | Not allowed |
| 404 | Not found |
| 422 | Wrong input (FastAPI auto) |
| 500 | Our bug |

- URL = noun, method = action
  - ✅ `GET /vans` · `DELETE /vans/12`
  - ❌ `GET /getAllVans`
- Filters go in the query: `/vans?page=2`
- Token goes in the header: `Authorization: Bearer <token>`
- 🏢 Run: `poetry run uvicorn app.main:app --reload` → open `/docs`

⚠️ **Traps**
- 🏢 Local `.env` points to the **staging** DB → careful with POST/PUT/DELETE

---

## 📌 Day 14 · FastAPI Routes

❓ **Ask yourself**
- How does FastAPI know path vs query vs body?
- Which route goes first: `/orders/static` or `/orders/{id}`?

✅ **Remember**
```python
router = APIRouter(prefix="/orders", tags=["Orders"])

@router.get("/{order_id}")
def get_order(order_id: int, page: int = 1):
    return {"id": order_id}
```
- In the path → path param
- A Pydantic model → body
- Anything else → query param
- Limits: `Query(20, le=100)`
- Plug it in: `app.include_router(router)`

⚠️ **Traps**
- Put specific routes **before** `{id}` routes
- Query param with no default = **required**
- 🏢 Route missing in /docs → the file isn't imported in `router.py`

---

## 📌 Day 15 · Body, Depends, Middleware

❓ **Ask yourself**
- `Depends(get_db)` or `Depends(get_db())`?
- What does `response_model` do?

✅ **Remember**
- `db: Session = Depends(get_db)` → FastAPI runs it for you
- `response_model=DriverOut` → hides extra fields (like passwords)
- 404 without raising: `response.status_code = 404`, then `return {...}`
- 🏢 Responses use `CustomResponseSchema(message, code, error, data)`
- Tests swap deps: `app.dependency_overrides[get_db] = fake_db`

⚠️ **Traps**
- `Depends(get_db())` ❌ → no brackets
- Middleware: the **last** one added runs **first**

---

## 📌 Day 16 · Pydantic

❓ **Ask yourself**
- `"5"` for an `int` field → what happens?
- How do you update only the sent fields?

✅ **Remember**
```python
class DriverCreate(BaseModel):
    name: str = Field(..., min_length=2)
    qty: int = Field(1, ge=1, le=50)
    phone: str | None = None
```
- `"5"` → becomes `5` · `"abc"` → 422 error
- v2 methods start with `model_`:
  - `model_dump()` · `model_validate()`
- Read DB rows: `model_config = ConfigDict(from_attributes=True)`
- 3 schemas: **Create** · **Update** · **Response**
- ⭐ PATCH: `body.model_dump(exclude_unset=True)`

⚠️ **Traps**
- `Optional[str]` without `= None` → still required
- A `model_validator` must `return self`

---

## 📌 Day 17 · SQL Basics

❓ **Ask yourself**
- What's the order of SELECT parts?
- What does UPDATE without WHERE do?

✅ **Remember**
```sql
SELECT id, status
FROM Orders
WHERE status = 'D'
ORDER BY created_at DESC
LIMIT 20 OFFSET 40;
```
- OFFSET = (page − 1) × limit
- `LIKE 'LS%'` · `IN (1, 2)`
- Empty value: `IS NULL`
- Soft delete: `SET is_deleted = 1`

⚠️ **Traps**
- UPDATE/DELETE without WHERE → **every row** 😱
- `= NULL` never works → use `IS NULL`

---

## 📌 Day 18 · JOIN, GROUP BY, Index, Transaction

❓ **Ask yourself**
- INNER vs LEFT JOIN?
- WHERE vs HAVING?

✅ **Remember**
- **INNER JOIN** → only matching rows
- **LEFT JOIN** → all left rows (NULL if no match)
- `GROUP BY city` + `COUNT(*)` / `SUM(qty)`
- **WHERE** filters rows · **HAVING** filters groups
- **Index** → fast reads, slower writes
- **Transaction** → all or nothing (`commit` / `rollback`)

⚠️ **Traps**
- `WHERE COUNT(*) > 5` ❌ → use HAVING
- Keep transactions short (they lock rows)

---

## 📌 Day 19 · SQLAlchemy Models

❓ **Ask yourself**
- How many engines and sessions?
- What does `relationship` do?

✅ **Remember**
```python
class Drivers(TimestampMixin, Base):
    __tablename__ = "Drivers"
    id = Column(Integer, primary_key=True)
    name = Column(String(100), nullable=False)
    van_id = Column(Integer, ForeignKey("Vans.id"))
    van = relationship("Vans")
```
- 1 engine per app · 1 session per request
- `d.van_id` → number · `d.van` → object
- 🏢 TimestampMixin adds: created_at/by, updated_at/by, client_id

⚠️ **Traps**
- Columns are **nullable by default** → write `nullable=False`
- 🏢 Always filter by `client_id` → or clients see each other's data
- 🏢 Soft delete check: `is_deleted.isnot(True)`

---

## 📌 Day 20 · SQLAlchemy Queries

❓ **Ask yourself**
- `.first()` vs `.all()` when nothing is found?
- How do you write OR?
- What is N+1?

✅ **Remember**
```python
db.query(Orders).filter(Orders.status == "D").first()   # object or None
db.query(Orders).filter(Orders.status == "D").all()     # list or []
```
- OR → `or_(a, b)` · IN → `.in_([1, 2])` · NULL → `.is_(None)`
- Save: `db.add(x)` → `db.commit()` → `db.refresh(x)`
- Error → `db.rollback()`
- ⭐ N+1 fix: `.options(joinedload(Orders.driver))`

⚠️ **Traps**
- Python `or` / `in` inside `.filter()` → silently wrong
- `db.add()` alone doesn't save → you need `commit()`
- `.first()` can be None → check before use (404)

---

## 📌 Day 21 · Alembic

❓ **Ask yourself**
- Does changing a model change MySQL?
- Which commands do you need?

✅ **Remember**
- Create: `alembic revision --autogenerate -m "add notes"`
- Apply: `alembic upgrade head`
- Undo: `alembic downgrade -1`
- Where am I: `alembic current`
- Two heads: `alembic merge heads`

⚠️ **Traps**
- Always **read** the generated file
- Renaming a column = data lost → use `alter_column`
- New NOT NULL column → add `server_default`
- Never edit an applied migration → make a new one
- 🏢 Never run migrations on staging yourself

---

## 📌 Day 22 · Security

❓ **Ask yourself**
- Authentication vs authorization?
- Can anyone read a JWT?

✅ **Remember**
- Authentication = who are you? → **401**
- Authorization = are you allowed? → **403**
- Passwords: `argon2.hash(pw)` · `argon2.verify(pw, hashed)`
- JWT: `jwt.encode(...)` · `jwt.decode(..., algorithms=["HS256"])`
- 🏢 Route order:
```python
@router.get("/orders")
@jwt_required
@check_permission("dms.order.view.read")
def list_orders(request: Request): ...
```

⚠️ **Traps**
- JWT payload is **readable** → no secrets in it
- Never build SQL with f-strings → SQL injection
- Permission ≠ data → still filter by `client_id`

---

## 📌 Day 23 · Redis & Celery

❓ **Ask yourself**
- Cache HIT vs MISS?
- `task(id)` vs `task.delay(id)`?

✅ **Remember**
```python
data = r.get(key)
if data:                                  # HIT
    return json.loads(data)
result = load_from_db()                   # MISS
r.set(key, json.dumps(result), ex=300)
return result
```
- Redis stores **strings** → `json.dumps` in, `json.loads` out
- After a DB update → `r.delete(key)`
- `task.delay(id)` → runs in the background (worker)
- `task(id)` → runs now, blocks the request
- Beat = timer: `crontab(hour=6, minute=15)`

⚠️ **Traps**
- Pass the **id**, not the object
- `commit()` **before** `.delay()`
- No worker running → tasks just wait
- `crontab(hour=3)` alone = every minute of 3am

---

## 📌 Day 24 · pytest

❓ **Ask yourself**
- How does pytest find tests?
- How do API tests avoid the real DB?

✅ **Remember**
```python
def test_fee():
    assert fee(1500) == 0

def test_bad_qty():
    with pytest.raises(ValueError):
        set_qty(0)
```
- Fixture → `@pytest.fixture`, passed in by name
- Shared fixtures go in `conftest.py`
- Fake DB: `app.dependency_overrides[get_db] = ...`
- Mock: `with patch("path.send_sms") as fake:`
- Run: `pytest -k order` · `-x` stop on fail · `-s` show print

⚠️ **Traps**
- Names must start with `test_` → otherwise they're skipped
- Patch where the function is **used**
- Floats → `pytest.approx(0.3)`

---

## 📌 Day 25 · APIs, S3, Kafka, Env

❓ **Ask yourself**
- Why always set a timeout?
- Are env vars numbers?

✅ **Remember**
- `requests.get(url, timeout=10)` + `res.raise_for_status()`
- In `async def` → use `httpx.AsyncClient`
- Retry only temporary errors (timeout, 503)
- S3 private file → presigned URL
- Kafka = "this happened" · Celery = "do this job"
- `int(os.getenv("TIMEOUT", 60))`

⚠️ **Traps**
- No timeout = waits forever
- `requests` does **not** raise on 404/500 by itself
- Env vars are always **strings**
- `bool("False")` is `True`!
- Never commit `.env`

---

## 📌 Day 26 · Git, Lint, Docker, PR

❓ **Ask yourself**
- What's the branch name style?
- What should you check before a PR?

✅ **Remember**
- 🏢 Branch: `BJS-12345-short-desc` (from `development`)
- 🏢 Commit: `BJS-12345: add notes field`
- Format: `isort .` + `black .` · Check: `flake8`
- 🏢 flake8 max line = **90**
- Docker compose: host = service name (`redis`, `mysql`)
- 🏢 CI only checks that the image builds → run lint + tests yourself

⭐ **Before every PR**
- [ ] Up to date with `development`
- [ ] Lint clean
- [ ] Tests pass
- [ ] Migration added + read
- [ ] `@check_permission` + `client_id` filter
- [ ] No prints / secrets

---

## 🚐 Project 1 lessons
- `package-mode = false` in `pyproject.toml` for apps
- Names are case-sensitive: `FastAPI`, not `Fastapi`
- PUT → `model_dump(exclude_unset=True)`
- Soft delete → `is_deleted = True` + 204
- Save the file **before** `alembic --autogenerate`
- Celery `include=["app.tasks"]` must match the file path
- The Celery task opens its own `SessionLocal()`
- The Celery queue lives in Redis **db 1**
