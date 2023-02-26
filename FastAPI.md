# dependencies

```python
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