The following page contains information on how to configure the Trigger and Action configuration file for Maestro.

The snippet below consists of the content from the configuration file which were used in a live T&A demo.


`
#trigger_ip;trigger_index;trigger_type[parameter];action_type[parameter];action[parameter];
10.130.22.6;BRAKE[PRESSED];0.0.0.0;INFRASTRUCTURE[DENM_BRAKE_WARNING];
10.130.22.6;BRAKE[PRESSED];10.130.22.6;MISC_DIGITAL_OUTPUT[ENABLE];
`

The first row of this document describes the property of each parameter. Each parameter is separated by a semi-colon.
In this example, the first column describes the IP-address of the trigger object. 