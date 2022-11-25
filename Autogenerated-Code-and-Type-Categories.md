# Type Categories

In Plato there are three kinds of types: classes, interfaces, and enums. Classes may be converted into structs by the compiler for performance reasons. Class have a strict layout of values with no padding. Classes haves different categories that are declared as attributes:

* `[Value]` - can have any number of fields
* `[Number]` - must have one or more fields of type number 
* `[Measure]` - must have exactly one field of type double 
* `[Vector]` - all fields must be of the same type, that type must be a number or vector. 
* `[Operations]` - must have no fields 
* `[VectorizedOperations]` - must have no fields 

# Generated Code

Similar to records in C# 9.0 and later, all Plato classes with fields
have a number of functions automatically provided:

* `ToString`, `GetHashCode`, `Equals`, `NotEquals`, `==`, `!=`
* A `WithX` function for each field 
* implicit casting operator to and from a value tuple containing the same types as the fields
* if a type contains only one field, then an implicit cast to/from the type of that field is created

## Measure Types

A measure type will have the following functions auto-generated. 

* Operators for addition/ subtraction / negation with itself with with doubles
* Operators for multiplication, division, and modulo with doubles
* A measure cannot be multiplied or divided by itself, as it would change the units  
* `CompareTo` function and declaration and implementation of 
* Comparison functions

For more information see: [[Units of Measure|Units-of-Measure]].

## Number Types

A number type has all of the same operations as provided for floats and doubles. 
In addition the same functions are generated for a measure type along with operations for multiplication, division, and modulo with itself.   

## Vector Types

A vector type (like Double3) has multiple fields all of the same type. It behaves like a Number 
Vector types have the same generated code as Number types, except for comparison operators.

## Operation Types

Operation types have no fields, just functions. 

Any functions in an operations class that has the form `ToSomething(SomeType value)` will be added as a property to the class SomeType, with the "To" prefix removed. This will occur only for types declared in the same library. 

Any functions in an operations class that have one the names `Multiply`, `Divide`, `Add`, `Subtract`, `Modulo`, `And`, `Or`, or `Not` will have an operator function generated for it.

A function with no arguments is turned into a static property on the return type of the class. For example: `Velocity Light() => 299792458;` makes a static property `Light` available on the type `Velocity`.

## VectorizedOperation Types

VectorizedOperation types have the same code generated as Operations types, and in addition any function that is declared with one or more `double` parameters, has similar versions generated for each Vector type (e.g. `Float2`, `Double3`, etc.).

# Example 

```csharp
[Measure]
class Velocity
{
    double MetersPerSecond;
}

[Operations]
class UnitOperations
{ 
    Velocity Light() => 299792458;
    Length Feet(double value) => value / Constants.FeetPerMeter;
    Length Miles(double value) => Feet(value * Constants.FeetPerMile);
    Time Hours(double value) => value * 60 * 60;
    Length Multiply(Velocity Velocity, Time time) => Velocity.MetersPerSecond * time.Seconds;
}

void Test() 
{
    Velocity c = Velocity.Light;            
    double value = c;
    Console.WriteLine($"Speed of light {value} {Velocity.Units}")

    Length length = c * 1.Hours();
    Console.WriteLine($"{length.Miles:n0} mph");
}
```

Produces as output: 

```
Speed of light 299792458 MetersPerSecond
670,616,629 mph
```

 
