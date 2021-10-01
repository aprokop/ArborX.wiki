# Glossary

- **bounding volume**: a closed volume of a specific kind that contains a given
  object. Examples: *Box*, *k-DOP*.
- **BVH**: Bounding Volume Hierarchy, a tree structure on a set of geometric
  objects to accelerate a spatial search. All geometric objects are wrapped in
  bounding volumes that form the leaf nodes of the tree. An alternative to
  *kd*-tree.
- **callback**: a function executed upon encountering a part of the search result.
- **predicate**: an object carrying information about the search task.
  Typically couples a geometric object (that is used to identify close objects)
  with additional data (such as a radius or a number of nearest neighbors).
  A *spatial predicate* returns true or false when acted upon a bounding
  volume. Examples: intersection predicate based on sphere checking
  intersection with a bounding volume, used for radius-based search.
  A *nearest predicate* searches for a given number of nearest neighbors.
- **primitive**: a geometric object that is boundable, *i.e.* that can be
  surrounded by a bounding volume. Examples: triangles, spheres, points, boxes.
