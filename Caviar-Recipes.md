These go in data/namespace/recipe/

In order to add new caviar processing recipeyou need to add it to data/namespace/recipe/

caviar is the type of caviar you want to add 
output_fluid takes a fluid and is optional example; {"id": "minecraft:water", "amount": 100}
results is a chance result list which accepts tags
Bottom example shows tags as outputs 

```js
{
  "type": "resourcefish:caviar_processor",
  "caviar": {
    "components": {
      "resourcefish:fish_type": "resourcefish:andesite"
    },
    "count": 1,
    "id": "resourcefish:caviar"
  },
  "output_fluid": {},
  "results": [
    {
      "chance": 0.4,
      "ingredient": {
        "count": 1,
        "item": "minecraft:andesite"
      }
    }
  ]
}
```

```js
{
  "neoforge:conditions": [
    {
      "type": "neoforge:not",
      "value": {
        "type": "neoforge:tag_empty",
        "tag": "c:ores/aluminum"
      }
    }
  ],
  "type": "resourcefish:caviar_processor",
  "caviar": {
    "components": {
      "resourcefish:fish_type": "resourcefish:aluminum"
    },
    "count": 1,
    "id": "resourcefish:caviar"
  },
  "output_fluid": {},
  "results": [
    {
      "chance": 0.2,
      "ingredient": {
        "count": 1,
        "tag": "c:ingots/aluminum"
      }
    }
  ]
}```