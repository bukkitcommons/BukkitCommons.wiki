This class contains many useful for location, region in games.

## getYawFace
You can get BlockFace by give a Yaw.
```Java
BlockFace faceing = LocationUtils.getYawFace(yaw);
```

## inRegion3D(_checkBorder)
Check a Location in or not in a region made by 2 Location (square) include/exclude border.
```Java
boolean inRegion = LocationUtils.inRegion3D_checkBorder(wantCheckLocation, location1, location2);
//OR
boolean inRegion = LocationUtils.inRegion3D(wantCheckLocation, location1, location2);
```

## inRegion2D(_checkBorder)
Check a Location in or not in a region made by 2 Location (square flat) include/exclude border.  
Ignore the Y(height).

```Java
boolean inRegion = LocationUtils.inRegion2D_checkBorder(wantCheckLocation, location1, location2);
//OR
boolean inRegion = LocationUtils.inRegion2D(wantCheckLocation, location1, location2);
```

## equalsLocation3D
Check two location is or not equal in 3D(XYZ).  
Ignore the Y(height).
```Java
boolean locIsEquials = LocationUtils.equalsLocation3D(locationA, locationB);
```

## equalsLocation2D
Check two location is or not equal in 2D(XZ).
```Java
boolean locIsEquials = LocationUtils.equalsLocation2D(locationA, locationB);
```

## equalsLocation3DBlockPosition
Check two location is or not equal in 3D(XYZ).  
Ignore the Y(height).  
Use blockPosition (ignore decimal point).
```Java
boolean locIsEquials = LocationUtils.equalsLocation3DBlockPosition(locationA, locationB);
```

## equalsLocation2DBlockPosition
Check two location is or not equal in 2D(XZ).  
Use blockPosition (ignore decimal point).
```Java
boolean locIsEquials = LocationUtils.equalsLocation2DBlockPosition(locationA, locationB);
```