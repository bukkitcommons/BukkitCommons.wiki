This class contains many utils for Item.

## getToolPercentage
If item is damageable, it will return durability percent.
```Java
String percentage = ItemUtils.getToolPercentage(itemStack);
```

## serialize
Serialize itemstack with YAML.
```Java
String yaml = ItemUtils.serialize(itemstack);
```

## deserialize
Deserialize itemstack..
```Java
ItemStack yaml = ItemUtils.deserialize(yaml);
```

## getDisplayName
Get itemstack's displayname, if no displayname, it will return material name for itemstack.
```Java
String displayname = ItemUtils.getDisplayName(itemStack);
```
