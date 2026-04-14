# Pythonisk koding – en introduksjon

> Skriv kode som føles naturlig i Python: lesbar, kortfattet og idiomatisk.

«Pythonisk» kode følger filosofien beskrevet i **PEP 20 – The Zen of Python**. Kjør `import this` i en Python-terminal for å lese den i sin helhet. Kjernen er enkel: kode leses langt oftere enn den skrives, så prioriter alltid lesbarhet.

---

## 1. Foretrekk uttrykk fremfor løkker

Unngå å bygge opp lister manuelt med `append()` når en list comprehension er klarere.

```python
# Ikke-pythonisk
squares = []
for x in range(10):
    squares.append(x**2)

# Pythonisk
squares = [x**2 for x in range(10)]

# Med betingelse
even_squares = [x**2 for x in range(10) if x % 2 == 0]

# Dict comprehension
word_lengths = {word: len(word) for word in ["hello", "world", "python"]}

# Generator (lat evaluering — ingen liste i minnet)
total = sum(x**2 for x in range(1_000_000))
```

---

## 2. Pakk ut verdier elegant (unpacking)

Python lar deg pakke ut samlinger direkte i variabler — bruk dette fremfor indeksering.

```python
# I stedet for point[0], point[1]
point = (10, 20)
x, y = point

# Stjerne-utpakking
first, *rest = [1, 2, 3, 4, 5]
*beginning, last = [1, 2, 3, 4, 5]
first, *middle, last = [1, 2, 3, 4, 5]

# I løkker
pairs = [("Alice", 30), ("Bob", 25)]
for name, age in pairs:
    print(f"{name} er {age} år gammel")

# Bytt verdier uten midlertidig variabel
a, b = 1, 2
a, b = b, a
```

---

## 3. Bruk `enumerate` og `zip`

Unngå manuelle indekstellere og parallelle løkker.

```python
fruits = ["apple", "banana", "cherry"]

# Ikke-pythonisk
for i in range(len(fruits)):
    print(i, fruits[i])

# Pythonisk
for i, fruit in enumerate(fruits):
    print(i, fruit)

# enumerate med startverdi
for i, fruit in enumerate(fruits, start=1):
    print(f"{i}. {fruit}")

# zip — iterer over to lister parallelt
names  = ["Alice", "Bob", "Charlie"]
scores = [95, 87, 92]

for name, score in zip(names, scores):
    print(f"{name} fikk {score} poeng")

# zip lager par — kan også brukes til å bygge dict
ranking = dict(zip(names, scores))
```

---

## 4. Pythonisk bruk av ordbøker

```python
user = {"name": "Alice", "age": 30}

# Bruk .get() for å unngå KeyError
city = user.get("city", "Ukjent")

# Slå sammen ordbøker (Python 3.9+)
defaults = {"theme": "light", "lang": "no"}
settings = {"lang": "en"} | defaults   # settings vinner

# Iterer over nøkler og verdier
for key, value in user.items():
    print(f"{key}: {value}")

# setdefault — sett verdi kun hvis nøkkel mangler
user.setdefault("role", "guest")

# defaultdict — unngår KeyError ved oppbygging
from collections import defaultdict

groups = defaultdict(list)
for name, group in [("Alice", "A"), ("Bob", "B"), ("Charlie", "A")]:
    groups[group].append(name)
# {"A": ["Alice", "Charlie"], "B": ["Bob"]}
```

---

## 5. Kontekstbehandlere med `with`

Bruk `with` for alt som må åpnes og lukkes — filer, nettverkstilkoblinger, låser.

```python
# Ikke-pythonisk — glemmer å lukke filen ved feil
f = open("data.txt")
content = f.read()
f.close()

# Pythonisk — filen lukkes alltid, selv ved unntak
with open("data.txt", "r", encoding="utf-8") as f:
    content = f.read()

# Flere kontekster på én gang
with open("input.txt") as src, open("output.txt", "w") as dst:
    dst.write(src.read())
```

---

## 6. F-strenger og strengformatering

F-strenger (PEP 498) er den anbefalte måten å formatere strenger på siden Python 3.6.

```python
name  = "Alice"
score = 1234.5678

# Grunnleggende interpolering
print(f"Hello, {name}!")

# Uttrykk direkte i strengen
print(f"2 + 2 = {2 + 2}")
print(f"Navn i store bokstaver: {name.upper()}")

# Tallformatering
print(f"{score:.2f}")        # "1234.57"
print(f"{score:,.2f}")       # "1,234.57"
print(f"{0.175:.1%}")        # "17.5%"
print(f"{255:#010b}")        # "0b11111111" — binær

# Selvdokumenterende uttrykk (Python 3.8+)
print(f"{name=}")            # name='Alice'
print(f"{score=:.2f}")       # score=1234.57
```

---

## 7. Ternær operator og `any` / `all`

```python
age = 20

# Ternær (kondisjonelt uttrykk)
status = "myndig" if age >= 18 else "mindreårig"

# any — sant hvis minst ett element er sant
numbers = [0, 1, 2, 3]
has_positive = any(n > 0 for n in numbers)   # True

# all — sant hvis alle elementer er sante
all_positive = all(n > 0 for n in numbers)   # False

# Praktisk eksempel — valider input
required_fields = ["name", "email", "age"]
data = {"name": "Alice", "email": "alice@example.com", "age": 30}

if all(field in data for field in required_fields):
    print("Alle felt er utfylt")
```

---

## 8. Klasser og dataklasser

Bruk `@dataclass` for enkle datacontainere — slipper å skrive `__init__` manuelt.

```python
from dataclasses import dataclass, field

# Ikke-pythonisk — mye kjeleplater
class Point:
    def __init__(self, x: float, y: float):
        self.x = x
        self.y = y

# Pythonisk
@dataclass
class Point:
    x: float
    y: float

    def distance_to_origin(self) -> float:
        return (self.x**2 + self.y**2) ** 0.5

# Med standardverdier og liste
@dataclass
class Team:
    name: str
    members: list = field(default_factory=list)

p = Point(3.0, 4.0)
p.distance_to_origin()   # 5.0
```

---

## 9. Bruk av `_` som konvensjon

Understrek har flere idiomatiske bruksområder i Python.

```python
# Ignorert variabel
for _ in range(5):
    print("Hello!")

# Upakket verdi vi ikke trenger
name, _, city = ("Alice", 30, "Oslo")

# Privat attributt (konvensjon — ikke håndhevet)
class BankAccount:
    def __init__(self, balance: float):
        self._balance = balance     # internt bruk

# Virkelig privat (name mangling)
class Config:
    def __init__(self):
        self.__secret = "abc123"    # tilgang via _Config__secret

# Lesbarhet i store tall
population = 5_400_000
pi_approx  = 3.141_592_653
```

---

## 10. Typehint og dokumentasjon

Typehint gjør koden selvdokumenterende og muliggjør statisk analyse med verktøy som `mypy`.

```python
from typing import Optional

# Enkle typehint
def greet(name: str) -> str:
    return f"Hello, {name}!"

# Optional — kan være None
def find_user(user_id: int) -> Optional[str]:
    users = {1: "Alice", 2: "Bob"}
    return users.get(user_id)

# Samlinger
def average(numbers: list[float]) -> float:
    return sum(numbers) / len(numbers)

# Docstring (Google-stil)
def divide(a: float, b: float) -> float:
    """Divider to tall.

    Args:
        a: Telleren.
        b: Nevneren — kan ikke være null.

    Returns:
        Resultatet av a / b.

    Raises:
        ValueError: Hvis b er null.
    """
    if b == 0:
        raise ValueError("Nevner kan ikke være null")
    return a / b
```

---

## 11. Nyttige innebygde funksjoner

Kjenn disse — de erstatter mange manuelle løkker.

```python
numbers = [3, 1, 4, 1, 5, 9, 2, 6]

# Sortering
sorted(numbers)                        # ny liste
sorted(numbers, reverse=True)
numbers.sort()                         # in-place

# Med nøkkelfunksjon
words = ["banana", "apple", "cherry"]
sorted(words, key=len)                 # etter lengde
sorted(words, key=str.lower)           # case-insensitivt

# map og filter (foretrekk comprehensions)
doubled = list(map(lambda x: x * 2, numbers))
evens   = list(filter(lambda x: x % 2 == 0, numbers))

# Pythonisk alternativ
doubled = [x * 2 for x in numbers]
evens   = [x for x in numbers if x % 2 == 0]

# min, max, sum med nøkkel
users = [{"name": "Alice", "age": 30}, {"name": "Bob", "age": 25}]
youngest = min(users, key=lambda u: u["age"])
```

---

## 12. Vanlige feil å unngå

```python
# FEIL: Mutable standardargument
def append_item(item, my_list=[]):      # deles mellom alle kall!
    my_list.append(item)
    return my_list

# RIKTIG
def append_item(item, my_list=None):
    if my_list is None:
        my_list = []
    my_list.append(item)
    return my_list

# FEIL: Sjekk type med ==
if type(x) == int: ...

# RIKTIG: Bruk isinstance (håndterer arv)
if isinstance(x, int): ...

# FEIL: Modifiser liste mens du itererer over den
items = [1, 2, 3, 4, 5]
for item in items:
    if item % 2 == 0:
        items.remove(item)   # hopper over elementer!

# RIKTIG: Iterer over en kopi
for item in items[:]:
    if item % 2 == 0:
        items.remove(item)

# Eller enda bedre:
items = [item for item in items if item % 2 != 0]
```

---

## Videre lesing

| Ressurs | Beskrivelse |
|---|---|
| [PEP 8](https://peps.python.org/pep-0008/) | Offisiell stilguide for Python-kode |
| [PEP 20](https://peps.python.org/pep-0020/) | The Zen of Python |
| [Real Python](https://realpython.com) | Praktiske artikler og tutorials |
| [Python Docs](https://docs.python.org/3/) | Offisiell dokumentasjon |
| `python -m this` | Zen of Python i terminalen |