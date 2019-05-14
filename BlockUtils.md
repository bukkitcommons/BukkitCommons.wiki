# BlockUtils.java
This class contains some useful for Blocks

## getSecondHalfChest
getSecondHalfChest can get another side of a DoubleChest, if it not a chest or not a DoubleChest, will return null;

### Demo
```Java
BlockUtils.getSecondHalfChest(aChestBlock)
```

### Return
```Java
Block anotherSideOfChest
```
*If not found another side of Chest, it will return a null.*

## getAttached
getAttached can get a block attached block.(e.g Sign attached Block, Hopper attached Chest)  
If no attached block founded, it will return null.
### Demo
```Java
BlockUtils.getAttached(wantCheckBlock)
```

### Return
```Java
Block attachedBlock
```
*If no attached block founded, it will return null.*