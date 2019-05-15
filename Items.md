This class contains many utils for Item.

## The Meta Reference™
*Meta Reference™* allows you modify the item meta directly without setting it back.
```Java
Items.acquireItemWrapper(itemStack);
```
You can also use `chain()` to enable the chain style ability.

## The Meta Clip™
*Meta Clip™* allows you to create the specific clip of item meta and apply it to anywhere.
```Java
Items.createItemMetaClip();
```

## getToolPercentage
If item is damageable, it will return durability percent.
```Java
String percentage = Items.getToolPercentage(itemStack);
```

## serialize
Serialize itemstack with YAML.
```Java
String yaml = Items.serialize(itemstack);
```

## deserialize
Deserialize itemstack..
```Java
ItemStack yaml = Items.deserialize(yaml);
```

## getDisplayName
Get itemstack's displayname, if no displayname, it will return material name for itemstack.
```Java
String displayname = Items.getDisplayName(itemStack);
```
