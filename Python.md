# Generator functions

```python
# Any function with a yield in it is a generator function.
def doh2():
    yield "Homer: D'oh!"
    yield "Marge: A deer!"
    yield "Lisa: A female deer!"
#using it
for line in doh2():
    print(line)
```

# Data in modern Python
```python

# tuple
tuple_thing = ("yeti", "Abominable Snowman", "Himalayas")
print("Name is", tuple_thing[0])
# list
list_thing = ["yeti", "Abominable Snowman", "Himalayas"]
print("Name is", list_thing[0])
# set

# dictionary
dict_thing = {"name": "yeti", "description": "Abominable Snowman","location": "Himalayas"}
print("Name is", dict_thing["name"])

#classes

# dataclasses
from dataclasses import dataclass
@dataclass
class CreatureDataClass():
    name: str
    location: str
    description: str
#using it
dataclass_thing = CreatureDataClass("yeti","Abominable Snowman", "Himalayas")
print("Name is", dataclass_thing.name)

```

# Pydantic
* A union of possible alternative types
* Missing/optional values if Optional is not in the type description, the field must have a value
* Default values
* Data validation
* Serialization to and from formats like JSON

# Constraints:
max_length | to_upper | regex | gt lt |  min_items
<br/>
```python
from pydantic import BaseModel, constr
class Creature(BaseModel):
    name: constr(min_length=2)
    location: str

# That ... argument to Field() means that a value is required, and that there’s no default value.
from pydantic import BaseModel, Field
class Creature(BaseModel):
      name: str = Field(..., min_length=2)
      location: str
     description: str
```

