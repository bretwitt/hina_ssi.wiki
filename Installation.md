

# Building the plugin

### Dependencies

Requires [GDAL](https://gdal.org/) and [libInterpolate](https://github.com/CD3/libInterpolate)

GDAL can be installed through the Conda route, and libInterpolate through their build/installation recommendation

### Build Script

A build script is provided for CMake 3.16 and above
```
chmod +x build.sh 
./build.sh 
```

The plugins will be in the `build/src/hina_ssi_physics` and `build/src/hina_ssi_visual` directories as a shared object (.so) file

# Gazebo Resources 
For Gazebo to look in this directory, you can append to your ~/.bashrc

```
export GAZEBO_PLUGIN_PATH=$GAZEBO_PLUGIN_PATH:PATH/TO/REPO/build/src/hina_ssi_physics:PATH/TO/REPO/build/src/hina_ssi_visual
```

The plugin also uses custom OGRE materials, for Gazebo to find them append to your ~/.bashrc
```
export GAZEBO_RESOURCE_PATH=$GAZEBO_RESOURCE_PATH:PATH/TO/REPO/gz_hina/media/materials:PATH/TO/REPO/gz_hina/media/texture
```
