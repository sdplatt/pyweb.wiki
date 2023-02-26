## A. HTTP Requests

1. get value of who from the JSON-formatted request body.

```python
@app.post("/hi")
   def greet(who:str = Body(embed=True)):
    return f"Hello? {who}?"
```

1.1 and in httpIE single =
`http -v localhost:8000/hi who=Mom`<br>
1.1.1 Compare to
`http localhost:8000/hi who==Mom`<br>

```python
import requests
r = requests.get("localhost:8000/hi/Mom")
r = requests.get("http://localhost:8000/hi?who=Mom")
r = requests.get("http://localhost:8000/hi", params={"who": "Mom"}) 
r = requests.post("http://localhost:8000/hi", json={"who": "Mom"})
r.json()
```
