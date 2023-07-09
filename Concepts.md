In Plato a `concept` is a set of fields and functions that a type can implement. It like a `trait` or `interface` in other languages. Any operation defined for a concept is available to all types that implement the concept.  

The following concepts are predefined. 

* `Interval` 
    * Implements `Vector`
    * Have a `Min` and a `Max` field
    * `Count` is always 2
    * Each field is the same type
    * Fields are `Numerical`
* `Vector` 
    * Implements `Numerical` 
    * Has a `Count` field, and an `At()` function
    * Each field is the same type
    * Fields are `Numerical` 
* `Numerical`
    * Implements `Measure`
    * Fields may be of different types
    * Each field implements `Numerical` 
    * Implements multiplicative arithmetic: Multiply, Divide, Modulo, Reciprocal.
* `Measure`
    * Implements `Comparable`
    * Each field implements `Measure` 
    * Implements additive arithmetic (Add, Subtract, Negate), and scalar arithmetic
        * Multiplying or dividing two measures might give a different types.
* `Comparable`
    * Implements `Equatable`
    * Provides a `CompareTo` function 
* `Equatable` 
    * Implements `Value`
    * All fields are `Equatable` 
* `Value`
    * Fields may be of different types
    * Each field is a `Value`
    * Implements `ToString`, `With<Field>`
    * Implicit conversions to/from tuples 
    * Fields `Default`, `Zero`, `One`, `MinValue`, `MaxValue`