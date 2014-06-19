### Entity Path

The path of an entity is obtained by concatenating the names of all its parents, starting from the scene (whose name is always `scene`) and traversing the hierarchy until the entity itself is reached. Entity names are separated by `/` characters.

For instance, a sub-assembly `wheel` inside an assembly `truck` will have the following path: `scene/truck/wheel`.

### Normalized Device Coordinates (NDC)

Normalized Device Coordinates are the set of points in [0,1)^2.