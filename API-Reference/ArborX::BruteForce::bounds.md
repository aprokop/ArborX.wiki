[`ArborX`](Home) / [Spatial indexes](SpatialIndexes) / [`ArborX::BruteForce`](ArborX%3A%3ABruteForce)

# `ArborX::BruteForce<MemorySpace>::bounds()`
```C++
KOKKOS_FUNCTION bounding_volume_type bounds() const noexcept;
```
Returns the smallest axis-aligned box able to contain all elements stored in the data structure.
## Parameters
(none)
## Return value
The smallest bounding volume that contains all elements stored in the data structure or an invalid bounding volume if the data structure is empty.
## Complexity
Constant.
## See also
