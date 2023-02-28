# resources
* Oreilly -> Lubanovic Fast API Still a WIP!
* https://fastapi.tiangolo.com/tutorial/
https://www.starlette.io/ 
https://docs.pydantic.dev/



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