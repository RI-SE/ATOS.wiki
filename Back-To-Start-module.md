# Back To Start# 

The Back To Start functionality is based on the BackToStart module. 

To activate Back To Start in Maestro, follow these steps:

1. Build Maestro without Relative Kinematics <br>
`cd <MaestroDir>/build` <br>
`cmake .. -DWITH_RELATIVE_KINEMATICS=FALSE` <br>
`make`

2. Start Maestro Core with an extra message queue <br>
`<MaestroDIR>/build/bin/Core -m 1`

3. Start the BackToStart module <br>
`<MaestriDIR>/build/bin/BackToStart`