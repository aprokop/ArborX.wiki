# Label naming conventions in ArborX

## View labels

Class member views are labelled `ArborX::ClassName::view_label`. All other views are labelled after the function they are constructed `ArborX::function::view_label`
(if the function is a class member function, it must include the class name, e.g. `ArborX::BVH::BVH::morton_indices`).

## Profiling and parallel region labels

Profiling and parallel regions are labelled after the function they are in as `ArborX::function::region_label` (if the function is a class member function, it must include the class name).
