# 🧠 Daily Recall: read in 2 minutes

> Read this **every morning** before starting new topics. If a line feels unclear, open that T-number in `short-notes.md`.

---

## 🔁 MERN ↔ Python
| Job | MERN | Python |
|---|---|---|
| Package manager | npm / yarn · `package.json` | pip / Poetry · `pyproject.toml` |
| Dev server | `nodemon` | `uvicorn --reload` |
| Route | `router.get("/orders/:id", handler)` | `@router.get("/orders/{order_id}")` |
| Input validation | Joi / zod / express-validator | Pydantic |
| Database | MongoDB (documents) | MySQL (tables) |
| Data modelling / ORM | Mongoose schema + model | SQLAlchemy model |
| Schema changes | (Mongo has no fixed schema) · migrate-mongo | Alembic migrations |
| Auth | `jsonwebtoken` + `bcrypt` | `pyjwt` + `passlib[argon2]` |
| Permissions | custom middleware `checkRole("admin")` | `@check_permission("dms.order.view.read")` |
| Cache | Redis (`ioredis`) | Redis (`redis-py`) |
| Background jobs | BullMQ / Agenda / node-cron | Celery + Celery beat |
| HTTP client | `axios` / `fetch` | `requests` / `httpx` |
| Tests | Jest + Supertest | pytest + httpx `AsyncClient` |
| Lint / format | ESLint / Prettier | flake8 / isort / mypy |

💡 Mongo gives **JS objects/arrays**; MySQL via SQLAlchemy gives **Python objects/lists**. Both leave the API as the **same JSON** React already understands.

---

## 📌 Day 1
- `python3 app.py` = `node app.js`
- version → `python3 --version` (node: `node -v`)
- just `python3` → REPL, `>>>`
- `poetry add x` / `pip install x` = `npm install x`
- `pyproject.toml` = `package.json`, `.venv/` = `node_modules/`
- `pyenv` = `nvm`
- `print("a", "b", sep="-")` → a-b
- snake_case → `order_id`, `get_db()`
- str, int/float, True/False, None (no undefined!), `type(x)`
- `/` always float (10/2 = 5.0), `//` whole, `%` remainder, `**` power
- `"5" * 2` → "55" (JS gives 10)
- `"5" + 1` → TypeError (JS gives "51")
- `int("3.5")` → ValueError
- `input()` always gives str → wrap in `int()`
- f-string: `f"Hi {name}"`, don't forget the f
- no `{ }` → 4 spaces. `:` at the end → indent next line
- `elif`, not else if
- `and or not`, not `&& || !`
- falsy: 0, "", [], {}, None, False
- `[]` / `{}` falsy here, truthy in JS ⚠️
- errors → read the LAST line. Name = typo, Type = mixing types, Value = bad value, Syntax = missing `:` or bracket

---


## 📌 Day 2

### List `[ ]` (= JS array)
| Python | JS | Note |
|---|---|---|
| `x = ["a", "b"]` | `const x = ["a", "b"]` | ordered, can change |
| `x[0]` | `x[0]` | same, starts at 0 |
| `x[-1]` | `x.at(-1)` | last item (JS `x[-1]` → undefined) |
| `x[1:3]` | `x.slice(1, 3)` | index 1 and 2 (end 3 NOT included) |
| `x[1:]` / `x[:2]` | `x.slice(1)` / `x.slice(0, 2)` | to the end / from the start |
| `x[::-1]` | `[...x].reverse()` | reversed copy |
| `len(x)` | `x.length` | function, not property |
| `x[10]` | `x[10]` | Python → IndexError, JS → undefined |

### List methods (= JS array methods)
| Python | JS | Note |
|---|---|---|
| `x.append(v)` | `x.push(v)` | add to end |
| `x.insert(0, v)` | `x.unshift(v)` | add at position |
| `x.extend([a, b])` | `x.push(...arr)` | add many |
| `x.remove(v)` | `x.splice(x.indexOf(v), 1)` | remove by VALUE, missing → ValueError |
| `x.pop()` | `x.pop()` | remove last + return it |
| `x.pop(0)` | `x.shift()` | remove first |
| `v in x` | `x.includes(v)` | True / False |
| `x.index(v)` | `x.indexOf(v)` | missing → ValueError (JS: -1) |
| `a + b` | `[...a, ...b]` | join → new list |
| `x.sort()` | `x.sort()` | changes x, returns None ⚠️ never `x = x.sort()` |
| `sorted(x)` | `[...x].sort()` | NEW sorted list, x untouched |
| `b = a` | `b = a` | same list, NOT a copy (same in JS) |
| `b = a.copy()` | `b = [...a]` | real copy |

### Dict `{key: value}` (= JS object)
| Python | JS | Note |
|---|---|---|
| `{"id": 1}` | `{ id: 1 }` | Python keys need quotes |
| `d["id"]` | `d.id` / `d["id"]` | no dot access in Python (`d.id` → AttributeError) |
| `d["x"]` missing | `d.x` | Python → KeyError, JS → undefined |
| `d.get("x")` | `d.x` | safe → None |
| `d.get("x", "def")` | `d.x ?? "def"` | safe + default |
| `d["x"] = 1` | `d.x = 1` | add or change |
| `del d["x"]` | `delete d.x` | delete (missing → KeyError) |
| `d.pop("x", None)` | `delete d.x` | safe delete + return value |
| `"x" in d` | `"x" in d` | same! checks KEYS |
| `d.update({"x": 5})` | `Object.assign(d, {x: 5})` | change many |
| `{**d, "x": 5}` | `{...d, x: 5}` | copy + change (`**` = `...`) |
| `d.keys()` / `d.values()` / `d.items()` | `Object.keys(d)` / `values` / `entries` | |

### Tuple `( )` (= locked JS array)
| Python | JS | Note |
|---|---|---|
| `t = ("Leeds", "LS1")` | `Object.freeze(["Leeds", "LS1"])` | JS has no tuple |
| `t[0]` / `len(t)` | `t[0]` / `t.length` | reading works like a list |
| `t[0] = "York"` | (frozen: silently ignored) | Python → TypeError |
| `t.append(x)` | frozen `t.push(x)` → TypeError | no append → AttributeError |
| `city, pc = t` | `const [city, pc] = t` | unpacking |
| `return a, b` | `return [a, b]` | Python returns a tuple |
| `("x",)` → tuple | `["x"]` | the COMMA makes a tuple |
| `("x")` → str | `("x")` → string | brackets alone do nothing |
| data changes → list · fixed → tuple | changes → array · fixed → `Object.freeze` | when to use which |

### Set `{ }` (= JS Set)
| Python | JS | Note |
|---|---|---|
| `{"a", "a", "b"}` | `new Set(["a", "a", "b"])` | duplicates removed → {"a", "b"} |
| `set()` | `new Set()` | empty set |
| `{}` | `{}` | ⚠️ empty DICT, not a set |
| `s.add(v)` | `s.add(v)` | add |
| `s.discard(v)` | `s.delete(v)` | remove, no error if missing |
| `v in s` | `s.has(v)` | very fast check |
| `len(s)` | `s.size` | |
| `list(set(x))` | `[...new Set(x)]` | remove duplicates from a list |
| `a & b` | `[...a].filter(v => b.has(v))` | in BOTH |
| `a \| b` | `new Set([...a, ...b])` | in EITHER |
| `a - b` | `[...a].filter(v => !b.has(v))` | only in a |
| `s[0]` | `s[0]` → undefined | Python → TypeError (no index, no order) |

### Nesting: list of dicts (= JS array of objects, real API data)
| Python | JS | Note |
|---|---|---|
| `orders = [{"id": 1, "items": ["sofa"]}]` | `const orders = [{ id: 1, items: ["sofa"] }]` | JSON from API = list of dicts |
| `orders[0]["id"]` | `orders[0].id` | index first, then key |
| `orders[0]["items"][-1]` | `orders[0].items.at(-1)` | go one level at a time |
| `orders.append({...})` | `orders.push({...})` | add a new order |
| `len(orders)` | `orders.length` | how many orders |

### Extra
| Python | JS | Note |
|---|---|---|
| no `;` needed | `;` optional | `a; b` works but write one statement per line |

---

## 📌 Day 3

### for loop + range() (= JS for…of / for i++)
| Python | JS | Note |
|---|---|---|
| `for s in stops:` | `for (const s of stops)` | Python `for…in` gives VALUES |
| `for x in [10, 20]` → 10, 20 | `for (x in [10, 20])` → "0", "1" | ⚠️ JS `for…in` gives indexes/keys; use `for…of` |
| `for i in range(3):` | `for (let i = 0; i < 3; i++)` | 0, 1, 2 |
| `range(1, 6)` | `i = 1; i < 6` | 1 to 5 (end NOT included, like slicing) |
| `range(0, 10, 2)` | `i += 2` | 0, 2, 4, 6, 8 (step) |
| `for ch in "SW1A":` | `for (const ch of "SW1A")` | strings loop letter by letter |
| `:` + 4-space indent | `{ }` | loop body |
| no `i++` | `i++` | Python uses `i += 1` |

### enumerate() + zip()
| Python | JS | Note |
|---|---|---|
| `for i, s in enumerate(stops):` | `stops.forEach((s, i) => …)` | index + value (Python: index FIRST) |
| `enumerate(stops, start=1)` | `i + 1` | count from 1 |
| `for a, b in zip(ids, names):` | `ids.map((id, i) => [id, names[i]])` | walk 2 lists together (JS has no zip) |
| `zip` shorter list | `map` uses first list length → `undefined` | ⚠️ stops at the SHORTER list, extra items ignored |

### while / break / continue / for-else
| Python | JS | Note |
|---|---|---|
| `while x < 3:` | `while (x < 3) { }` | repeat while True |
| `x += 1` | `x++` | ⚠️ no `++` in Python; forget it → infinite loop (Ctrl+C) |
| `continue` | `continue` | skip to next item |
| `break` | `break` | stop the loop |
| `for … else:` | no equivalent (use a flag) | `else` runs only if the loop did NOT `break` |

### Looping over a dict
| Python | JS | Note |
|---|---|---|
| `for k in d:` | `for (const k in d)` | KEYS (same in both) |
| `for v in d.values():` | `for (const v of Object.values(d))` | values |
| `for k, v in d.items():` | `for (const [k, v] of Object.entries(d))` | both ← most used |
| change dict while looping | changing is allowed | Python → RuntimeError; loop over `list(d.items())` |

### List comprehension (= JS map / filter in one line)
| Python | JS | Note |
|---|---|---|
| `[o["id"] for o in orders]` | `orders.map(o => o.id)` | map |
| `[o for o in orders if o["city"] == "London"]` | `orders.filter(o => o.city === "London")` | filter (`if` at the END) |
| `[o["id"] for o in orders if …]` | `.filter(…).map(…)` | filter + map together |
| `[n * n for n in range(5)]` | `[...Array(5).keys()].map(n => n * n)` | [0, 1, 4, 9, 16] |
| `["big" if q > 5 else "small" for q in qtys]` | `qtys.map(q => q > 5 ? "big" : "small")` | if/else goes BEFORE `for` |
| too long to read? | long `.map().filter()` chain | use a normal `for` loop instead |

### Dict & set comprehensions
| Python | JS | Note |
|---|---|---|
| `{o["id"]: o for o in orders}` | `Object.fromEntries(orders.map(o => [o.id, o]))` | dict = `{key: value for …}` → lookup by id |
| `by_id[102]` | `byId[102]` | fast lookup, no searching the list |
| `{o["city"] for o in orders}` | `new Set(orders.map(o => o.city))` | set = `{value for …}` (no colon) → unique |
| `{k: v * 1.2 for k, v in d.items()}` | `Object.fromEntries(Object.entries(d).map(([k, v]) => [k, v * 1.2]))` | change every value |
| `[ ]` list · `{k: v}` dict · `{v}` set | `[]` / `{}` / `new Set()` | bracket + colon decide the type |

### Useful built-ins: sum / min / max / sorted / any / all
| Python | JS | Note |
|---|---|---|
| `sum([2, 3, 5])` | `arr.reduce((s, n) => s + n, 0)` | 10 |
| `min(x)` / `max(x)` | `Math.min(...x)` / `Math.max(...x)` | |
| `sum(o["qty"] for o in orders)` | `orders.reduce((s, o) => s + o.qty, 0)` | no `[ ]` needed inside sum |
| `sorted(orders, key=lambda o: o["qty"])` | `[...orders].sort((a, b) => a.qty - b.qty)` | sort dicts by a field |
| `sorted(…, reverse=True)` | `(a, b) => b.qty - a.qty` | biggest first |
| `max(orders, key=lambda o: o["qty"])` | `orders.reduce((a, b) => a.qty > b.qty ? a : b)` | the whole order with the biggest qty |
| `any(o["urgent"] for o in orders)` | `orders.some(o => o.urgent)` | at least one True |
| `all(o["paid"] for o in orders)` | `orders.every(o => o.paid)` | every one True |
| `lambda o: o["qty"]` | `o => o.qty` | tiny one-line function |
| `sum(o["qty"] for o in orders)` ✅ / `sum['qty'] …` ❌ | `reduce(...)` | sum needs `( )`, write `o["qty"]` FIRST, then `for` |
| `f"{o['id']}"` | `` `${o.id}` `` | quotes inside an f-string must be DIFFERENT (`'` inside `"`) |

## 📌 Day 4

### def + return (= JS function)
| Python | JS | Note |
|---|---|---|
| `def fee(total):` | `function fee(total) {` | ends with `:`, body indented, no `{ }` |
| `return 0` | `return 0;` | same |
| no `return` → `None` | no return → `undefined` | |
| `return a, b` | `return [a, b]` | gives a TUPLE (the comma!) |
| `x, y = func()` | `const [x, y] = func()` | unpack |
| no arrow function (only `lambda`, 1 line) | `(t) => t > 1000 ? 0 : 100` | |
| `delivery_fee` | `deliveryFee` | snake_case names |
| `return qty > 10` | `return qty > 10` | comparison already IS True/False, no if needed |

### Defaults + keyword args (= JS default params / options object)
| Python | JS | Note |
|---|---|---|
| `def label(name, qty=1):` | `function label(name, qty = 1)` | default value |
| `label("Ravi")` | `label("Ravi")` | qty uses default 1 |
| `label("Ravi", express=True)` | `label("Ravi", { express: true })` | keyword arg, JS has none, uses options object |
| `label(qty=2, name="Sara")` | ❌ no equivalent | any order when using names |
| defaults go LAST | same in practice | `def f(qty=1, name)` → SyntaxError |
| `stops=[]` default ❌ | JS makes a fresh `[]` each call ✅ | ⚠️ Python reuses the SAME list every call |
| `stops=None` + `if stops is None: stops = []` ✅ | `stops = []` | the safe Python way |
| calling with names → any order ✅ | ❌ | `def` rule (defaults last) ≠ calling rule |

### *args / **kwargs (= JS ...rest / options object)
| Python | JS | Note |
|---|---|---|
| `def total(*prices):` | `function total(...prices)` | any number of args |
| `prices` is a TUPLE | `prices` is an array | |
| `def log(event, **details):` | `function log(event, details = {})` | any number of keyword args |
| `details` is a DICT | object | `log("x", id=1)` → `{'id': 1}` |
| `total(*nums)` | `total(...nums)` | unpack list into args |
| `f(**opts)` | `f({ ...opts })` | unpack dict into keyword args |
| `*` = list/tuple, `**` = dict | `...` does both | one star vs two stars |
| `def wrapper(*args, **kwargs):` | `(...args) => fn(...args)` | pass EVERYTHING through (decorators) |

### Scope (= JS let/const scope, but different!)
| Python | JS | Note |
|---|---|---|
| `COMPANY = "BJS"` at top | top-level `const` | global (module level) |
| `x = 1` inside `def` | `let x` inside function | local, gone after the function |
| reading a global inside `def` ✅ | ✅ | fine |
| assigning a global inside `def` → makes a NEW local | changes the outer var | ⚠️ needs `global COMPANY` (avoid it, use return instead) |
| `if True: y = 5` → `y` visible after ✅ | `if (true) { let y = 5 }` → y ❌ outside | ⚠️ Python has NO block scope, only function scope |
| `for i in range(3): pass` → `i` is 2 after | `for (let i…)` → i ❌ outside | loop var survives the loop |

### lambda (= JS arrow function, but tiny)
| Python | JS | Note |
|---|---|---|
| `square = lambda x: x * x` | `const square = x => x * x` | |
| `lambda a, b: a + b` | `(a, b) => a + b` | |
| `lambda: datetime.now()` | `() => new Date()` | no args |
| ONE expression only, no `return` keyword | `x => { ...; return y }` full body OK | need more lines? use `def` |
| `sorted(orders, key=lambda o: o["qty"])` | `.sort((a, b) => a.qty - b.qty)` | main use: small throwaway function |

### Docstrings + clean functions (= JSDoc)
| Python | JS | Note |
|---|---|---|
| `"""Return the fee."""` as 1st line inside `def` | `/** Return the fee. */` ABOVE the function | docstring goes INSIDE, JSDoc goes above |
| `help(delivery_fee)` | ❌ (only editor hover) | prints the docstring |
| `def fee(total: float) -> int:` | `function fee(total: number): number` (TS) | type hints, optional, Python doesn't enforce them |
| `get_order`, `calculate_fee` | `getOrder`, `calculateFee` | verb name, one function = one job |
| `def` needs `return`, `lambda` returns automatically | `{ }` arrow needs return, `x => x*2` auto | forgot `return` → None |

### Day 4 quiz gotchas
| Python | JS | Note |
|---|---|---|
| `if coupon:` | `if (coupon) {` | no ( ) needed in Python |
| two separate `if`s | two separate `if`s | `elif` = only ONE runs; both can be true → use 2 `if`s |
| `total = total + 150` / `total += 150` | same | `total + 150` alone does nothing (not saved) |
| `x * 0.9` | `x * 0.9` | 10% off |
| `calculate_total` | `calculateTotal` | function names lowercase (Capital = class) |

## 📌 Day 5

### What an exception is (= JS thrown Error)
| Python | JS | Note |
|---|---|---|
| exception = error that STOPS the program unless caught | same (thrown Error) | |
| `int("abc")` → `ValueError` | `parseInt("abc")` → `NaN` (no error) | right type, bad value |
| `"5" + 5` → `TypeError` | `"55"` (no error) | wrong type |
| `order["driver"]` → `KeyError` | `undefined` (no error) | ⚠️ missing key = crash in Python |
| `[1, 2][5]` → `IndexError` | `undefined` (no error) | ⚠️ missing index = crash |
| `10 / 0` → `ZeroDivisionError` | `Infinity` (no error) | |
| `None.upper()` → `AttributeError` | `null.toUpperCase()` → TypeError | |
| `open("x.txt")` missing → `FileNotFoundError` | `ENOENT` error (fs) | |
| many named error types | few (`Error`, `TypeError`, `RangeError`) | Python is stricter, JS often stays quiet |

### try / except / else / finally (= JS try / catch / finally)
| Python | JS | Note |
|---|---|---|
| `try:` | `try {` | |
| `except ValueError:` | `catch (e) {` | ⚠️ `except`, NOT catch; Python catches BY TYPE, JS catches everything |
| `except ValueError as e:` | `catch (e)` | `e` = the error object |
| `except (KeyError, TypeError):` | `if (e instanceof …)` by hand | several types in one line (a tuple) |
| `else:` | ❌ no equivalent | runs only if NO error |
| `finally:` | `finally {` | ALWAYS runs (cleanup) |
| specific excepts first, general last | same idea with instanceof | first match wins |
| bare `except:` ❌ | `catch (e) {}` empty ❌ | hides bugs; if you must, log it |

### raise (= JS throw)
| Python | JS | Note |
|---|---|---|
| `raise ValueError("qty must be positive")` | `throw new Error("qty must be positive")` | ⚠️ `raise`, NOT throw; no `new` |
| `raise ValueError(...)` | `throw new RangeError(...)` | pick a fitting error TYPE |
| `except ValueError:` + `raise` | `catch (e) { log(e); throw e; }` | bare `raise` = re-throw the SAME error |
| `str(e)` | `e.message` | the error text |

### Custom exceptions (= JS class extends Error)
| Python | JS | Note |
|---|---|---|
| `class OrderNotFound(Exception):` | `class OrderNotFound extends Error {` | `(Exception)` = inherits; ⚠️ brackets, not `extends` |
| `    pass` | `{}` (empty body) | `pass` = "nothing here", body can't be empty |
| `raise OrderNotFound("Order 5 not found")` | `throw new OrderNotFound("Order 5 not found")` | |
| `except OrderNotFound:` | `if (e instanceof OrderNotFound)` | catch exactly this case |
| name ends with `Error` / clear name, CapitalCase | same | `OrderNotFound`, `PaymentFailedError` |

### Errors in FastAPI (= Express res.status().json())
| Python | JS | Note |
|---|---|---|
| `from fastapi import HTTPException` | (Express has it built in) | |
| `raise HTTPException(status_code=404, detail="Order not found")` | `return res.status(404).json({ detail: "Order not found" })` | ⚠️ Python RAISES it, Express RETURNS a response |
| → `{"detail": "Order not found"}` + 404 | same JSON | FastAPI builds the response for you |
| `status.HTTP_404_NOT_FOUND` | `404` | named constant, same number |
| uncaught exception → 500 | uncaught → 500 (error middleware) | |
| exception handlers | `app.use((err, req, res, next) => …)` | central place to turn errors into responses |
| dms-backend: `response.status_code = 404` + `CustomResponseSchema(code=404, error=…)` | `res.status(404).json({...})` | team's custom style, follow what the file already uses |

### Day 5 quiz gotchas
| Python | JS | Note |
|---|---|---|
| `try: qty = int(input())` / `except ValueError: print("Invalid qty")` | `Number(x)` + `isNaN` check | JS doesn't throw, Python does |
| loop → `return` if found, `raise` AFTER the loop | same with `throw` | ⚠️ raise inside the loop = fails on the 1st non-match |

## 📌 Day 6

### Importing (= JS import / require)
| Python | JS | Note |
|---|---|---|
| `import json` → `json.dumps(...)` | `import fs from "fs"` | whole module, use with `module.` prefix |
| `from datetime import datetime` | `import { readFile } from "fs"` | one name; ⚠️ order is `from … import …` (JS: import … from …) |
| `from typing import List, Optional` | `import { a, b } from "./x"` | several names, no `{ }` |
| `import pandas as pd` | `import * as pd from "pandas"` | alias |
| no `export` needed | `export function fee() {}` | every top-level name is importable |
| `from x import *` ❌ | `import * as x` (namespaced, OK) | ⚠️ Python dumps ALL names in, can't tell where they came from |
| `from order.models import Order` | `import { Order } from "./order/models"` | dots instead of `/`, no `.py`, no `./` |
| one import per line | one import per line | `;` works but nobody writes it |

### Packages + __init__.py (= JS folder + index.js)
| Python | JS | Note |
|---|---|---|
| module = one `.py` file | one `.js` file | |
| package = folder + `__init__.py` | folder + `index.js` | `__init__.py` can be EMPTY, it just says "this is a package" |
| `app/services/order/routers/v0/get.py` | same folders | |
| `from app.services.order.routers.v0.get import …` | `import … from "../../services/order/…"` | dms-backend = ABSOLUTE imports from `app`, no `../` |
| circular import (A↔B) → `ImportError` | circular `require` → `undefined` / half-loaded | fix: move shared code into a 3rd file |
| `routers/ models/ schemas/ helpers/` | `routes/ models/ controllers/ middleware/` | dms-backend layout vs MERN layout |

### if __name__ == "__main__": (= JS require.main === module)
| Python | JS | Note |
|---|---|---|
| `if __name__ == "__main__":` | `if (require.main === module)` | "only when this file is RUN directly" |
| `python3 seed.py` → `__name__` is `"__main__"` → runs | `node seed.js` → true | |
| `import seed` → `__name__` is `"seed"` → skipped | `require("./seed")` → false | importing does NOT run it |
| `__name__` = 2 underscores each side ("dunder") | ❌ no equivalent | |
| dms-backend seeder: `python app/dependencies/seeder/seed.py` (+ `PYTHONPATH`) | `node seed.js` / `npm run seed` | |
| WHY: test/start code at bottom of `fees.py` runs when `main.py` imports it 😱 | JS keeps start code in separate `server.js` | wrap it in the `if` → runs only on `python3 fees.py` |
| `__pycache__/` folder | build/cache folder | auto speed-up cache after import, ignore + `.gitignore` |

### pip + venv (= npm + node_modules)
| Python | JS | Note |
|---|---|---|
| `pip install requests` | `npm install axios` | install a package |
| `.venv/` folder | `node_modules/` | ⚠️ Python installs GLOBALLY unless a venv is active |
| `python3 -m venv .venv` | (not needed, node_modules is per-project already) | create the private box (once per project) |
| `source .venv/bin/activate` | ❌ no equivalent | turn it on; prompt shows `(.venv)` (each new terminal!) |
| `deactivate` | ❌ | turn it off |
| `pip freeze > requirements.txt` | `package.json` deps | save the list of packages |
| `pip install -r requirements.txt` | `npm install` | install everything from the list |
| `sudo pip install` ❌ | `npm i -g` (avoid) | breaks system Python |
| `.venv/` in `.gitignore` | `node_modules/` in `.gitignore` | never commit it |
| no venv → `pip install` → `error: externally-managed-environment` | ❌ (npm never blocks) | Ubuntu PROTECTS the shared Python → make + activate a venv first |
| `--break-system-packages` ❌ | ❌ | never use it, same as `sudo pip` |
| `python3 -m venv` fails → `sudo apt install python3-venv` | ❌ | one-time setup on Ubuntu |

### Poetry (= npm, what dms-backend uses)
| Python | JS | Note |
|---|---|---|
| `pyproject.toml` | `package.json` | list of packages + project info |
| `poetry.lock` | `package-lock.json` | exact versions, commit it |
| `poetry install` | `npm install` | install everything (makes the venv FOR you) |
| `poetry add fastapi` | `npm install express` | add one package |
| `poetry run uvicorn app.main:app --reload` | `npm run dev` | start dev server |
| `poetry run pytest` | `npx jest` | run a tool inside the venv |
| `poetry env info` | ❌ | shows where the venv is |
| pip + venv by hand vs Poetry | ❌ | Poetry = pip + venv + requirements.txt in one tool |

## 📌 Day 7

### Files with `with open()` (= Node fs)
| Python | JS | Note |
|---|---|---|
| `with open("a.txt", "w") as f:` | `fs.writeFileSync("a.txt", …)` | `with` = auto-close the file, even on error |
| `"w"` | `writeFile` | ⚠️ WRITE = ERASES the file first |
| `"a"` | `appendFile` | add to the end |
| `"r"` (default) | `readFile` | read |
| `f.write("101,Ravi\n")` | `writeFile(…, "101,Ravi\n")` | ⚠️ no auto newline, add `\n` yourself |
| `f.read()` | `readFileSync(…, "utf8")` | whole file as one string |
| `for line in f:` | streams / `readline` | line by line, memory-friendly |
| `line.strip()` | `line.trim()` | removes the `\n` at the end |
| `open(…, encoding="utf-8")` | `"utf8"` | for non-English text |
| missing file + `"r"` → `FileNotFoundError` | `ENOENT` | |
| `"w"` 3 times → only the LAST write survives | `writeFile` 3 times → same | `"a"` would keep all lines |

### JSON (= JSON.parse / JSON.stringify)
| Python | JS | Note |
|---|---|---|
| `import json` | built in (`JSON`) | must import in Python |
| `json.loads(text)` | `JSON.parse(text)` | string → dict (s = string) |
| `json.dumps(data)` | `JSON.stringify(data)` | dict → string |
| `json.dumps(data, indent=2)` | `JSON.stringify(data, null, 2)` | pretty |
| `json.load(f)` | `JSON.parse(fs.readFileSync(…))` | FILE → dict (no s = file) |
| `json.dump(data, f, indent=2)` | `fs.writeFileSync(…, JSON.stringify(…))` | dict → FILE |
| `{}` → dict, `[]` → list | object, array | |
| `null` / `true` / `false` → `None` / `True` / `False` | same words in JS | ⚠️ capital letters in Python |
| `json.dumps(datetime)` → TypeError ❌ | `JSON.stringify(new Date())` works ✅ | fix: `default=str` |
| `redis.set(key, json.dumps(x))` / `json.loads(redis.get(key))` | `JSON.stringify` / `JSON.parse` | dms-backend cache pattern |

### pathlib (= Node path)
| Python | JS | Note |
|---|---|---|
| `from pathlib import Path` | `import path from "path"` | |
| `Path("data") / "orders.json"` | `path.join("data", "orders.json")` | ⚠️ the `/` operator JOINS paths (not division!) |
| `p.exists()` | `fs.existsSync(p)` | True / False |
| `p.read_text()` | `fs.readFileSync(p, "utf8")` | no `with open` needed |
| `p.write_text("hi")` | `fs.writeFileSync(p, "hi")` | overwrites like `"w"` |
| `p.suffix` → `".json"` | `path.extname(p)` | |
| `p.name` → `"orders.json"` | `path.basename(p)` | |
| `Path(__file__).parent` | `__dirname` | folder of the current file |

### Day 7 quiz + Week-1 test gotchas
| Python | JS | Note |
|---|---|---|
| `json.load("orders.json")` ❌ → `with open(...) as f: json.load(f)` ✅ | `JSON.parse(fs.readFileSync(...))` | load needs the OPENED file, not its name |
| `Json` ❌ / `json` ✅ | `JSON` | Python is case-sensitive, module names are lowercase |
| `json.dumps(x, default=str)` | automatic | fixes datetime TypeError |
| `totals[city] = totals.get(city, 0) + qty` | `totals[city] = (totals[city] \|\| 0) + qty` | GROUP-BY pattern ⭐ |
| `try: … except FileNotFoundError: … else: …` | try/catch + code after | `else` = the normal path when the file was found |

### 🛠️ Mini project: Week-1 test (redo it without looking!)
`example/orders.json`:
```json
[
  {"id": 1, "customer": "Ravi", "city": "London", "qty": 4, "status": "done"},
  {"id": 2, "customer": "Sara", "city": "Leeds",  "qty": 1, "status": "done"},
  {"id": 3, "customer": "Amit", "city": "London", "qty": 2, "status": "done"},
  {"id": 4, "customer": "Neha", "city": "Leeds",  "qty": 7, "status": "cancelled"},
  {"id": 5, "customer": "John", "city": "Leeds",  "qty": 3, "status": "done"}
]
```
Write `example/week1.py`:
| # | Task | Uses |
|---|---|---|
| 1 | Load `orders.json` | `with open` + `json.load(f)` |
| 2 | Skip cancelled orders | `continue` |
| 3 | Total qty per city → `{"London": 6, "Leeds": 4}` | `totals.get(city, 0) + qty` |
| 4 | `fee(qty)`: qty > 5 → 0, else 50 | `def` + `return` |
| 5 | Print `London: 6 items, fee 0` | `.items()` + f-string |
| 6 | Missing file → print `orders.json not found` | `try/except FileNotFoundError` |
| 7 | Save totals to `summary.json` | `json.dump(totals, f, indent=2)` |

Expected output:
```
London: 6 items, fee 0
Leeds: 4 items, fee 50
```

<details><summary>▶ Answer (only after trying!)</summary>

```python
import json


def fee(qty):
    if qty > 5:
        return 0
    return 50


try:
    with open("orders.json") as f:
        orders = json.load(f)
except FileNotFoundError:
    print("orders.json not found")
else:
    totals = {}
    for o in orders:
        if o["status"] == "cancelled":
            continue
        city = o["city"]
        totals[city] = totals.get(city, 0) + o["qty"]

    for city, qty in totals.items():
        print(f"{city}: {qty} items, fee {fee(qty)}")

    with open("summary.json", "w") as f:
        json.dump(totals, f, indent=2)
```
</details>

## 📌 Day 8

### class + __init__ + self (= JS class + constructor + this)
| Python | JS | Note |
|---|---|---|
| `class Order:` | `class Order {` | blueprint; CapitalCase name |
| `def __init__(self, order_id, customer):` | `constructor(orderId, customer) {` | runs when an object is made |
| `self.customer = customer` | `this.customer = customer` | `self` = this object |
| `self` written as 1st param of EVERY method | `this` is automatic | ⚠️ forget it → `TypeError: takes 0 positional arguments but 1 was given` |
| `o = Order(101, "Ravi")` | `new Order(101, "Ravi")` | ⚠️ NO `new` in Python |
| `o.customer` | `o.customer` | dot access on objects (dicts use `["key"]`) |
| class = blueprint, object = one thing built from it | same | "order form" vs "Ravi's order #101" |
| SQLAlchemy model class (dms-backend) | Mongoose model | every DB table is a class |
| `print(amit)` → `<__main__.Driver object at 0x…>` | `console.log` shows `Driver { name: … }` | Python doesn't know how to show it; use `amit.van` (or `__repr__` later) |

### Methods (= JS class methods)
| Python | JS | Note |
|---|---|---|
| `def total(self):` inside class | `total() {` inside class | method = function inside a class |
| `return self.qty * self.price` | `return this.qty * this.price` | ⚠️ always `self.` to reach the object's data |
| `def add_items(self, n):` | `addItems(n) {` | `self` first, then your params |
| `self.qty += n` | `this.qty += n` | changes THIS object only |
| `o.total()` | `o.total()` | ⚠️ call with `()`, you DON'T pass self |
| `o.total` (no `()`) | `o.total` | gives the method itself, not the result |
| Mongoose: `schema.methods.total = function(){}` | same | |
| `Driver.info()` ❌ / `amit.info()` ✅ | same | call methods on an OBJECT, not the class |
| code indented under `class` = part of the class | inside `{ }` | normal code goes at the left edge, after 2 blank lines |

### Class vs instance attributes (= JS static vs this)
| Python | JS | Note |
|---|---|---|
| `company = "BJS"` directly under `class` | `static company = "BJS"` | CLASS attribute, SHARED by all objects |
| `self.qty = qty` inside `__init__` | `this.qty = qty` | INSTANCE attribute, one per object |
| `Order.company` / `o.company` | `Order.company` (`o.company` ❌) | ⚠️ Python lets objects READ class attrs too |
| `items = []` as class attribute ❌ | `static items = []` | ⚠️ ONE list shared by every object (like the `def f(x=[])` trap) |
| `self.items = []` in `__init__` ✅ | `this.items = []` | each object gets its own list |
| `__tablename__ = "Orders"`, `id = Column(...)` | Mongoose schema | dms-backend models = class attributes |

### Inheritance + super() (= JS extends + super)
| Python | JS | Note |
|---|---|---|
| `class Delivery(Job):` | `class Delivery extends Job {` | ⚠️ parent in BRACKETS, no `extends` |
| child gets all parent methods for free | same | "Delivery IS A Job" |
| `super().__init__(job_id)` | `super(jobId)` | ⚠️ Python: `super().__init__(…)` with `()` after super |
| `super().describe()` | `super.describe()` | call the parent's version |
| same method name in child = override | same | child's version wins |
| `isinstance(d, Job)` → True | `d instanceof Job` | |
| `class OrderNotFound(Exception):` (Day 5!) | `extends Error` | you already used inheritance |
| child `__init__` = `super().__init__(…)` + `self.newthing = newthing` | `super(…)` + `this.newthing = …` | parent saves its stuff, child saves the NEW stuff |

### Multiple inheritance + mixins (= Mongoose plugins / timestamps)
| Python | JS | Note |
|---|---|---|
| `class A(B, C):` | ❌ `extends` only ONE parent | Python allows MANY parents |
| mixin = small class that only adds a few fields/methods | Mongoose plugin | "sticker" you add to a class |
| `class TimestampMixin(...)`: `created_at`, `updated_at`, `created_by` | `{ timestamps: true }` | dms-backend: every table gets these for free |
| `class EscalationReasons(TimestampMixin, Module):` | `schema.plugin(...)` | real dms-backend model |
| `__abstract__ = True` | ❌ | "no table of its own, just for sharing" (SQLAlchemy) |

### Dunder (magic) methods (= JS toString / toJSON)
| Python | JS | Note |
|---|---|---|
| dunder = `__x__` (double underscore) | ❌ | Python calls them FOR you |
| `def __repr__(self): return f"Order({self.oid})"` | `toString()` / `console.log` shows fields | fixes `<__main__.Order object at 0x…>` |
| `def __str__(self):` | `toString()` | nice text for `print()` (falls back to `__repr__`) |
| `def __eq__(self, other): return self.oid == other.oid` | ❌ `==` can't be customised | what `==` means for your objects |
| `def __len__(self):` | ❌ (`.length` is just a property) | what `len(o)` returns |
| `__init__` is a dunder too | `constructor` | |
| `print(o)` → `__repr__`, `o == p` → `__eq__`, `len(o)` → `__len__` | | Python secretly calls these |

### @property / @classmethod / @staticmethod (= JS get / static)
| Python | JS | Note |
|---|---|---|
| `@property` + `def gross(self):` | `get gross() {` | ⚠️ use as `o.gross` with NO `()` |
| `@classmethod` + `def from_dict(cls, d): return cls(d["net"])` | `static fromObject(d) { return new Order(d.net) }` | `cls` = the class; "another way to build an object" |
| `@staticmethod` + `def is_valid(pc):` | `static isValid(pc) {` | no `self`, no `cls`; just a helper living in the class |
| `Order.from_dict({...})` / `Order.is_valid("…")` | `Order.fromObject(...)` | called on the CLASS |
| `@something` above a def = decorator | (TS decorators) | more on Day 10 |
| Mongoose virtual | `schema.virtual("gross").get(...)` | ≈ `@property` |

### Day 8 quiz gotchas
| Python | JS | Note |
|---|---|---|
| `__repr__` (r-e-p-r) | `toString()` | spelling! short for "representation" |
| `self.jobs = []` INSIDE `__init__` | `this.jobs = []` in constructor | each driver gets its own list (not a class attr) |
| `len(self.jobs) >= 3` inside `@property` | `get isBusy() { return this.jobs.length >= 3 }` | property = calculated live |

## 📌 Day 9

### Basic type hints (= TypeScript types)
| Python | JS/TS | Note |
|---|---|---|
| `order_id: int = 101` | `let orderId: number = 101` | |
| `customer: str = "Ravi"` | `let customer: string = "Ravi"` | |
| `int` / `float` | `number` | Python has 2 number types |
| `str` / `bool` | `string` / `boolean` | |
| `def fee(total: float) -> int:` | `function fee(total: number): number` | `->` = return type |
| `def f(express: bool = False)` | `(express: boolean = false)` | hint + default |
| `-> None` | `: void` | returns nothing |
| wrong type → plain Python does NOT complain ⚠️ | TS: compile error | hints are notes for editor / mypy |
| FastAPI / Pydantic DO check them at runtime ✅ | (TS can't at runtime, needs zod) | that's why dms-backend uses hints everywhere |

### Optional / Union / | (= TS string | null)
| Python | JS/TS | Note |
|---|---|---|
| `driver: str \| None = None` | `let driver: string \| null = null` | modern way (Python 3.10+) ✅ |
| `Optional[str]` | `string \| null` | same meaning, older style (`from typing import Optional`) |
| `Union[int, float]` / `int \| float` | `number` | one OR the other |
| `Optional[str]` = "CAN be None" | — | ⚠️ does NOT make the param optional |
| `= None` default makes it optional to pass | `driver?: string` | the DEFAULT does that |
| `Optional[X]` all over dms-backend | `?:` / `\| null` | e.g. `driver_id: Optional[int] = None` |
| `notes: str \| None = None` / `notes: Optional[str] = None` | `notes?: string \| null` | both ways, same meaning |

### Collection types (= TS number[], Record, tuple)
| Python | JS/TS | Note |
|---|---|---|
| `ids: list[int] = [1, 2]` | `ids: number[]` | list of ints |
| `List[int]` (from typing) | same | older style, same meaning |
| `order: dict[str, int]` | `Record<string, number>` | `[key type, value type]` |
| `point: tuple[float, float]` | `[number, number]` | exactly 2 floats |
| `tuple[int, ...]` | `number[]` (readonly) | any length tuple |
| `tags: set[str]` | `Set<string>` | |
| ⚠️ square brackets `list[int]` | angle brackets `Set<string>` / `number[]` | |
| `customer_ids: Optional[List[int]] = Depends(...)` | `customerIds?: number[]` | real dms-backend line |
| `stops: list[str]` / `prices: dict[str, int]` / `location: tuple[float, float]` | `string[]` / `Record<string, number>` / `[number, number]` | T57 answer |

### Any / Callable / type alias (= TS any / function type / type X =)
| Python | JS/TS | Note |
|---|---|---|
| `data: Any` | `data: any` | anything goes, turns checking OFF, use rarely |
| `handler: Callable[[int], str]` | `handler: (n: number) => string` | a FUNCTION: `[[inputs], output]` |
| `Callable[[], None]` | `() => void` | no inputs, returns nothing |
| `OrderDict = dict[str, Any]` | `type OrderDict = Record<string, any>` | alias = short nickname for a long type |
| `def f(o: OrderDict):` | `function f(o: OrderDict)` | use the alias like a normal type |
| `def check_permission(...) -> Callable:` | `(): Function` | dms-backend: returns a decorator (Day 10) |
| `qty > 10` → `bool`, so `Callable[[int], bool]` | `(q: number) => boolean` | run it in your head to find the output type |

### How FastAPI uses hints (= Express + zod, but automatic)
| Python | JS | Note |
|---|---|---|
| `def retrieve_order(order_id: int):` | `z.coerce.number().int().parse(req.params.orderId)` | FastAPI validates from the hint alone ✨ |
| `/orders/abc` → **422** automatically | zod throws → YOU send 400/422 | no extra code in FastAPI |
| `?page=2` → `"2"` converted to int `2` | `Number(req.query.page)` by hand | auto conversion |
| `search: Optional[str] = None` | `req.query.search` (may be undefined) | optional query param |
| `page: int = 1` | `Number(req.query.page) \|\| 1` | default value |
| hints → Swagger docs at `/docs` | swagger-jsdoc by hand | free API docs |

### Day 9 quiz gotchas
| Python | JS/TS | Note |
|---|---|---|
| `x: int = "hello"` → runs fine, NO error | TS: compile error, but JS runs | ⚠️ plain Python ignores hints |
| `def calculate_total(qty: int, unit_price: float, coupon: str \| None = None, express: bool = False) -> float:` | `(qty: number, unitPrice: number, coupon: string \| null = null, express = false): number` | full example |
| `?active=false` → FastAPI gives `False` | Express: `"false"` string = truthy 😱 | FastAPI converts bools too |

## 📌 Day 10

### Functions are values (= JS first-class functions)
| Python | JS | Note |
|---|---|---|
| `yell = shout` | `const yell = shout` | no `()` = the function itself, not a call |
| `yell("hi")` → `"HI"` | `yell("hi")` | same function, new name |
| `shout` vs `shout()` | same | box vs open-the-box-and-run |
| `def apply(fn, value): return fn(value)` | `const apply = (fn, v) => fn(v)` | pass a function IN |
| `sorted(x, key=len)` | `arr.sort(...)` / `arr.map(fn)` | you've done this already (Day 3) |
| `def outer(): def inner(): …; return inner` | `function outer() { return function inner(){} }` | a function can RETURN a function (needed for decorators) |
| `router.get("/x")(handler)` behind `@router.get` | `router.get("/x", handler)` | Express passes handlers as values too |
| `double(5)` → `10` (n * 2, not n * n) | same | read the body! |

### Closures (= JS closures)
| Python | JS | Note |
|---|---|---|
| `def make_fee(amount):` + inner `def fee(order): return amount` | `const makeFee = amount => order => amount` | inner function REMEMBERS `amount` 🎒 |
| `return fee` (no `()`) | `return fee` | hand back the function |
| `express_fee = make_fee(150)` | `const expressFee = makeFee(150)` | a new function with 150 packed inside |
| `express_fee({...})` → 150 | same | remembers even after `make_fee` finished |
| closure = function + the backpack of outer variables it remembers | same | basis of decorators |
| React `useCallback(() => setQty(qty+1))` | same | closures in React |
| `make_machine("mango")()` → "mango ice cream" | `makeMachine("mango")()` | closure = machine that remembers its setting 🏷️ |

### Writing a decorator (= JS higher-order function / React HOC)
| Python | JS | Note |
|---|---|---|
| decorator = takes a function, returns a WRAPPED function | `const timer = fn => (...args) => {…}` | gift-wrap 🎁 around your function |
| `def wrapper(*args, **kwargs):` | `(...args) =>` | accept ANY arguments |
| `result = fn(*args, **kwargs)` | `const result = fn(...args)` | call the original inside |
| `return result` | `return result` | ⚠️ forget it → decorated function returns None |
| `return wrapper` (no `()`) | `return wrapper` | |
| `@timer` above `def load():` | `const load = timer(loadRaw)` | `@timer` = shortcut for `load = timer(load)` |
| `fn.__name__` | `fn.name` | the function's name |
| React `withAuth(Component)` / Express middleware | same idea | extra work BEFORE/AFTER the real thing |

### functools.wraps (= copying fn.name by hand in JS)
| Python | JS | Note |
|---|---|---|
| `import functools` | ❌ | |
| `@functools.wraps(fn)` above `def wrapper(...)` | `Object.defineProperty(wrapper, "name", {value: fn.name})` | copies the name tag 🏷️ from the gift onto the wrapping paper |
| without it: `hello.__name__` → `"wrapper"` ❌ | `wrapped.name` → `"wrapper"` | |
| with it: `hello.__name__` → `"hello"` ✅ | | keeps name, docstring, signature |
| ⚠️ FastAPI reads the function's params → without `@wraps` routes BREAK | Express doesn't care | dms-backend ALWAYS uses it |

### ⭐ Decorator + functools.wraps (SIMPLE version, important!)
```python
import functools

def log(fn):
    @functools.wraps(fn)      # keep real name
    def wrapper():
        print("⏰ start")      # before
        fn()                  # real function
        print("✅ end")        # after
    return wrapper

@log
def make_tea():
    print("☕ tea")

make_tea()     # ⏰ start → ☕ tea → ✅ end
```
| Python | JS | Note |
|---|---|---|
| decorator = add steps BEFORE + AFTER a function 🎀 | `const log = fn => () => { …; fn(); … }` | function itself not changed |
| `@log` above `def make_tea` | `makeTea = log(makeTea)` | `@log` = shortcut for this |
| `@log` runs ONCE when Python reads it | | gives back `wrapper` → now `make_tea` IS `wrapper` |
| calling `make_tea()` → runs `wrapper` → wrapper calls real `make_tea` | same | |
| without wraps: `make_tea.__name__` → `"wrapper"` 😩 | `fn.name` → `"wrapper"` | every decorated function called "wrapper" |
| `@functools.wraps(fn)` ABOVE `def wrapper` | ❌ not needed in JS | keeps real name 🏷️ → `"make_tea"` ✅ |
| use case: FastAPI reads name + params (`order_id: int`) | Express doesn't read params | no wraps → route / validation / `/docs` break 💥 |
| use case: logs + `help()` show the right function | | |

### Decorators with arguments: check_permission (= Express middleware factory)
| Python | JS | Note |
|---|---|---|
| `@check_permission("dms.order.view.read")` | `checkPermission("dms.order.view.read")` middleware | decorator that takes a SETTING |
| 3 layers: `check_permission(perm)` → `decorator(func)` → `wrapper(*args)` | `perm => (req, res, next) => {}` | setting → function → each call |
| layer 1 remembers the permission (closure 🏷️) | same | like `make_machine("mango")` |
| no permission → 403 | `res.status(403)` | |
| `@router.get` on TOP, `@check_permission` below | `router.get(path, checkPermission(...), handler)` | ⚠️ decorators apply BOTTOM-UP |
| route must have `request: Request` param | `req` always there | ⚠️ else 400 "Request object is missing" |

### Day 10 quiz gotchas
| Python | JS | Note |
|---|---|---|
| `yell = shout` (function) vs `yell = shout()` (result) | same | brackets = RUN |
| `@timer` = `f = timer(f)` | `f = timer(f)` | the whole secret of `@` |
| wrapper forgets `return fn(...)` → caller gets `None` | forgets return → `undefined` | ⚠️ FastAPI route returns null |
| `print(f"Calling {fn.__name__} with {args}")` | `` console.log(`Calling ${fn.name} with ${args}`) `` | `args` is a tuple → `(2, 3)` |

## 📌 Day 11

### Iterables + iterators (= JS Symbol.iterator)
| Python | JS | Note |
|---|---|---|
| iterable = anything `for` can walk over (list, dict, str, file, range) | anything `for…of` can walk | |
| `it = iter([1, 2])` | `const it = arr[Symbol.iterator]()` | iterator = a "pointer" that remembers where it is 👆 |
| `next(it)` → `1` | `it.next()` → `{ value: 1, done: false }` | Python gives the value directly |
| end → `StopIteration` error | `{ value: undefined, done: true }` | ⚠️ Python RAISES at the end |
| `for x in lst:` does `iter()` + `next()` for you, stops at StopIteration | same for `for…of` | you rarely call them yourself |
| iterator is used up after one pass | same | can't rewind |

### Generators `yield` (= JS function* / yield)
| Python | JS | Note |
|---|---|---|
| `def f(): yield 1; yield 2` | `function* f() { yield 1; yield 2 }` | Python: no `*`, the `yield` alone makes it a generator |
| `g = f()` → runs NOTHING yet | `const g = f()` | lazy 😴: work starts at the first `next()` |
| `next(g)` → `1` (pauses at yield) | `g.next()` → `{ value: 1, done: false }` | it continues from where it paused |
| `for x in f():` | `for (const x of f())` | the usual way to use one |
| `(o["qty"] for o in orders)` | no short form (use `function*`) | `( )` = generator, `[ ]` = list ⚠️ |
| `sum(o["qty"] for o in orders)` | `orders.reduce((s,o)=>s+o.qty,0)` | one item in memory at a time 🧠 |
| a generator is used up after one loop | same | loop again → nothing comes out ⚠️ |
| `yield` = pause + give | `return` = stop for good | |

### get_db() = real generator in dms-backend (= Mongo session try/finally)
| Python | JS | Note |
|---|---|---|
| `db = SessionLocal()` | `const session = await mongoose.startSession()` | 1️⃣ setup: open DB session |
| `yield db` | (use session in route) | 2️⃣ hand db to route, PAUSE while route runs ⏸️ |
| `finally: db.close()` | `finally { session.endSession() }` | 3️⃣ cleanup ALWAYS runs, even on error |
| `db: Session = Depends(get_db)` | middleware / pass session manually | FastAPI calls `next()` for you |
| pattern: setup → yield → cleanup | try → use → finally | 🏨 hotel key: take, use, return |
| `squares = (x*x for x in range(5))` | — | Q: `[ ]` → `( )` = generator |

### Context managers `with` (= JS try/finally)
| Python | JS | Note |
|---|---|---|
| `with open("a.txt") as f:` | `const fh = await fs.open("a.txt")` | 1️⃣ setup (open) |
| `    data = f.read()` | `try { await fh.readFile("utf8") }` | 2️⃣ use inside the indented block |
| (auto close at end of block) | `finally { await fh.close() }` | 3️⃣ cleanup ALWAYS, even on error 🚪 |
| `with` = try/finally in ONE keyword | JS needs try/finally by hand (new: `using`) | 🚿 automatic tap |
| uses: files, DB session, transaction, lock | same jobs | |
| `as f` = name for the thing you got | `const fh =` | `as` is optional |
| `with open("a") as a, open("b") as b:` | two try/finally | many in one line |
| `with open("drivers.txt") as f: print(f.read())` | try/finally | Q: try/finally → `with` |

### Own `with` via @contextmanager (= JS try/finally helper fn)
| Python | JS | Note |
|---|---|---|
| `from contextlib import contextmanager` | — | built-in helper |
| `@contextmanager` + `def f(): setup; yield; cleanup` | `async function withX(fn) { setup; try { await fn() } finally { cleanup } }` | code before yield = setup, after = cleanup |
| `with timer("load"):` | `await withTimer("load", () => ...)` | the with-block runs AT the `yield` ⏸️ |
| `yield value` → `with f() as v:` | pass value to callback | `as` gets the yielded value |
| use `try: yield / finally:` | finally | ⚠️ without try/finally, cleanup SKIPPED on error |
| `@asynccontextmanager async def lifespan(app)` (app/main.py) | `mongoose.connect` + `process.on("SIGTERM")` | start Redis/DB → yield (app runs) → shut down |
| `with tag(): print("hello")` → `<b>` / `hello` / `</b>` | wrap callback | Q: before yield → block → after yield (each print = new line) |

### Day 11 quiz gotchas
| Python | JS | Note |
|---|---|---|
| `next()` past the end → raises `StopIteration` | `{ done: true }` (no error) | Q97: inside `for` it just stops quietly |
| `return` = end function for good; `yield` = pause + give one value, continue on next `next()` | same in `function*` | Q98: 🫓 chef leaves vs chef waits |
| `[x for x in rows]` = list, ALL in memory now; `(x for x in rows)` = generator, one at a time (lazy) | `rows.map()` = full array; lazy = `function*` | Q99: `( )` for millions of rows 🧠 |
| `get_db`: before yield = open db (`SessionLocal()`), yield = route runs, after = `db.close()` | startSession → use → endSession | Q100: 🔑 → 🛏️ → 🚪 |
| `try: yield db / finally: db.close()` → db closes even if route crashes | `finally { endSession() }` | Q101: no leaked connections 🚰 |
| `with` guarantees setup before + cleanup after, even on error | try/finally by hand | Q102: 🚿 automatic tap |
| `def batches(items, size): for i in range(0, len(items), size): yield items[i:i+size]` | `function*` + `slice(i, i+size)` | Q103: slice past the end is safe → `[5]` |

## 📌 Day 12

### async / await (= JS async/await)
| Python | JS | Note |
|---|---|---|
| `import asyncio` | built-in event loop | Python needs `asyncio` |
| `async def fetch(did):` | `async function fetch(id)` | Python calls it a "coroutine" |
| `await asyncio.sleep(1)` | `await new Promise(r => setTimeout(r, 1000))` | wait WITHOUT blocking others ☕ |
| `asyncio.run(fetch(1))` | just call it / top-level await | start async from normal code |
| `fetch(1)` without await → does NOT run ⚠️ | `fetch(1)` → runs, returns Promise | Python: coroutine object + warning "never awaited" |
| `await asyncio.gather(a(), b())` | `await Promise.all([a(), b()])` | run many at the same time ⚡ |
| `time.sleep(1)` inside async ❌ | blocking loop | blocks EVERYONE, use `asyncio.sleep` |
| `async def` route in FastAPI | async Express handler | FastAPI awaits it for you |
| `x = get_order()` → `<coroutine object ...>` | Promise | Q: fix → `x = await get_order()` inside async def |

### asyncio.gather (= JS Promise.all)
| Python | JS | Note |
|---|---|---|
| `a, b = await asyncio.gather(f(1), f(2))` | `const [a, b] = await Promise.all([f(1), f(2)])` | run together, results in SAME order 📦 |
| total time = slowest one | same | 1s + 1s → 1s ⚡ |
| one fails → gather raises ❌ | `Promise.all` rejects | |
| `gather(..., return_exceptions=True)` | `Promise.allSettled` | errors come back in the list instead of raising |
| `gather(f(1), f(2))` (no list, no `*`) | `Promise.all([ ])` (array!) | ⚠️ Python: pass them as separate args |
| `app/resources.py`: `gather(connect_redis(), start_database(), dms_cache())` | `Promise.all([redis, mongo, cache])` | startup all at once 🚀 |
| `gather(load_orders(), load_drivers(), load_vans())` each 2s → ~2s total | `await Promise.all([loadOrders(), loadDrivers(), loadVans()])` | Q: time = slowest, not sum |

### def vs async def in FastAPI ⚠️ (= Express: everything must be non-blocking)
| Python | JS | Note |
|---|---|---|
| `def route():` → runs in a **thread pool** 👥 | (no thread pool for your code) | blocking stuff is OK here (sync SQLAlchemy, `requests`) |
| `async def route():` → runs on the **event loop** 🔁 | every Express handler | must ONLY `await` non-blocking things |
| `time.sleep` / sync `db.query` / `requests.get` inside `async def` ❌ | `while(true)` / heavy CPU loop | 🥶 FREEZES the whole server for everyone |
| `await asyncio.sleep`, `httpx.AsyncClient`, async Redis inside `async def` ✅ | `await` DB/HTTP | |
| dms-backend: most routes = plain `def` + sync `Session` | — | safe default 👍 |
| `check_permission` (def) + `check_permission_async` (async def) | — | two versions for two worlds |
| 🤔 not sure? use `def` | — | wrong `async def` is worse than plain `def` |
| `async def` + `time.sleep(5)` → everyone frozen 5s | blocking loop | Q: fix = plain `def` OR `await asyncio.sleep(5)` |

### datetime & time zones (= JS Date / dayjs)
| Python | JS | Note |
|---|---|---|
| `from datetime import datetime, date, timedelta, timezone` | `new Date()` built-in | Python: import first |
| `datetime.now(timezone.utc)` ✅ | `new Date()` (UTC inside) | timezone-AWARE, has `+00:00` |
| `datetime.now()` ❌ | — | "naive" = no timezone, a bug source ⚠️ |
| `now + timedelta(days=1)` / `hours=2` | `dayjs().add(1, "day")` | add/subtract time ➕ |
| `now.strftime("%d/%m/%Y %H:%M")` | `dayjs().format("DD/MM/YYYY HH:mm")` | datetime → text (**f** = format) |
| `datetime.strptime("2026-11-24", "%Y-%m-%d")` | `dayjs("2026-11-24")` | text → datetime (**p** = parse) |
| `now.isoformat()` → `"2026-12-07T15:01:04+00:00"` | `toISOString()` → `"...Z"` | API JSON format |
| `(date2 - date1).days` → `18` | `dayjs(d2).diff(d1, "day")` | subtract dates → timedelta |
| `now.astimezone(ZoneInfo("Europe/London"))` | `dayjs.tz(...)` | UK: winter +00:00, summer +01:00 🇬🇧 |
| store UTC in DB, convert to UK only for display | same | 🌍 |
| `TimestampMixin`: `datetime.now(timezone.utc).replace(microsecond=0)` | `{ timestamps: true }` | drop microseconds |
| `datetime.now(timezone.utc) + timedelta(days=7)`; `datetime.strptime("25/12/2026", "%d/%m/%Y")` | `dayjs().add(7,"day")`; `dayjs(s, "DD/MM/YYYY")` | Q: format string must MATCH the text exactly |

### Decimal for money 💰 (= JS decimal.js / pence as int)
| Python | JS | Note |
|---|---|---|
| `0.1 + 0.2` → `0.30000000000000004` ❌ | same problem in JS | float = tiny rounding errors |
| `from decimal import Decimal` | `import Decimal from "decimal.js"` | built into Python 🎁 |
| `Decimal("0.1") + Decimal("0.2")` → `Decimal('0.3')` ✅ | `new Decimal("0.1").plus("0.2")` | Python uses normal `+ - * /` 😎 |
| `Decimal(0.1)` ❌ → `0.1000000000000000055…` | same trap | ⚠️ ALWAYS create from a STRING |
| `Decimal("12.50") * 3` → `37.50` / `+ 1` OK | — | Decimal with int ✅ |
| `Decimal("1.5") + 1.5` → TypeError | — | ⚠️ Decimal + float NOT allowed |
| `.quantize(Decimal("0.01"), rounding=ROUND_HALF_UP)` | `.toFixed(2)` | round money to pence |
| or store pence as int: `1250` = £12.50 | same trick | Mongo: `Decimal128` |
| SQLAlchemy `Numeric(10, 2)` → returns Decimal | Mongoose `Decimal128` | DB money columns |
| `Decimal("19.99")` ✅; `Decimal(19.99)` sneaky bug; `Decimal("19.99") + 0.01` TypeError | — | Q: fix c → `+ Decimal("0.01")` |

### enum (= TS enum / Mongoose enum)
| Python | JS | Note |
|---|---|---|
| `from enum import Enum` | TS `enum` built in | Python: import |
| `class PDAStatusEnum(str, Enum): ACTIVE = "Active"` | `enum PDAStatus { ACTIVE = "Active" }` | it's a CLASS in Python 🏷️ |
| `PDAStatusEnum.ACTIVE.value` → `"Active"` | `PDAStatus.ACTIVE` | `.value` = the text |
| `.name` → `"ACTIVE"` | — | the label |
| `PDAStatusEnum("Fault")` → `.FAULT` | — | text → enum (lookup by value) |
| `PDAStatusEnum("Broken")` → ValueError ❌ | — | not allowed = error |
| `(str, Enum)` → `== "Active"` is True, JSON-friendly | string enum | ⚠️ without `str`, comparison with text is False |
| `[x.value for x in PDAStatusEnum]` | `Object.values(PDAStatus)` | loop over all |
| FastAPI field `status: PDAStatusEnum` → wrong value = 422 | Mongoose `enum: ["Active","Fault"]` | auto validation ✅ |
| no typos: `"Actvie"` impossible | `"Active" \| "Fault"` union | |
| `class OrderStatus(str, Enum):` one member per line; `OrderStatus("Delivered").name` → `"DELIVERED"` | — | Q: ⚠️ trailing comma `= "Pending",` → tuple `("Pending",)` in plain Enum |

### logging (= JS winston / pino)
| Python | JS | Note |
|---|---|---|
| `import logging` | `import winston` / `pino` | built into Python 🎁 |
| `logger = logging.getLogger(__name__)` | `const logger = pino()` | `__name__` = file name → you see WHERE the log came from |
| `logger.debug("…")` | `logger.debug()` | 🔍 dev details (hidden by default) |
| `logger.info("Order %s created", oid)` | `logger.info(...)` | ℹ️ normal events, `%s` filled in lazily |
| `logger.warning("…")` | `logger.warn()` | ⚠️ Python: `warning`, not `warn` |
| `logger.error("…")` | `logger.error()` | ❌ |
| `logger.exception("Failed")` inside `except` | `logger.error(err.stack)` | 💥 logs the FULL traceback automatically |
| levels: DEBUG < INFO < WARNING < ERROR < CRITICAL | debug/info/warn/error/fatal | `level=INFO` hides DEBUG 🔇 |
| `print()` ❌ in backend | `console.log` ❌ in prod | no time/level/file, can't filter |
| `app/dependencies/logger.py`, `loguru`, `config/slack_logger.py` | morgan (HTTP logs) | dms-backend setup |
| driver missing but app continues → `logger.warning`; full traceback in except → `logger.exception` (NOT `error`) | `logger.warn` / `logger.error(err.stack)` | Q: `exception` = ERROR level + traceback 📜 |

### Day 12 quiz gotchas
| Python | JS | Note |
|---|---|---|
| `await asyncio.gather(a(), b())` | `await Promise.all([a(), b()])` | Q104: no `[ ]` in Python |
| `f()` without await → coroutine object, body never runs (+ "never awaited" warning) | JS: runs, returns Promise | Q105: ⚠️ biggest JS→Python difference |
| `time.sleep(5)` in `async def` → blocks event loop, ALL users frozen 5s | `while` busy loop in Node | Q106: use `await asyncio.sleep` or plain `def` |
| dms-backend routes mostly `def` → thread pool, so sync `Session` / blocking calls are safe | — | Q107: 👥 many cashiers |
| `datetime.now(timezone.utc)` ✅ aware `+00:00`; `datetime.now()` ❌ naive; `datetime.utcnow()` ❌ deprecated | `new Date()` | Q108: needs `from datetime import datetime, timezone` |
| money → `Decimal("12.50")` from STRING; float has rounding errors (`0.1+0.2`) | decimal.js / pence int | Q109 |
| `PDAStatusEnum.ACTIVE.value` → `"Active"`, `.name` → `"ACTIVE"` | `PDAStatus.ACTIVE` | Q110: value = text, name = label |
| `logger.exception("msg")` inside except → full traceback | `logger.error(err.stack)` | Q111: spelling! exc-**e**-ption (not "expect") |
| `dt.strftime("%Y-%m-%d")` → text; `datetime.strptime(s, "%Y-%m-%d")` → datetime | `format` / `dayjs(s)` | Q112: f=format, p=parse |
| 3 × `sleep(1)` in `gather` → `[{id:1},{id:2},{id:3}]` in ~1.0s; start with `asyncio.run(main())` | `Promise.all` | Q113 ✅ |
