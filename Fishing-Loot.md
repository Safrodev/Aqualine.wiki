# Datapack

To add your own fishing loot to the pool, simply create a datapack and the directory `yourmodid/fishing`. All JSON files added to this directory will be automatically read by Aqualine and added to the loot pool.

# Fishing Results

Fishing loot JSON files take in different values depending on what is being added. See the table below and make sure to include all required fields. Additionally, all fishing results support NeoForge data load conditions.

| Field | Value | Required |
| ----- | ----- | -------- |
| type  | `item`, `entity`, or `enchanted_item` | Yes |
| rarity | `common`, `uncommon`, `rare`, or `legendary` | Yes |
| item | any item id (Ex. minecraft:stone) | Yes, for items |
| entity | any entity id (Ex. minecraft:zombie) | Yes, for entities |
| count | a JSON object that takes a `min_inclusive` and `max_inclusive` value | No; only works for items and enchanted items |
| levels | a decimal value representing the enchanting max levels (for enchanting power) | Yes, for enchanted items |
| tag | any enchantment tag (Ex. minecraft:on_random_loot) | Yes, for enchanted items |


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

```
{
  "type": "enchanted_item",
  "item": "minecraft:bow",
  "rarity": "legendary",
  "levels": 28.0,
  "tag": "minecraft:on_random_loot"
}
```

### More examples [here](https://github.com/Safrodev/Aqualine/tree/main/src/main/resources/data/aqualine/fishing)

