## A. HTTP Requests

1. get value of who from the JSON-formatted request body.

```python
@app.post("/hi")
   def greet(who:str = Body(embed=True)):
    return f"Hello? {who}?"
```

```console
# Body only
http -b localhost:8000/hi 
http -v localhost:8000/hi
# in httpIE single =
http -v localhost:8000/hi who=Mom
# Compare to
http localhost:8000/hi who==Mom
# Header
http -v localhost:8000/hi who:Mom
```


```python
import requests
r = requests.get("localhost:8000/hi/Mom")
r = requests.get("http://localhost:8000/hi?who=Mom")
r = requests.get("http://localhost:8000/hi", params={"who": "Mom"}) 
r = requests.post("http://localhost:8000/hi", json={"who": "Mom"})
r.json()
```

# Header

```python
from fastapi import FastAPI, Header

app = FastAPI()

@app.post("/hi")
def greet(who:str = Header()):
    return f"Hello? {who}?"
```