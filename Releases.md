To create a release click on "release" in the header containing commits, branches and collaborators. Then click on "Draft new release" and enter the relevant info and select the relevant branch. 

### Release numbers 
The version system is defined according to the [semantic versioning](https://semver.org/) system. This means the version number is defined as v<MAJOR>.<MINOR>.<PATCH> e.g. v1.5.2 where
* MAJOR is incremented when non-backward compatible functionality is implemented.
* MINOR is incremented when backward compatible functionality is implemented.
* PATCH is incremented when backward compatible bugfixes and small changes are implemented.

If you are creating a release and wish to mark it as "not production ready" e.g. an implementation used during a demo, append the suffix "-alpha" or "-beta" depending on how hacky the code is.

### Software
If you add create a new release this should of course also be reflected in the software. In many cases this means changing the value of a defined string. For anything Qt the main.cpp should use the following: QCoreApplication::setApplicationName(__APP_NAME__). App name should be defined in a .h file and there you should add the new version number before adding your creating the new release.


 