# Version 4.0.2

## Line drawing may produce incorrect results when multiple View Layers are created.

There is a problem when selecting "Copy Settings" instead of "New" to add View Layers. The cause is that the add-on attempts to write the line drawing results from multiple View Layers into a single image when "Copy Settings" is selected. We are considering addressing this problem in an upcoming update, but in the meantime, the problem can be avoided by pasting the script below into Blender's text editor and executing the script.

```
import bpy

images = set()

def correct(object):
    image = object.main
    if image:
        if image in images:
            object.main = bpy.data.images.new("pcl4tmp", width=8, height=8, alpha=True)
        else:
            images.add(image)

for scene in bpy.data.scenes:
    for view_layer in scene.view_layers:
        correct(view_layer.pencil4_line_outputs.output)
        for render_element in view_layer.pencil4_line_outputs.render_elements:
            correct(render_element.output)
```