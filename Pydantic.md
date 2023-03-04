# Validators

```html
<font color="red">This text is red
In FastAPI (and Pydantic), the always=True argument passed to a validator method indicates that the validator should be run even if the field being validated is not provided in the input data.

By default, if a field is not provided in the input data, Pydantic will not run any validators for that field. However, by setting always=True, you can ensure that the validator is run even if the field is not provided.
</font>
````

# Union 

When defining a [Union](https://pydantic-docs.helpmanual.io/usage/types/#unions), include the most specific type first, followed by the less specific type. In the example below, the more specific PlaneItem comes before CarItem in Union[PlaneItem, CarItem].

_Example_:

```python
class BaseItem(BaseModel):
    description: str
    type: str


class CarItem(BaseItem):
    type = "car"


class PlaneItem(BaseItem):
    type = "plane"
    size: int

items = {
    "item1": {"description": "All my friends drive a low rider", "type": "car"},
    "item2": {
        "description": "Music is my aeroplane, it's my aeroplane",
        "type": "plane",
        "size": 5,
    },
}

# returns either PlaneItem or CarItem
@app.get("/items/{item_id}", response_model=Union[PlaneItem, CarItem])
async def read_item(item_id: str):
    return items[item_id]



```