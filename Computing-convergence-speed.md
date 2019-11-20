**This page is a wip.**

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

The reference image must be converged (noise free) for your results to be correct/

In `progressive_frame_renderer`:
- `performance_statistics ` : `true` or `false`
- `luminance_statistics` : `true` or `false`

In `frame`:
- `reference_image` : plot RMS