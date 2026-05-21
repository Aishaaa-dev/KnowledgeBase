### Overview
A minimal Python example implementing a simple in-memory knowledge base of people. The project demonstrates basic object oriented design with a `Person` model and a `KnowledgeBase` container that supports adding and looking up people by name.

---

### Features
- **Simple data model** for a person with `name` and `age`.  
- **In-memory knowledge base** that stores `Person` instances in a list.  
- **Lookup function** to find a person by name and return a readable string representation.

---

### Setup
**Requirements**
- **Python 3.7+**.

**Install**
No external dependencies are required. Save the code to a file named `kb.py` or another filename of your choice.

---

### Usage
**Run from the command line**
```bash
python kb.py
```

**Expected output**
```
Alice, 30 years old
```

**Example usage inside another script**
```python
from kb import Person, KnowledgeBase

kb = KnowledgeBase()
kb.add_person(Person("Bob", 25))
found = kb.find_person_by_name("Bob")
if found:
    print(found)
```

---

### API Reference
| **Class** | **Purpose** | **Key Methods** |
|---|---|---|
| Person | Represents a person with a name and age | `__init__(self, name, age)`; `__str__(self)` |
| KnowledgeBase | Stores Person objects and provides lookup | `__init__(self)`; `add_person(self, person)`; `find_person_by_name(self, name)` |

**Behavior notes**
- `find_person_by_name` performs a case sensitive exact match and returns the first matching `Person` or `None` if not found.  
- `__str__` on `Person` returns a human readable string in the format `Name, Age years old`.

---

