[`ArborX`](Home) / [Spatial indexes](SpatialIndexes)

# `ArborX::BruteForce`
Defined in header [`<ArborX_BruteForce.hpp>`](https://github.com/arborx/ArborX/blob/master/src/ArborX_BruteForce.hpp)
```C++
template <typename MemorySpace>
class BruteForce;
```

The class template `ArborX::BruteForce` is a data structure that can be used to search for geometrical objects in space.  When performing queries, it checks all primitives against all predicates.

## Template parameter
`MemorySpace`
: A valid Kokkos memory space.

## Member types
Member type | Definition
--- | ---
`memory_space` | `MemorySpace`
`size_type` | `MemorySpace::size_type`
`bounding_volume_type` | `ArborX::Box`

## Member functions
| | |
|-|-|
|[`(constructor)`](ArborX%3A%3ABruteForce%3A%3ABruteForce)|constructs the data structure|
|[`size`](ArborX%3A%3ABruteForce%3A%3Asize)|returns the number of elements stored in the data structure|
|[`empty`](ArborX%3A%3ABruteForce%3A%3Aempty)|checks whether the data structure has no elements|
|[`bounds`](ArborX%3A%3ABruteForce%3A%3Abounds)|returns a bounding volume able to contain all elements stored in the data structure|
|[`query`](ArborX%3A%3ABruteForce%3A%3Aquery)|finds all elements that satisfy given predicates, e.g. nearest to a point or intersecting with a box or a sphere|
