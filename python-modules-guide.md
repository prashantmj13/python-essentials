# 🐍 PyMastery — Python Modules Guide

> One section per module. Real examples, practical exercises, and cheat sheets.

---

## Table of Contents

### 📦 Standard Library
1. [os / sys](#1-os--sys)
2. [pathlib](#2-pathlib)
3. [datetime](#3-datetime)
4. [re — Regular Expressions](#4-re--regular-expressions)
5. [json](#5-json)
6. [collections](#6-collections)
7. [itertools / functools](#7-itertools--functools)
8. [logging](#8-logging)
9. [subprocess](#9-subprocess)
10. [threading / multiprocessing](#10-threading--multiprocessing)
11. [typing](#11-typing)
12. [csv / xml / zipfile](#12-csv--xml--zipfile)
13. [argparse](#13-argparse)
14. [math / random / hashlib](#14-math--random--hashlib)

### 📊 Data & Science
15. [numpy](#15-numpy)
16. [pandas](#16-pandas)
17. [matplotlib / seaborn](#17-matplotlib--seaborn)

### 🌐 Web & Database
18. [requests / httpx](#18-requests--httpx)
19. [flask / fastapi](#19-flask--fastapi)
20. [sqlite3 / sqlalchemy](#20-sqlite3--sqlalchemy)

---

## 1. `os` / `sys`

> Interact with the operating system, file system, environment variables, and the Python runtime.

### Key Concepts

| Name | Description |
|---|---|
| `os.path` | Manipulate file paths cross-platform |
| `os.environ` | Read/write environment variables |
| `os.listdir()` | List directory contents |
| `os.makedirs()` | Create nested directories |
| `os.walk()` | Recursively traverse a directory tree |
| `sys.argv` | Command-line arguments as a list |
| `sys.exit()` | Exit the interpreter with a status code |
| `sys.version` | Python version string |

### Examples

```python
import os, sys

# ── os.path ──────────────────────────────────────────────────
base = os.getcwd()
full = os.path.join(base, "data", "file.txt")
print(os.path.exists(full))        # False
print(os.path.basename(full))      # file.txt
print(os.path.dirname(full))       # .../data
print(os.path.splitext("file.txt"))# ('file', '.txt')

# ── environment variables ─────────────────────────────────────
os.environ["APP_ENV"] = "production"
env = os.environ.get("APP_ENV", "dev")   # safe default

# ── walk directory tree ───────────────────────────────────────
for root, dirs, files in os.walk("."):
    for f in files:
        print(os.path.join(root, f))

# ── create dirs ───────────────────────────────────────────────
os.makedirs("a/b/c", exist_ok=True)

# ── sys ───────────────────────────────────────────────────────
print(sys.version)     # 3.12.0 (...)
print(sys.platform)    # linux / darwin / win32
print(sys.argv)        # ['script.py', 'arg1', ...]
sys.exit(0)            # 0 = success
```

### Exercises

**Exercise 1 — Easy: Directory Scanner**
Write a function `scan_dir(path)` that returns a dict with two keys `"files"` and `"dirs"`, each containing a list of names found at the given path.

<details>
<summary>💡 Hint</summary>

Use `os.listdir()` to get all entries, then `os.path.isfile()` and `os.path.isdir()` to classify them.
</details>

<details>
<summary>✅ Solution</summary>

```python
import os

def scan_dir(path):
    entries = os.listdir(path)
    return {
        "files": [e for e in entries if os.path.isfile(os.path.join(path, e))],
        "dirs":  [e for e in entries if os.path.isdir(os.path.join(path, e))]
    }
```
</details>

---

**Exercise 2 — Medium: Env Config Loader**
Write `load_config()` that reads `DB_HOST`, `DB_PORT`, and `APP_SECRET` from environment variables, casts `DB_PORT` to `int`, and raises a `ValueError` if any are missing.

<details>
<summary>💡 Hint</summary>

Build a list of missing keys first, then raise once with all missing names in the message.
</details>

<details>
<summary>✅ Solution</summary>

```python
import os

def load_config():
    required = ["DB_HOST", "DB_PORT", "APP_SECRET"]
    missing = [k for k in required if k not in os.environ]
    if missing:
        raise ValueError(f"Missing env vars: {missing}")
    return {
        "host":   os.environ["DB_HOST"],
        "port":   int(os.environ["DB_PORT"]),
        "secret": os.environ["APP_SECRET"]
    }
```
</details>

---

**Exercise 3 — Hard: Recursive File Finder**
Write `find_files(root, extension)` that recursively finds all files with the given extension (e.g. `".py"`) under `root`, returning absolute paths sorted alphabetically.

<details>
<summary>💡 Hint</summary>

`os.walk()` yields `(root, dirs, files)` tuples for every subdirectory. Use `f.endswith(extension)` to filter.
</details>

<details>
<summary>✅ Solution</summary>

```python
import os

def find_files(root, extension):
    matches = []
    for dirpath, _, files in os.walk(root):
        for f in files:
            if f.endswith(extension):
                matches.append(os.path.abspath(os.path.join(dirpath, f)))
    return sorted(matches)
```
</details>

### Cheat Sheet

| Function | Description |
|---|---|
| `os.getcwd()` | Current working directory |
| `os.chdir(path)` | Change working directory |
| `os.path.join(*parts)` | Build cross-platform paths |
| `os.makedirs(p, exist_ok=True)` | Create dirs recursively |
| `os.remove(path)` | Delete a file |
| `os.rename(src, dst)` | Rename or move a file |
| `sys.argv[1:]` | CLI arguments (skip script name) |
| `sys.exit(0)` | Exit with code 0 (success) |

---

## 2. `pathlib`

> Object-oriented filesystem paths — the modern replacement for `os.path`.

### Key Concepts

| Name | Description |
|---|---|
| `Path(".")` | Create a path object |
| `/` operator | Join path segments naturally |
| `.name` `.stem` `.suffix` | Filename components |
| `.exists()` `.is_file()` `.is_dir()` | Test path type |
| `.read_text()` / `.write_text()` | Read/write without `open()` |
| `.mkdir(parents=True)` | Create directory tree |
| `.glob()` / `.rglob()` | Pattern-based file finding |

### Examples

```python
from pathlib import Path

p = Path(".") / "data" / "file.txt"

print(p.name)          # file.txt
print(p.stem)          # file
print(p.suffix)        # .txt
print(p.parent)        # data
print(p.exists())      # False

# Create dirs and write
p.parent.mkdir(parents=True, exist_ok=True)
p.write_text("Hello, pathlib!")
content = p.read_text()

# Rename / move
new_p = p.with_name("renamed.txt")
p.rename(new_p)

# Glob — find all .py files recursively
for f in Path(".").rglob("*.py"):
    print(f.relative_to("."))

# Iterate directory
for child in Path(".").iterdir():
    print(child, "DIR" if child.is_dir() else "FILE")
```

### Exercises

**Exercise 1 — Easy: Safe File Writer**
Write `safe_write(path_str, content)` that creates all parent directories before writing the file.

<details>
<summary>✅ Solution</summary>

```python
from pathlib import Path

def safe_write(path_str, content):
    p = Path(path_str)
    p.parent.mkdir(parents=True, exist_ok=True)
    p.write_text(content)
```
</details>

---

**Exercise 2 — Medium: File Inventory**
Write `inventory(root)` that returns a dict mapping each file extension to the count of files with that extension under `root` (recursive).

<details>
<summary>✅ Solution</summary>

```python
from pathlib import Path
from collections import Counter

def inventory(root):
    return dict(Counter(f.suffix for f in Path(root).rglob("*") if f.is_file()))
```
</details>

### Cheat Sheet

| Function | Description |
|---|---|
| `Path.home()` | User's home directory |
| `Path.cwd()` | Current working directory |
| `p.resolve()` | Absolute, canonical path |
| `p.stat().st_size` | File size in bytes |
| `p.unlink()` | Delete file |
| `p.rmdir()` | Delete empty directory |
| `p.with_suffix(".csv")` | Change extension |

---

## 3. `datetime`

> Work with dates, times, durations, and timezones.

### Key Concepts

| Name | Description |
|---|---|
| `date` | Year, month, day — no time |
| `datetime` | Full date and time |
| `time` | Time of day only |
| `timedelta` | Duration between two datetimes |
| `strftime` | Format datetime → string |
| `strptime` | Parse string → datetime |
| `timezone` | Attach UTC offset |

### Examples

```python
from datetime import datetime, date, timedelta, timezone

now   = datetime.now()
utc   = datetime.now(timezone.utc)
today = date.today()

# Formatting
print(now.strftime("%Y-%m-%d %H:%M:%S"))   # 2026-06-06 14:30:00
print(now.strftime("%A, %B %d"))           # Saturday, June 06

# Parsing
dt = datetime.strptime("2026-01-15 09:00", "%Y-%m-%d %H:%M")

# Arithmetic
deadline = now + timedelta(days=30, hours=5)
diff     = deadline - now            # timedelta
print(f"{diff.days} days, {diff.seconds // 3600} hours")

# Comparisons
print(now < deadline)    # True

# Components
print(now.year, now.month, now.day)
print(now.weekday())     # 0=Mon … 6=Sun
```

### Exercises

**Exercise 1 — Easy: Days Until Birthday**
Write `days_until_birthday(month, day)` that returns days until the next occurrence of that birthday.

<details>
<summary>💡 Hint</summary>

Build the birthday for this year. If it has already passed, use next year.
</details>

<details>
<summary>✅ Solution</summary>

```python
from datetime import date

def days_until_birthday(month, day):
    today = date.today()
    bday  = date(today.year, month, day)
    if bday < today:
        bday = date(today.year + 1, month, day)
    return (bday - today).days
```
</details>

---

**Exercise 2 — Medium: Working Days Counter**
Write `working_days(start, end)` that counts weekdays (Mon–Fri) between two `date` objects (start inclusive, end exclusive).

<details>
<summary>✅ Solution</summary>

```python
from datetime import timedelta

def working_days(start, end):
    count, current = 0, start
    while current < end:
        if current.weekday() < 5:
            count += 1
        current += timedelta(days=1)
    return count
```
</details>

---

**Exercise 3 — Hard: Age Calculator**
Write `age(birth_date)` that returns a person's exact age in years as an integer, correctly handling leap-year birthdays.

<details>
<summary>✅ Solution</summary>

```python
from datetime import date

def age(birth_date):
    today = date.today()
    years = today.year - birth_date.year
    # Check if birthday hasn't occurred yet this year
    if (today.month, today.day) < (birth_date.month, birth_date.day):
        years -= 1
    return years
```
</details>

### Cheat Sheet

| Function | Description |
|---|---|
| `datetime.now()` | Local current datetime |
| `datetime.utcnow()` | UTC datetime (naive) |
| `dt.strftime(fmt)` | datetime → string |
| `datetime.strptime(s, fmt)` | string → datetime |
| `timedelta(days=n)` | Duration object |
| `dt.timestamp()` | Unix timestamp (float) |
| `dt.isoformat()` | ISO 8601 string |
| `dt.replace(hour=0)` | Clone with field changed |

---

## 4. `re` — Regular Expressions

> Pattern matching, searching, and text manipulation using regex.

### Key Concepts

| Function | Description |
|---|---|
| `re.match(p, s)` | Match only at the start |
| `re.search(p, s)` | First match anywhere |
| `re.findall(p, s)` | List of all matches |
| `re.finditer(p, s)` | Iterator of match objects |
| `re.sub(p, r, s)` | Replace all matches |
| `re.split(p, s)` | Split by pattern |
| `re.compile(p)` | Pre-compile for reuse |

### Examples

```python
import re

text = "Contact: alice@example.com or bob@test.org — call 555-867-5309"

# findall
emails = re.findall(r'[\w.-]+@[\w.-]+\.\w+', text)
# ['alice@example.com', 'bob@test.org']

# search + named groups
m = re.search(r'(?P<user>\w+)@(?P<domain>[\w.]+)', text)
if m:
    print(m.group("user"))    # alice
    print(m.group("domain"))  # example.com

# sub — redact emails
clean = re.sub(r'[\w.-]+@[\w.-]+\.\w+', "[REDACTED]", text)

# compile for reuse
phone_re = re.compile(r'\b\d{3}[-.]?\d{3}[-.]?\d{4}\b')
print(phone_re.findall(text))   # ['555-867-5309']

# flags
pattern = re.compile(r'hello', re.IGNORECASE)
```

### Regex Quick Reference

| Pattern | Matches |
|---|---|
| `\d` / `\D` | Digit / non-digit |
| `\w` / `\W` | Word char `[a-zA-Z0-9_]` / non-word |
| `\s` / `\S` | Whitespace / non-whitespace |
| `.` | Any character except newline |
| `^` / `$` | Start / end of string |
| `*` / `+` / `?` | 0+ / 1+ / 0 or 1 |
| `{n,m}` | Between n and m repetitions |
| `[abc]` | Character class |
| `[^abc]` | Negated character class |
| `(abc)` | Capture group |
| `(?:abc)` | Non-capturing group |
| `(?=abc)` | Positive lookahead |

### Exercises

**Exercise 1 — Easy: URL Extractor**
Write `extract_urls(text)` that returns all `http://` or `https://` URLs from a string.

<details>
<summary>✅ Solution</summary>

```python
import re

def extract_urls(text):
    return re.findall(r'https?://[^\s]+', text)
```
</details>

---

**Exercise 2 — Medium: Password Validator**
Write `is_strong_password(pw)` returning `True` if the password has ≥8 chars, one uppercase, one lowercase, one digit, and one special char (`!@#$%^&*`).

<details>
<summary>💡 Hint</summary>

Use lookaheads: `(?=.*[A-Z])` asserts "at least one uppercase exists anywhere".
</details>

<details>
<summary>✅ Solution</summary>

```python
import re

def is_strong_password(pw):
    pattern = (
        r'^'
        r'(?=.*[A-Z])'
        r'(?=.*[a-z])'
        r'(?=.*\d)'
        r'(?=.*[!@#$%^&*])'
        r'.{8,}$'
    )
    return bool(re.match(pattern, pw))
```
</details>

---

**Exercise 3 — Hard: Log Parser**
Given lines like `"2026-06-06 14:23:01 ERROR Database timeout"`, write `parse_logs(text)` that returns a list of dicts with keys `date`, `time`, `level`, `message`.

<details>
<summary>✅ Solution</summary>

```python
import re

def parse_logs(text):
    pattern = r'(\d{4}-\d{2}-\d{2}) (\d{2}:\d{2}:\d{2}) (\w+) (.+)'
    return [
        {"date": m[1], "time": m[2], "level": m[3], "message": m[4]}
        for m in re.finditer(pattern, text)
    ]
```
</details>

---

## 5. `json`

> Serialize Python objects to JSON and deserialize JSON back to Python.

### Examples

```python
import json

data = {"name": "Alice", "scores": [95, 87, 92], "active": True, "extra": None}

# Python → JSON string
s = json.dumps(data, indent=2, sort_keys=True)

# JSON string → Python
obj = json.loads(s)
print(obj["name"])   # Alice

# Write to file
with open("data.json", "w") as f:
    json.dump(data, f, indent=2)

# Read from file
with open("data.json") as f:
    loaded = json.load(f)

# Custom encoder for non-serialisable types
from datetime import datetime
json.dumps({"ts": str(datetime.now())})   # convert manually
```

### Exercises

**Exercise 1 — Easy: Config File Manager**
Write `save_config(path, data)` and `load_config(path)`. `load_config` should return `{}` if the file doesn't exist.

<details>
<summary>✅ Solution</summary>

```python
import json, os

def save_config(path, data):
    with open(path, "w") as f:
        json.dump(data, f, indent=2)

def load_config(path):
    if not os.path.exists(path):
        return {}
    with open(path) as f:
        return json.load(f)
```
</details>

---

**Exercise 2 — Medium: JSON Merge**
Write `deep_merge(base, override)` that merges two dicts recursively — nested dicts are merged, not replaced.

<details>
<summary>✅ Solution</summary>

```python
def deep_merge(base, override):
    result = base.copy()
    for k, v in override.items():
        if k in result and isinstance(result[k], dict) and isinstance(v, dict):
            result[k] = deep_merge(result[k], v)
        else:
            result[k] = v
    return result
```
</details>

### Cheat Sheet

| Function | Description |
|---|---|
| `json.dumps(obj, indent=2)` | Python → pretty JSON string |
| `json.loads(s)` | JSON string → Python |
| `json.dump(obj, f)` | Write JSON to file object |
| `json.load(f)` | Read JSON from file object |
| `sort_keys=True` | Sort keys alphabetically |
| `ensure_ascii=False` | Allow Unicode characters |

---

## 6. `collections`

> Specialised container datatypes beyond the built-in `list`, `dict`, and `set`.

### Examples

```python
from collections import Counter, defaultdict, deque, namedtuple, OrderedDict

# ── Counter ───────────────────────────────────────────────────
words = ["apple", "banana", "apple", "cherry", "banana", "apple"]
c = Counter(words)
print(c.most_common(2))    # [('apple', 3), ('banana', 2)]
c2 = Counter("aabbcc")
print(c + c2)              # combine counts
print(c - c2)              # subtract counts

# ── defaultdict ───────────────────────────────────────────────
graph = defaultdict(list)
graph["A"].append("B")
graph["A"].append("C")     # no KeyError for missing keys

scores = defaultdict(int)
scores["Alice"] += 10      # auto-initialises to 0

# ── deque ─────────────────────────────────────────────────────
q = deque(maxlen=3)
for i in range(5):
    q.append(i)
print(q)           # deque([2, 3, 4], maxlen=3)
q.appendleft(99)   # O(1) prepend

# ── namedtuple ────────────────────────────────────────────────
Point = namedtuple("Point", ["x", "y"])
p = Point(3, 4)
print(p.x, p.y)    # 3 4
print(p._asdict()) # {'x': 3, 'y': 4}
```

### Exercises

**Exercise 1 — Easy: Word Frequency Analyzer**
Write `top_words(text, n)` that returns the n most common words (case-insensitive, letters only).

<details>
<summary>✅ Solution</summary>

```python
import re
from collections import Counter

def top_words(text, n):
    words = re.findall(r'\b\w+\b', text.lower())
    return Counter(words).most_common(n)
```
</details>

---

**Exercise 2 — Medium: Graph with defaultdict**
Build a `Graph` class using `defaultdict(set)` with `add_edge(u, v)` (bidirectional) and `neighbors(node)`.

<details>
<summary>✅ Solution</summary>

```python
from collections import defaultdict

class Graph:
    def __init__(self):
        self.adj = defaultdict(set)

    def add_edge(self, u, v):
        self.adj[u].add(v)
        self.adj[v].add(u)

    def neighbors(self, node):
        return self.adj[node]
```
</details>

---

**Exercise 3 — Hard: Sliding Window Maximum**
Using `deque`, implement `sliding_max(nums, k)` that returns the maximum of every window of size `k` in O(n).

<details>
<summary>💡 Hint</summary>

Store indices in the deque. Maintain a decreasing-values invariant — pop from the right when the new element is larger.
</details>

<details>
<summary>✅ Solution</summary>

```python
from collections import deque

def sliding_max(nums, k):
    dq, result = deque(), []
    for i, n in enumerate(nums):
        while dq and nums[dq[-1]] <= n:
            dq.pop()
        dq.append(i)
        if dq[0] == i - k:
            dq.popleft()
        if i >= k - 1:
            result.append(nums[dq[0]])
    return result
```
</details>

### Cheat Sheet

| Function | Description |
|---|---|
| `Counter(iterable)` | Count elements |
| `c.most_common(n)` | Top n (element, count) pairs |
| `c.update(other)` | Add counts from another Counter |
| `defaultdict(factory)` | Dict with auto-default values |
| `deque(maxlen=n)` | Fixed-size sliding window |
| `d.appendleft(x)` | O(1) prepend |
| `d.popleft()` | O(1) remove from left |
| `namedtuple("T", ["a","b"])` | Tuple with named fields |

---

## 7. `itertools` / `functools`

> Functional programming tools: lazy iterators, combinatorics, and higher-order functions.

### Examples

```python
import itertools, functools

# ── itertools ─────────────────────────────────────────────────

# chain — flatten iterables lazily
flat = list(itertools.chain([1, 2], [3, 4], [5]))

# combinations / permutations
pairs  = list(itertools.combinations(["A", "B", "C"], 2))
# [('A','B'), ('A','C'), ('B','C')]
perms  = list(itertools.permutations([1, 2, 3], 2))

# product — cartesian product
grid = list(itertools.product([0, 1], repeat=2))

# groupby (input must be sorted by key)
data = sorted([("fruit","apple"), ("veg","carrot"), ("fruit","pear")], key=lambda x: x[0])
for key, group in itertools.groupby(data, key=lambda x: x[0]):
    print(key, list(group))

# islice — lazy slice
first_5 = list(itertools.islice(itertools.count(10), 5))  # [10,11,12,13,14]

# ── functools ─────────────────────────────────────────────────

# reduce
total = functools.reduce(lambda a, b: a + b, [1, 2, 3, 4])  # 10

# lru_cache — memoisation
@functools.lru_cache(maxsize=None)
def fib(n):
    return n if n < 2 else fib(n - 1) + fib(n - 2)

# partial — fix some arguments
from functools import partial
double = partial(pow, exp=2)   # double(3) → 9

# wraps — preserve function metadata in decorators
def my_decorator(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        print("before")
        return func(*args, **kwargs)
    return wrapper
```

### Exercises

**Exercise 1 — Easy: Flatten Nested List**
Use `itertools.chain.from_iterable` to write `flatten(lst)` that turns `[[1,2],[3,4],[5]]` into `[1,2,3,4,5]`.

<details>
<summary>✅ Solution</summary>

```python
import itertools

def flatten(lst):
    return list(itertools.chain.from_iterable(lst))
```
</details>

---

**Exercise 2 — Medium: Memoized Fibonacci**
Implement `fib(n)` with `@functools.lru_cache`. After calling `fib(35)`, print `fib.cache_info()`.

<details>
<summary>✅ Solution</summary>

```python
import functools

@functools.lru_cache(maxsize=None)
def fib(n):
    return n if n < 2 else fib(n - 1) + fib(n - 2)

print(fib(35))
print(fib.cache_info())   # CacheInfo(hits=33, misses=36, ...)
```
</details>

---

**Exercise 3 — Hard: Groupby Aggregation**
Given a list of `(category, value)` tuples, write `group_sum(data)` that returns a dict mapping each category to the sum of its values — using `itertools.groupby`.

<details>
<summary>✅ Solution</summary>

```python
import itertools

def group_sum(data):
    data = sorted(data, key=lambda x: x[0])
    return {
        key: sum(v for _, v in group)
        for key, group in itertools.groupby(data, key=lambda x: x[0])
    }
```
</details>

---

## 8. `logging`

> Structured application logging — the professional alternative to `print()`.

### Examples

```python
import logging

# Basic config (call once, at startup)
logging.basicConfig(
    level=logging.DEBUG,
    format="%(asctime)s [%(levelname)-8s] %(name)s: %(message)s",
    datefmt="%Y-%m-%d %H:%M:%S"
)

logger = logging.getLogger("myapp")

logger.debug("Verbose debug detail")
logger.info("Server started on :8080")
logger.warning("Disk space running low: 15%")
logger.error("DB connection failed: timeout")
logger.critical("System shutting down")

# Attach a file handler (WARNING+ to file)
fh = logging.FileHandler("app.log")
fh.setLevel(logging.WARNING)
fh.setFormatter(logging.Formatter("%(asctime)s %(levelname)s %(message)s"))
logger.addHandler(fh)

# Log exceptions with traceback
try:
    1 / 0
except ZeroDivisionError:
    logger.exception("Unexpected error")   # includes traceback
```

### Log Levels (lowest → highest)

| Level | Value | When to use |
|---|---|---|
| `DEBUG` | 10 | Detailed diagnostic info |
| `INFO` | 20 | Confirmation things work normally |
| `WARNING` | 30 | Something unexpected, but still working |
| `ERROR` | 40 | A function failed |
| `CRITICAL` | 50 | Program may not be able to continue |

### Exercise

**Exercise — Medium: Timed Function Decorator**
Write a `@timed` decorator that logs how long a function takes using the module's logger.

<details>
<summary>✅ Solution</summary>

```python
import logging, time, functools

logger = logging.getLogger(__name__)

def timed(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = func(*args, **kwargs)
        elapsed = time.perf_counter() - start
        logger.info(f"{func.__name__} took {elapsed:.4f}s")
        return result
    return wrapper
```
</details>

---

## 9. `subprocess`

> Run shell commands and external programs from Python.

### Examples

```python
import subprocess

# Run a command and capture output
result = subprocess.run(
    ["ls", "-la"],
    capture_output=True,
    text=True
)
print(result.stdout)
print(result.returncode)   # 0 = success

# Raise on non-zero exit
subprocess.run(["git", "status"], check=True)

# Get output directly as string
output = subprocess.check_output(["echo", "hello"], text=True).strip()

# Run with shell (use sparingly — security risk with untrusted input)
subprocess.run("ls -la | grep .py", shell=True)

# Pipe between processes
p1 = subprocess.Popen(["cat", "file.txt"], stdout=subprocess.PIPE)
p2 = subprocess.Popen(["grep", "error"], stdin=p1.stdout, stdout=subprocess.PIPE)
p1.stdout.close()
out, _ = p2.communicate()
```

### Exercise

**Exercise — Medium: Git Log Parser**
Write `recent_commits(n)` that runs `git log --oneline -n {n}` and returns a list of commit strings.

<details>
<summary>✅ Solution</summary>

```python
import subprocess

def recent_commits(n=10):
    result = subprocess.run(
        ["git", "log", "--oneline", f"-{n}"],
        capture_output=True, text=True, check=True
    )
    return result.stdout.strip().splitlines()
```
</details>

---

## 10. `threading` / `multiprocessing`

> Concurrency: threads for I/O-bound, processes for CPU-bound work.

### Key Concepts

| Tool | Best for | GIL affected? |
|---|---|---|
| `threading` | I/O-bound (network, files) | Yes |
| `multiprocessing` | CPU-bound (computation) | No |
| `concurrent.futures.ThreadPoolExecutor` | Easy thread pool | Yes |
| `concurrent.futures.ProcessPoolExecutor` | Easy process pool | No |
| `asyncio` | Async I/O (single thread) | Yes |

### Examples

```python
import threading
from concurrent.futures import ThreadPoolExecutor, ProcessPoolExecutor

# ── Thread Pool (I/O) ─────────────────────────────────────────
def fetch(url):
    import requests
    return requests.get(url).status_code

urls = ["https://example.com", "https://python.org"]
with ThreadPoolExecutor(max_workers=4) as pool:
    results = list(pool.map(fetch, urls))

# ── Process Pool (CPU) ────────────────────────────────────────
def is_prime(n):
    return n > 1 and all(n % i for i in range(2, int(n**0.5) + 1))

with ProcessPoolExecutor() as pool:
    primes = list(pool.map(is_prime, range(10_000)))

# ── Thread-safe counter ───────────────────────────────────────
lock    = threading.Lock()
counter = 0

def increment():
    global counter
    for _ in range(100_000):
        with lock:
            counter += 1
```

### Exercise

**Exercise — Hard: Parallel Downloader**
Write `download_all(urls)` using `ThreadPoolExecutor` that downloads all URLs concurrently and returns a dict of `{url: status_code}`.

<details>
<summary>✅ Solution</summary>

```python
import requests
from concurrent.futures import ThreadPoolExecutor

def download_all(urls):
    def fetch(url):
        try:
            return url, requests.get(url, timeout=5).status_code
        except Exception:
            return url, None

    with ThreadPoolExecutor(max_workers=10) as pool:
        return dict(pool.map(fetch, urls))
```
</details>

---

## 11. `typing`

> Type hints for safer, more readable, and IDE-friendly Python code.

### Examples

```python
from typing import Optional, Union, List, Dict, Tuple, Callable, TypeVar, TypedDict

T = TypeVar("T")

# Basic annotations
def greet(name: str, times: int = 1) -> str:
    return (name + " ") * times

# Optional (value or None)
def find_user(id: int) -> Optional[str]:
    users = {1: "Alice"}
    return users.get(id)

# Union (multiple types)
UserId = Union[int, str]

# Generic function
def first(items: List[T]) -> Optional[T]:
    return items[0] if items else None

# TypedDict — typed dict schema
class Config(TypedDict):
    host: str
    port: int
    debug: bool

# Callable
def apply(func: Callable[[int], int], value: int) -> int:
    return func(value)

# Python 3.10+ shorthand
def process(x: int | str | None) -> list[int]:
    ...
```

### Cheat Sheet

| Type | Example |
|---|---|
| `list[int]` | List of ints (3.9+) |
| `dict[str, Any]` | Dict with string keys |
| `tuple[int, str]` | Fixed-length tuple |
| `Optional[X]` | `X \| None` |
| `Union[X, Y]` | X or Y |
| `Callable[[A], R]` | Function taking A, returning R |
| `TypeVar("T")` | Generic type variable |
| `TypedDict` | Dict with typed keys |
| `Final[int]` | Constant value |
| `ClassVar[int]` | Class-level variable |

---

## 12. `csv` / `xml` / `zipfile`

> Read and write structured file formats built into the standard library.

### Examples

```python
import csv, zipfile, xml.etree.ElementTree as ET

# ── CSV Write ─────────────────────────────────────────────────
with open("data.csv", "w", newline="") as f:
    writer = csv.DictWriter(f, fieldnames=["name", "score"])
    writer.writeheader()
    writer.writerows([
        {"name": "Alice", "score": 95},
        {"name": "Bob",   "score": 87},
    ])

# ── CSV Read ──────────────────────────────────────────────────
with open("data.csv") as f:
    rows = list(csv.DictReader(f))
    # [{'name': 'Alice', 'score': '95'}, ...]

# ── XML Parse ─────────────────────────────────────────────────
tree = ET.parse("config.xml")
root = tree.getroot()
for child in root:
    print(child.tag, child.attrib, child.text)

# ── ZIP Archive ───────────────────────────────────────────────
with zipfile.ZipFile("bundle.zip", "w", zipfile.ZIP_DEFLATED) as zf:
    zf.write("data.csv")
    zf.writestr("readme.txt", "This is the readme.")

with zipfile.ZipFile("bundle.zip") as zf:
    print(zf.namelist())
    zf.extractall("./unpacked/")
```

### Exercise

**Exercise — Medium: CSV Aggregator**
Write `csv_summary(filepath)` that reads a CSV file and returns `{"rows": n, "columns": [...col names...]}`.

<details>
<summary>✅ Solution</summary>

```python
import csv

def csv_summary(filepath):
    with open(filepath) as f:
        reader = csv.DictReader(f)
        rows = list(reader)
    return {"rows": len(rows), "columns": list(rows[0].keys()) if rows else []}
```
</details>

---

## 13. `argparse`

> Build command-line interfaces with automatic help generation.

### Examples

```python
import argparse

parser = argparse.ArgumentParser(
    description="Process and convert data files",
    formatter_class=argparse.RawDescriptionHelpFormatter
)

# Positional argument (required)
parser.add_argument("input", help="Input file path")

# Optional arguments
parser.add_argument("-o", "--output", default="out.txt", help="Output path")
parser.add_argument("-v", "--verbose", action="store_true", help="Verbose output")
parser.add_argument("-n", "--count",   type=int, default=10, help="Number of items")
parser.add_argument("--format", choices=["json", "csv", "txt"], default="json")

# Parse
args = parser.parse_args()

if args.verbose:
    print(f"Input: {args.input}, Output: {args.output}")
print(f"Processing {args.count} items as {args.format}")
```

### Exercise

**Exercise — Medium: Word Count CLI**
Build a CLI tool `wc.py` that accepts a filename and optional `--words`, `--lines`, `--chars` flags and prints the requested counts.

<details>
<summary>✅ Solution</summary>

```python
import argparse

def main():
    parser = argparse.ArgumentParser(description="Word count tool")
    parser.add_argument("file")
    parser.add_argument("--words", action="store_true")
    parser.add_argument("--lines", action="store_true")
    parser.add_argument("--chars", action="store_true")
    args = parser.parse_args()

    text = open(args.file).read()
    if args.lines or not any([args.words, args.chars]):
        print(f"lines: {text.count(chr(10))}")
    if args.words:
        print(f"words: {len(text.split())}")
    if args.chars:
        print(f"chars: {len(text)}")

if __name__ == "__main__":
    main()
```
</details>

---

## 14. `math` / `random` / `hashlib`

> Mathematical functions, random number generation, and cryptographic hashing.

### Examples

```python
import math, random, hashlib, secrets

# ── math ──────────────────────────────────────────────────────
print(math.sqrt(16))         # 4.0
print(math.log(100, 10))     # 2.0
print(math.factorial(10))    # 3628800
print(math.gcd(48, 18))      # 6
print(math.ceil(4.1))        # 5
print(math.floor(4.9))       # 4
print(math.pi, math.e, math.tau)

# ── random ────────────────────────────────────────────────────
random.seed(42)                           # reproducible
print(random.randint(1, 6))               # dice roll
print(random.random())                    # [0.0, 1.0)
print(random.uniform(1.5, 2.5))          # float range
print(random.choice(["a", "b", "c"]))    # random element
print(random.sample(range(100), 5))       # 5 unique items
lst = [1, 2, 3, 4, 5]
random.shuffle(lst)                       # in-place

# ── hashlib ───────────────────────────────────────────────────
h = hashlib.sha256(b"password123").hexdigest()
md5 = hashlib.md5(b"data").hexdigest()

# ── secrets (cryptographically secure) ───────────────────────
token = secrets.token_hex(32)             # 64-char hex token
pin   = secrets.randbelow(10_000)         # secure 4-digit PIN
```

### Exercise

**Exercise — Medium: Secure Token Generator**
Write `generate_token(length=32)` that returns a URL-safe base64 token of the given byte length using `secrets`.

<details>
<summary>✅ Solution</summary>

```python
import secrets

def generate_token(length=32):
    return secrets.token_urlsafe(length)
```
</details>

---

## 15. `numpy`

> Fast N-dimensional array computing — the foundation of scientific Python.

### Examples

```python
import numpy as np

# ── Creating arrays ───────────────────────────────────────────
a = np.array([1, 2, 3, 4, 5])
b = np.arange(0, 10, 2)           # [0, 2, 4, 6, 8]
c = np.linspace(0, 1, 5)          # [0.  0.25 0.5 0.75 1.]
z = np.zeros((3, 4))              # 3×4 matrix of zeros
e = np.eye(3)                     # 3×3 identity matrix

# ── Vectorised operations ─────────────────────────────────────
print(a * 2)             # [2 4 6 8 10]
print(a ** 2)            # [1 4 9 16 25]
print(np.sqrt(a))
print(a[a > 2])          # boolean mask → [3 4 5]

# ── 2D arrays ─────────────────────────────────────────────────
m = np.array([[1, 2], [3, 4]])
print(m.shape)           # (2, 2)
print(m.T)               # transpose
print(m @ m)             # matrix multiply (Python 3.5+)
print(np.linalg.det(m))  # determinant

# ── Statistics ────────────────────────────────────────────────
data = np.random.randn(1000)
print(data.mean(), data.std(), data.min(), data.max())
print(np.percentile(data, [25, 50, 75]))
```

### Exercises

**Exercise 1 — Medium: Moving Average**
Write `moving_average(arr, window)` using `np.convolve`.

<details>
<summary>✅ Solution</summary>

```python
import numpy as np

def moving_average(arr, window):
    weights = np.ones(window) / window
    return np.convolve(arr, weights, mode='valid')
```
</details>

---

**Exercise 2 — Hard: Normalise Rows**
Write `normalize_rows(matrix)` that normalises each row of a 2D array to have unit L2 norm (without loops).

<details>
<summary>✅ Solution</summary>

```python
import numpy as np

def normalize_rows(matrix):
    norms = np.linalg.norm(matrix, axis=1, keepdims=True)
    return matrix / norms
```
</details>

### Cheat Sheet

| Function | Description |
|---|---|
| `np.zeros((m, n))` | m×n array of zeros |
| `np.ones_like(a)` | Ones with same shape |
| `a.reshape(r, c)` | Reshape without copy |
| `np.vstack / hstack` | Stack arrays vertically / horizontally |
| `np.argmax(a)` | Index of maximum value |
| `np.where(cond, x, y)` | Conditional element selection |
| `np.unique(a)` | Unique values (sorted) |
| `np.concatenate([a, b])` | Join arrays along an axis |

---

## 16. `pandas`

> DataFrames for data manipulation, analysis, and transformation.

### Examples

```python
import pandas as pd

df = pd.DataFrame({
    "name":  ["Alice", "Bob", "Carol", "Dave"],
    "score": [92, 85, 78, 92],
    "dept":  ["eng", "eng", "hr", "hr"]
})

# ── Select & filter ───────────────────────────────────────────
print(df[["name", "score"]])               # select columns
print(df[df["score"] > 80])               # filter rows
print(df.loc[0])                           # row by label
print(df.iloc[0])                          # row by position

# ── New column ────────────────────────────────────────────────
df["grade"] = df["score"].apply(lambda s: "A" if s >= 90 else "B")

# ── Groupby ───────────────────────────────────────────────────
avg = df.groupby("dept")["score"].mean()
summary = df.groupby("dept").agg({"score": ["mean", "max", "count"]})

# ── Sorting ───────────────────────────────────────────────────
df_sorted = df.sort_values("score", ascending=False)

# ── I/O ───────────────────────────────────────────────────────
df.to_csv("out.csv", index=False)
df2 = pd.read_csv("out.csv")

# ── Quick stats ───────────────────────────────────────────────
print(df.describe())
print(df.info())
print(df.isnull().sum())
```

### Exercises

**Exercise 1 — Medium: Top Performer per Department**
Write `top_per_dept(df)` that returns a DataFrame with only the highest-scoring person per department.

<details>
<summary>✅ Solution</summary>

```python
def top_per_dept(df):
    idx = df.groupby("dept")["score"].idxmax()
    return df.loc[idx].reset_index(drop=True)
```
</details>

---

**Exercise 2 — Hard: Pivot Report**
Given sales data with columns `date`, `product`, `quantity`, `price`, write `monthly_revenue(df)` that returns a pivot table of total revenue (quantity × price) per product per month.

<details>
<summary>✅ Solution</summary>

```python
import pandas as pd

def monthly_revenue(df):
    df = df.copy()
    df["revenue"] = df["quantity"] * df["price"]
    df["month"]   = pd.to_datetime(df["date"]).dt.to_period("M")
    return df.pivot_table(
        values="revenue", index="month", columns="product", aggfunc="sum", fill_value=0
    )
```
</details>

### Cheat Sheet

| Function | Description |
|---|---|
| `df.head(n)` | First n rows |
| `df.dropna()` | Drop rows with any null |
| `df.fillna(val)` | Replace nulls |
| `df.sort_values("col")` | Sort by column |
| `pd.merge(a, b, on="id")` | SQL-style join |
| `pd.concat([a, b])` | Stack DataFrames |
| `df.rename(columns={})` | Rename columns |
| `df["col"].str.lower()` | String operations |

---

## 17. `matplotlib` / `seaborn`

> Publication-quality data visualisation in Python.

### Examples

```python
import matplotlib.pyplot as plt
import numpy as np

x = np.linspace(0, 2 * np.pi, 100)

# ── Subplots ──────────────────────────────────────────────────
fig, axes = plt.subplots(1, 2, figsize=(12, 4))

# Line chart
axes[0].plot(x, np.sin(x), label="sin", color="#4CAF50", linewidth=2)
axes[0].plot(x, np.cos(x), label="cos", color="#2196F3", linewidth=2)
axes[0].set_title("Trigonometric Functions")
axes[0].legend()
axes[0].grid(True, alpha=0.3)

# Histogram
data = np.random.randn(1000)
axes[1].hist(data, bins=30, color="#9C27B0", edgecolor="none", alpha=0.7)
axes[1].set_title("Normal Distribution")
axes[1].set_xlabel("Value")
axes[1].set_ylabel("Frequency")

plt.tight_layout()
plt.savefig("charts.png", dpi=150, bbox_inches="tight")

# ── seaborn (statistical charts) ─────────────────────────────
import seaborn as sns
import pandas as pd

df = sns.load_dataset("tips")
sns.boxplot(data=df, x="day", y="total_bill", hue="sex")
sns.heatmap(df.corr(numeric_only=True), annot=True, cmap="coolwarm")
plt.show()
```

### Exercise

**Exercise — Medium: Score Distribution**
Given a list of test scores, write `plot_scores(scores)` that creates a histogram with a vertical line at the mean.

<details>
<summary>✅ Solution</summary>

```python
import matplotlib.pyplot as plt
import numpy as np

def plot_scores(scores):
    fig, ax = plt.subplots(figsize=(8, 4))
    ax.hist(scores, bins=20, color="#4CAF50", edgecolor="white", alpha=0.8)
    ax.axvline(np.mean(scores), color="red", linestyle="--", linewidth=2, label=f"Mean: {np.mean(scores):.1f}")
    ax.set_title("Score Distribution")
    ax.set_xlabel("Score")
    ax.set_ylabel("Count")
    ax.legend()
    plt.tight_layout()
    plt.savefig("scores.png", dpi=150)
```
</details>

---

## 18. `requests` / `httpx`

> HTTP for humans — make web requests with ease.

### Examples

```python
import requests

# ── GET ───────────────────────────────────────────────────────
r = requests.get(
    "https://api.github.com/users/python",
    params={"per_page": 5},
    timeout=10
)
r.raise_for_status()             # raises HTTPError on 4xx/5xx
data = r.json()

# ── POST with JSON ────────────────────────────────────────────
resp = requests.post(
    "https://httpbin.org/post",
    json={"key": "value"},
    headers={"Authorization": "Bearer YOUR_TOKEN"}
)

# ── Session (reuse connection + cookies) ─────────────────────
session = requests.Session()
session.headers.update({"User-Agent": "MyApp/1.0"})
r1 = session.get("https://httpbin.org/cookies/set/foo/bar")
r2 = session.get("https://httpbin.org/cookies")   # cookie persists

# ── Error handling ────────────────────────────────────────────
try:
    r = requests.get(url, timeout=5)
    r.raise_for_status()
except requests.exceptions.Timeout:
    print("Request timed out")
except requests.exceptions.HTTPError as e:
    print(f"HTTP error: {e.response.status_code}")
except requests.exceptions.RequestException as e:
    print(f"Request failed: {e}")
```

### Exercises

**Exercise 1 — Easy: GitHub Profile Fetcher**
Write `github_info(username)` returning a dict with `name`, `public_repos`, and `followers`.

<details>
<summary>✅ Solution</summary>

```python
import requests

def github_info(username):
    r = requests.get(f"https://api.github.com/users/{username}", timeout=10)
    r.raise_for_status()
    d = r.json()
    return {"name": d["name"], "public_repos": d["public_repos"], "followers": d["followers"]}
```
</details>

---

**Exercise 2 — Hard: Retry Decorator**
Write a `@retry(times=3, delay=1)` decorator that retries an HTTP call on failure.

<details>
<summary>✅ Solution</summary>

```python
import time, functools, requests

def retry(times=3, delay=1):
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(times):
                try:
                    return func(*args, **kwargs)
                except requests.RequestException as e:
                    if attempt == times - 1:
                        raise
                    time.sleep(delay * (attempt + 1))
        return wrapper
    return decorator

@retry(times=3, delay=0.5)
def fetch(url):
    r = requests.get(url, timeout=5)
    r.raise_for_status()
    return r.json()
```
</details>

### Cheat Sheet

| Property/Method | Description |
|---|---|
| `r.status_code` | HTTP status (200, 404, …) |
| `r.json()` | Parse JSON response body |
| `r.text` | Response as string |
| `r.content` | Response as bytes |
| `r.headers` | Response headers dict |
| `params={}` | Append query string to URL |
| `timeout=5` | Seconds before timeout error |
| `r.raise_for_status()` | Raise on 4xx/5xx |

---

## 19. `flask` / `fastapi`

> Build web APIs: Flask for simplicity, FastAPI for speed and type safety.

### Flask Example

```python
from flask import Flask, jsonify, request, abort

app = Flask(__name__)
items = {}

@app.route("/items", methods=["GET"])
def list_items():
    return jsonify(list(items.values()))

@app.route("/items/<int:item_id>", methods=["GET"])
def get_item(item_id):
    item = items.get(item_id)
    if not item:
        abort(404)
    return jsonify(item)

@app.route("/items", methods=["POST"])
def create_item():
    data = request.get_json()
    if not data or "name" not in data:
        abort(400, "name is required")
    item_id = len(items) + 1
    items[item_id] = {**data, "id": item_id}
    return jsonify(items[item_id]), 201

if __name__ == "__main__":
    app.run(debug=True)
```

### FastAPI Example

```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
from typing import Optional

app = FastAPI()

class Item(BaseModel):
    name: str
    price: float
    in_stock: bool = True

items: dict[int, Item] = {}

@app.get("/items/{item_id}")
async def get_item(item_id: int) -> Item:
    if item_id not in items:
        raise HTTPException(status_code=404, detail="Item not found")
    return items[item_id]

@app.post("/items", status_code=201)
async def create_item(item: Item) -> Item:
    item_id = len(items) + 1
    items[item_id] = item
    return item

# Run: uvicorn main:app --reload
# Docs: http://localhost:8000/docs
```

### Flask vs FastAPI

| Feature | Flask | FastAPI |
|---|---|---|
| Learning curve | Low | Medium |
| Performance | Good | Excellent (async) |
| Auto docs | No | Yes (Swagger + ReDoc) |
| Validation | Manual | Pydantic (automatic) |
| Type hints | Optional | First-class |
| Best for | Simple apps | APIs, production |

---

## 20. `sqlite3` / `sqlalchemy`

> Persistent data storage: from raw SQL to ORM abstraction.

### sqlite3 Example

```python
import sqlite3

conn = sqlite3.connect("app.db")
conn.row_factory = sqlite3.Row     # dict-like rows
cur = conn.cursor()

# Create table
cur.execute("""
    CREATE TABLE IF NOT EXISTS users (
        id    INTEGER PRIMARY KEY AUTOINCREMENT,
        name  TEXT    NOT NULL,
        email TEXT    UNIQUE
    )""")

# Insert (always use parameterised queries — prevents SQL injection)
cur.execute("INSERT INTO users (name, email) VALUES (?, ?)", ("Alice", "alice@x.com"))
conn.commit()

# Query
rows = cur.execute("SELECT * FROM users WHERE name LIKE ?", ("%li%",)).fetchall()
for row in rows:
    print(dict(row))

conn.close()

# Context manager (auto-commit / rollback)
with sqlite3.connect("app.db") as conn:
    conn.execute("UPDATE users SET name = ? WHERE id = ?", ("Alicia", 1))
```

### SQLAlchemy ORM Example

```python
from sqlalchemy import create_engine, Column, Integer, String
from sqlalchemy.orm import DeclarativeBase, Session

engine = create_engine("sqlite:///app.db", echo=False)

class Base(DeclarativeBase):
    pass

class User(Base):
    __tablename__ = "users"
    id    = Column(Integer, primary_key=True)
    name  = Column(String, nullable=False)
    email = Column(String, unique=True)

    def __repr__(self):
        return f"<User {self.name}>"

Base.metadata.create_all(engine)

# Insert
with Session(engine) as session:
    session.add(User(name="Alice", email="alice@x.com"))
    session.commit()

# Query
with Session(engine) as session:
    users = session.query(User).filter(User.name.like("%li%")).all()
    print(users)
```

### Exercise

**Exercise — Hard: Repository Pattern**
Implement a `UserRepository` class backed by sqlite3 with methods `create(name, email)`, `find_by_id(id)`, `find_all()`, and `delete(id)`.

<details>
<summary>✅ Solution</summary>

```python
import sqlite3

class UserRepository:
    def __init__(self, db_path=":memory:"):
        self.conn = sqlite3.connect(db_path)
        self.conn.row_factory = sqlite3.Row
        self.conn.execute(
            "CREATE TABLE IF NOT EXISTS users (id INTEGER PRIMARY KEY AUTOINCREMENT, name TEXT, email TEXT UNIQUE)"
        )
        self.conn.commit()

    def create(self, name, email):
        cur = self.conn.execute("INSERT INTO users (name, email) VALUES (?, ?)", (name, email))
        self.conn.commit()
        return cur.lastrowid

    def find_by_id(self, id):
        row = self.conn.execute("SELECT * FROM users WHERE id = ?", (id,)).fetchone()
        return dict(row) if row else None

    def find_all(self):
        return [dict(r) for r in self.conn.execute("SELECT * FROM users").fetchall()]

    def delete(self, id):
        self.conn.execute("DELETE FROM users WHERE id = ?", (id,))
        self.conn.commit()
```
</details>

---

## 📚 Recommended Learning Order

```
Week 1: os, pathlib, json, datetime
Week 2: re, collections, itertools/functools
Week 3: logging, subprocess, argparse, math/random
Week 4: typing, csv, threading basics
Week 5: numpy, pandas
Week 6: requests, matplotlib
Week 7: flask or fastapi, sqlite3
```

## 🔗 Official Documentation

| Module | Link |
|---|---|
| All standard library | https://docs.python.org/3/library/ |
| numpy | https://numpy.org/doc/ |
| pandas | https://pandas.pydata.org/docs/ |
| matplotlib | https://matplotlib.org/stable/ |
| requests | https://requests.readthedocs.io |
| fastapi | https://fastapi.tiangolo.com |
| sqlalchemy | https://docs.sqlalchemy.org |

---

*Happy coding! 🐍*
