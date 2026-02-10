[`ArborX`](Home) / [Geometries](Geometries) / [`ArborX::Box`](Geometries%3A%3ABox)

# `ArborX::Box<DIM, Coordinate>::maxCorner()`
```C++
KOKKOS_FUNCTION
constexpr auto &maxCorner(); // (1)

KOKKOS_FUNCTION
constexpr auto const &maxCorner() const; // (2)
```
1) Returns a reference to the maximum corner. This can be used to modify the
maximum corner of the box.
2) Returns a constant reference to the maximum corner.
