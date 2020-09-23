# Label naming conventions in ArborX

The approach presented below is not a strict requirement, merely a rule of thumb. Some parts are flexible, like using domain area instead of a function name for standalone functions associated with sorting.

## View labels

Class member views are labeled `ArborX::ClassName::view_label`. All other views are labeled after the function they are constructed `ArborX::function::view_label`
(if the function is a class member function, it must include the class name, e.g. `ArborX::BVH::BVH::morton_indices`).

## Profiling and parallel region labels

Profiling and parallel regions are labeled after the function they are in as `ArborX::function::region_label` (if the function is a class member function, it must include the class name).
