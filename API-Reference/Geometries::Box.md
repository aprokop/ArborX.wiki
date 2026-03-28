[`ArborX`](Home) / [`Geometries`](Geometries)

# `ArborX::Box`
Defined in header [`<ArborX_Box.hpp>`](https://github.com/arborx/ArborX/blob/master/src/geometry/ArborX_Box.hpp)
```C++
template <int DIM, class Coordinate = float>
struct Box;
```

The class template `ArborX::Box` defines a multi-dimensional axis-aligned box.

## Template parameter
`DIM`
: dimension of the box

`Coordinate`
: type of vertex coordinates: float or double

## Member types
None

## Member functions
| | |
|-|-|
|[`(constructor)`](Geometries%3A%3ABox%3A%3ABox)| constructs the box |
|[`minCorner`](Geometries%3A%3ABox%3A%3AminCorner) | returns the minimum (bottom left) corner |
|[`maxCorner`](Geometries%3A%3ABox%3A%3AmaxCorner) | returns the maximum (top right) corner |
