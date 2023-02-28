# resources
* Oreilly -> Lubanovic Fast API Still a WIP!
* https://fastapi.tiangolo.com/tutorial/
https://www.starlette.io/ 
https://docs.pydantic.dev/

# Basics

Required query parameters[¶](https://fastapi.tiangolo.com/tutorial/query-params/#required-query-parameters)
When you declare a default value for non-path parameters (for now, we have only seen query parameters), then it is not required.
If you don't want to add a specific value but just make it optional, set the default as None.
But when you want to make a query parameter required, you can just not declare any default value:

needy, a required str.
skip, an int with a default value of 0.
limit, an optional int.

```python
@app.get("/items/{item_id}")
async def read_user_item(
    item_id: str, needy: str, skip: int = 0, limit: int | None = None
):
    item = {"item_id": item_id, "needy": needy, "skip": skip, "limit": limit}
    return item
```

# dependencies

```python

# simpel use one path
def pathfunc(name: depfunc = Depends(depfunc)):
# name is whatever you want to call the value(s) returned by depfunc.


# depfunc1 2 apply to all of its path functions
from fastapi import FastAPI, Depends

def depfunc1(...):
    pass

def depfunc2(...):
    pass

app = FastAPI(dependencies=[Depends(depfunc1), Depends(depfunc2)])

@app.get("/main")
def get_main():
    pass

#  dependency function just checks something and doesn’t actually return any values
@app.method(url, dependencies=[Depends(depfunc)])

```

# Examples of dependency funcs

```python
from fastapi import FastAPI, Depends, Query

def user_dep(name: str = Query(...), password: str = Query(...)):
    return {"name": name, "valid": True}

def check_dep(name: str = Query(...), password: str = Query(...)):
    if not name:
        raise ValueError("Name cannot be empty")

```

# Body Fields

Actually, Query, Path and others you'll see next create objects of subclasses of a common Param class, which is itself a subclass of Pydantic's FieldInfo class.

And Pydantic's Field returns an instance of FieldInfo as well.

Body also returns objects of a subclass of FieldInfo directly. And there are others you will see later that are subclasses of the Body class.

Remember that when you import Query, Path, and others from fastapi, those are actually functions that return special classes.
