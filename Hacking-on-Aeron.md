### Working in Eclipse

The Aeron project has set up the gradle build such that it is able to generate the appropriate eclipse project configuration files.  To get up and running in Eclipse you need to do the following

1. Install the latest JDK 8 from Oracle.
1. Install the [JDT 8 Beta](https://wiki.eclipse.org/JDT/Eclipse_Java_8_Support_(BETA)) for Eclipse Kepler
1. Create a new JDK configuration within Eclipse pointing the freshing installed JDK8.  Make sure that you give this JDK the name 'JDK1.8'.
1. Clone the Aeron project.
1. Run ./gradlew eclipse.
1. From Eclipse go to 'Import' -> 'Import Existing Projects into Workspace'.  Select the directory contain the cloned Aeron project.  Ensure that you check the 'Search for nested projects' option.  Click Finish.

You should now have 5 new projects within Eclipse:

* Aeron
* aeron-core
* aeron-example
* aeron-iodriver
* aeron-util