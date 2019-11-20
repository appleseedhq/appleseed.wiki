**This page is a wip.**

----------------

You will first need to configure a reference image in your `.appleseed` file. To do so, simply add a `reference_image` parameter in the `frame` block :

```xml
<output>
    <frame name="beauty">
        <parameter name="camera" value="camera" />
        ...
        <parameter name="reference_image" value="converged.exr" />
    </frame>
</output>
```

The reference image must be converged (noise free).

If configured correctly, you should see this debug message when loading the project:
```sh
debug   | loading reference image converged.exr...
```

```xml
<configuration name="interactive" base="base_interactive">
    <parameter name="lighting_engine" value="pt" />
    <parameters name="pt">
        ...
    </parameters>
    <parameters name="progressive_frame_renderer">        
	<parameter name="performance_statistics" value="true" />
	<parameter name="luminance_statistics" value="true" />
    </parameters>
</configuration>
```

```sh
debug   | average luminance 2.913555 (1.132% error), rms deviation 0.467829
```

```sh
debug   | writing ...\rms_deviation.gnuplot...
```