# Setup

`$ python3 --version # > 3.9``

# VirtuaLEnv

First TIME
```console
python -m venv .env
source .env/bin/activate
python3.10 -m venv .venv #.venv hidden
pip install -r requirements.txt
pip freeze > requirements.txt 
```

VS Code 
Command SHift P select interpreter w path created


# Poetry (pyproject.toml) vs PIP
`pip install poetry`&nbsp;
`poetry add <pckg> `&nbsp;
`poetry install..`&nbsp;

## Srce formatting
https://black.readthedocs.io/en/stable/integrations/editors.html#visual-studio-code
`pip install black`




#Tyepsafety

```console
pip install mypy
```


# Manual Testing
insomnia client

# Automated Testing
..later...

## Unit testing
pytest

# Api testing
`http localhost:8888/hi`
`#just response_`
`http -b localhost:8000/hi`
`#Everything_`
`http -v localhost:8000/hi`

*query params auto detect if not in decorator
http localhost:8000/hi who==Mom
 
# Run it

```console
uvicorn hello:app --port 8888 --reload
uvicorn web:app --port 8002 --reload
```

