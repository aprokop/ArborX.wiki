# Spatial indexes

ArborX provides data structures called spatial indexes which may be used to accelerate searching for objects in space.

Current version of ArborX implements two local and one distributed spatial indexes.

[ArborX::BoundingVolumeHierarchy](ArborX%3A%3ABoundingVolumeHierarchy)

[ArborX::BruteForce](ArborX%3A%3ABruteForce)

[ArborX::DistributedTree](ArborX%3A%3ADistributedTree)

> [!Note]
> ArborX 2.0 broke backwards compatibility. For API1 used in ArborX 1.x, see
> [ArborX::BoundingVolumeHierarchy (v1)](v1/ArborX%3A%3ABoundingVolumeHierarchy)
> [ArborX::BruteForce (v2)](v1/ArborX%3A%3ABruteForce)
> Also, see [API2 Migration Guide](MigrationGuide)

[[ArborX::DistributedTree]]

## Complexity

| Data structure | Construction | Query |
| -- | -- | -- |
| [BoundingVolumeHierarchy](ArborX%3A%3ABoundingVolumeHierarchy) | *O(N log N)* | *O(M log N)* |
| [BruteForce](ArborX%3A%3ABruteForce) | *O(N)* | *O(M N)* |
| [DistributedTree](ArborX%3A%3ADistributedTree) | *O(N log N)* | *O(M log N)* |

## Current support

| Data structure | Spatial queries | Nearest queries |
| -- | -- | -- |
| [BoundingVolumeHierarchy](ArborX%3A%3ABoundingVolumeHierarchy) | :heavy_check_mark: | :heavy_check_mark: |
| [BruteForce](ArborX%3A%3ABruteForce) | :heavy_check_mark: | :heavy_check_mark: |
| [DistributedTree](ArborX%3A%3ADistributedTree) | :heavy_check_mark: | :heavy_check_mark: |
