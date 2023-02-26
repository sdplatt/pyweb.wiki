## HTTP Requests

```python
@app.post("/hi")
   def greet(who:str = Body(embed=True)):
    return f"Hello? {who}?"
```

# HTTPie
```console
# Body only
http -b localhost:8000/hi 
#all
http -v localhost:8000/hi
# agent
http -v localhost:8000/agent
# in httpIE single =
http -v localhost:8000/hi who=Mom
# Compare to
http localhost:8000/hi who==Mom
# Header
http -v localhost:8000/hi who:Mom
# pass params
http http://localhost:8002/user name==dyde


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