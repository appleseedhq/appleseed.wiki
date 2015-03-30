### Supported

- Standard `diffuse`, `oren_nayar`, `translucent`, `reflection`, `refraction`, `phong` and `microfacet` closures
- appleseed-specific Ashikhmin-Shirley and Disney's principled BRDF closures
- Emission and surfacearea()
- Background (for procedural environments)
- Transparency
- Texture lookups
- Bump mapping
- Object coordinate systems
- Camera coordinate system
- `get_attribute` and `trace` calls
- `dtime` and `dPdtime` globals

### Missing

- NDC and screen coordinate transforms (work in progress)
- `holdout` and `debug` closures are ignored

### Not yet supported by appleseed

- Geometry user data
- Displacement
- Subsurface closures
- Arbitrary AOVs from shadergroups

### Would be nice to have

- Light attenuation shaders
- Named coordinate systems?

### Should work but untested

- Point clouds (using [partio](http://www.disneyanimation.com/technology/partio.html))
- Texture3d (using [Field3D](https://sites.google.com/site/field3d/))
