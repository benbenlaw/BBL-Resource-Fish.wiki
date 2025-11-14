In order to create a new fish you need to add it to data/namespace/fish

This will also create the caviar item for that fish if you wish to use it 

drop_interval is the time in ticks that the fish will drop its items
drop_items are a list of chance result items example below shows the fish dropping caviar (andersite) and a 40% chance of 4x andesite
main_color this is the main color of the fish, this value can have an alpha value eg (#20A9A9A9) will make the fish more transparent
models the size of the fish either "small" or "large"
pattern_color is the sencondary color of the fish 
patterns is a list of valid pattern currently there is small 1 to 6 and large 1 to 6 this is for variety 

Bottom example shows fish loading using neoforge conditions

```js
{
  "drop_interval": 300,
  "drop_items": [
    {
      "item": {
        "components": {
          "resourcefish:fish_type": "resourcefish:andesite"
        },
        "count": 1,
        "id": "resourcefish:caviar"
      }
    },
    {
      "item": {
        "count": 4,
        "id": "minecraft:andesite"
      },
       "chance": 0.4"
    }
  ],
  "main_color": "#FFD3D3D3",
  "models": [
    "small"
  ],
  "pattern_color": "#FF696969",
  "patterns": [
    "small_1",
    "small_2"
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
  "drop_interval": 300,
  "drop_items": [
    {
      "item": {
        "components": {
          "resourcefish:fish_type": "resourcefish:aluminum"
        },
        "count": 1,
        "id": "resourcefish:caviar"
      }
    }
  ],
  "main_color": "#FFC0C0C0",
  "models": [
    "small"
  ],
  "pattern_color": "#FF808080",
  "patterns": [
    "small_6",
    "small_2"
  ]
}
```
