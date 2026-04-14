# Python – introduksjonsjukselapp

> Grunnleggende syntaks, datatyper og oppsett av utviklingsmiljø

---

## Datatyper

```python
# Tall
age     = 30
price   = 19.99
complex = 3+2j

# Tekst og boolsk
name    = "Hello, World!"
active  = True
nothing = None

# Samlinger
my_list  = [1, 2, 3]
my_tuple = (10, 20)
my_set   = {"apple", "pear"}
my_dict  = {"name": "Ola", "age": 30}

# Typesjekk og konvertering
type(age)    # <class 'int'>
str(age)     # "30"
int("42")    # 42
```

---

## Kontrollstrukturer

```python
# Betingelser
if age >= 18:
    print("Adult")
elif age >= 13:
    print("Teenager")
else:
    print("Child")

# For-løkke
for i in range(5):
    print(i)

# While-løkke
counter = 0
while counter < 3:
    counter += 1

# List comprehension
squares = [x**2 for x in range(10)]
```

---

## Funksjoner

```python
# Enkel funksjon
def greet(name: str) -> str:
    return f"Hello, {name}!"

# Standardverdi
def power(base, exponent=2):
    return base ** exponent

# *args og **kwargs
def total(*numbers):
    return sum(numbers)

def info(**kwargs):
    for key, value in kwargs.items():
        print(f"{key}: {value}")

# Lambda (anonym funksjon)
double = lambda x: x * 2

# Bruk
greet("Alice")       # "Hello, Alice!"
total(1, 2, 3)       # 6
```

---

## Feilhåndtering

```python
# Try / except
try:
    result = 10 / 0
except ZeroDivisionError as e:
    print(f"Error: {e}")
except (TypeError, ValueError):
    print("Invalid value")
else:
    print("All good!")
finally:
    print("Always runs")

# Egendefinert unntak
class MyError(Exception):
    pass

raise MyError("Something went wrong")
```

---

## Moduler og importer

```python
# Importer hele modul
import math
print(math.sqrt(16))    # 4.0

# Importer spesifikk funksjon
from math import pi, floor

# Alias
import datetime as dt
now = dt.datetime.now()

# Nyttige standardbibliotek
import os       # file system
import sys      # the interpreter
import json     # JSON data
import pathlib  # file paths
import re       # regular expressions
```

---

## Klasser

```python
class Animal:
    species = "Unknown"     # klassevariabel

    def __init__(self, name: str):
        self.name = name    # instansvariabel

    def greet(self) -> str:
        return f"My name is {self.name}"

# Arv
class Dog(Animal):
    species = "Canis lupus"

    def bark(self):
        return "Woof!"

rex = Dog("Rex")
rex.greet()     # "My name is Rex"
rex.bark()      # "Woof!"
```

---

## Strengformatering

```python
# f-strenger (anbefalt)
name = "Alice"
print(f"Hello, {name}!")
print(f"{3.14159:.2f}")     # "3.14"
print(f"{1000000:,}")       # "1,000,000"
print(f"{'left':<10}")      # left-justified

# Strengmetoder
s = "  hello world  "
s.strip()           # "hello world"
s.upper()           # "HELLO WORLD"
s.split()           # ["hello", "world"]
"-".join(["a","b"]) # "a-b"
```

---

## Virtuelt miljø — venv & pip

> Innebygd i Python 3.3+

```bash
# Opprett miljøet i mappen .venv
python -m venv .venv

# Aktiver (macOS/Linux)
source .venv/bin/activate

# Aktiver (Windows)
.venv\Scripts\activate

# Installer pakker
pip install requests flask

# Lagre avhengigheter
pip freeze > requirements.txt

# Installer fra fil
pip install -r requirements.txt

# Deaktiver miljøet
deactivate
```

> **Tips:** Legg `.venv/` i `.gitignore` — del aldri selve miljøet på GitHub.

---

## uv — rask pakkebehandler

> Fra Astral — anbefalt 2024+. 10–100× raskere enn pip.

```bash
pip install uv          # Installer uv

uv init my-project      # Nytt prosjekt
uv venv                 # Opprett .venv
uv add requests         # Legg til pakke
uv run main.py          # Kjør i miljøet
uv sync                 # Synkroniser avhengigheter
```

> **Tips:** uv håndterer både Python-versjon og pakker i ett verktøy.

---

## pyenv — Python-versjoner

> Administrer flere Python-versjoner side om side.

```bash
curl https://pyenv.run | bash  # Installer pyenv

pyenv install 3.12.4    # Last ned Python
pyenv global 3.12.4     # Sett global versjon
pyenv local 3.11.9      # Sett lokal versjon (per mappe)
pyenv versions          # List alle installerte versjoner
```

> **Tips:** Kombinér gjerne pyenv + uv: pyenv håndterer Python-versjonen, uv resten.

---

## Nyttige CLI-kommandoer

```bash
python --version                # Sjekk versjon
python -m idlelib               # Start IDLE GUI
python -i script.py             # Kjør + åpne REPL etterpå
pip show package-name           # Info om pakke
pip list --outdated             # List utdaterte pakker
python -m http.server           # Enkel lokal webserver
python -m json.tool file.json   # Formater og valider JSON
```