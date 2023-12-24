# Spatial indexes

ArborX provides data structures called spatial indexes which may be used to accelerate searching for objects in space.

Current version of ArborX implements two spatial indexes.

[ArborX::BoundingVolumeHierarchy](ArborX%3A%3ABoundingVolumeHierarchy)

[ArborX::BruteForce](ArborX%3A%3ABruteForce)

## Complexity

| Data structure | Construction | Query |
| -- | -- | -- |
| [BoundingVolumeHierarchy](ArborX%3A%3ABoundingVolumeHierarchy) | *O(N log N)* | *O(M log N)* |
| [BruteForce](ArborX%3A%3ABruteForce) | *O(N)* | *O(M N)* |

## Current support

| Data structure | Spatial queries | Nearest queries |
| -- | -- | -- |
| [BoundingVolumeHierarchy](ArborX%3A%3ABoundingVolumeHierarchy) | :heavy_check_mark: | :heavy_check_mark: |
| [BruteForce](ArborX%3A%3ABruteForce) | :heavy_check_mark: | :x: |
