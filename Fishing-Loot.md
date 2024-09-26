# Datapack

To add your own fishing loot to the pool, simply create a datapack and the directory `yourmodid/fishing`. All JSON files added to this directory will be automatically read by Aqualine and added to the loot pool.

# Fishing Results

Fishing loot JSON files take in different values depending on what is being added. See the table below and make sure to include all required fields.

| Field | Value | Required |
| ----- | ----- | -------- |
| type  | `item`, `entity`, or `enchanted_item` | Yes |
| rarity | `common`, `uncommon`, `rare`, or `legendary` | Yes |
| item | any item id (Ex. minecraft:stone) | Yes, for items |
| entity | any entity id (Ex. minecraft:zombie) | Yes, for entities |
| count | a JSON object that takes a `min_inclusive` and `max_inclusive` value | No, only works for items and enchanted items |


# Examples
```
{
  "type": "item",
  "item": "minecraft:bone",
  "rarity": "uncommon",
  "count": {
    "min_inclusive": 1,
    "max_inclusive": 3
  }
}
```

```
{
  "type": "entity",
  "entity": "minecraft:guardian",
  "rarity": "rare"
}
```

