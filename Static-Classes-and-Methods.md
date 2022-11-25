# Static Classes and Methods

Plato has no static keyword. Classes that have no fields are automatically treated as if they are static classes.  

Methods are treated as static methods automatically if they do not have any reference to a member field 
or non-static method.  

# Extension Methods

In Plato all methods that are inferred to be static are automatically made into extension methods. 
An extension method is available to be called on an object as if it were defined on the class itself. 

```
    [Operations]
    class UnitOperations
    {
        Angle Radians(double d) => d;
        Angle Turns(double d) => d * 2 * Math.PI;
        Angle Degrees(double d) => Turns(d / 360.0);
        Angle Grads(double d) => Turns(d / 400.0);
        Angle ArcMinutes(double d) => Degrees(d / 60);
        Angle ArcSeconds(double d) => ArcMinutes(d / 60);
        double ToTurns(Angle a) => a * 2 * Math.PI;
        double ToDegrees(Angle a) => ToTurns(a) * 360;
        double ToGrads(Angle a) => ToTurns(a) * 400;
        double ToArcMinutes(Angle a) => ToDegrees(a) * 60;
        double ToArcSeconds(Angle a) => ToArcMinutes(a) * 60;
   }
```

# Visibility Specifiers

Plato doesn't have any visibility specifiers, all fields and functions are public.