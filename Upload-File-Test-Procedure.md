#  Test Procedure

This instruction is a first draft of a testing procedure. Tests in this document are not considered as acceptance test for software, but rather a living document containing possible test procedures for testing different functionalities.

## Setup

When testing a new pull-request to any branch in any repository, the following programs should be used:

* `VirtualObject` - A virtual test object
* `GUC` - Also known as the Graphical User Control, which is controlling the server
* `Maestro` - The server

If `Maestro` is the program being tested, the `dev` branch should be used for `Maestro-Tools`.  If a program in `Maestro-Tools` is being tested, `Maestro` should be put in `dev` branch.

Make sure that you have built all of the softwares before testing. Then run all of the mentioned programs.

## Normal Test

Assuming you have started all of the programs, perform the actions bellow. If the bellow steps can be performed with the expected results, this test is passed.

| Step | Action | Description | Expected Response |
|------|------|------|------|
| 1  | Connect to the server.  | In the `GUC`-window, type the IP-address of the server and hit connect. | Once connected, the connect screen will disappear and the operating view will be visible. |
| 2 | Load one trajectory file.| Click `Load File` and select a desired trajectory. Trajectories can be found in `Maestro/traj/`. The default trajectory is called `GarageplanYtterring.traj` | The list at the bottom of the screen will be populated with a single element. |
| 3 | Set the IP address of the object. | In the textbox in the loaded object, type the IP-address assigned to the computer running the `VirtualObject` program. Then press enter. | The textbox should contain the set IP and the color of the text should be green. |
| 4 | Upload trajectory files.| Press the `Upload` button in the `GUC` interface.| The progress bar beneath the `Upload` button turns green. |
| 5 | Initialize the server | Press the `INIT` button. | After a short while, the `IITIALIZED` led should be lit in the OCS panel. |
| 6 | Connect to all objects. | Press the `Connect` button. | The server will now try to connect to all objects on the specified IP-addresses. Once it has completed, the led `CONNECTED` will be lit. A yellow light on all of the objects in the list will be flashing to display that messages are being received from the objects.
| 7 | Arm the scenario. | Press the `ARM` button. |  The `ARMED` led is lit to indicate that all objects are armed and ready to start. The led on the object is flashing with a red light. | 
| 8 | Start the scenario. | Press the `START` button. | The test starts, lighting the `RUNNING` led. |
| 9 | Abort the scenario. | Press the `ABORT` button. | The led for `CONNECTED` is lit. |
| 10 | Reset the system. | Press the `RESET` button. | The led for `IDLE` is lit. |
