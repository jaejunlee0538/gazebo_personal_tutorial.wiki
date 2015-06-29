## Gazebo

```
$ export GAZEBO_MODEL_PATH=$PATH/TO/YOUR/MODELS
$ export GAZEBO_PLUGIN_PATH=$PATH/TO/YOUR/PLUGINS
```

## ROS

#### Using `spawn_model` node
```shell
$ rosrun gazebo_ros spawn_model -file my_robot.urdf -urdf -x 0 -y 0 -z 0 -model my_robot_name
```

#### Adding your model into world file

You have to set an environment variable to include your own model into model database.
```shell
$ export GAZEBO_MODEL_PATH=$PATH/TO/YOUR/MODELS
```
Then you can easily add your model to the world file. 
```xml
<sdf version="1.4">
  <world name="world">
    <!----ground_plane, sun---->
    <include>
       <uri>model://MYROBOT</uri>
    </include>
  </world>
</sdf>
```
