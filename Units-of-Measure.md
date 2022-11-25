# Units of Measure

Plato provides a number of types in the standard library for working with Units. These types are defined here:
[math.types.plato.cs](https://github.com/cdiggins/plato/blob/main/PlatoStandardLibrary/math.types.plato.cs). 
Any class that is provided a `[Measure]` attribute is given a number of auto-generated functions. 
Here is an example of the `Angle` class.

```csharp
[StructLayout(LayoutKind.Sequential, Pack = 1)]
public partial struct Angle
{
    public Angle(double radians) => (Radians) = (radians);
    public static Angle Create(double radians) => new Angle(radians);
    public const string Units = nameof(Radians);
    public double Radians { get; }
    public static implicit operator Angle(double value) => new Angle(value);
    public static implicit operator double(Angle value) => value.Radians;
    public override string ToString() => $"{{ \"Radians\" : { Radians } }}";
    public override bool Equals(object other) => other is Angle typedOther && this == typedOther;
    public override int GetHashCode() => (Radians).GetHashCode();
    public static readonly Angle Default = default;
    public static Angle Zero = new Angle(Default.Radians.Zero());
    public static Angle One = new Angle(Default.Radians.One());
    public static Angle MinValue = new Angle(Default.Radians.MinValue());
    public static Angle MaxValue = new Angle(Default.Radians.MaxValue());
    public static bool operator ==(Angle a, Angle b) => (a.Radians == b.Radians);
    public static bool operator !=(Angle a, Angle b) => (a.Radians != b.Radians);
    public Angle WithRadians(double value) => new Angle(value);
    public static Angle operator +(Angle a, Angle b) => new Angle(a.Radians + b.Radians);
    public static Angle operator +(double a, Angle b) => new Angle(a + b.Radians);
    public static Angle operator +(Angle a, double b) => new Angle(a.Radians + b);
    public static Angle operator -(Angle a, Angle b) => new Angle(a.Radians - b.Radians);
    public static Angle operator -(double a, Angle b) => new Angle(a - b.Radians);
    public static Angle operator -(Angle a, double b) => new Angle(a.Radians - b);
    public static Angle operator *(Angle a, double  b) => new Angle(a.Radians * b);
    public static Angle operator *(double  a, Angle b) => new Angle(a * b.Radians);
    public static Angle operator /(Angle a, double  b) => new Angle(a.Radians / b);
    public static Angle operator /(double  a, Angle b) => new Angle(a / b.Radians);
    public static Angle operator %(Angle a, double  b) => new Angle(a.Radians % b);
    public static Angle operator %(double  a, Angle b) => new Angle(a % b.Radians);
    public static Angle operator -(Angle a) => new Angle(- a.Radians);
    public static bool operator <(Angle a, Angle b) => a.Radians < b.Radians;
    public static bool operator <=(Angle a, Angle b) => a.Radians <= b.Radians;
    public static bool operator >(Angle a, Angle b) => a.Radians > b.Radians;
    public static bool operator >=(Angle a, Angle b) => a.Radians >= b.Radians;
    public int CompareTo(Angle other) => this < other ? -1 : this > other ? 1 : 0;
}
```

```csharp
[Test]
    public static void AngleDemo()
    {
        var angle = 1.Turns() / 4;
        Console.WriteLine($"{angle}");

        var degrees = angle.Degrees;
        Console.WriteLine($"Angle is {degrees:n2} degrees");

        var sin = angle.Sin();
        Console.WriteLine($"Sin(angle) = {sin}");
    }
```

The output is:

```
{ "Radians" : 1.5707963267948966 }
Angle is 90.00 degrees
Sin(angle) = 1
```
