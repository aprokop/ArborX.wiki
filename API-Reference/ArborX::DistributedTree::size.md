[`ArborX`](Home) / [Spatial indexes](SpatialIndexes) / [`ArborX::DistributedTree`](ArborX%3A%3ADistributedTree)

# `ArborX::DistributedTree<MemorySpace>::size()`
```C++
KOKKOS_FUNCTION size_type size() const noexcept;
```
Returns the number of leaves in the tree globally.
## Parameters
(none)
## Return value
The number of leaves in the tree globally.
## Complexity
Constant.
## See also
[`empty`](ArborX%3A%3ADistributedTree%3A%3Aempty)
: checks whether the tree is empty.  
[`bounds`](ArborX%3A%3ADistributedTree%3A%3Abounds)
: returns the bounding volume that contains all leaves.
