To create a release click on "release" in the header containing commits, branches and collaborators. Then click on "Draft new release" and enter the relevant info and select the relevant branch. 

### Release numbers 
The version system is defined as follows: \<master\>.\<dev\>.\<iteration\>. 
At the time of writing we have not released anything from master, but have made one development release from dev. This gives us release 0.1.0, aka "Drottning Kristina"

An X is added to the end "0.1.x" to indicate that you have added functionality to dev that is not yet subject to a release.  

### Software
If you add create a new release this should of course also be reflected in the software. For anything Qt the main.cpp should use the following: QCoreApplication::setApplicationName(__APP_NAME__). App name should be defined in a .h file and there you should add the new version number before adding your creating the new release.   

For Maestro this is defined in a text file "version.txt" which should also be updated if the server gets a new release. 


 