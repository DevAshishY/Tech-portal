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
| Lint / format | ESLint / Prettier | flake8 (lint ≈ ESLint) · black + isort (format ≈ Prettier) · mypy (types ≈ tsc) |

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
| `t[0] = "York"` | (frozen: ignored in sloppy mode, TypeError in strict/ESM) | Python → TypeError |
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
| `list(set(x))` | `[...new Set(x)]` | remove duplicates ⚠️ Python set LOSES order (JS Set keeps it) → keep order: `list(dict.fromkeys(x))` |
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
| change dict while looping | changing is allowed | add/delete KEYS while looping → RuntimeError (changing values is OK); loop over `list(d.items())` |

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
| `f"{o['id']}"` | `` `${o.id}` `` | before 3.12 inner quotes had to be DIFFERENT; 3.12+ allows same quotes — `'` inside `"` is still the safe habit |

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
| `label("Ravi", qty=3)` | `label("Ravi", { qty: 3 })` | keyword arg, JS has none, uses options object |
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
| circular import (A↔B) → `ImportError` or `AttributeError: partially initialized module … (circular import)` | circular `require` → `undefined` / half-loaded | fix: move shared code into a 3rd file |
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
| `print(o)` → `__repr__`, `o == p` → `__eq__`, `len(o)` → `__len__` | `toString()` / no `==` overload / `.length` | Python secretly calls these |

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
| with it: `hello.__name__` → `"hello"` ✅ | `fn.name` keeps "hello" only if you return the original | keeps name, docstring, signature |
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
| `@log` runs ONCE when Python reads it | `makeTea = log(makeTea)` runs once at load | gives back `wrapper` → now `make_tea` IS `wrapper` |
| calling `make_tea()` → runs `wrapper` → wrapper calls real `make_tea` | same | |
| without wraps: `make_tea.__name__` → `"wrapper"` 😩 | `fn.name` → `"wrapper"` | every decorated function called "wrapper" |
| `@functools.wraps(fn)` ABOVE `def wrapper` | ❌ not needed in JS | keeps real name 🏷️ → `"make_tea"` ✅ |
| use case: FastAPI reads name + params (`order_id: int`) | Express doesn't read params | no wraps → route / validation / `/docs` break 💥 |
| use case: logs + `help()` show the right function | `console.trace` / stack shows `wrapper` too | |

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
| `from zoneinfo import ZoneInfo` · `now.astimezone(ZoneInfo("Europe/London"))` | `dayjs.tz(...)` | UK: winter +00:00, summer +01:00 🇬🇧 |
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

## 📌 Day 13

### HTTP methods & status codes (= same as Express)
| Python (FastAPI) | JS (Express) | Note |
|---|---|---|
| `@router.get("/orders/{id}")` | `router.get("/orders/:id")` | GET = read 📖 |
| `@router.post("/orders/create", status_code=201)` | `res.status(201).json(...)` | POST = create / action ➕ |
| `@router.put` / `@router.patch` | `router.put` / `router.patch` | PUT = replace all, PATCH = change part ✏️ |
| `@router.delete` | `router.delete` | DELETE = remove 🗑️ |
| 200 OK (default) | `res.json()` → 200 | success |
| 201 Created | `res.status(201)` | after POST creates |
| 400 Bad Request → `raise HTTPException(400, ...)` | `res.status(400)` | business rule broken (qty < 0) |
| 401 Unauthorized | 401 | NOT logged in / bad token 🔑 |
| 403 Forbidden | 403 | logged in, but NO permission 🚫 |
| 404 Not Found | 404 | order doesn't exist |
| 422 → FastAPI AUTO (Pydantic) | no auto, your validator sends 400/422 | wrong type / missing field |
| 500 → uncaught exception | uncaught error | = a BUG 🐛 |
| 2xx ✅ / 4xx client's fault 🙋 / 5xx server's fault 🖥️ | same | quick rule |
| expired token 401 · admin page 403 · `"qty":"abc"` 422 · van created 201 | same | Q: 401 = who are you? 403 = not allowed |

### Parts of a request (= req.params / req.query / req.headers / req.body)
| Python (FastAPI) | JS (Express) | Note |
|---|---|---|
| path `/orders/{order_id}` → `def f(order_id: int)` | `req.params.id` → `"101"` STRING | 🏠 address; FastAPI converts to int ✨ |
| query `?notify=true` → `def f(notify: bool = False)` | `req.query.notify` → `"true"` STRING | 📝 delivery instructions; not in path = query param |
| header → `authorization: str = Header()` | `req.headers.authorization` | 🏷️ label on the box (token, content-type) |
| body → `def f(data: NoteIn)` (Pydantic model) | `req.body` (needs `express.json()`) | 📦 contents (JSON) |
| FastAPI decides by: in path? → path · Pydantic model? → body · else → query | you read each by hand | magic rule ✨ |
| `"abc"` for `order_id: int` → 422 | `parseInt` → NaN (no error) | free validation |
| React: `axios.post("/orders/101/notes?notify=true", {note}, {headers})` | same | the other side |
| `GET /drivers/7/jobs?status=pending&page=2` → `def list_jobs(driver_id: int, status: str = "pending", page: int = 1)` | `req.params.driverId`, `req.query.status/page` | Q: no default on a query param = REQUIRED (missing → 422) |

### REST design (= same rules as Express)
| Python (FastAPI) | JS (Express) | Note |
|---|---|---|
| URL = NOUN, method = VERB | same | `GET /orders` ✅ not `GET /getOrders` ❌ |
| `GET /orders` | `router.get("/orders")` | list all |
| `GET /orders/{id}` | `router.get("/orders/:id")` | one |
| `POST /orders` | `router.post("/orders")` | create |
| `PUT/PATCH /orders/{id}` | `router.put("/orders/:id")` | update |
| `DELETE /orders/{id}` | `router.delete("/orders/:id")` | remove |
| plural: `/orders`, `/drivers` | same | collection = plural |
| filter/page/search → query: `/orders?page=2&status=D` | same | NOT `/orders/page/2` |
| nested: `/drivers/7/jobs` | same | jobs OF driver 7 |
| dms-backend also has `/product/create`, `/getStaticData/all/`, `v0`/`v1` | — | 🏢 follow the style of the module you're in |
| `GET /getAllVans` → `GET /vans`; `POST /deleteVan/12` → `DELETE /vans/12`; `/vans/colour/red/page/3` → `/vans?colour=red&page=3` | same | Q: REST fixes ✅ |

### Run dms-backend locally (= npm install + npm run dev)
| Python | JS | Note |
|---|---|---|
| `cd ~/Documents/BJS/PROJECTS/backend/dms-backend` | `cd project` | ✅ exists on my machine |
| `poetry env use python3.12` | `nvm use 20` | 1️⃣ pick Python version + make venv |
| `poetry install` | `npm install` | 2️⃣ install packages from pyproject.toml/poetry.lock |
| `cp docker/local/example.env docker/local/.env` | `cp .env.example .env` | 3️⃣ config (MySQL, Redis…) ask team for values 🔐 |
| `export $(grep -v '^#' docker/local/.env \| xargs -d '\n')` | `dotenv` loads it for you | Python: load env vars into the shell by hand |
| `poetry run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000` | `npm run dev` (nodemon) | 4️⃣ start server |
| `app.main:app` = file `app/main.py` : variable `app` | `node server.js` | module:variable |
| `--reload` | nodemon | restart on save 🔄 |
| http://localhost:8000/docs | add swagger-ui-express by hand | 🎁 Swagger UI FREE, try every API |
| `alembic upgrade head` | `migrate-mongo up` | DB migrations (Day 21) |
| startup error → MySQL/Redis not running or env var missing | same | read traceback BOTTOM-UP 👇 |
| `uvicorn app.main:app` → file `app/main.py`, variable `app`; `--reload` = nodemon | `node server.js` / nodemon | Q: T80 |
| ✅ I ran it! `GET /` → **401** = server WORKS, just no token (auth middleware) | Express auth middleware → 401 | 401 ≠ crash 🎉 |
| `GET /favicon.ico` 401 | same | browser asks for tab icon automatically, ignore |
| log `DB ROUTING ... db_type=SLAVE` | — | GET → read-replica DB (SLAVE); writes → MASTER. This is `logger.info` (T76) |
| open `/docs` → 🔓 allowed without token → click **Authorize** (username + password from team / `USER_PASSWORD` env) | swagger-ui | `authorised_from_docs()` in `app/utils/security/swagger_utilities.py` |
| ⚠️ local server → STAGING DB | — | careful with POST/PUT/DELETE, real shared data |

### Day 13 quiz gotchas
| Python | JS | Note |
|---|---|---|
| logged in, not allowed → 403 Forbidden; not logged in → 401 Unauthorized | same | Q114: 401 = who? 403 = no! |
| body fails Pydantic validation → 422 automatically | Express: manual 400/422 | Q115 |
| `/orders/101?include=products` → path `101`, query `include=products` | `req.params.id` / `req.query.include` | Q116 |
| token → header `Authorization: Bearer <token>` (never in URL, URLs get logged) | `req.headers.authorization` | Q117 |
| `GET /getAllOrders` ❌ → `GET /orders` ✅ | same | Q118: verb is in the method, URL = plural noun |
| `app.main:app` = module `app/main.py` : variable `app = FastAPI()` | `node server.js` | Q119 |
| `--reload` = restart on file save (dev only, not production) | nodemon | Q120 |
| interactive docs → `http://localhost:8000/docs` (Swagger) · `/redoc` = read-only version | swagger-ui-express | Q121 🎁 |

## 📌 Day 14

### The app & first route (= express() + app.get)
| Python | JS | Note |
|---|---|---|
| `from fastapi import FastAPI` | `import express from "express"` | |
| `app = FastAPI()` | `const app = express()` | 🏪 open the shop |
| (JSON body parsing built in) | `app.use(express.json())` | FastAPI: nothing to add ✨ |
| `@app.get("/health")` + `def health():` | `app.get("/health", (req, res) => ...)` | decorator above a normal function (Day 10!) |
| `return {"status": "ok"}` → JSON auto | `res.json({ status: "ok" })` | just RETURN, no `res` 😎 |
| return a list / dict → `application/json`, 200 | `res.json([...])` | |
| unknown URL → 404 `{"detail": "Not Found"}` | Express default 404 HTML | auto |
| wrong method (POST to a GET route) → 405 Method Not Allowed | 404 in Express | auto |
| `uvicorn main:app --reload` | `app.listen(8000)` | server started OUTSIDE the code |
| 🏢 `app/main.py`: `app = ModFastAPI(title="DMS-backend", ..., lifespan=lifespan)` | — | custom subclass of FastAPI (hides header login in /docs) |
| test without server: `TestClient(app).get("/health")` | supertest | `fastapi.testclient` |
| `@app.get("/version")` / `def version(): return {"version": "1.0"}`; `DELETE /version` → 405 | `app.get(...)` | Q: wrong method = 405 |

### Path parameters (= req.params)
| Python | JS | Note |
|---|---|---|
| `@app.get("/orders/{order_id}")` | `router.get("/orders/:orderId")` | `{ }` in Python, `:` in Express |
| `def f(order_id: int):` | `Number(req.params.orderId)` | ⚠️ name MUST match `{order_id}` |
| `/orders/101` → `101` as int ✨ | `"101"` string | auto-converted |
| `/orders/abc` → 422 "Input should be a valid integer" | NaN, you check by hand | auto-validated |
| `/orders/static` BEFORE `/orders/{order_id}` ✅ | same rule in Express | ⚠️ first match wins! |
| wrong order → `/orders/static` = 422 (treats "static" as an id) | wrong handler runs | top-to-bottom like Express |
| many: `/drivers/{driver_id}/jobs/{job_id}` | `/drivers/:d/jobs/:j` | |
| `@app.get("/drivers/{driver_id}/jobs/{job_id}")` + `def job(driver_id: int, job_id: int)`; `/vans/{van_id}` before `/vans/available` → 422 → put `available` first | same | Q: specific before general |

### Query parameters (= req.query)
| Python | JS | Note |
|---|---|---|
| param NOT in path → query param | `req.query.x` | FastAPI's rule ✨ |
| `page: int = 1` | `Number(req.query.page ?? 1)` | default = OPTIONAL |
| `city: str` (no default) | — | REQUIRED → missing = 422 "Field required" ⚠️ |
| `status: Optional[str] = None` | `req.query.status` (undefined) | optional, None if not sent |
| `limit: int = Query(20, le=100)` | `Math.min(Number(limit), 100)` | default 20 + max 100 validation |
| `?limit=500` → 422 "less than or equal to 100" | you clamp by hand | `le`=≤ `ge`=≥ `lt`=< `gt`=> |
| `?page=two` → 422 | NaN | auto type check |
| `/orders?page=2&status=D` → page=2 (int), status="D" | all strings | auto-converted |
| 🏢 `pagination = Depends(XPagination())`, `x_filters = Depends(XFilter())` | pagination middleware | reusable query params in dms-backend |
| `colour: str \| None = None, page: int = Query(1, ge=1), limit: int = Query(10, le=50)` | — | Q: ⚠️ missing comma between params → SyntaxError "Perhaps you forgot a comma?" |
| `color: str = None` works but hint lies → write `str \| None = None` | — | honest type hint (Day 9) |
| `page: int = 1` has no ≥1 rule → `Query(1, ge=1)` → `?page=0` = 422 | — | rule needs `Query()` |
| function needs a body: `return {...}` | — | empty def = `IndentationError: expected an indented block` (use `pass`) |

### Swagger docs /docs (= swagger-jsdoc + swagger-ui-express, but FREE)
| Python | JS | Note |
|---|---|---|
| `/docs` built automatically | write OpenAPI spec by hand 😩 | Swagger UI 🎁 |
| `/redoc` | — | read-only pretty docs |
| `/openapi.json` | swagger.json | raw spec (frontend codegen can use it) |
| docs built from: path + type hints + defaults + docstring | JSDoc comments | your code IS the docs ✨ |
| `@app.get("/vans", tags=["Vans"])` | `@swagger tags:` | groups routes in sections 📂 |
| `summary="List vans"` | `summary:` | short title shown on the route |
| `"""docstring"""` → description | `description:` | Day 4 docstrings pay off 🔗 |
| `colour: str \| None = None` → `required: False` | — | Optional shown in docs |
| `Query(10, le=50)` → `maximum: 50, default: 10` | — | rules shown in docs |
| "Try it out" → Execute | Postman | test without Postman 🧪 |
| `app.openapi()` → dict of the spec | — | what /docs reads |
| docstring → description; `tags=["Orders"]` → "Orders" section | JSDoc | Q: T84 ✅ |

### APIRouter + include_router (= express.Router() + app.use)
| Python | JS | Note |
|---|---|---|
| `from fastapi import APIRouter` | `express.Router()` | mini-app for one topic 📁 |
| `router = APIRouter(prefix="/orders", tags=["Orders"])` | `app.use("/orders", router)` | prefix set on the ROUTER in FastAPI |
| `@router.get("/{order_id}")` → full URL `/orders/{order_id}` | `router.get("/:id")` | prefix + path |
| `app.include_router(router)` | `app.use("/orders", ordersRouter)` | 🔌 plug it into the app |
| `include_router(router, dependencies=[Depends(Revocations)])` | `app.use("/orders", authMiddleware, router)` | run a check on EVERY route of the router |
| forgot `include_router` / forgot import → 404 | forgot `app.use` → 404 | ⚠️ route never registers |
| 🏢 `app/services/order/routers/v0/__init__.py`: `router = APIRouter(prefix='/orders', tags=["Orders"])` | routes/orders.js | 1 router… |
| 🏢 `v0/get.py`, `create.py`, `update.py` all do `from ...v0 import router` + `@router.get(...)` | split handlers | …many files add routes to it |
| 🏢 `app/services/order/router.py` imports every file (`from ...v0 import get as orders_get`) | `require` each file | importing = registering ⚠️ |
| 🏢 `app/main.py`: `for router in routers: app.include_router(router, dependencies=[Depends(Revocations)])` | loop of `app.use` | Revocations = revoked-token check on all routes 🔐 |
| prefix `/vans` + `/{van_id}/fuel` → `/vans/7/fuel`; 404 → check file is IMPORTED (router.py) + router is in `include_router` | `app.use` + `require` | Q: T85 ✅ |

### Day 14 quiz gotchas
| Python | JS | Note |
|---|---|---|
| just `return {...}` / list / Pydantic model → JSON | `res.json(data)` | Q122: no `res` object |
| `/orders/abc` with `order_id: int` → 422 "Input should be a valid integer" | Express: NaN, no error | Q123 |
| `page` not in `/{order_id}` → query param (optional, default 1) | `req.query.page` | Q124 |
| required query → no default: `city: str` → missing = 422 "Field required" | check by hand | Q125 |
| first match wins (top→bottom) → `/orders/{order_id}` first eats "static" → 422 | same in Express | Q126: specific before general |
| prefix `/orders` + `/{order_id}` → `/orders/{order_id}` e.g. `/orders/101` | `app.use("/orders")` + `/:id` | Q127 |
| route missing in /docs → forgot import in `router.py` (or `include_router`) | forgot `require`/`app.use` | Q128: import = register |
| `APIRouter(prefix="/drivers")` + `@router.get("/{driver_id}")` + `def get_driver(driver_id: int, active: bool = True)` | — | Q129 ✅ `?active=false/no/0` → False, `maybe` → 422 |

## 📌 Day 15

### Request body (= req.body + Joi/Zod validation)
| Python | JS | Note |
|---|---|---|
| `from pydantic import BaseModel` | Joi / Zod schema | 📋 the "form" shape |
| `class NoteCreate(BaseModel): note: str; notify: bool = False` | `z.object({ note: z.string(), notify: z.boolean().default(false) })` | no default = required |
| `def create_note(order_id: int, payload: NoteCreate)` | `req.params.orderId` + `req.body` | Pydantic type → read from JSON BODY |
| `payload.note` (dot access) | `req.body.note` | it's an object, not a dict ⚠️ |
| `status_code=201` on the decorator | `res.status(201)` | created ✅ |
| missing `note` → 422 `loc: ['body','note']` "Field required" | manual check | `loc` tells WHERE the error is 📍 |
| `{"note": 123}` → 422 "Input should be a valid string" | manual check | strict on int → str |
| where does a value come from? `{}` in URL → path · Pydantic model → body · else → query | you choose by hand | FastAPI's 3-way rule ✨ |
| no `express.json()` needed | `app.use(express.json())` | built in |
| `class VanCreate(BaseModel):` fields ONE PER LINE, no commas (`number: str` / `capacity: int` / `electric: bool = False`); `{"number":"V12"}` → 422 `["body","capacity"]` | Zod object uses commas | Q: ⚠️ class fields ≠ function params |

### Dependency injection: Depends (= Express middleware that sets req.user)
| Python | JS | Note |
|---|---|---|
| `db: Session = Depends(get_db)` | Mongoose is global, no db param | "run get_db FIRST, give me the result" 🚚 |
| `dms_user: DMSUserSchema = Depends(fetch_dms_user)` | `loadUser` middleware → `req.user` | per-PARAMETER + typed ✨ |
| `Depends(get_db)` NOT `Depends(get_db())` | `loadUser` not `loadUser()` | ⚠️ pass the function, FastAPI calls it |
| order: open db → check user → route → close db (yield cleanup) | middleware chain → handler | `get_db` yield = Day 11 🔗 |
| dependency raises `HTTPException(401)` → route never runs | `return res.status(401)` in middleware | cleanup (finally) still runs ✅ |
| dependency can have its own params (Header, Query, other Depends) | middleware reads req | deps can depend on deps 🔗 |
| `app.dependency_overrides[get_user] = lambda: fake_user` | jest.mock | swap in tests (Day 24) 🧪 |
| `include_router(router, dependencies=[Depends(Revocations)])` | `app.use(auth)` | run on ALL routes, result not needed |
| 🏢 `fetch_dms_user`, `fetch_accessible_customer_ids`, `XPagination()`, `XFilter()` | middlewares | dms-backend's common deps |
| `Depends(get_db())` ❌ → `Depends(get_db)` ✅; dep raises 401 → route body skipped, `finally: db.close()` still runs | — | Q: T87 ✅ |

### Request & Response objects (= req / res)
| Python | JS | Note |
|---|---|---|
| `from fastapi import Request, Response` | `(req, res)` | ask for them as params when you need them |
| `request.headers.get("authorization")` | `req.headers.authorization` | headers are case-insensitive |
| `request.state.permissions` | `req.user` / `res.locals` | 🎒 backpack: data middleware attached |
| `request.url.path`, `request.method` | `req.path`, `req.method` | |
| `response.status_code = 404` then `return {...}` | `res.status(404).json({...})` | change status WITHOUT raising |
| `raise HTTPException(404, "...")` | `return res.status(404)...` | other way: `{"detail": ...}` shape |
| `response.headers["X-Order"] = "101"` | `res.set("X-Order", "101")` | add a response header |
| 🏢 `retrieve_order`: `response.status_code = status.HTTP_404_NOT_FOUND` + `return CustomResponseSchema(code=404, error="Order Not Found")` | `res.status(404).json({...})` | app/services/order/routers/v0/get.py:263 |
| `status.HTTP_404_NOT_FOUND` | `404` | named constant, easier to read |
| read middleware data → `request.state.user_id`; 400 without raise → `response.status_code = 400` + `return {"success": False, "error": "..."}` | `req.user`; `res.status(400).json()` | Q: T88 ✅ (needs `request: Request, response: Response` params) |

### response_model & standard envelope (= pick fields by hand / toJSON transform)
| Python | JS | Note |
|---|---|---|
| `@router.get("/x", response_model=DriverOut)` | `res.json({ id, name })` by hand | 🔍 airport scanner on the way OUT |
| return a dict with `password_hash` → only schema fields sent ✅ | `toJSON transform: delete ret.password` | stops leaking secret columns 🔐 |
| returned data missing a required field → `ResponseValidationError` → 500 | no check | bug in OUR code, not client's |
| `/docs` shows the response shape from `response_model` | write by hand | free docs again 🎁 |
| `status.HTTP_404_NOT_FOUND` | `404` | named constant |
| 🏢 `CustomResponseSchema(message="", code=..., error="", error_traceback="", data=[])` | `res.json({ message, code, data, error })` | standard envelope React relies on 📨 |
| 🏢 `HideDbErrorMixin` → SQL / DB error text replaced with "Database error. Reference: <ref>" | — | app/custom_response/custom_response_schema.py |
| hide `password_hash` → `response_model=UserOut` (schema without it); bad request 422 (client) / bad response 500 (us) | toJSON transform | Q: T89 ✅ |

### Middleware (= app.use((req, res, next) => ...))
| Python | JS | Note |
|---|---|---|
| `@app.middleware("http")` + `async def mw(request, call_next):` | `app.use((req, res, next) => {...})` | runs around EVERY request 🧅 |
| code before `await call_next(request)` | code before `next()` | ➡️ on the way IN |
| `response = await call_next(request)` | `next()` | 🍕 route runs here |
| code after → `response.headers["X-Time"] = ...` | `res.on("finish")` | ⬅️ on the way OUT (Express can't easily) |
| `return JSONResponse({...}, status_code=401)` without call_next | `return res.status(401)` | 🛑 block the request |
| `app.add_middleware(Cls)` (class style) | `app.use(mw)` | dms-backend uses classes |
| ⚠️ LAST added = OUTERMOST = runs FIRST | Express: FIRST `app.use` runs first | opposite order! 🔄 |
| Middleware vs Depends: middleware = ALL requests, can't see route params; Depends = per route, gives a value | Express `app.use(mw)` vs per-route `router.get(path, mw, handler)` | |
| 🏢 main.py order: Idempotency → Auth → DBSession → QueueTime → DevAlert → RateLimit → HideDbError → CORS (last = outermost) | cors, json, morgan, auth, rateLimit | CORS added last → runs first ✅ |
| `add_middleware(A)`, `(B)`, `(C)` → C runs FIRST (last added = outermost); IN: C→B→A→route, OUT: A→B→C | Express opposite | Q: ⚠️ got this wrong once; header on EVERY response → middleware ✅ |

### Day 15 quiz gotchas
| Python | JS | Note |
|---|---|---|
| param typed as a Pydantic `BaseModel` → read from JSON body | `req.body` | Q130: path `{}` / model → body / else query |
| `Depends(get_db)` = run get_db before the route, inject the session, close it after (yield) | middleware `req.db` | Q131 |
| testing → `app.dependency_overrides[get_db] = fake_db` swaps real DB/user for fakes, no code change | jest.mock | Q132 |
| 404 without raise → `response: Response` param, `response.status_code = 404`, `return {...}` | `res.status(404).json()` | Q133 |
| `response_model` → filters to schema fields (hides password_hash) + validates (wrong shape → 500) + documents | pick fields by hand | Q134 |
| `CustomResponseSchema` = standard envelope `{message, code, error, error_traceback, data}` so React always reads the same shape | team `res.json({...})` | Q135 |
| dms middlewares: AuthMiddleware, CORSMiddleware (+ DBSession, RateLimitMiddleware, IdempotencyMiddleware, HideDbErrorMiddleware…) | cors(), auth | Q136 |
| `class DriverCreate(BaseModel): name: str / van: str \| None = None` + `@app.post("/drivers/", status_code=201)` + `def create_driver(payload: DriverCreate): return payload` | — | Q137 ✅ returning a model → JSON |

## 📌 Day 16

### BaseModel (= Zod schema + TS type in one)
| Python | JS | Note |
|---|---|---|
| `class X(BaseModel): id: int` | `z.object({ id: z.number().int() })` + `z.infer` | shape + runtime check 📐 |
| `X(id=1, ...)` | `X.parse({...})` | create = validate ✅ |
| `X(**data)` / `X.model_validate(data)` | `X.parse(data)` | from a dict (`**` unpacks, Day 4) |
| `"5"` for `id: int` → becomes `5` | `z.coerce.number()` | lax mode: numeric strings converted |
| `"abc"` for int → `ValidationError` | `ZodError` | ALL errors listed at once with `loc` |
| outside FastAPI → you catch `ValidationError`; inside FastAPI → 422 | `try { parse } catch` | |
| `s.id` | `s.id` | dot access |
| `s.model_dump()` → dict | plain object already | (v1: `.dict()`) ⚠️ |
| `s.model_dump_json()` → JSON str | `JSON.stringify(s)` | (v1: `.json()`) |
| Pydantic model = API shape | Zod | ≠ DB table |
| SQLAlchemy model = DB table | Mongoose schema | ⚠️ don't mix them up |
| 🏢 `EscalationReasonsSchema` in `order/schemas/escalation_reasons_schema.py` | — | |
| `Van(capacity="40")` → `type(v.capacity)` = **int** (converted to the HINT type, not str!) · `v.model_dump()` → dict · `Van(number="V12")` → ValidationError capacity "Field required" | `z.coerce.number()` | Q: ⚠️ got "str" wrong, hint wins |

### Validation & conversion (= z.coerce + safeParse issues)
| Python | JS | Note |
|---|---|---|
| lax (default): `"5"`→5, `2.0`→2, `"yes"`→True | `z.coerce.number()` | converts when SAFE ✅ |
| `2.5` for int → error "got a number with a fractional part" | — | never silently loses data 🛡️ |
| `"maybe"` for bool → error | — | |
| `model_config = ConfigDict(strict=True)` → `"5"` for int = error | `z.number()` (no coerce) | strict = exact types only |
| 422 body: `{"detail": [{"type", "loc", "msg", "input"}, ...]}` | `error.issues` `[{path, message}]` | ALL errors at once 📋 |
| `loc: ["body", "id"]` → which field | `issue.path` | React shows the error under that input 🎯 |
| `type: "missing"` / `"int_parsing"` | `issue.code` | machine-readable reason |
| `Job(stops="3", urgent="true")` ✅ · `stops=3.7` ❌ fractional · `urgent="no"` ✅ False | — | Q: T92 ✅ |

### Optional, defaults, Field (= zod .optional/.default/.min/.max)
| Python | JS | Note |
|---|---|---|
| `customer_id: int` | `z.number()` | REQUIRED (no default) |
| `note: Optional[str] = None` | `z.string().nullable().optional()` | optional, None if missing |
| `note: Optional[str]` (no `= None`) | `z.string().nullable()` | ⚠️ STILL REQUIRED, may be null! |
| `qty: int = Field(1, ge=1, le=50)` | `z.number().int().min(1).max(50).default(1)` | default 1, range 1–50 |
| `postcode: str = Field(..., min_length=5)` | `z.string().min(5)` | `...` (Ellipsis) = required + rules |
| `ge gt le lt` (numbers) | `.min() .max()` | ≥ > ≤ < (same as Query, Day 14) |
| `min_length / max_length` (str, list) | `.min() .max()` | |
| `pattern=r"^[A-Z]"` | `.regex()` | regex rule |
| `Field(..., description="...", examples=[...])` | `.describe()` | shows in /docs 📖 |
| `qty: int = Field(1, ge=1, le=50)` (validates the REQUEST) | Mongoose: `{ type: Number, min: 1, max: 50, default: 1, required: true }` | same rules, but Mongoose checks on DB save |
| `name: str = Field(..., min_length=2)` · `phone: Optional[str] = None` · `rating: int = Field(5, ge=1, le=5)` | zod | Q: T93 ✅ perfect |

### Nested models & lists (= z.object inside z.object / z.array)
| Python | JS | Note |
|---|---|---|
| `address: Address` (another BaseModel) | `address: z.object({...})` | model inside model 🪆 |
| `products: list[ProductIn]` | `z.array(z.object({...}))` | validates EVERY item |
| `o.address.postcode`, `o.products[1].qty` | `o.address.postcode` | dot + index, all objects |
| nested `"4"` → `4` too | coerce | conversion works deep |
| error `loc: ('products', 1, 'qty')` | `path: ["products", 1, "qty"]` | 📍 exact item index + field |
| `model_dump()` → nested dicts all the way | plain object | |
| define the inner model FIRST (above) | same | Python reads top→bottom |
| Mongoose `products: [productSchema]` | embedded sub-docs | SQL: separate table + relationship (Day 19) |
| `class Stop(BaseModel): postcode: str / order_id: int` + `class RouteIn(BaseModel): driver_id: int / stops: list[Stop]`; stop #0 bad → `loc: ("stops", 0, "order_id")` (FastAPI adds "body" first) | z.array | Q: T94 |

### From ORM objects: from_attributes (= doc.toObject() / .lean())
| Python | JS | Note |
|---|---|---|
| SQLAlchemy row: `row.name` ✅ / `row["name"]` ❌ TypeError | Mongoose doc: `doc.name` | DB rows have ATTRIBUTES, not keys 🔑 |
| no config → `model_validate(row)` ❌ "Input should be a valid dictionary" | — | Pydantic expects a dict by default |
| `model_config = ConfigDict(from_attributes=True)` | `doc.toObject()` / `.lean()` | ✅ v2: read `.attributes` |
| `class Config: orm_mode = True` | — | v1 OLD name (101 files in dms-backend) |
| `class Config: from_attributes = True` | — | v2 in old class style (205 files use from_attributes) |
| `Schema.model_validate(db_row)` | — | ORM row → schema (drops extra cols like password_hash 🔐) |
| `response_model=Schema` + return a row → needs from_attributes | — | FastAPI does model_validate for you |
| 🏢 new code: `model_config = ConfigDict(from_attributes=True)` | — | ✅ |
| "valid dictionary" error on a DB row → missing `from_attributes=True`; v2: `model_config = ConfigDict(from_attributes=True)` | `.lean()` | Q: T95 ✅ |

### Create vs Update vs Response schemas (= CreateX / X.partial() / select:false)
| Python | JS | Note |
|---|---|---|
| `XCreate` → POST body: required fields, NO `id` | `CreateX = z.object({...})` | 📝 new form |
| `XUpdate` → PATCH body: EVERYTHING `Optional[...] = None` | `CreateX.partial()` | ✏️ change only what you send |
| `XResponse` → output: `id`, timestamps, safe fields, `from_attributes=True` | pick fields / `select: false` | 📤 no password/token/internal flags 🔐 |
| `u.model_dump(exclude_unset=True)` → only fields actually SENT | `Object.entries(body)` | ⚠️ PATCH must use this, else Nones overwrite DB! |
| `@model_validator(mode="after")` + `def check(self): ... raise ValueError(...); return self` | `.refine()` / `.superRefine()` | cross-field rule ("if A then B required") |
| ⚠️ validator must `return self` | refine returns bool | forget it → breaks |
| ValueError in validator → 422 "Value error, ..." | ZodError | |
| `@field_validator("phone")` | `.refine` on one field | single-field custom rule |
| 🏢 `assets/schemas/asset_schema.py:48` → status DEACTIVATED needs `deactivate_reason` | — | real model_validator |
| 🏢 `AssetUpdateSchema` → all `Optional[...] = Field(None, max_length=...)` | `.partial()` | real Update schema |
| no `id` in Create (DB makes it) · PATCH → `model_dump(exclude_unset=True)` · "if electric then charger_type" → `@model_validator` | — | Q: T96 ✅ |

### Day 16 quiz gotchas
| Python | JS | Note |
|---|---|---|
| Pydantic model = Zod schema + TS type in one | `z.object` + `z.infer` | Q138 (≠ Mongoose schema!) |
| `id="5"` → 5 (lax convert); `id="abc"` → ValidationError (422 in FastAPI) | z.coerce | Q139 |
| v1 `.dict()` → v2 `.model_dump()` (NOT dict.dump / modal.dump) · `.json()` → `.model_dump_json()` · `parse_obj` → `model_validate` | — | Q140: ⚠️ 2nd miss on this name, all v2 methods start with `model_` |
| `note: Optional[str]` (no default) → YES required (may be None, but must be sent) | `.nullable()` | Q141 |
| qty 1–50 default 1 → `qty: int = Field(1, ge=1, le=50)` (1st arg = default, ge = min, le = max) | `.min(1).max(50).default(1)` | Q142: ⚠️ read the question, I answered the old rating one |
| `from_attributes=True` → model can read SQLAlchemy objects (`row.name`), not only dicts; `Schema.model_validate(db_row)` | `doc.toObject()` | Q143 (asked to be told) |
| Create = what client SENDS (no id, has password); Response = what client SEES (id, timestamps, no password) | CreateX vs select:false | Q144 |
| `name: str = Field(..., min_length=2, max_length=50)` · `van: Optional[str] = None` · `max_jobs: int = Field(10, ge=1)` + Response with `ConfigDict(from_attributes=True)` | zod | Q145 (answer given) |

## 📌 Day 17

### Tables, rows, columns, keys (= Mongo collection / document / field)
| MySQL (dms-backend) | MongoDB (MERN) | Note |
|---|---|---|
| database | database | same |
| table `Orders` | collection `orders` | 📊 a spreadsheet |
| row | document `{...}` | one record |
| column | field | |
| `id INT PRIMARY KEY AUTO_INCREMENT` | `_id: ObjectId` (auto) | unique per row, 1, 2, 3… 🆔 |
| foreign key `customer_id → Customers.id` | ref `customerId: ObjectId` | 🔗 link to another table |
| FK to a missing customer (99) → IntegrityError ❌ | Mongo saves it anyway 😬 | DB protects links |
| `NOT NULL` → missing value = error | `required: true` (Mongoose only) | |
| `NULL` = no value | `null` / missing field | Python `None` |
| unknown column → error | Mongo saves any new field | fixed schema |
| change schema = migration (Alembic, Day 21) | just add the field | ⚠️ |
| demo: `sqlite3` built into Python | — | same SQL ideas, no server |
| order #3 → customer_id 2 → Argos ✅ | `populate("customer")` | follow the FK to the other table |
| PK = `id`, FK = `customer_id` ✅ | `_id` / `customerId` ref | order #2 note = NULL = Python `None` |

### SELECT (= Mongo `.find().select().sort().skip().limit()`)
| Python / SQL | JS / Mongo | Note |
|---|---|---|
| `SELECT id, status FROM Orders` | `.find().select("status")` | pick columns; `*` = all |
| `WHERE status='D' AND client_id=1` | `find({status:"D", clientId:1})` | single quotes for strings; `=` not `==` |
| `ORDER BY created_at DESC` | `.sort({createdAt:-1})` | ASC is default |
| `LIMIT 20 OFFSET 40` | `.skip(40).limit(20)` | page 3 of 20 → OFFSET = (page-1)*20 |
| `WHERE id IN (101, 102)` | `{_id:{$in:ids}}` | match any in list |
| `LIKE 'SW1%'` | `/^SW1/` | `%` = any chars, `_` = one char |
| `BETWEEN '2026-11-01' AND '2026-11-30'` | `{$gte, $lte}` | both ends included ⚠️ on DATETIME `'2026-11-30'` = 00:00 → misses that day; use `created_at >= '2026-11-01' AND created_at < '2026-12-01'` |
| order of clauses: SELECT→FROM→WHERE→ORDER BY→LIMIT | chain order free | ⚠️ wrong order = syntax error |
| ⚠️ `ORDER_BY` → `ORDER BY` | `.sort()` | two words, a space and no underscore, or you get a syntax error |
| ⚠️ `STATUS = 'id'` → `status = 'P'` | `find({status:"P"})` | compare against the **value** you want, not a column name |
| ⚠️ newest first needs `DESC` | `sort({createdAt:-1})` | ASC is the default (oldest first) |
| ⚠️ `POSTPCODE` typo | — | unknown column → error |
| keywords any case; MySQL **table names are case-sensitive on Linux** (`ORDERS` ≠ `Orders`) | — | write keywords in CAPS and names exactly as they are |
| ⚠️ "client 5" → `WHERE client_id = 5` (not status) | `find({clientId:5})` | read the question: filter by the column it names |
| ⚠️ page 3, 20 per page → `LIMIT 20 OFFSET 40` (not 10) | `.skip(40).limit(20)` | OFFSET = (page-1) × limit = 2 × 20 |
| page 5, 10 per page → OFFSET 40 | `.skip(40)` | (5-1)×10 |

### INSERT / UPDATE / DELETE (= Mongo create / updateOne / deleteOne)
| SQL | JS / Mongo | Note |
|---|---|---|
| `INSERT INTO Notes (order_id, note) VALUES (101, 'Leave at door')` | `Note.create({...})` | list the columns, then the values in the same order |
| `UPDATE Orders SET status='C' WHERE id=101` | `updateOne({_id:101}, {$set:{status:"C"}})` | `SET col = value`; separate several with commas |
| `DELETE FROM Notes WHERE id=5` | `deleteOne({_id:5})` | removes the row for good |
| ⚠️ `UPDATE Orders SET status='X'` (no WHERE) | `updateMany({}, ...)` | changes EVERY row (the demo hit all 3) 😱 write the WHERE first |
| soft delete: `UPDATE ... SET is_deleted=1, deleted_at=NOW()` | `$set:{isDeleted:true}` | dms-backend style; reads add `WHERE is_deleted=0` |
| `cursor.rowcount` | `result.modifiedCount` | how many rows changed |
| ⚠️ `UPDATE Orders WHERE ... SET ...` → `UPDATE Orders SET status='D' WHERE id=205` | `updateOne(filter, update)` (filter first in Mongo!) | SQL order is UPDATE → SET → WHERE; "write WHERE first" is a habit for *typing*, its place is still at the end |
| ⚠️ asked for `'D'`, wrote `'X'` | — | use the value the question asks for |
| soft delete 300: `UPDATE Orders SET is_deleted = 1, deleted_at = NOW() WHERE id = 300` ✅ | `updateOne({_id:300},{$set:{isDeleted:true, deletedAt:new Date()}})` | U-S-W order right; commas between SET columns |
| `DELETE FROM Orders;` (no WHERE) → deletes EVERY row ✅ | `deleteMany({})` | table stays (empty); `DROP TABLE` removes the table itself |

### NULL handling (= Mongo `null` / missing field)
| SQL / Python | JS / Mongo | Note |
|---|---|---|
| `WHERE driver_id IS NULL` ✅ | `find({driverId: null})` | Mongo's version also matches a missing field |
| ⚠️ `WHERE driver_id = NULL` → always empty | — | NULL = "unknown"; `NULL = NULL` is NULL, not true |
| `IS NOT NULL` | `{$ne: null}` | |
| ⚠️ `WHERE driver_id != 7` skips NULL rows | `{$ne: 7}` includes null | add `OR driver_id IS NULL` |
| `COALESCE(note, 'no note')` | `$ifNull` / `note ?? "no note"` | Python: `note or "no note"` |
| DB NULL → Python `None` | `null` | |
| SQLAlchemy `Model.col.is_(None)` → `IS NULL` | — | `== None` also works there; `is None` does NOT ⚠️ |
| `WHERE driver_id IS NULL` ✅, `SELECT COALESCE(note, '-') FROM Orders` ✅ | `find({driverId:null})`, `note ?? "-"` | both right first time |

### Day 17 quiz gotchas
| Q | Answer | Note |
|---|---|---|
| Q146 | "id, relationship key" ~✅ | ⚠️ say more: PK = unique + NOT NULL id of each row (`_id`); FK = column pointing to another table PK, DB checks it exists (`ref` but enforced) |
| Q147 | ❌ `... CREATE AT = NEWEST` | ⚠️ "newest" = `ORDER BY created_at DESC`; "10" = `LIMIT 10` → `SELECT * FROM Orders WHERE status = 'D' ORDER BY created_at DESC LIMIT 10` (Mongo `.sort({createdAt:-1}).limit(10)`) |
| Q148 | no WHERE → updates every row ✅ | = `updateMany({}, ...)`; no undo |
| Q149 | NULL = unknown, use IS NULL ✅ | `x = NULL` → NULL (not true) → row skipped |
| Q150 | ❌ `SELECT * FROM WHERE POSTCODE ISLIkE% "LEEDS"` | ⚠️ `SELECT * FROM Orders WHERE postcode LIKE 'LS%'` — missing table name; `LIKE` not `ISLIKE`; `%` goes INSIDE the quotes after the text; match the code `LS` not the word Leeds; single quotes (Mongo `/^LS/`) |
| Q151 | mark is_deleted = 1 instead of removing ✅ | reads must add `WHERE is_deleted = 0`; keeps history/audit |
| Q152 | LIMIT 25 OFFSET 25 ✅ | (2-1)×25 — offset formula learned 🎉 |
| Q153 | (asked for answer) `SELECT status, COUNT(*) AS total FROM Orders GROUP BY status` | = `$group:{_id:"$status", count:{$sum:1}}`; full lesson Day 18 |

## 📌 Day 18

### JOINs (= Mongo `populate` / `$lookup`)
| SQL | JS / Mongo | Note |
|---|---|---|
| `FROM Orders o JOIN Drivers d ON d.id = o.driver_id` | `$lookup` (then `$unwind`) | INNER: only rows that match on BOTH sides (order 103 with no driver dropped) |
| `LEFT JOIN Drivers d ON ...` | `.populate("driverId")` | ALL left rows; right side NULL if no match (103 → None) |
| `Drivers d LEFT JOIN Orders o` | — | left table = the one you keep all of; Lee (no orders) → None |
| `o`, `d` = aliases | — | `Orders o` = nickname; then `o.id` vs `d.id` (both tables have `id`) |
| ⚠️ forgot `ON` → 4×3 = 12 rows | — | every combination (cartesian product) |
| one-to-many: a driver with 2 orders shows twice | populate gives arrays | JOIN = flat rows, repeated |
| Mongo can embed to avoid joins | — | MySQL: separate tables + FK + JOIN |
| "only orders WITH customer" → INNER ✅; "ALL orders, driver if any" → LEFT ✅ | `$lookup` / `populate` | `SELECT o.id, c.name FROM Orders o JOIN Customers c ON c.id = o.customer_id` (plain JOIN = INNER) |

### GROUP BY, aggregates, HAVING (= Mongo `$group` / JS `reduce`)
| SQL | JS / Mongo | Note |
|---|---|---|
| `COUNT(*)`, `SUM(qty)`, `AVG`, `MIN`, `MAX` | `$sum:1`, `$sum:"$qty"`, `$avg`, `$min`, `$max` | no GROUP BY → 1 row for whole table |
| `GROUP BY customer_id` | `$group:{_id:"$customerId"}` | one row per pile |
| `WHERE status <> 'C'` | `$match` BEFORE `$group` | `<>` = `!=`; filters rows before grouping |
| `HAVING COUNT(*) > 5` | `$match` AFTER `$group` | filters the piles after grouping |
| ⚠️ `WHERE COUNT(*) >= 2` → "misuse of aggregate" (SQLite demo; MySQL: "Invalid use of group function") | — | counts need HAVING, not WHERE |
| order: SELECT→FROM→WHERE→GROUP BY→HAVING→ORDER BY→LIMIT | pipeline stages | |
| `AS orders` then `ORDER BY orders` | `$sort:{orders:-1}` | alias usable in ORDER BY |
| (asked for answer) per driver: `SELECT driver_id, COUNT(*) AS orders FROM Orders GROUP BY driver_id HAVING COUNT(*) > 10` | `$group` then `$match` | "more than 10 orders" = a count → HAVING |

### Indexes (= Mongo `schema.index()`)
| SQL / SQLAlchemy | JS / Mongo | Note |
|---|---|---|
| `CREATE INDEX ix_orders_customer_id ON Orders(customer_id)` | `orderSchema.index({customerId:1})` | book index → jump to page |
| demo 1M rows: no index 43 ms (SCAN) → index 0.003 ms (SEARCH USING INDEX) | — | ~10,000× faster read |
| insert 100k: 62 ms → 123 ms with index | same in Mongo | ⚠️ every write must update the index too |
| `EXPLAIN SELECT ...` | `.explain()` | SCAN = reads every row 🐢; SEARCH/ref = uses index 🚀 |
| index what you WHERE / JOIN / ORDER BY on | same | PK is indexed automatically |
| `Column(Integer, index=True)` | `{ type: Number, index: true }` | dms-backend `app/dependencies/timestampmixin.py`: client_id, created_at, created_by |
| slow `WHERE status ORDER BY created_at` → index status + created_at ✅; why not all → writes slower ✅ (+ more disk) | `index({status:1, createdAt:1})` | best: one composite index `(status, created_at)`, WHERE column first |

### Transactions (= Mongo `session.withTransaction`)
| SQL / Python | JS / Mongo | Note |
|---|---|---|
| `START TRANSACTION; ...; COMMIT;` | `s.withTransaction(async () => {...})` | all succeed or all fail |
| `ROLLBACK;` | auto on error inside withTransaction | undo everything since START |
| demo no transaction, step 2 fails → stock 4, no order line 😱 | same in Mongo without session | half-done = corrupt data (stock lost) |
| demo transaction + ROLLBACK → stock 5, no line 🛟 | — | as if nothing happened |
| SQLAlchemy `db.commit()` / `db.rollback()` | — | `try: ...; db.commit() except: db.rollback(); raise` (T112) |
| ⚠️ keep transactions SHORT | — | open transaction holds row locks → others wait (dms "row-lock waits" fix) |
| Mongo needs a replica set for transactions | — | MySQL (InnoDB): built in |
| step 3 fails → rollback 1 & 2 ✅; COMMIT saves, ROLLBACK undoes ✅ | `withTransaction` aborts | all-or-nothing |

### Day 18 quiz gotchas
| Q | Answer | Note |
|---|---|---|
| Q154 | INNER only matching, LEFT keeps all left ✅ | left no match → right cols NULL |
| Q155 | WHERE rows before grouping, HAVING groups after ✅ | aggregates (COUNT/SUM) only in HAVING |
| Q156 | `SELECT city, SUM(qty) FROM Orders GROUP BY city HAVING SUM(qty) > 100` ✅ | tip: `SUM(qty) AS total` for a nice column name |
| Q157 | speeds reads (WHERE/JOIN), slows writes ✅ | + ORDER BY; writes = INSERT/UPDATE/DELETE; demo 43ms→0.003ms read, 62→123ms write |
| Q158 | `EXPLAIN SELECT ...`, index vs full scan ✅ | MySQL: `type: ALL` = full scan 🐢, `key` column = index used 🚀; Mongo `.explain()` COLLSCAN vs IXSCAN |
| Q159 | group of changes, all succeed or all fail ✅ | bank transfer; START TRANSACTION → COMMIT/ROLLBACK |
| Q160 | undoes all changes since START TRANSACTION ✅ | SQLAlchemy `db.rollback()` in except |
| Q161 | (asked for answer) `SELECT o.id, d.name FROM Orders o LEFT JOIN Drivers d ON d.id = o.driver_id` | "including no driver" = LEFT; Orders first so all orders kept; ON matches FK→PK |

## 📌 Day 19

### What an ORM is (= Mongoose / Prisma / Sequelize)
| Python (SQLAlchemy) | JS | Note |
|---|---|---|
| class `Orders(Base)` + `__tablename__` | `mongoose.model("Order", schema)` | class = table |
| an `Orders(...)` object | a document | object = row |
| `Orders.status` attribute | schema field | attribute = column |
| `db.add(Orders(...)); db.commit()` | `Order.create({...})` | ORM writes `INSERT INTO ... VALUES (?, ?)` |
| `db.query(Orders).filter(Orders.status == "P").all()` | `Order.find({status:"P"})` | ORM writes `SELECT ... WHERE status = ?` |
| `filter(Orders.status == "P")` — `==` not `=` | object filter | Python expression, SQL `=` |
| `echo=True` on engine | `mongoose.set("debug", true)` | prints the SQL it writes 👀 |
| result is a list of objects: `rows[0].product` | doc.product | not tuples like sqlite3 |
| `?` placeholders = safe from SQL injection | — | never f-string SQL |
| dms-backend: SQLAlchemy 2.0.45, MySQL | — | ORM = Object Relational Mapper (Mongoose = ODM) |
| ❓ "why not Mongo?" → dms-backend DB is **MySQL** (pyproject: sqlalchemy, pymysql, mysqlclient; 0 Mongo libs; `from sqlalchemy` in 1235 files) | MERN: Mongo + Mongoose | the DB decides the tool: Mongo → pymongo/beanie (= Mongoose), MySQL → SQLAlchemy |
| DB = MySQL, tool = SQLAlchemy ✅ | Mongo → Mongoose | |

### Engine & Session (= `mongoose.connect` + per-request db)
| Python (SQLAlchemy) | JS | Note |
|---|---|---|
| `engine = create_engine(DB_URL)` once per app | `mongoose.connect(MONGO_URL)` once | connection POOL (phone line) |
| `SessionLocal = sessionmaker(bind=engine)` | — | factory that makes sessions |
| `db = SessionLocal()` per request | no session; call `Order.find()` directly | one unit of work (phone call) |
| `get_db`: setup → `yield db` → `finally: db.close()` | — | Day 11 generator pattern! |
| route: `db: Session = Depends(get_db)` | `req`-scoped | ⚠️ never `SessionLocal()` by hand in routes |
| demo: A `add()` without `commit()` → B sees 0 | — | ⚠️ no commit = lost when session closes |
| dms: `app/dependencies/config/database.py` `_create_engine(role)` master/slave, `QueuePool`, `pool_size`, `pool_pre_ping=True` | `{maxPoolSize}` | master = writes, slave = reads (the DB ROUTING log!) |
| dms `get_db` at `database.py:345` | — | |
| 1 engine per app, 1 session per request ✅; add() but not saved → forgot `db.commit()` ✅ | connect once | |

### Defining a model (= Mongoose Schema + model)
| Python (SQLAlchemy) | JS / Mongoose | Note |
|---|---|---|
| `class Vans(TimestampMixin, Base): __tablename__ = "Vans"` | `model("Van", vanSchema)` | mixin first, Base last |
| `Column(Integer, primary_key=True, autoincrement=True)` | `_id` auto | INT AUTO_INCREMENT |
| `Column(String(10), unique=True, nullable=False)` | `{type:String, unique:true, required:true}` | VARCHAR(10) NOT NULL UNIQUE |
| `Column(Integer, ForeignKey("Depots.id"))` | `{type:ObjectId, ref:"Depot"}` | FK uses **table name** string "Depots.id" |
| `Numeric(10, 2)` → `Decimal` | `Decimal128` | money (Day 12 Decimal) |
| `Boolean` → TINYINT(1)/BOOL | `Boolean` | |
| `default=False` (Python side) vs `server_default=text("0")` (DB side) | `default:false` | server_default works even for raw SQL inserts |
| `nullable=True` is the default! | not required | ⚠️ say `nullable=False` for required |
| `TimestampMixin` → created_at/by, updated_at/by, client_id | `{timestamps:true}` | `app/dependencies/timestampmixin.py` |
| demo: duplicate reg → IntegrityError UNIQUE; missing reg → IntegrityError NOT NULL | E11000 / ValidationError | DB rules raised on `commit()` |
| (asked for answer) Drivers model: `name = Column(String(100), nullable=False)`, `phone = Column(String(20), unique=True)`, `van_id = Column(Integer, ForeignKey("Vans.id"))` | `{required:true}`, `{unique:true}`, `{ref:"Van"}` | "required" → nullable=False |

### ForeignKey & relationship (= Mongoose `ref` + `.populate()`)
| Python (SQLAlchemy) | JS / Mongoose | Note |
|---|---|---|
| `van_id = Column(Integer, ForeignKey("Vans.id"))` | `vanId: {type:ObjectId, ref:"Van"}` | the DB link (a number) |
| `van = relationship("Vans", back_populates="drivers")` | `.populate("vanId")` | Python shortcut, NOT a column |
| `d.van_id` → 1 vs `d.van.reg` → "AB12 CDE" | `vanId` vs populated `vanId.reg` | follow the link like an attribute |
| `drivers = relationship("Drivers", back_populates="van")` on Vans | virtual populate | reverse side → list `[Ravi, Sam]` |
| `back_populates` names must match each other | — | van ↔ drivers |
| ⚠️ loop `d.van.reg` over drivers → 1 + 1 per van queries (N+1) | populate in a loop | fix with `joinedload` (T114) |
| relationship("Vans") = **class** name; ForeignKey("Vans.id") = **table** name | — | same here, but can differ |
| van_id = number, van = object ✅; relationship is NOT a column ✅ | vanId vs populated | only ForeignKey column exists in MySQL |

### Common dms-backend model patterns (= timestamps / isDeleted / clientId)
| Python (dms-backend) | JS / Mongoose | Note |
|---|---|---|
| `TimestampMixin` → created_at/by, updated_at/by, client_id | `{timestamps:true}` | every table |
| soft delete: `is_deleted`, `deleted_at`; `Model.soft_delete(db, id, username)` (BaseMixin) | `isDeleted` / mongoose-delete | row stays, hidden |
| ⚠️ `is_deleted == False` misses NULL rows (demo: Lamp lost) | — | Day 17 NULL trap! |
| ✅ `Orders.is_deleted.isnot(True)` (order_queryset) or `or_(is_(False), is_(None))` (BaseMixin) | `{isDeleted:{$ne:true}}` | keeps False AND NULL |
| multi-tenant: always filter by client → `order_queryset(db, client_id)` | `pre("find")` adds clientId | ⚠️ forget it = client sees another client's orders 😱 |
| Orders uses `func.find_in_set(client_id, Orders.client_ids) > 0` | — | client_ids is a comma list "1,5,9" |
| seeders: JSON files + `last_perform_seeder_date()` | seed script | fixed lookup data (statuses, reasons) |
| `order_queryset` uses `.options(joinedload(...))` | populate | N+1 fix (T114) |
| isnot(True) keeps NULL rows ✅; no client filter → data leak to other clients ✅ | `$ne:true`; pre-find hook | |

### Day 19 quiz gotchas
| Q | Answer | Note |
|---|---|---|
| Q162 | Object Relational Mapper, like Mongoose/Prisma ✅ | strictly Mongoose = ODM (documents); Prisma/Sequelize/TypeORM = ORM (SQL) |
| Q163 | engine = one pool per app, session = one per request ✅ | session = unit of work: queries + changes → commit → close |
| Q164 | ❌ "by session" | ⚠️ `db: Session = Depends(get_db)` — Depends calls get_db (yield db → finally close); `Session` is only the type hint |
| Q165 | default = Python side, server_default = DB side ✅ | server_default goes into CREATE TABLE (`DEFAULT 0`), so raw SQL inserts get it too; takes a string `"0"` (→ `DEFAULT '0'`) or `text("0")` for raw SQL like `text("CURRENT_TIMESTAMP")` |
| Q166 | access related object `reason.order_reason.name` ✅ | not a column; needs the ForeignKey; watch N+1 in loops |
| Q167 | created_at, created_by, updated_at, updated_by, client_id ✅ | all 5, all indexed |
| Q168 | client_id stops data leaks, is_deleted hides deleted rows ✅ | use `isnot(True)` to keep NULL rows |
| Q169 | (asked for answer) `class DriverNotes(TimestampMixin, Base)`; `driver_id = Column(Integer, ForeignKey("Drivers.id"))`; `note = Column(String(500), nullable=False)`; `is_deleted = Column(Boolean, default=False, server_default=text("0"), nullable=False)` | JS: Mongoose schema + timestamps · mixin first, Base last; dms real base is `(TimestampMixin, Module)` |

## 📌 Day 20

### Reading: query / filter / first / all (= Mongoose find / findOne)
| Python (SQLAlchemy) | JS / Mongoose | Note |
|---|---|---|
| `db.query(Orders).filter(Orders.id == 101).first()` | `Order.findOne({_id:101})` | one object or **None** |
| `.filter(Orders.status == "D").all()` | `Order.find({status:"D"})` | list, `[]` if none |
| `.count()` | `countDocuments()` | |
| `db.get(Orders, 102)` | `findById(102)` | by PK; `query().get()` is legacy |
| `db.query(Orders.id, Orders.status)` | `.select("status")` | returns tuples, not objects |
| `.order_by(Orders.created_at.desc()).offset(20).limit(20)` | `.sort({createdAt:-1}).skip(20).limit(20)` | |
| `.filter(a == 1, b == 2)` | `find({a:1, b:2})` | comma = AND |
| ⚠️ `Orders.status == "D"` builds SQL `status = :status_1`, not True/False | — | so `==` not `=` |
| ⚠️ `.first()` → None → `.product` → AttributeError | `null.product` TypeError | check `if not order:` → 404 |
| `db.query(Orders).filter(Orders.status == "P").order_by(Orders.created_at.desc()).all()` ✅; missing id → None ✅ | `find().sort({createdAt:-1})`; null | id 205: `.filter(Orders.id == 205).first()` or `db.get(Orders, 205)` |

### Filter operators (= Mongo `$ne`, `$in`, regex, `$or`)
| Python (SQLAlchemy) | JS / Mongo | Note |
|---|---|---|
| `Orders.status != "C"` | `{$ne:"C"}` | |
| `Orders.id.in_([101, 102])` | `{$in:[...]}` | trailing underscore (in is a keyword) |
| `Orders.postcode.like("SW1%")` | `/^SW1/` | `.ilike()` = case-insensitive |
| `.is_(None)` / `.isnot(None)` | `null` / `{$ne:null}` | IS NULL (never `== None` style in lint) |
| `.between(start, end)` | `{$gte, $lte}` | both ends included ⚠️ same DATETIME trap → `>= start` and `< next_day` |
| `or_(a == 1, b == 2)` | `{$or:[...]}` | `from sqlalchemy import or_, and_` |
| `.filter(a, b)` comma | `{a, b}` | AND |
| ⚠️ Python `or` inside filter → demo gave [103] instead of [102, 103] | — | SILENT wrong result 😱 use `or_()` |
| ⚠️ Python `in` inside filter → demo gave [] | — | SILENT wrong; use `.in_()` |
| `~Orders.id.in_([...])` | `$nin` | `~` = NOT (not Python `not`) |
| `is_deleted == False` → flake8 E712 | — | prefer `.is_(False)` / `.isnot(True)` |
| ⚠️ `Orders.status == "D" or c` → Python `or` returns "C" → ArgumentError (Textual SQL "C") | `$or` / `$in` | ✅ `or_(Orders.status == "D", Orders.status == "C")` or `Orders.status.in_(["D", "C"])`; no driver → `Orders.driver_id.is_(None)` |
| retry `.filter(Orders.status != "C", Orders.driver_id.isnot(None))` ✅ | `{status:{$ne:"C"}, driverId:{$ne:null}}` | comma = AND, isnot(None) |

### Writing: add / commit / refresh / rollback (= `Model.create()`)
| Python (SQLAlchemy) | JS / Mongoose | Note |
|---|---|---|
| `n = Notes(order_id=101, ...)` | `new Note({...})` | just a Python object, id None |
| `db.add(n)` | — | staged (shopping basket), still not in DB |
| `db.commit()` | `await note.save()` / `Note.create()` | saved; id assigned |
| `db.refresh(n)` | `Note.findById(id)` | reload fresh values (server defaults, triggers) |
| update: `order.status = "C"; db.commit()` | `order.status = "C"; await order.save()` | change attribute, then commit |
| delete: `db.delete(obj); db.commit()` (dms: soft delete) | `deleteOne` | |
| `try: ... db.commit() except: db.rollback(); raise` | session.abortTransaction | demo: both notes undone |
| ⚠️ error without rollback → next query `PendingRollbackError` | — | session stuck until rollback |
| dms: DBSession middleware / ambient session may commit for you | — | check the module before adding commits |
| `order = db.get(Orders, 101); order.status = "D"; db.commit()` ✅; after add before commit → not in DB ✅ | `findById → save()` | real code: `if not order: 404` before setting |

### Update & delete (= `save()` / `updateMany` / soft delete)
| Python (SQLAlchemy) | JS / Mongoose | Note |
|---|---|---|
| `o = db.get(Orders, 101); o.status = "C"; db.commit()` | `order.status="C"; await order.save()` | demo: 2 orders = 4 queries (SELECT + UPDATE each) |
| `db.query(Orders).filter(Orders.id.in_(ids)).update({"status": "C"}, synchronize_session=False)` | `updateMany({_id:{$in:ids}}, {$set:{...}})` | ONE UPDATE; returns rows changed; dict with **string** keys |
| `synchronize_session=False` | — | don't update objects already loaded in memory (fast) |
| soft delete: `row.is_deleted = True; row.deleted_at = now; row.deleted_by = email; db.commit()` | `updateOne({$set:{isDeleted:true}})` | preferred in DMS (or `Model.soft_delete`) |
| ⚠️ `db.query(Orders).update({...})` with no filter → ALL rows (demo 4) | `updateMany({})` | Day 17 "no WHERE" trap again |
| hard delete: `db.delete(obj)` / `query.delete()` | `deleteOne` / `deleteMany` | rarely in DMS |
| `db.query(Orders).filter(Orders.driver_id == 7).update({"status": "C"})` ✅ (+ `synchronize_session=False`, `db.commit()`); no filter → every row ✅ | `updateMany({driverId:7}, {$set:{status:"C"}})` | don't forget commit after bulk |

### Joins, eager loading & N+1 (= `.populate()` vs findById in a loop)
| Python (SQLAlchemy) | JS / Mongoose | Note |
|---|---|---|
| `db.query(Orders.id, Drivers.name).join(Drivers, Drivers.id == Orders.driver_id)` | `$lookup` | explicit INNER JOIN → tuples |
| `.outerjoin(...)` | — | LEFT JOIN |
| ⚠️ loop `o.driver.name` (lazy) → demo 1000 orders = **101 queries**, 32 ms | `findById` in a loop | 1 + one per distinct driver (N+1) |
| ✅ `.options(joinedload(Orders.driver))` → **1 query**, 8 ms | `.populate("driver")` | adds LEFT OUTER JOIN to the same SELECT |
| dms `order_queryset` has 8× `.options(joinedload(...))` | — | that's why |
| `selectinload(...)` | — | 2nd query with `IN (...)`; better for one-to-many lists |
| print SQL: `str(q.statement.compile())` or `echo=True` | `mongoose.set("debug", true)` | |
| on real MySQL each query = network round trip → N+1 hurts far more | — | |
| N+1 = one extra query per row in a loop ✅; fix `db.query(Orders).options(joinedload(Orders.driver)).all()` ✅ | `.populate("driver")` | |

### Day 20 quiz gotchas
| Q | Answer | Note |
|---|---|---|
| Q170 | first → None, all → [] ✅ | null / [] in Mongoose |
| Q171 | `=` is assignment, `==` builds SQL ✅ | Python raises SyntaxError before running |
| Q172 | (asked for answer) `.filter(Orders.driver_id.is_(None))` | `{driverId:null}`; also `== None` works but lint E711; never Python `is None` |
| Q173 | `or_(Orders.status == "D", Orders.status == "P")` and `Orders.status.in_(["D", "P"])` ✅✅ | fixed the earlier `or` mistake 🎉 |
| Q174 | no, only staged until commit ✅ | basket 🛒 → pay 💳 |
| Q175 | reload fresh values (new id, server defaults) ✅ | receipt 📦 |
| Q176 | extra query per row in loop; fix joinedload ✅ | also selectinload; Mongo populate |
| Q177 | (asked for answer) `db.query(Orders).filter(Orders.is_deleted.isnot(True), Orders.client_id == cid, Orders.driver_id.is_(None)).order_by(Orders.created_at.desc()).offset((page-1)*limit).limit(limit).all()` | JS: `find({...}).sort({createdAt:-1}).skip(20).limit(20)` · order: query → filter → order_by → offset → limit → all |

## 📌 Day 21

### What a migration is (= Prisma Migrate / Knex / migrate-mongo)
| Python (Alembic) | JS | Note |
|---|---|---|
| migration = versioned script that changes DB structure | Prisma migrate / Knex migration | same schema on laptop, staging, prod |
| demo: add `colour` to model only → `table Vans has no column named colour` | Mongo just saves the new field | ⚠️ changing the model does NOT change MySQL |
| `create_all()` never alters existing tables | — | only creates missing ones |
| `def upgrade(): op.add_column("Routes", sa.Column("shunter_base_time", sa.Time(), nullable=True))` | `up(db)` | real dms migration |
| `def downgrade(): op.drop_column("Routes", "shunter_base_time")` | `down(db)` | undo |
| `revision` + `down_revision` | migration filename order | chain of versions |
| dms: `alembic/versions/` (104 files), `alembic.ini`, `alembic/env.py` | `migrations/` | alembic ^1.13 |
| model change alone → no column, needs migration ✅; upgrade applies, downgrade undoes ✅ | Mongo needs none | |

### Creating a migration (= `prisma migrate dev` / `migrate-mongo create`)
| Python (Alembic) | JS | Note |
|---|---|---|
| `poetry run alembic revision --autogenerate -m "add DriverNotes table"` | `npx prisma migrate dev --name ...` | compares **models** vs **DB**, writes a file |
| demo output: "Detected added table 'Drivers'" → `op.create_table(...)` + `downgrade: op.drop_table(...)` | migrate-mongo: write by hand | generated file says "please adjust!" |
| `alembic revision -m "..."` (no autogenerate) | — | empty upgrade/downgrade, write yourself (data migrations) |
| ⚠️ rename `name` → `full_name`: autogenerate = `add_column full_name` + `drop_column name` | — | 💀 data in `name` LOST; fix by hand: `op.alter_column("Drivers", "name", new_column_name="full_name")` |
| ⚠️ new NOT NULL column on table with rows → fails | — | SQLite/Postgres fail; MySQL silently fills 0/'' → always add `server_default` so YOU choose the value |
| ALWAYS read the generated file before running | — | may also catch unrelated diffs |
| `alembic revision --autogenerate -m "..."` ✅; drop+add = data loss → `alter_column(new_column_name=...)` ✅ | prisma migrate dev | dms: prefix `poetry run` |

### Applying & undoing (= `migrate-mongo up / down / status`)
| Python (Alembic) | JS | Note |
|---|---|---|
| `alembic upgrade head` | `migrate-mongo up` / `prisma migrate deploy` | run all pending up to the latest |
| `alembic downgrade -1` | `migrate-mongo down` | undo the last one (demo: full_name → name back) |
| `alembic current` | `migrate-mongo status` | which revision the DB is on (`... (head)` = latest) |
| `alembic history` | — | list chain `<base> -> 44bf… -> 0018… (head)` |
| DB stores its version in table `alembic_version` | `changelog` collection | demo: `[('0018792b6814',)]` |
| ⚠️ 2 devs branch from same parent → `alembic heads` shows 2 → `upgrade head` FAILS "Multiple head revisions" | merge conflict | fix: `alembic merge heads -m "merge ..."` → 1 head |
| dms: `poetry run alembic upgrade head` | — | ⚠️ .env points at staging DB — don't run migrations there yourself |
| `alembic upgrade head` / `alembic downgrade -1` ✅; multiple heads = 2 migrations on same parent → `alembic merge heads -m "..."` ✅ | migrate-mongo up/down | |

### Team rules for migrations
| Rule | JS | Note |
|---|---|---|
| one migration per change, clear `-m` message | same | dms names like `2026_11_19_1100-<id>_add_shunter_base_time_to_routes.py` |
| ⚠️ NEVER edit a migration already run on staging/prod → make a NEW one | same | alembic_version says "done", so your edit never runs there |
| ⚠️ NOT NULL column on a table with rows → demo "Cannot add a NOT NULL column with default value NULL" | — | ✅ `sa.Column("priority", sa.Integer(), nullable=False, server_default="0")` → old rows get 0 (demo was SQLite; MySQL would silently fill 0 instead of failing) |
| big tables (Orders): adding index/column can LOCK the table | big Mongo index = slow | coordinate with team, off-peak |
| always write a working `downgrade()` | `down()` | |
| files: `alembic/versions/`, `alembic.ini`, `alembic/env.py` | `migrations/` | |
| applied migration typo → new migration ✅; NOT NULL on big table → server_default ✅ (+ tell the team: lock risk) | — | |

### Day 21 quiz gotchas
| Q | Answer | Note |
|---|---|---|
| Q178 | same schema everywhere, versioned & repeatable ✅ | + reviewable in git, undoable (downgrade) |
| Q179 | `poetry run alembic revision --autogenerate -m "..."` ✅ | |
| Q180 | `poetry run alembic upgrade head` ✅ | |
| Q181 | read the generated file before running ✅ | renames = drop+add, unrelated diffs |
| Q182 | reverses what upgrade did ✅ | run by `alembic downgrade -1` |
| Q183 | two migrations on same parent → `alembic merge heads` ✅ | like git merge |
| Q184 | existing rows need a value, else fails ✅ | demo: "Cannot add a NOT NULL column with default value NULL" (SQLite; MySQL fills implicit 0/'') |

## 📌 Day 22

### Authentication vs authorization (= auth middleware vs role middleware)
| Python (FastAPI) | JS / Express | Note |
|---|---|---|
| **Authentication** = who are you? → fail **401** | `verifyToken` middleware → 401 | no/fake token (demo) |
| **Authorization** = what may you do? → fail **403** | `requireRole("admin")` → 403 | Ravi (driver) deletes → 403 |
| `def get_current_user(authorization = Header(None))` → `raise HTTPException(401)` | `req.user = jwt.verify(...)` | dependency |
| `def require_admin(user = Depends(get_current_user))` → 403 | chained middleware | Depends inside Depends |
| route: `user = Depends(require_admin)` | `router.delete("/", auth, admin, handler)` | |
| `raise HTTPException(401, "...")` → `{"detail": "..."}` | `res.status(401).json(...)` | |
| dms: AuthMiddleware returns 401 (Day 13 `GET /` log) | | 401 = "unauthorized" but really means unauthenticated |
| no token 401 ✅, driver→admin page 403 ✅, expired token 401 ✅ | same in Express | expired = can't prove who you are → 401 |

### Password hashing (= `bcrypt.hash` / `bcrypt.compare`)
| Python (passlib) | JS | Note |
|---|---|---|
| `from passlib.hash import argon2` | `import bcrypt from "bcrypt"` / `argon2` | dms pyproject: `passlib[argon2]` |
| `hashed = argon2.hash("secret")` | `await bcrypt.hash("secret", 10)` | store THIS, never the password |
| `argon2.verify("secret", hashed)` → True/False | `await bcrypt.compare(pw, hash)` | (password, hash) order |
| same password → different hash each time (random **salt** inside `$argon2id$...$<salt>$<hash>`) | same | so `h1 == h2` is False → never compare hashes with `==` |
| one-way: can't "unhash" | same | forgot password = reset, not reveal |
| ⚠️ plain `sha256` = same output every time + super fast → rainbow tables / brute force | `crypto.createHash` ❌ | demo: argon2 56 ms vs sha256 0.016 ms — slow on purpose |
| Python is sync: no `await` | async in Node | |
| passlib + bcrypt 4.x prints harmless `__about__` traceback | — | ignore; argon2 unaffected |
| (asked for answer) `hashed = argon2.hash("driver@123")`; `argon2.verify("driver@123", hashed)` → True; different each time = random salt | bcrypt.hash / compare | |

### JWT (= `jsonwebtoken` sign / verify)
| Python (PyJWT) | JS | Note |
|---|---|---|
| `import jwt` (pip PyJWT 2.10) | `import jwt from "jsonwebtoken"` | |
| `jwt.encode({"sub": ..., "exp": now + timedelta(hours=1)}, SECRET, algorithm="HS256")` | `jwt.sign({sub}, SECRET, {expiresIn:"1h"})` | exp = datetime (Day 12 timedelta); ⚠️ `sub` must be a STRING: `str(user.id)` → else decode raises `InvalidSubjectError` |
| `jwt.decode(token, SECRET, algorithms=["HS256"])` | `jwt.verify(token, SECRET)` | ⚠️ `algorithms=` is a LIST, plural |
| token = `header.payload.signature` | same | |
| payload is base64, readable WITHOUT secret (demo) | same | ⚠️ never put passwords/secrets in it |
| tampered role→admin → `InvalidSignatureError` | `JsonWebTokenError` | signature protects it |
| expired → `ExpiredSignatureError` | `TokenExpiredError` | → 401 |
| catch all: `except jwt.PyJWTError` | `catch (e)` | → `HTTPException(401)` |
| `Authorization: Bearer <token>` | same | |
| dms: `sso_login/decorator.py` `jwt_required` / `jwt_required_async`; `Revocations` on every router; AuthMiddleware | Express `passport` / jwt middleware + Redis blocklist | revocation list = logout before exp |
| (asked for answer) read payload: YES (base64); change: NO (InvalidSignatureError); expired → `jwt.ExpiredSignatureError` → 401 | TokenExpiredError → 401 | |

### Permissions in dms-backend (= `checkPermission("...")` middleware)
| Python (dms-backend) | JS / Express | Note |
|---|---|---|
| permission string `"dms.order.view.read"` | `checkPermission("dms.order.view.read")` | app.area.action |
| `@check_permission("dms.order.view.read", ["dms.portal.order.view.read"])` | middleware | primary + fallbacks: ANY one is enough (demo: client portal perm → 200) |
| denied → 403 `CustomResponseSchema(message="Permission Denied")` | `res.status(403)` | |
| route needs `request: Request` param | `req` | decorator finds it in args/kwargs, else 400 |
| `request.state.permissions` | `req.perms` | for permission-logging middleware |
| order in get.py: `@router.get` → `@jwt_required` → `@check_permission` → `@use_master_db` → def | `router.get(path, auth, perm, handler)` | 1252 uses in dms |
| ⚠️ `@check_permission` ABOVE `@router.get` → check NEVER runs (demo DELETE as nobody → 200 😱) | — | router registers the unwrapped func; route decorator must be TOP |
| dms "rollout" mode: log-only `[SECURITY-LOGONLY] would deny` until `PERMISSION_ENFORCE_MODE=enforce` | — | they're fixing exactly that trap |
| data-level: `fetch_accessible_customer_ids` + client_id filter | `find({clientId})` | permission ≠ which rows |
| portal-only user → yes via fallback ✅; `@check_permission` above `@router.put` → route decorator must be on top ✅ | | otherwise check silently skipped |

### Security checklist for every new endpoint (= same checklist in Express)
| Check (Python / dms) | JS / MERN | Note |
|---|---|---|
| `@router...` on top, then `@jwt_required`, `@check_permission("dms.x.y")` | auth + permission middleware | 401 / 403 |
| filter `client_id` / accessible customers | `find({clientId})` | data leak otherwise |
| `response_model=` hides internal fields (pw_hash, tokens) | `select:false` / toJSON | Day 15 |
| validate input with Pydantic model | zod / Joi | 422 |
| never log tokens / passwords / DB hosts | same | logs end up in Slack |
| ⚠️ never f-string SQL: demo `nobody' OR '1'='1` leaked EVERY user + hashes | NoSQL injection `{"$gt": ""}` | `express-mongo-sanitize` |
| ✅ `text("... WHERE email = :e"), {"e": value}` or ORM `.filter(Users.email == value)` | parameterized | demo → [] |
| f-string postcode → SQL injection, bound params ✅ (`text("... WHERE postcode = :p"), {"p": postcode}`); checklist: permission, client_id, Pydantic ✅ | | |

### Day 22 quiz gotchas
| Q | Answer | Note |
|---|---|---|
| Q185 | authN = who 401, authZ = permissions 403 ✅ | |
| Q186 | one-way, stolen DB can't reveal passwords ✅ | encryption = two-way, leak the key → all passwords |
| Q187 | yes (base64), can't change (signature) ✅ | no secrets in payload |
| Q188 | raises ExpiredSignatureError → 401 ✅ | |
| Q189 | ❌ "@permission" | ⚠️ string = `"dms.order.view.read"` (fallback `"dms.portal.order.view.read"`); decorator = `@check_permission(...)` — string = app.area.action |
| Q190 | client_id filter + accessible customer ids ✅ | order_queryset(db, client_id), fetch_accessible_customer_ids |
| Q191 | SQL injection → ORM filter / bound params ✅ | e.g. order_id = "1 OR 1=1" |
| Q192 | permissions list, set by check_permission ✅ | = [primary] + fallbacks the ROUTE needs; read by permission-logging middleware |

## 📌 Day 23

### Redis as a cache (= `ioredis` get / set EX)
| Python (redis-py) | JS (ioredis) | Note |
|---|---|---|
| `r = redis.Redis(...)` | `new Redis(REDIS_URL)` | in-memory key → value |
| `data = r.get(key)` → `None` on miss | `await redis.get(key)` → null | sync in Python, no await |
| `r.set(key, json.dumps(obj), ex=600)` | `redis.set(key, JSON.stringify(o), "EX", 600)` | ex = seconds TTL |
| dms: `set(...)` then `expire(key, 60*10)` | `expire` | same thing, 2 calls |
| `json.loads(data)` on hit | `JSON.parse` | ⚠️ Redis stores STRINGS (even 5 → "5") |
| pattern: get → miss → fetch + set → return; hit → loads | same | cache-aside |
| demo: MISS 1008 ms → HIT 0.4 ms → after TTL MISS again | — | |
| key naming `f"{config.ENV}.perimeter:department"` | — | ENV prefix so dev/staging don't clash |
| `r.ttl(key)`, `r.delete(key)` | same | delete = invalidate after data changes |
| ⚠️ stale data until TTL ends | same | short TTL or delete on update |
| Q: MISS vs HIT? → "radis call" | — | ⚠️ too thin. MISS = not in Redis → slow DB/API fetch → `set` with TTL → return. HIT = found → `json.loads` → return fast |
| Q: store `{"id":1}`? → "json.dumps" | `JSON.stringify` / `JSON.parse` | ⚠️ half: `json.dumps` going IN **and** `json.loads` coming OUT |

### TTL & cache invalidation (= `redis.expire` / `redis.del`)
| Python | JS | Note |
|---|---|---|
| `r.set(k, v, ex=600)` / `r.expire(k, 600)` | `set(k, v, "EX", 600)` / `expire` | TTL = auto-wipe after N seconds |
| `r.ttl(k)` → seconds left (-2 = gone) | `await redis.ttl(k)` | |
| `r.delete(k)` after the DB changes | `redis.del(k)` | invalidation = wipe the board so the next read is fresh |
| demo: cache "Warehouse" → DB renamed "Main Depot" → still HIT "Warehouse" 😱 → `delete` → MISS "Main Depot" | — | ⚠️ stale until TTL or delete |
| dms `warm_order_static_cache` Celery beat every 30 min: clear → re-read DB → rewrite `OrderStaticData_*` (5-day TTL) | cron + BullMQ repeat job | "warming" = refill before users ask |
| client-scoped data NOT put in shared keys | — | ⚠️ cache key without `client_id` = data leak between clients |
| Q: rename dept, cache ex=600? → "old department name, r.delete(key)" ✅ | `redis.del(key)` | delete AFTER `db.commit()` (if before, a parallel request can re-cache the old value) |

### Celery tasks (= BullMQ `queue.add` + `Worker`)
| Python | JS | Note |
|---|---|---|
| `celery = Celery("dms.celery")` (`config/celery_worker.py:65`) | `new Queue("sms", { connection })` | the app/queue, broker = Redis |
| `@celery.task(name="...")` on a function | `new Worker("sms", async job => ...)` | defines the background job |
| `send_sms.delay(101)` | `await queue.add("send", { orderId: 101 })` | queue it, return immediately |
| `send_sms.apply_async(args=[101], queue="x", countdown=60)` | `queue.add(..., { delay: 60000 })` | delay = with options (queue, delay) |
| `send_sms(101)` (no `.delay`) | calling the fn directly | ⚠️ runs NOW in the API, blocks the request |
| demo: direct 2.00 s ❌ vs `.delay()` 27 ms ✅ (state PENDING) | — | worker does it after |
| worker = separate process: `celery -A app.dependencies.config.celery_worker.celery worker` | `node worker.js` | ⚠️ no worker running = tasks just sit in the queue |
| args must be JSON-able: pass `order_id`, not the ORM object / db session | `job.data` is JSON | ⚠️ worker opens its own `db = next(get_db())` |
| ⚠️ never `res.get()` inside a task (blocks/deadlocks) | — | Celery raises RuntimeError |
| dms: `offload_webhook_dispatcher.delay()` in `event_ingest.py:577` | — | |
| Q: why Celery for email? / `.delay(order)`? → "so API responds fast; pass order.id not the object" ✅ | — | ORM object is not JSON-able + would be stale/detached in worker |

### Celery beat (= `node-cron` / BullMQ repeatable jobs)
| Python | JS | Note |
|---|---|---|
| `celery.conf.beat_schedule = {"name": {"task": "...", "schedule": crontab(...)}}` | `cron.schedule("*/30 * * * *", fn)` | dms has 67 scheduled entries (`celery_worker.py:183`) |
| `crontab(minute="*/30")` | `"*/30 * * * *"` | every 30 min |
| `crontab(minute=0, hour="1-7")` | `"0 1-7 * * *"` | hourly 01:00–07:00 |
| `crontab(hour=3, minute=0)` | `"0 3 * * *"` | daily 03:00 |
| `crontab(minute=0, hour=9, day_of_week="mon")` | `"0 9 * * 1"` | Monday 09:00 |
| ⚠️ `crontab(hour=3)` alone = EVERY MINUTE of 3am (minute defaults to `*`) | same in cron | always set `minute` |
| beat = only the clock ⏰, it QUEUES tasks; a worker still runs them | — | run `celery beat` + `celery worker` |
| ⚠️ run ONE beat process only | — | 2 beats = every task runs twice |
| ⚠️ dms schedules are UTC: `hour="1,2", minute=30` + task checks UK time → 02:30 UK all year (BST/GMT) | — | timezone trick |
| demo `remaining_estimate`: */30 → 19 min, 1-7am → 619 min, Mon 9am → 9739 min | — | |
| Q: daily 06:15? / beat without worker? → "crontab(hour=6, minute=15); tasks sit in the queue" ✅ | `"15 6 * * *"` | they pile up and all run once a worker starts |

### Async (Celery) vs inline (= BullMQ job vs `await` in the route)
| Python | JS | Note |
|---|---|---|
| inline: fast (< ~1 s), the user needs the result now, must share the same DB transaction | `await` in the Express route | e.g. GET order, update status |
| Celery: slow/heavy, "processing…" is OK, retries help | `queue.add(...)` | e.g. CSV export, emails, webhooks, 3rd-party APIs |
| return `{"task_id": res.id}` → frontend polls / gets notified | return jobId | 202-style flow |
| `@celery.task(bind=True, max_retries=3)` + `self.retry(countdown=10)` | `{ attempts: 3, backoff }` | dms exports: `EXPORT_TASK_MAX_RETRIES` (`file_operations/celery_task.py:57`) |
| ⚠️ args = ids only (JSON) | `{ orderId }` not a Mongoose doc | |
| ⚠️ `.delay()` BEFORE `db.commit()` → worker may not find the new row yet | same race | commit first, then `.delay()` |
| Q: 40 s export → ? → "Celery, too slow for a request and retries help" ✅ | — | also: request timeouts (~30–60 s gateway) would kill it inline |

### Day 23 quiz gotchas
| Q | Answer | Note |
|---|---|---|
| Q193 Redis in dms? | "order and route data for fast fetch" | ⚠️ half: (1) CACHE (static data, departments) ✅ (2) Celery BROKER = the task queue (3) token revocation list (`revocation.py`) |
| Q194 hit vs miss? | "radis vs caching" | ⚠️ wrong. HIT = key found → `json.loads` → return fast. MISS = `get` → None → fetch DB → `set(..., ex=)` → return. (2nd time this was thin, revise!) |
| Q195 TTL? dept cache? | (asked for answer) | TTL = Time To Live, seconds until Redis auto-deletes the key. Dept cache = `expire(key, 60*10)` = 10 min |
| Q196 why json.dumps? | "because Redis stores strings, dict must become a string" ✅ | + `json.loads` on the way out |
| Q197 task(101) vs .delay(101)? | "task(101) runs now and blocks, delay queues it for worker" ✅ | demo 2.00 s vs 27 ms |
| Q198 why order_id not object? | "objects aren't JSON-able, worker re-queries by id" ✅ | + worker gets FRESH data from its own session |
| Q199 crontab(minute="*/15")? | "every 15 minutes" ✅ | :00 :15 :30 :45 every hour = cron `*/15 * * * *` |
| Q200 get_depots cache | `data = r.get("depots"); if data: return json.loads(data)` | ⚠️ half: HIT branch only. MISS: `depots = load_depots_from_db(); r.set("depots", json.dumps(depots), ex=300); return depots` (5 min = 300 s) |

## 📌 Day 24

### Test functions & `assert` (= Jest `test` + `expect`)
| Python | JS | Note |
|---|---|---|
| file `tests/test_fee.py`, fn `def test_...():` | `fee.test.js`, `test("...", () => {})` | ⚠️ names MUST start with `test_` or pytest skips them silently |
| `assert delivery_fee(1500) == 0` | `expect(fee(1500)).toBe(0)` | plain `assert`, no matchers to learn |
| `assert x is None`, `assert "a" in lst`, `assert len(r) == 2` | `toBeNull()`, `toContain()`, `toHaveLength(2)` | any Python expression |
| `with pytest.raises(ValueError): set_qty(0)` | `expect(() => setQty(0)).toThrow()` | passes only if it raises |
| `pytest -q` / `pytest tests/test_fee.py::test_x` / `-k "fee"` | `jest` / `jest -t "fee"` | run all / one / by name |
| demo: `...F` → `assert 50 == 0  where 50 = delivery_fee(999)` | Jest diff | pytest shows the real values on fail |
| dms: `tests/` + `conftest.py`, 555 `test_*.py` files; `pytest.raises(ValueError)` for `offload_depot` > 50 chars (`test_bjs52349_offload_location.py:108`) | — | |
| class `TestX:` grouping (no `self.` setup needed) | `describe("X", ...)` | methods also start with `test_` |
| Q: test fee(1000)==0 / `def check_postcode()`? → pasted the 1500 example, Q2 blank | — | ⚠️ copied example. Needed `def test_free_at_1000(): assert delivery_fee(1000) == 0` (boundary test!). `check_postcode` = NOT collected, never runs, fake green |

### Fixtures & `conftest.py` (= Jest `beforeEach` / `afterEach` / `jest.setup.js`)
| Python | JS | Note |
|---|---|---|
| `@pytest.fixture def sample_order(): return {...}` | `let order; beforeEach(() => { order = {...} })` | reusable setup |
| `def test_qty(sample_order):` | uses outer `let` var | injected by PARAMETER NAME (like `Depends`) ⚠️ typo in name = "fixture not found" |
| `yield order` then cleanup code | `beforeEach` + `afterEach` | setup → test → cleanup in ONE fn |
| `scope="function"` (default) | `beforeEach` | fresh per test |
| `scope="session"` | `beforeAll` (global) | once per whole run, for slow things (build DB) |
| fixture can take another fixture: `def sample_order(fake_db):` | — | chains, like Depends chains |
| `conftest.py` = shared fixtures, NO import needed | `jest.setup.js` / `setupFilesAfterEnv` | ⚠️ never `import conftest` |
| `@pytest.fixture(autouse=True)` | `beforeEach` at top level | runs for every test without asking |
| demo order: SESSION open once → (setup → test → cleanup) ×2 → SESSION close | — | `pytest -s` shows prints |
| dms `tests/conftest.py`: `session_db` (session) builds + seeds SQLite once; `db_session` (function) copies it per test → each test gets a clean DB; also `auth_headers`, `mock_jwt_and_permissions` | — | tests never touch MySQL/staging |
| Q: driver fixture + session vs function scope? | (asked for answer) | `@pytest.fixture def driver(): return {...}` + `def test_driver_name(driver): assert driver["name"] == "Sam"`. session_db = slow build+seed ONCE; db_session = cheap copy per test → isolated, no test sees another test's writes |

### Testing API endpoints (= Supertest `request(app).get(...)`)
| Python | JS | Note |
|---|---|---|
| `client = TestClient(app)`; `res = client.get("/orders/101", headers=AUTH)` | `await request(app).get("/orders/101").set("Authorization", t)` | calls the app in-memory, no real server |
| dms: `AsyncClient(transport=ASGITransport(app=_app), base_url="http://test")` → `await client.get(...)` | same | async version; `asyncio_mode = "auto"` in pyproject → no `@pytest.mark.asyncio` needed |
| `res.status_code`, `res.json()` | `res.status`, `res.body` | ⚠️ `status_code` not `status` |
| `app.dependency_overrides[get_db] = lambda: test_db` | `mongodb-memory-server` / jest.mock | swap a `Depends` for tests 🪄 |
| ⚠️ `app.dependency_overrides.clear()` after (yield fixture) | — | else the override leaks into other tests |
| demo: 200 `{'db': '🧪 test DB'}` / 404 / 401 — real `get_db` (staging) never called | — | |
| test the sad paths too: 401 no token, 403 no permission, 404, 422 bad body | same | most bugs live there |
| dms `client` fixture: overrides `get_db` with `db_session` + adds `auth_headers` automatically | — | `tests/conftest.py:198` |
| Q: POST qty 0 → 422 / what does dependency_overrides do? | (asked for answer) | `res = client.post("/orders", json={"qty": 0}); assert res.status_code == 422` (Pydantic `Field(gt=0)`). Override swaps `get_db` → test DB, so tests never write to the STAGING DB that `.env` points at |

### Factories & mocking (= faker/fishery + `jest.mock`)
| Python | JS | Note |
|---|---|---|
| `class OrdersFactory(SQLAlchemyModelFactory): class Meta: model = Orders` | `fishery` `Factory.define(...)` | dms `tests/factories/factories.py` |
| `OrdersFactory(owner_id=86, is_deleted=False)` | `orderFactory.build({ ownerId: 86 })` | defaults for everything, override only what the test cares about |
| `factory.Sequence` / `factory.Faker("name")` | `faker.person.fullName()` | unique ids / fake data |
| `with patch("app.utils.utility.fire_and_forget") as faf:` | `jest.mock("../utils/utility")` | replace a real call with a fake (MagicMock) |
| `faf.assert_called_once()` / `faf.call_count == 1` / `faf.call_args` | `toHaveBeenCalledTimes(1)` / `toHaveBeenCalledWith(...)` | check it was called, how |
| `patch(..., return_value=200)` / `side_effect=TimeoutError` | `mockReturnValue(200)` / `mockRejectedValue(err)` | fake result / fake failure |
| ⚠️ patch where it's USED (`"orders.sms.send_sms"` / module that imported it), not where defined | jest.mock path | wrong path = real call still happens |
| demo: real `send_sms` raises "💸 REAL SMS" → patched → `call('07700900000', 'Order 3 delivered')` | — | |
| mock: SMS, email, S3, other services, `fire_and_forget` webhooks; DON'T mock the thing you're testing | — | |
| Q: patch send_email + why factory? | (asked for answer) | `with patch("app.services.email.send_email") as fake: ...; fake.assert_called_once()`. Factory = auto defaults for all columns, override only what matters → short, readable, survives new NOT NULL columns |

### Running tests (= `npx jest` flags)
| Python | JS | Note |
|---|---|---|
| `poetry run pytest` | `npx jest` | all tests |
| `pytest tests/test_fee.py::test_x` | `jest fee -t "x"` | one test |
| `pytest -k qty` → "1 selected / 3 deselected" | `jest -t qty` | name filter (substring, `and`/`or`/`not` allowed) |
| `pytest -x` | `jest --bail` | stop at first failure |
| `pytest -v` / `-vv` / `-q` | `--verbose` / `--silent` | more / less output |
| `pytest -s` | (console shown by default) | ⚠️ pytest HIDES print() unless `-s` |
| `pytest --lf` | `jest --onlyFailures` | rerun only last failed |
| `pytest --cov=app --cov-report=term-missing` → `fee.py 83% missing 7` | `jest --coverage` | which lines never ran |
| dms `make test_only`: `docker-compose --env-file .env.testing up -d` + `pytest --cov app/` | `npm test` script | uses `.env.testing`, NOT `.env` (staging) |
| ⚠️ two `test_orders.py` in different folders w/o `__init__.py` → "import file mismatch" error | — | unique test file names |
| Q: -k + stop? / print hidden? → "pytest -k order -x; pytest hides print, use -s" ✅ | `jest -t order --bail` | |

### Day 24 quiz gotchas
| Q | Answer | Note |
|---|---|---|
| Q201 how pytest finds tests | "files and functions starting with test_" ✅ | + classes `TestX` (no `__init__`); also `*_test.py` files |
| Q202 test raises | `with pytest.raises(ValueError): set_qty(0)` ✅ | bonus `match="qty"` checks the message |
| Q203 how fixture reaches test | "by parameter name, pytest injects it" ✅ | like `Depends` |
| Q204 scope="session" | "created once per whole test run, shared by all tests" ✅ | dms `session_db` |
| Q205 API → test DB | "dependency_overrides[get_db] swaps in the test db_session" ✅ | SQLite copy per test, never staging |
| Q206 why mock | "no real SMS or cost, and tests stay fast" ✅ | + reliable (no flaky network) + can fake failures with `side_effect` |
| Q207 only "order" tests | "pytest -k order" ✅ | dms: `poetry run pytest -k order` |
| Q208 tests for calculate_total | (asked for answer) | 3 tests: `(2,500)==1000`, coupon `== pytest.approx(900)`, express `==1150` (+ combo 1050). ⚠️ floats → `pytest.approx` (0.1*3 != 0.3) |

## 📌 Day 25

### Calling other APIs: `requests` / `httpx` (= axios / fetch)
| Python | JS | Note |
|---|---|---|
| `res = requests.get(url, params={"page": 1}, headers=h, timeout=10)` | `axios.get(url, { params, headers, timeout: 10000 })` | ⚠️ timeout in SECONDS (axios = ms) |
| `requests.post(url, json=payload)` | `axios.post(url, payload)` | `json=` sends JSON + sets header |
| `res.status_code`, `res.json()` | `res.status`, `res.data` | json() is a METHOD |
| `res.raise_for_status()` → `HTTPError` | axios throws on 4xx/5xx by default | ⚠️ requests does NOT throw on 404/500 — demo got status 404 silently |
| `except requests.Timeout:` | `ECONNABORTED` | demo: `timeout=1` gave up after 1.0 s instead of hanging |
| no timeout = waits forever ⏳ | same with fetch | ⚠️ ALWAYS set a timeout (worker hangs for ever) |
| `async with httpx.AsyncClient(timeout=10) as c: r = await c.get(url)` | `await axios.get(url)` | use httpx in `async def`; ⚠️ `requests` blocks the event loop |
| dms `InternalRequest(method, path, service=..., timeout=, max_retries=, retry_status_codes=).send_request()` → `(status, data)` | custom axios instance | wraps `requests.request(...)`, default `REQUEST_TIMEOUT = 60` s, auth token, error mapping (`internal_requests.py:170`) |
| Q: GET page=2 5 s + raise / 500 then .json()? | (asked for answer) | `res = requests.get("https://partner/api/orders", params={"page": 2}, timeout=5); res.raise_for_status(); data = res.json()`. 500 w/o check → no error, `.json()` parses an error body (or `JSONDecodeError` on HTML) → bad data flows on silently |

### Retries with `tenacity` (= `axios-retry` / `p-retry`)
| Python | JS | Note |
|---|---|---|
| `@retry(stop=stop_after_attempt(4), wait=wait_exponential(multiplier=0.2))` | `axiosRetry(axios, { retries: 3, retryDelay: exponentialDelay })` | decorator wraps the fn |
| `stop_after_attempt(n)` / `stop_after_delay(3)` | `retries: n` | give up after n tries / 3 s |
| `wait_exponential(multiplier=0.2)` → 0.2 s, 0.4 s, 0.8 s… | exponentialDelay | demo: tries at 0.00 → 0.20 → 0.60 s ✅ |
| `retry=retry_if_exception_type(Temporary)` | `retryCondition: isNetworkOrIdempotentRequestError` | only retry TEMPORARY errors |
| retry: timeout, ConnectionError, 502/503/504, 429 | same | ⚠️ never 400/404/422 → same answer every time (demo: gave up after 1 try) |
| all tries fail → `RetryError` (`e.last_attempt.exception()`) | throws last error | `reraise=True` to get the original error instead |
| dms `app/resources.py:67,101`: `@retry(stop=stop_after_delay(3), wait=wait_exponential(multiplier=0.2))` on DB + Redis connect at startup | — | also `InternalRequest(max_retries=, retry_status_codes=)` |
| ⚠️ retrying a POST (create order) can create DUPLICATES | idempotency key | only retry safe/idempotent calls |
| Q: retry which? / why backoff? → "503 and Timeout; backoff gives the server time to recover" ✅ | — | + instant retries ×100 = you DDoS the partner yourself |

### AWS S3 with `boto3` (= `@aws-sdk/client-s3`)
| Python | JS | Note |
|---|---|---|
| `s3 = boto3.client("s3", region_name="eu-west-2")` | `new S3Client({ region })` | creds from env / IAM role, never hard-coded |
| `s3.upload_file("pod.pdf", bucket, "pods/101.pdf")` | `s3.send(new PutObjectCommand({ Bucket, Key, Body }))` | from disk |
| `s3.upload_fileobj(file.file, bucket, key)` | same with stream | FastAPI `UploadFile.file`; dms `qc/upload.py:43` (`file.file.seek(0)` first!) |
| `s3.put_object(Bucket=, Key=, Body=bytes)` | `PutObjectCommand` | small bytes |
| `s3.generate_presigned_url("get_object", Params={"Bucket": b, "Key": k}, ExpiresIn=3600)` | `getSignedUrl(s3, new GetObjectCommand(...), { expiresIn: 3600 })` | temp link, bucket stays PRIVATE |
| demo: presign is LOCAL signing (fake creds worked offline) → `X-Amz-Expires=3600`, `X-Amz-Signature=…` | same | ⚠️ editing the URL breaks the signature |
| `ResponseContentDisposition='attachment; filename="x.pdf"'` | same param | forces download (dms `qc/upload.py:93`) |
| key = "path" inside bucket: `folder/YYYY-MM-DD/timestamp_name` | same | S3 has no real folders, `/` is just part of the key |
| tests: `botocore.stub.Stubber` / `moto` | `aws-sdk-client-mock` | never hit real S3 in tests |
| ⚠️ boto3 is SYNC → in `async def` it blocks | v3 SDK is async | use `def` route / threadpool |
| Q: private POD download / 0-byte upload? → "presigned URL, bucket stays private; forgot file.file.seek(0)" ✅ | — | public bucket = every customer's PODs guessable by URL |

### Kafka overview (= `kafkajs`)
| Python | JS | Note |
|---|---|---|
| topic = append-only LOG of events ("order-events") | same | events are KEPT (not deleted when read) |
| producer: `await producer.send_and_wait("topic", value)` | `producer.send({ topic, messages })` | publish "order 101 delivered" |
| `value_serializer=lambda v: json.dumps(v).encode()` | `JSON.stringify` | bytes on the wire (like Redis strings) |
| consumer: `AIOKafkaConsumer("topic", group_id="billing")` + `async for msg in consumer:` | `consumer.run({ eachMessage })` | each GROUP gets every event once |
| offset = bookmark per group | same | demo: billing offset 3, tracking 2 → each reads at its own pace |
| late joiner can replay old events | `fromBeginning: true` | demo: analytics read all 3 |
| Kafka vs Celery: Celery = "do this job" (1 worker); Kafka = "this happened" (many listeners) | Kafka vs BullMQ | decouples services |
| dms: `app/kafka/kafka_client.py` → `KafkaClient` (aiokafka, `send_message(topic, value, key)`), started in `resources.py` | — | `aiokafka ^0.13.0` |
| `key=order_id` → same order's events stay IN ORDER (same partition) | `key` | ⚠️ no key = events for one order may arrive out of order |
| ⚠️ consumers can get a message TWICE (at-least-once) → make handlers idempotent | same | |
| Q: email vs delivered? offset? → "Celery for email, Kafka for delivered; offset is group bookmark" ✅ | — | |

### Config & environment variables (= `process.env` + dotenv)
| Python | JS | Note |
|---|---|---|
| `os.getenv("REGION", "USA")` | `process.env.REGION ?? "USA"` | missing → default (None if no default) |
| `os.environ["SECRET_KEY"]` → KeyError if missing | `process.env.X` (undefined) | fail fast for REQUIRED settings |
| `int(os.getenv("GSIT_API_TIMEOUT", 120))` | `Number(process.env.X ?? 120)` | ⚠️ env vars are ALWAYS strings: `"120" + 30` → TypeError |
| `os.getenv("X", "false").lower() in ("1", "true", "yes")` | `process.env.X === "true"` | ⚠️ `bool("False")` → True (non-empty string) — demo |
| `from dotenv import load_dotenv; load_dotenv()` | `import "dotenv/config"` | copies `.env` into `os.environ` |
| ⚠️ dms `config.py:25`: `REGION` read BEFORE `load_dotenv()` → ignores `.env` value (comment says use `settings.REGION`) | same order trap | order matters! |
| `class Environment(str, Enum)`: production / staging / development / testing; `ENV = os.getenv("ENV", Environment.PRODUCTION).lower()` | `NODE_ENV` | ⚠️ dms defaults to PRODUCTION if ENV unset |
| `.env` in `.gitignore` (line 50); secrets in `.env` / CI vars | same | never commit secrets |
| TODO in dms: move to `pydantic-settings` (`BaseSettings`) | `zod` env schema | typed + validated config |
| Q: `getenv("MAX_RETRIES") > 2` / `FEATURE_ON=False` truthy? → "TypeError comparing str to int, use int(); non-empty string is truthy" ✅ | JS: `"3" > 2` is true (coerces!) | Python refuses to coerce — safer |

### Day 25 quiz gotchas
| Q | Answer | Note |
|---|---|---|
| Q209 why timeout= | "so a slow partner can't hang the worker forever" ✅ | dms default 60 s |
| Q210 raise_for_status | "raises HTTPError on 4xx/5xx responses" ✅ | does nothing on 2xx |
| Q211 client in async def | "httpx.AsyncClient, requests blocks the event loop" ✅ | |
| Q212 retry which | "retry 503, 502, 504 and timeouts; not 400, 404, 422" ✅ | + 429 (with backoff), connection errors |
| Q213 presigned URL | "temporary signed link to a private file, expires" ✅ | `ExpiresIn=3600` |
| Q214 Kafka in 1 line | "services publish events, others consume them later" ✅ | decouples services |
| Q215 why int(getenv) | "env vars are always strings, int() converts it" ✅ | sneaky: w/o int → set = "120" (str), unset = 120 (int) → type changes per env! |
| Q216 secrets never in | "in code or git, use .env and CI variables" ✅ | + not in logs / error messages / frontend |

## 📌 Day 26

### Git workflow (= same as any MERN team)
| Python | JS | Note |
|---|---|---|
| `git checkout development && git pull` | same | always branch from fresh `development` |
| `git checkout -b BJS-12345-short-description` | same | dms style: ticket first (2023 `BJS-` branches); `-development` suffix when targeting dev |
| `git add -p` | same | review each change chunk, avoid committing junk |
| `git commit -m "BJS-12345: fix route lookup in crew swap"` | same | dms: `TICKET: imperative lowercase sentence` |
| `git push -u origin BJS-12345-...` → PR in Bitbucket → review → merge | GitHub PR | "Merged in ... (pull request #8514)" |
| flow: feature branch → `development` → `staging` → `master` (prod) | same | origin/HEAD = master |
| ⚠️ never commit `.env`, test exports, big files | same | real commit: "Remove test export files committed by mistake" |
| ⚠️ never push straight to development/staging/master | same | PR only |
| `git pull --rebase origin development` before PR / fix conflicts | same | keep branch current |
| Q: branch + commit for BJS-60001 / why add -p? → "BJS-60001-driver-notes-development; reviews each chunk, avoids junk" | — | ⚠️ branch ✅, add -p ✅, commit msg missing → `git commit -m "BJS-60001: add notes field to drivers"` |

### pre-commit, flake8, isort, mypy, black (= husky + lint-staged + ESLint + Prettier + tsc)
| Python | JS | Note |
|---|---|---|
| `.pre-commit-config.yaml` + `poetry run pre-commit install` (once) | husky + lint-staged | runs checks on staged files at `git commit` |
| dms hooks: black-check, isort-check, mypy, flake8, interrogate | — | any fails → commit BLOCKED |
| `black` | Prettier | formatter (code layout) |
| `isort` (profile black, line 82) | `eslint-plugin-import` order | import order: stdlib → 3rd party → app |
| `flake8` (`.flake8`: max_line_length 90) | ESLint | demo: F401 unused import, F841 unused var, E711 `== None`, E701 one-liner if, E302 blank lines |
| `mypy` | `tsc --noEmit` | demo: "Missing return statement", "got str, expected dict \| None" |
| `interrogate` | — | docstring coverage |
| `make format_code` → `isort .` ; `black file.py` | `prettier --write` | AUTO-fix formatting |
| `make lint` | `npm run lint` | run manually |
| `git commit --no-verify` skips hooks | same | ⚠️ don't — and in dms CI lint is COMMENTED OUT, so pre-commit + reviewers are the ONLY lint gate (corrected T142) |
| Q: E711 fix / black-flake8-mypy ↔ ? → "use is None; Prettier, ESLint, tsc" ✅ | — | |

### Docker & docker-compose (= same as a Node app)
| Python | JS | Note |
|---|---|---|
| `FROM python:3.12-alpine` | `FROM node:20-alpine` | base image |
| `RUN pip install poetry==1.8.5` + `RUN poetry install --only main` | `RUN npm ci --omit=dev` | install deps |
| copy `pyproject.toml`/`poetry.lock` BEFORE `COPY . /app` | copy `package*.json` first | ⚠️ layer cache: deps only reinstall when lock changes. dms local Dockerfile does `COPY . /app` FIRST → any code change = full `poetry install` again (slow rebuild) |
| `EXPOSE 8000` + `CMD ["poetry","run","gunicorn","app.main:app",...]` | `CMD ["node","server.js"]` | gunicorn = prod server (≈ pm2) running uvicorn workers |
| dms extras: tzdata (Europe/London), libreoffice, openjdk11, mariadb-dev | — | system libs for PDFs/exports + mysqlclient |
| compose services: `dms-backend` 8000, `mysql` 3307→3306, `redis`, `celery-worker`, `celery-beat` | api + mongo + redis | same image, different `command:` for worker/beat |
| `./start.sh` = cp example.env → .env + `docker-compose -f docker/local/docker-compose.yml up --build -d` | `docker compose up` | |
| `docker compose ps` / `logs -f dms-backend` / `down` | same | |
| ⚠️ inside compose, host = service name (`mysql`, `redis`), NOT localhost | same | `"3307:3306"` = host 3307 → container 3306 |
| Q: redis host in compose / poetry install & gunicorn in MERN? → "redis, service name; npm ci --omit=dev, pm2" ✅ | — | localhost inside a container = the container itself |

### CI: Bitbucket Pipelines (= GitHub Actions)
| Python | JS | Note |
|---|---|---|
| `bitbucket-pipelines.yml` | `.github/workflows/ci.yml` | runs on every push |
| `definitions: steps: - step: &BuildTestOnly` + reuse with `*BuildTestOnly` | reusable workflow / composite action | YAML anchors `&` define, `*` reuse |
| `default:` (push to any branch not matched elsewhere) → Build Only (No Push): `docker build -f ./docker/local/Dockerfile` | `on: push` (all branches) | proves the image builds; PRs would use a separate `pull-requests:` section (dms has none) |
| `branches: development / staging / us-master` → Build Image Push | `on: push: branches: [...]` | image pushed → deploy (kube) |
| `tags: '*.*.*'` → BuildAndPushTag | `on: push: tags` | versioned releases, can roll back |
| `custom: regular_deploy_branch` | `workflow_dispatch` | manual / scheduled run |
| ⚠️ dms: Sonar Scan + LintStep COMMENTED OUT, no pytest step ("TODO: Add linting steps later") | — | green CI = "image builds", NOT "code is correct" → run `make lint` + `pytest` yourself |
| red pipeline → open failing step log, read bottom-up | same | like a traceback |
| MERN CI usual: `npm ci → lint → test → docker build → push` | — | the ideal order |
| Q: what does CI check on my branch / what to run before PR? → "only that the Docker image builds; make lint and pytest" ✅ | — | `poetry run pytest` + `make lint` (or pre-commit run --all-files) |

### PR checklist before review (= same in MERN)
| Python | JS | Note |
|---|---|---|
| up to date: `git fetch && git rev-list --left-right --count origin/development...HEAD` → behind / ahead | same | real: local `ay-review-code` was 444 behind, 0 ahead → `git pull --rebase origin development` |
| `make lint` / `pre-commit run --all-files` clean | `npm run lint` | CI won't catch it (lint commented out) |
| tests added + `poetry run pytest` green | Jest / Supertest | happy + sad paths (401/403/404/422) |
| models changed → Alembic migration included + READ it (Day 21) | migration script | NOT NULL → `server_default` |
| new endpoint: `@router` on top → `@jwt_required` → `@check_permission(...)` + `client_id` filter (Day 22) | auth middleware | ⚠️ missing = data leak |
| `git diff origin/development... \| grep -n "print("` → none | `console.log` | no debug prints, no secrets, no test export files |
| Celery: pass ids, commit before `.delay()`; Redis: invalidate on update | — | Day 23 |
| PR description: WHY + how to test + ticket `BJS-xxxxx` | same | reviewer can't read your mind |
| Q: 4 checklist items for notes endpoint + column → "migration, check_permission + client_id, tests, no debug prints" ✅ | — | + lint clean, up to date, PR description |

### Day 26 quiz gotchas
| Q | Answer | Note |
|---|---|---|
| Q217 branch style | "BJS-60001-driver-notes-development, ticket first then description" ✅ | |
| Q218 before each commit | "pre-commit runs black, isort, flake8, mypy" ✅ | + interrogate (docstrings); needs `pre-commit install` once |
| Q219 flake8 max line | "LENGT" (no number) | ⚠️ **90** (`.flake8`: `max_line_length = 90`). isort/black line_length = 82 |
| Q220 isort checks | "SORTIG" | ⚠️ half: sorts IMPORTS — groups stdlib → 3rd party → app (`app.`), A–Z inside each; `isort -c` = check, `isort .` = fix |
| Q221 ./start.sh | "copies example.env to .env and runs docker-compose up" ✅ | `up --build -d` → api + mysql + redis + worker + beat |
| Q222 pipeline steps | "Build Only, Build Image Push; Sonar and Lint commented out" ✅ + bonus | Build Only = any branch; Build Image Push = development/staging/us-master; tags → BuildAndPushTag |
| Q223 red pipeline first step | "open the failing step log and read it bottom-up" ✅ | then reproduce locally (`docker build -f ./docker/local/Dockerfile .`) |
| Q224 5 PR checks | "up to date, make lint, pytest, migration, check_permission + client_id" ✅ | + no secrets/prints, PR description (why + how to test) |
