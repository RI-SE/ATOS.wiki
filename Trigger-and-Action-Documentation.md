The following page contains information on how to configure the Trigger and Action configuration file for Maestro.


### Example T&A Configuration File
The snippet below consists of the content from the configuration file which were used in a live T&A demo.
<br>
<br>
`#trigger_ip;trigger_index;trigger_type[parameter];action_type[parameter];action[parameter];`
`10.130.22.6;BRAKE[PRESSED];0.0.0.0;INFRASTRUCTURE[DENM_BRAKE_WARNING];`
`10.130.22.6;BRAKE[PRESSED];10.130.22.6;MISC_DIGITAL_OUTPUT[ENABLE];`


It may be hard to read in strict text-form but the file is structured such as the table shown below:

|  Trigger-IP | Trigger-Type[PARAM] |  Action-IP  |         Action-Type[PARAM]         |
|:-----------:|:-------------------:|:-----------:|:----------------------------------:|
| 10.130.22.6 |    BRAKE[PRESSED]   |   0.0.0.0   | INFRASTRUCTURE[DENM_BRAKE_WARNING] |
| 10.130.22.6 |    BRAKE[PRESSED]   | 10.130.22.6 |     MISC_DIGITAL_OUTPUT[ENABLE]    |

The **first** row of this document describes the structure the server requires the content to follow. Also note that each parameter is separated by a semi-colon.

#### Trigger-IP
The Trigger IP should contain the hostname of the object that is supposed to activate a trigger when something specified has happened.

#### Trigger-Type[PARAM]
The trigger type should be the type of trigger you want to activate the action. The Trigger-type is directly followed by the parameters for the type, contained in square brackets. In the above example we want to trigger by pressing the brakes on the selected object.

#### Action-IP
The hostname for the object that you want to perform a specified action.

#### Action-Type[PARAM]
This follows the same rules as the Trigger-Type but using Action-Types instead. 

More details about the different field can be found in the ISO-Specification [here](#).