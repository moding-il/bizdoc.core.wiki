Represent a value or combination of values.

Methods

| Name | Usage
| -- | --
| Contains(Axis) |
| Join(Axis) |
| Negate()
| Unwrap(params chars[])
| Equals(Axis)
| Combine(params Axis[]) | Static
| Parse(expression) | Static
| FromValue(value) | Static
| FromRange(start, end) | Static
| FromArray(params value[]) | Static
| GetEnumerator() | IEnumerable of AxisEntry
| IsInclusive
| IsEmpty

To create an axis expression of range 1-3, but not 2, use:

```c#
var range = Axis.Combine(Axis.FromRange(1, 3), 
    Axis.FromValue(2).Negate());
```
