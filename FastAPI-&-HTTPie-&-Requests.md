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

`import requests`<br>
`r = requests.get("localhost:8000/hi/Mom")`<br>
`r = requests.get("http://localhost:8000/hi?who=Mom")`<br>
`r = requests.get("http://localhost:8000/hi", params={"who": "Mom"}) `<br>
`r = requests.post("http://localhost:8000/hi", json={"who": "Mom"})`<br>
`r.json()`<br>
