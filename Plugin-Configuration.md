# World File 

The plugin hooks into Gazebo through any world file


## Physics Plugin

The physics plugin goes anywhere in the ```<world>``` tag
```
<plugin name='hina_physics' filename='libhina_ssi_plugin_physics.so'>
    <col_threads>12</col_threads>
    <sandbox> 
	<width_x>2</width_x>
	<width_y>4</width_y>
	<resolution>0.005</resolution>
	<angle>0.0</angle>
    </sandbox>
    <links>
        <link>link1</link>
        <link>link2</link>
        <link>link3</link>
    </links>
    <params>
        <k_phi> 814000 </k_phi>
        <k_e> 7.8e7 </k_e>
        <c> 3500 </c>
        <phi> 0.55 </phi>
    </params>
</plugin>
```
### Links
You must pre-declare the name of each link that can interact with the physics plugin

### Sandbox
The above is the sandbox configuration. Width and height is in meters while resolution is the (uniform) distance between each vertex in meters. Angle tilts the sandbox in the y-direction and is in radians.

### DEM
You can also add a ```<dem/>``` tag in place of ```<sandbox/>``` to use a DEM. 
```
<dem>
    <file>testdem.gtif</file>
    <upscale_res>0.03</upscale_res> # High resolutions not recommended for DEMs (yet)
</dem>
```

We currently support GeoTiffs, specifically with a raster band (Band 1) for heightmap values. The built in GeoTransform specifies resolution, only
uniform resolutions are supported.

Adding extra bands for better representation of terrain is planned. Specifically using Band 2 for a boolean mask of soil/bedrock and Band 3 for specifying integer classes of soil, whose properties would be defined in a configuration file.

Large scale DEMs are not currently recommended, adaptive LOD and other optimizations for scalable terrain are planned.

## Visual Plugin

The visual plugin, which is not required for soft-soil physics, also goes anywhere in the ```<world>``` tag

```
    <model name='_HINA_VISUAL_ROOT_MODEL'>
      <static>1</static>
      <link name='_HINA_VISUAL_ROOT_LINK'>
        <visual name='visual'>
          <plugin name='hina_visual' filename='libhina_ssi_plugin_visual.so'/>
          <cast_shadows>0</cast_shadows>
          <geometry>
            <plane>
              <normal>0 0 1</normal>
              <size>0.0001 0.0001</size>
            </plane>
          </geometry>
          <material>
            <script>
              <uri>file://media/materials/scripts/gazebo.material</uri>
              <name>Gazebo/Grey</name>
            </script>
          </material>
        </visual>
        <self_collide>0</self_collide>
        <enable_wind>0</enable_wind>
        <kinematic>0</kinematic>
      </link>
    </model>
```

The plugin is embedded into a link out of Gazebo's requirements for visual plugins