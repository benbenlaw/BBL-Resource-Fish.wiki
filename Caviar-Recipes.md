These go in data/namespace/recipe/

In order to add new caviar processing recipeyou need to add it to data/namespace/recipe/

caviar is the type of caviar you want to add 
output_fluid takes a fluid and is optional example; {"id": "minecraft:water", "amount": 100}
results is a chance result list 

```js
{
  "type": "resourcefish:caviar_processor",
  "caviar": {
    "components": {
      "resourcefish:fish_type": "resourcefish:granite"
    },
    "count": 1,
    "id": "resourcefish:caviar"
  },
  "output_fluid": {},
  "results": [
    {
      "chance": 0.2,
      "item": {
        "count": 1,
        "id": "minecraft:granite"
      }
    }
  ]
}
```