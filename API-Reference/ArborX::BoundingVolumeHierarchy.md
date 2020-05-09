# `ArborX::BVH`
Defined in header [`<ArborX_LinearBVH.hpp>`](https://github.com/arborx/ArborX/blob/master/src/ArborX_LinearBVH.hpp)
```C++
template <typename MemorySpace>
class BoundingVolumeHierarchy;
```

The class template `ArborX::BoundingVolumeHierarchy` is a tree data structure that can be used to accelerate the search for geometrical objects in space.

ArborX defines the `ArborX::BVH` alias template for convenience.
```C++
template <typename MemorySpace>
using BVH = BoundingVolumeHierarchy<MemorySpace>;
```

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
[`(constructor)`](ArborX%3a%3aBoundingVolumeHierarchy%3a%3aBoundingVolumeHierarchy)
: constructs the tree data structure.

[`size`](ArborX%3a%3aBoundingVolumeHierarchy%3a%3asize)
: returns the number of leaves stored in the tree.

[`empty`](ArborX%3a%3aBoundingVolumeHierarchy%3a%3aempty)
: checks whether the tree has no leaves.

[`bounds`](ArborX%3a%3aBoundingVolumeHierarchy%3a%3abounds)
: returns a bounding volume able to contain all leaves stored in the tree.

[`query`](ArborX%3a%3aBoundingVolumeHierarchy%3a%3aquery)
: finds all leaves that satisfy given predicates, e.g. nearest to a point or intersecting with a box or a sphere.
