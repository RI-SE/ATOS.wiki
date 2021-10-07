# Back To Start

The Back To Start functionality is based on the BackToStart Maestro-module which can run alongside other modules on the Maestro server.

## Activation
To activate Back To Start in Maestro, follow these steps:

1. Build Maestro without Relative Kinematics <br>
`cd <MaestroDir>/build` <br>
`cmake .. -DWITH_RELATIVE_KINEMATICS=FALSE` <br>
`make`

2. Start Maestro Core with an extra message queue <br>
`<MaestroDIR>/build/bin/Core -m 1`

3. Start the BackToStart module <br>
`<MaestriDIR>/build/bin/BackToStart`

## Usage

### Basis
In order for the current version of the BTS-feature to work, there following criteria must be met:
* There must be at least one trajectory in the .maestro/trajectory folder
* The position and heading of each object must coincide with the position and heading stated in the last point. The margin of error is 1m positional difference and 1 degree to the heading.
* The objects must be in connected state.


To trigger the back to start event in Maestro, you need to send a REMOTE_CONTROL_MANOEVRE MSCP-message to Maestro. This will trigger the function in the BackToStart-module that will generate BTS-trajectories. 

### How to use with the GUC

1. Load and run a scenario. More info on how to do this can be found [here](#).

2. Make sure that the OCS is in "connected" state and that the test object is at the end of its trajectory. <br>
![](https://i.ibb.co/Z6hF1sb/image.png)

3. Press "RemoteControl On" and then press "Back To Start" <br>
![](https://i.ibb.co/yBKR2cB/image.png)

4. Verify that the trajectories looks good and choose whether to use them or discard them.  <br>
![](https://i.ibb.co/KDzdQQP/image-psd-2.png)

5. Run the newly loaded scenario by initialising, connecting, Arming, and starting in the normal fashion. Once the scenario is done, your objects should be all back in place.