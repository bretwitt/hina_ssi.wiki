## World File 

The plugin hooks into Gazebo through any world file

The physics plugin goes anywhere in the ```<world>``` tag
```
    <plugin name='hina_physics' filename='libhina_ssi_plugin_physics.so'>
	<width_x>250</width_x>
        <width_y>50</width_y>
        <scale>0.05</scale>
	<angle>0</angle>
	<links>
	    <link>wheel</link>
	</links>
    </plugin>
```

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
```

The plugin is embedded into a link out of Gazebo's requirements for visual plugins