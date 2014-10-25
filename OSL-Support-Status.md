![](http://opensource.imageworks.com/images/large/osl.jpg)

### Supported

- Standard `diffuse`, `oren_nayar`, `translucent`, `reflection`, `refraction` and `microfacet` closures
- appleseed-specific Ashikhmin-Shirley and Disney's principled BRDF closures
- Emission
- Texture lookups
- Transparency
- Object coordinate systems
- Camera coordinate system
- `get_attribute` and `trace` calls
- `dtime` and `dPdtime` globals

### Missing

- NDC and screen coordinate transforms (work in progress)
- Bump mapping (requires ray differentials)
- The background closure is ignored right now
- Holdout and debug closures are ignored
- Add OSL scenes to the test suite

### Not yet supported by appleseed

- `ShaderGlobal` members that depend on ray differentials are set to 0 (we don't have ray differentials in appleseed yet)
- Geometry user data
- Displacement
- Subsurface scattering
- Arbitrary AOVs from shadergroups

### Would be nice to have

- Light attenuation shaders
- Named coordinate systems
- More closures

### Should work but untested

- Point clouds (using [partio](http://www.disneyanimation.com/technology/partio.html))
- Texture3d (using [Field3D](https://sites.google.com/site/field3d/))
