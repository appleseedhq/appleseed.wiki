![](http://opensource.imageworks.com/images/large/osl.jpg)

### Missing

- There's a tricky bug when using transformations to object coordinate systems with hierarchical instancing (Simple instancing, as used in other renderers, works)
- Camera, NDC and screen coordinate transforms
- Emission
- Support for standard OSL microfacet refraction closures is work-in-progress
- Background closure, for IBL, is ignored right now, but it shouldn't be too difficult to add
- `get_attribute` (work-in-progress)
- `trace` and `get_message` calls (work-in-progress)
- Holdout and debug closure are ignored (we need some refactors to support it)

### Not yet supported by appleseed

- `ShaderGlobal` members that depend on ray differentials are set to 0 (we don't have ray differentials in appleseed yet)
- `get_user_data` (appleseed does not have geometry user data, yet)
- Bump mapping (requires ray differentials)
- Displacement
- Subsurface scattering

### Would be nice to have

- Named coordinate systems
