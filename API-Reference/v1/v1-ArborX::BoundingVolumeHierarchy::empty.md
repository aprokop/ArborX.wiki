[`ArborX`](Home) / [Spatial indexes](SpatialIndexes) / [`ArborX::BVH`](v1-ArborX%3A%3ABoundingVolumeHierarchy)

# `ArborX::BVH<MemorySpace>::empty()`
```C++
KOKKOS_FUNCTION bool empty() const noexcept;
```
Checks if the tree has no leaves.
## Parameters
(none)
## Return value
`true` if the tree is empty, `false` otherwise.
## Complexity
Constant.
## See also
[`size`](v1-ArborX%3A%3ABoundingVolumeHierarchy%3A%3Asize)
: returns the number of leaves.
