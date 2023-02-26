* FastAPI > Flask > Django
* Uvicorn: An asynchronous web server
* Httpie: A text web client > curl
* Requests: A synchronous web client package
* Httpx: A synchronous/asynchronous web client package
* Starlette> werkzeug (Flask)HTTP request parsing and response generation
* ASGI > WSGI (Flask Django)

# why one over other?

Improved Flask os called quart which is async

## Fast API v Flask
* By default, FastAPI converts that f"Hello? {who}?" string to JSON and returns it to the web client.

```python
# query params

from fastapi import FastAPI

app = FastAPI()

@app.get("/hi")
def greet(who):
    return f"Hello? {who}?"


from flask import Flask, request
app = Flask(__name__)

@app.route("/hi", methods=["GET"])
def greet():
    who: str = request.args.get("who")
    return jsonify(f"Hello? {who}?")

# body route
@app.route("/hi", methods=["GET"])
def greet():
    who: str = request.json["who"]
    return jsonify(f"Hello? {who}?")

#header
@app.route("/hi", methods=["GET"])
def greet():
    who: str = request.headers.get("who")
    return jsonify(f"Hello? {who}?")
```


# also worth considering
[Socketify](https://docs.socketify.dev/): a new entrant that claims very high performance.


# Non Python
Obviously Go is the main competitor



