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
