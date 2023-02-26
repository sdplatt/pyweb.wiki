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