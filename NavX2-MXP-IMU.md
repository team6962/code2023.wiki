# Documentation
- [Docs](https://pdocs.kauailabs.com/navx-mxp/wp-content/uploads/2020/09/navx2-mxp_robotics_navigation_sensor_user_guide-8.pdf).

# Power
- Needs to use USB power via Mini-USB to USB-A as backup in case of RoboRIO brownouts.

# Mounting
- Needs to be mounted ridigly (metal) to the chassis rather than something flexible (polycarb) so properly pick up motion.
- Needs to be mounted as close to the center of the robot as possible.
- Needs to be mounted horizontally, pointed up. 
- Ensure the rotation is correct (`navX2 mxp` logo in "back left" quadrant relative to robot, little compass symbol with N pointed foward to front of robot)
- If necessary, can be adjusted via `OmniMount` (see Docs).

# Interface
- Use the `SPI` interface! It operates at <1ms of latency and supports 2Mbps (megabits per second) data rate (see Docs).
  - The `I2C` interface, by contrast, is ~10ms and supports 400kbps (kilobits per second). :(
  - Sample code: `ahrs = new AHRS(SPI.Port.kMXP);`

# Calibration
- Seems to be very important, need to do more research.


# Testing
- RESET button performs self-tests and emits LED responses (see [Factory Test](https://www.kauailabs.com/support/navx-mxp/kb/faq.php?id=50))
- [NavXUI](https://pdocs.kauailabs.com/navx-mxp/software/navx-mxp-ui/) on Windows can emit visuals and output data.

# Code
- [Sample Java code repository](https://github.com/kauailabs/navxmxp/tree/master/roborio/java)
  - [Java DataMonitor](https://github.com/kauailabs/navxmxp/blob/master/roborio/java/navXMXP_Java_DataMonitor/src/org/usfirst/frc/team2465/robot/Robot.java)