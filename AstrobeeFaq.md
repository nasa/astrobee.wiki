# Simulation

## Localization manager produces the following error

`[ERROR] [...] : (ros.Astrobee./localization_manager) Could not toggle localization pipeline: ml`

If the localization manager cannot switch to the Mapped Landmarks (`ml`) localization pipeline, Astrobee cannot localize.

Potential causes:
1. When no registration or feature messages are being produced by one of the nav_cam plugins, which is usually because either:
  1. The nav_cam URDF has been commented out in the ’simulation/astrobee_description/urdf/astrobee.urdf.xacro’ or the plugin has been commented out in ’simulation/astrobee_description/urdf/sensor_nav_cam.xacro’.
  1. Correct graphics drivers are not installed, which means that Gazebo is not successfully producing raytraced images of the world, and the sensor plugin callback is not called / producing registration and feature messages. You can type 'rosrun  image_view image_view image:=/hw/cam_nav’ to test that that images are being produced.
1. When the EKF has not stabilized, which is usually due to the bias being incorrect.
1. On conditions of extraordinarily high load, where the initialization of the pipeline is blocked by another process.

I