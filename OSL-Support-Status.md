![](http://opensource.imageworks.com/images/large/osl.jpg)

### Supported

- Diffuse, translucent, reflection, refraction and microfacet reflection standard closures
- oren_nayar, ashikhmin_shirley and disney appleseed specific closures
- Texture lookups
- Transparency
- Object coordinate systems and instancing (when not using **hierarchical** instancing)
- `get_attribute` calls (work-in-progress)
- `trace` calls

### Should work but untested

- Point clouds (using partio)

### Missing

- Camera, NDC and screen coordinate transforms
- Emission
- Support for standard OSL microfacet refraction closures is work-in-progress
- Background closure, for IBL, is ignored right now. It shouldn't be too difficult to add
- Holdout and debug closure are ignored (we need some refactors to support it)

### Not yet supported by appleseed

- `ShaderGlobal` members that depend on ray differentials are set to 0 (we don't have ray differentials in appleseed yet)
- `get_user_data` (appleseed does not have geometry user data, yet)
- Bump mapping (requires ray differentials)
- Displacement
- Subsurface scattering
- Arbitrary AOVs from shadergroups

### Would be nice to have

- Named coordinate systems
- More closures
