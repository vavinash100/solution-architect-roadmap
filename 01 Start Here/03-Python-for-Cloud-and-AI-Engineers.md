# 03 Python for cloud and AI engineers

**Step 3 of 204** · [Stage 1: Start here](../LEARNING-PATH.md#stage-1-start-here) · about 4 h

> Information reflects December 2026. Azure first.

## 1. Title and learning goals
You will be able to:
- Read and write basic Python: values, lists, dictionaries, conditions, loops and functions.
- Handle bad input without losing the good input.
- Set up a project so that it runs the same way on another computer.
- Review a Python script and ask the right questions about it.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
None. If you have never programmed, type every example yourself. Reading is not enough. Install Python from [python.org](https://www.python.org/downloads/) and choose a version that is [still supported](https://devguide.python.org/versions/).

## 4. Why
Architects rarely write large programs, but they often need small ones: to compare two exports, test an API, or check an idea before a team spends a month on it. Python is a good first language for this. It reads almost like English, and it is the most common language for data and AI work, which you will meet in Stages 9 and 10.

You also need to **read** it. When a team shows you a script that moves customer data, you should be able to say "what happens if this line fails halfway?"

## 5. What it is
**Plain language.** Python is a language for giving a computer clear instructions, one after another.

**Analogy.** A program is a recipe. **Variables** are labelled bowls. **Functions** are small recipes that you can reuse, such as "make the sauce". **Libraries** are cookbooks written by other people.

**Technical definition.** Python is an interpreted, dynamically typed language. *Interpreted* means another program, the interpreter, runs your file directly. *Dynamically typed* means that a value has a type, but the name does not: `x` can be a number now and text later.

### The values you will use
```python
price = 450            # int: a whole number
rate = 0.18            # float: a number with decimals
city = "Pune"          # str: text
paid = True            # bool: True or False

cities = ["Pune", "Mumbai"]            # list: ordered, can change
point = (18.52, 73.86)                 # tuple: ordered, cannot change
seen = {"Pune", "Pune", "Delhi"}       # set: no duplicates
stock = {"pen": 12, "book": 0}         # dict: look up a value by a key

cities.append("Delhi")
print(len(seen), stock["pen"], cities[0], cities[-1])
```
```text
2 12 Pune Delhi
```
The set has two items, because "Pune" is counted once. `cities[0]` is the **first** item: Python counts from 0. `cities[-1]` is the last.

| Use a | When |
|---|---|
| list | Order matters, or you go through everything |
| dict | You look things up by a name or id |
| set | You only ask "is it in there?", or want to remove duplicates |
| tuple | A few values that belong together and should not change |

## 6. How it works
![Animated diagram: 6. How it works](../images/01-03-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Src[script.py] --> Interp[Python interpreter] --> Libs[Standard library + packages from pip]
    Venv[.venv isolates dependencies] -.-> Interp
```

</details>

### Decisions, loops and functions
```python
for item, count in stock.items():
    if count == 0:
        print(item, "is out of stock")
    else:
        print(item, "has", count)
```
```text
pen has 12
book is out of stock
```
**Spaces matter.** The indented lines belong to the `for` or the `if` above them. Use four spaces.

A **function** gives a piece of work a name, so you can use it again and test it:
```python
def with_tax(amount: float, rate: float = 0.18) -> float:
    return round(amount * (1 + rate), 2)

print(with_tax(450))
```
```text
531.0
```
`amount: float` is a **type hint**. Python does not enforce it, but it tells readers and tools what you expect. `rate: float = 0.18` is a default, used when the caller gives none. (Real systems use the `decimal` module for money, because floats can be off by a tiny amount.)

A **list comprehension** builds a list in one line: `[name.upper() for name in cities if name != "Mumbai"]` gives `['PUNE', 'DELHI']`. Use it when it is easy to read. Use a loop when it is not.

### When something goes wrong
Python stops and prints a **traceback**. Read it from the **bottom**: the last line says what went wrong, and the lines above say where. To handle a problem you expect, use `try` and `except`:
```python
try:
    amount = float("abc")
except ValueError:
    print("That is not a number")
```
Name the error you expect. A bare `except:` hides every mistake, including your own typing errors.

## 7. Need and when to use it
**Use Python for** automation, data work, AI, small APIs and quick experiments.

**Think again when**
- the team knows only C# or Java and will own the code for years: a familiar language is safer;
- you need very low latency or heavy calculation in your own loops: use a compiled language, or a library such as NumPy that does the work in fast code;
- the job is three command-line calls: a shell script may be enough.

## 8. Alternatives comparison
| Need | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Library for the cloud's services | Azure SDK (`azure-identity`, `azure-storage-blob`) | `boto3` | `google-cloud-*` | n/a |
| Run a script on a schedule or event | Azure Functions | Lambda | Cloud Run functions | cron, Airflow |
| Run a larger Python service | App Service, Container Apps | App Runner, ECS | Cloud Run | Kubernetes |
| Notebooks for data | Microsoft Fabric, Azure Machine Learning | SageMaker | Colab, Vertex AI | Jupyter |

| Language | Good at | Weaker at |
|---|---|---|
| Python | Data, AI, scripts, speed of writing | Raw speed in your own loops |
| C# | Large business systems on Azure | Quick data experiments |
| PowerShell | Windows and Azure administration | Applications |
| JavaScript or TypeScript | Browsers and web applications | Data science |

## 9. How to use it (hands-on, Azure first)
**Goal:** add up the shop's orders by city, and survive a bad row.

**1. Make an isolated project.** A **virtual environment** keeps this project's libraries apart from others.
```bash
mkdir orders-report
cd orders-report
python -m venv .venv
source .venv/bin/activate        # Windows PowerShell: .venv\Scripts\Activate.ps1
pip install pytest
pip freeze > requirements.txt    # the exact versions, so others get the same
```

**2. Save this as `orders.csv`.** One amount is wrong on purpose.
```text
order_id,city,amount
1,Pune,450
2,Mumbai,1200
3,Pune,abc
4,Delhi,300
```

**3. Save this as `report.py`.**
```python
import csv
from pathlib import Path


def read_orders(path: Path) -> tuple[list[dict], list[str]]:
    """Return the good orders and a list of problems."""
    orders, problems = [], []
    with path.open(newline="", encoding="utf-8") as file:
        for line, row in enumerate(csv.DictReader(file), start=2):
            try:
                orders.append({"city": row["city"], "amount": float(row["amount"])})
            except ValueError:
                problems.append(f"line {line}: amount is {row['amount']!r}")
    return orders, problems


def total_by_city(orders: list[dict]) -> dict[str, float]:
    totals: dict[str, float] = {}
    for order in orders:
        totals[order["city"]] = totals.get(order["city"], 0) + order["amount"]
    return totals


if __name__ == "__main__":
    orders, problems = read_orders(Path("orders.csv"))
    for city, total in sorted(total_by_city(orders).items()):
        print(f"{city}: {total:.2f}")
    for problem in problems:
        print("SKIPPED", problem)
```

**4. Run it** with `python report.py`:
```text
Delhi: 300.00
Mumbai: 1200.00
Pune: 450.00
SKIPPED line 4: amount is 'abc'
```

**Read the code again and notice:**
- `with` closes the file, even if an error happens in between.
- Reading and adding up are separate functions, so each can be tested alone.
- The bad row is **reported**, not silently dropped. The total for Pune is incomplete, and the reader can see why.

**5. Test it.** Save this as `test_report.py` and run `python -m pytest -q`.
```python
from report import total_by_city


def test_adds_orders_from_the_same_city():
    orders = [{"city": "Pune", "amount": 450.0}, {"city": "Pune", "amount": 50.0}]
    assert total_by_city(orders) == {"Pune": 500.0}


def test_no_orders_gives_no_totals():
    assert total_by_city([]) == {}
```
```text
2 passed in 0.01s
```

**6. Later: the same script in Azure.** Come back to this after [step 14, identity](../02%20Core%20Azure/03-Identity-Entra-ID-and-RBAC.md). The file will live in Azure Storage, and the script will sign in **without a password**:
```python
from azure.identity import DefaultAzureCredential
from azure.storage.blob import BlobServiceClient

service = BlobServiceClient("https://<account>.blob.core.windows.net",
                            credential=DefaultAzureCredential())
data = service.get_blob_client("exports", "orders.csv").download_blob().readall()
```
`DefaultAzureCredential` uses your own `az login` on your laptop, and a managed identity in Azure. The code does not change. (This part was not run here. It needs an Azure account.)

## 10. Architecture patterns and a reference scenario
**Pattern: a small scheduled job.**

![Animated diagram: 10. Architecture patterns and a reference scenario](../images/01-03-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Timer[Timer trigger] --> Fn[Azure Function in Python] --> Blob[(Blob)] 
    Fn --> KV[Key Vault via managed identity]
```

</details>

**Reference scenario.** Every night the shop adds up orders and saves a report. The script runs in Azure Functions on a timer, reads secrets through a managed identity, writes the result to storage, and sends an alert when it skips more than 1 percent of the rows.

### Worked failure walkthroughs
![Animated diagram: One bad row must not stop the job](../images/01-03-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    F[orders.csv] -->|1| T[Read a row: try]
    T -->|2. ok| G[(Good rows)]
    T -->|3. except| P[Problems: line 4]
    G -->|4| R[Report]
    P -->|5. alert| H[A person corrects it]
```

</details>

**1. One bad row stops the whole night.** The first version had no `try`. Row 4 had `abc`, the script stopped, and there was no report in the morning.
- *Signal:* a traceback that ends in `ValueError: could not convert string to float: 'abc'`.
- *Fix:* handle the row, keep going, and report it, as in section 9.
- *Do not go too far:* if half the rows are bad, stop. Something is wrong with the file itself.

**2. The other system is busy for a moment.** A call fails, and works two seconds later. Try again a few times, wait longer each time, and add some randomness so that a hundred scripts do not all return at the same second:
```python
import random
import time


class Busy(Exception):
    """The other system asked us to slow down."""


def call_with_retry(action, attempts=4, base_delay=0.5):
    for attempt in range(1, attempts + 1):
        try:
            return action()
        except Busy:
            if attempt == attempts:
                raise
            delay = random.uniform(0, base_delay * 2 ** (attempt - 1))
            print(f"attempt {attempt} failed, waiting")
            time.sleep(delay)
```
Retry only errors that can go away. A wrong password will still be wrong in two seconds. And retry only work that is safe to repeat: you will learn why in [step 10](10-Resources-URLs-and-HTTP-Methods.md).

**3. "It works on my computer."** The script fails on the server because a library has a different version. *Fix:* `requirements.txt` with exact versions, a virtual environment on both sides, and the same Python version.

## 11. Well-Architected view
| Pillar | What good Python scripts do |
|---|---|
| Reliability | Handle bad rows, retry short failures, can run twice safely |
| Security | Keep secrets out of the code; update libraries |
| Cost optimization | Run when needed, not all day |
| Operational excellence | Have tests, logs and a clear owner |
| Performance efficiency | Use the right data structure ([next steps](05-Data-Structures-and-Algorithms-for-Architects.md)) |

## 12. Security, governance and cost
- **No passwords or keys in code.** Use a managed identity, or read them from Key Vault.
- **Check what you install.** Anyone can publish a package. A name with one wrong letter may be a trap. Scan dependencies in the pipeline.
- **Never use `eval()` or `pickle.load()`** on data from outside. Both can run an attacker's code.
- **Do not put customer data in logs.**
- **Cost drivers:** run time and memory. Check current pricing.

## 13. Common pitfalls and anti-patterns
**The famous one: a list as a default value.**
```python
def add(item, basket=[]):
    basket.append(item)
    return basket

print(add("pen"))    # ['pen']
print(add("book"))   # ['pen', 'book']  <- the pen is still there
```
Python creates the default list **once**, so every call shares it. Two customers would share one basket. Use `basket=None`, and create a new list inside the function.

| Mistake | What happens | Better |
|---|---|---|
| Bare `except:` | Real errors are hidden | Name the error |
| Installing libraries globally | Projects break each other | One virtual environment per project |
| `print` in a live service | No time, no level, hard to search | The `logging` module |
| Float for money | Small rounding errors | `decimal.Decimal` |
| A 500 line script with no functions | Nobody can test or change it | Small functions with clear names |

## 14. Solution Architect decision lens
**Trade-offs.** Python is quick to write and slower to run. A script is cheap today, and it becomes a system when three teams depend on it.

**Ask:** Who owns this after the author leaves? What happens if it stops halfway? Can it run twice safely? How will we know that it did not run?

**Checklist for reviewing a script:**
- [ ] An owner and a README.
- [ ] Exact library versions.
- [ ] No secrets in the code.
- [ ] Bad input is reported, not hidden.
- [ ] At least one test for the main rule.
- [ ] An alert when it fails **or does not start**.

## 15. Glossary
- **Interpreter:** the program that runs Python files.
- **Variable:** a name for a value.
- **Type:** the kind of a value, such as number or text.
- **Type hint:** a note that says which type is expected.
- **List, tuple, set, dict:** the four built-in containers; see the table in section 5.
- **Function:** a named, reusable piece of work.
- **Module:** one Python file. **Package:** a group of modules.
- **Library:** code that other people wrote and you import.
- **pip:** the tool that installs libraries.
- **Virtual environment:** a private set of libraries for one project.
- **Exception:** an error that Python raises and your code can handle.
- **Traceback:** the report that Python prints when it stops.
- **Context manager:** what `with` uses to open and close something safely.
- **List comprehension:** a short way to build a list.
- **SDK (software development kit):** a library for calling a service, such as Azure Storage.

## 16. Self-check questions and an exercise
1. What does `cities[0]` return?
2. You have a million ids and often ask "is this one known?" List or set?
3. Why is a bare `except:` dangerous?
4. What is a virtual environment for?
5. Why does the retry wait a random time?

**Exercise.** Change `report.py` so that it also prints the number of orders per city, and stops with a clear message if more than half of the rows are bad. Write one test for each change.

**Answers.** 1) The first item. 2) A set: it finds the answer without looking at every item. 3) It hides errors you did not expect. 4) To keep one project's libraries apart from others. 5) So that many clients do not all come back at the same moment. Exercise: keep a second dictionary with a count per city. After reading, compare `len(problems)` with `len(orders) + len(problems)`, and raise `ValueError("Too many bad rows")` when it is more than half. Test it with a list of two bad rows and one good row.

## 17. Further reading
- [The Python Tutorial](https://docs.python.org/3/tutorial/), chapters 3 to 9 ([python.org](https://python.org)).
- [Status of Python versions](https://devguide.python.org/versions/) ([python.org](https://python.org)).
- [Azure SDK for Python](https://learn.microsoft.com/azure/developer/python/sdk/azure-sdk-overview) (Microsoft Learn).

## 18. Gaps identified and filled
**Also covered:** reading a traceback, bad rows, retries and reviewing a script. Every example was run with Python 3.13, except the Azure part of section 9.
**Verify:** which Python versions your cloud service supports.

---
**Previous:** [Git and collaboration workflows](02-Git-and-Collaboration-Workflows.md) · **Next:** [SQL and relational databases (MySQL)](04-SQL-and-Relational-Databases-MySQL.md) · [Learning path](../LEARNING-PATH.md)
