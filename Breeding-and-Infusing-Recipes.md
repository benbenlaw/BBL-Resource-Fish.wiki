With your custom fish you may want a way to obtain them again these are recipe so gom in data/namespace/recipe

If you are using custom fish the name of your fishes will be "namespace:my_fish" where namespace is the datapack name and my_fish is the resource 

Breeding, pretty self explanatory, chance 1.0 means 100% of a sucessful breed, 0.4 would be 40%, failed breed produce bones

```js
{
  "type": "resourcefish:fish_breeding",
  "breeding_ingredient": {
    "count": 64,
    "item": "minecraft:charcoal"
  },
  "chance": 1.0,
  "created_fish": "resourcefish:coal",
  "duration": 100,
  "parent_a": "resourcefish:stone",
  "parent_b": "resourcefish:wood"
}
```

Infusing pretty self explanatory, chance 1.0 means 100% of a sucessful breed, 0.4 would be 40%, failed breed produce bones
```js
{
  "type": "resourcefish:fish_infusing",
  "chance": 1.0,
  "created_fish": "resourcefish:andesite",
  "duration": 100,
  "fish": "resourcefish:stone",
  "input_1": {
    "count": 12,
    "item": "minecraft:andesite"
  },
  "input_2": {
    "count": 12,
    "item": "minecraft:andesite"
  },
  "input_3": {
    "count": 12,
    "item": "minecraft:andesite"
  }
}
```
