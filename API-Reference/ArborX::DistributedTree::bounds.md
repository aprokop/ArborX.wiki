[`ArborX`](Home) / [Spatial indexes](SpatialIndexes) / [`ArborX::DistributedTree`](ArborX%3A%3ADistributedTree)

# `ArborX::DistributedTree<MemorySpace>::bounds()`
```C++
KOKKOS_FUNCTION bounding_volume_type bounds() const noexcept;
```
Returns the smallest axis-aligned box able to contain all leaves stored in the tree globally.
## Parameters
(none)
## Return value
The smallest bounding volume that contains all leaves stored in the tree globally or an invalid bounding volume if the tree is empty.
## Complexity
Constant.
## See also
