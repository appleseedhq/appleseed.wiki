![](http://opensource.imageworks.com/images/large/osl.jpg)

### Missing

- There's a tricky bug when using transformations to object coordinate systems with hierarchical instancing
- Camera, NDC and screen coordinate transforms
- Emission
- Support for standard OSL microfacet closures is work-in-progress
- Background closure, for IBL, is ignored right now, but it shouldn't be too difficult to add
- `get_attribute` and `get_user_data` (easy)
- Trace and `get_message` calls (easy)
- Holdout and debug closure are ignored (we need some refactors to support it)
- Bump and normal maps (easy)

### Missing and not yet supported by appleseed

- `ShaderGlobal` members that depend on ray differentials are set to 0 (we don't have ray differentials in appleseed yet)
- Displacement
- Subsurface scattering
