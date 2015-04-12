# Developing with Open Mika

## Using Mika to run projects in an IDE

By default Mika is built with the following file layout:
* `bin/`
  * `mika` (the executable)
 * `lib/`
   * `mika/`
     * `wre.jar` (the class libraries)
     * various configuration files etc.
     * `ext/`
       * extension libraries, e.g. microedition-io.jar

This "traditional" layout is very convenient for small Linux systems: you can just unpack the `bin` and `lib` 
directories into `/usr/local` or `/usr` (or even just `/`!) and hey presto, `mika` is on your `PATH` and the remaining files are in a place which seems logical. For test purposes you can install the `bin` and `lib` 
directories under your home directory, so long as the two directories are side-by-side Mika will be able to find its class libraries.

When developing Java code which will be executed on Mika it is a really good idea to use the Mika libraries at compile time (so you will see immediately if you try to step outside Mika's profile) and at execution time when running tests.  You can do this by registering Mika with your IDE as an "Alternative JRE"; however the IDE will then expect Mika to have the same layout as an Oracle JRE, which is a little different.  Under the `java-blah-blah/jre` directory the Oracle JREs have this structure:
* `bin/`
  * `java` (the executable)
  * other executables
* `lib/`
  * `rt.jar` (the class libraries)
  * various configuration files, libraries etc.
  * `ext/`
    * extension libraries, e.g. icedtea-sound.jar

If `-DLAYOUT=jre` is passed to the ant build task, Mika will be built using this layout and with the necessary changes to file names (`mika` -> `java`, `wre.jar` -> `rt.jar`). This should be enough to persuade your IDE to accept Open Mika for use as an "Alternative JRE" which can be used in a Run Configuration. Tested on Eclipse and IntelliJ, on Eclipse select "Standard VM" in the _Installed JREs -> Add_ dialogue.

**Important Note: This is only applicable to x86 linux machines. It will not work on Windows systems! **

If you get a java.lang.ClassFormatError when trying to run your project in Mika, you probably need to set the project compiler compliance level (Eclipse: _Preferences -> Java -> Compiler_) or project language level (IntelliJ: _Project settings -> Project_) to 1.4.



