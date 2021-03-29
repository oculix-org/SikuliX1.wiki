**Be aware:** The behavior is slightly different between using Java 8 and using Java 9+

**Recommendation:** Use Java 11 from [AdoptOpenJDK](https://adoptopenjdk.net)

### Background

On newer macOS versions when using the SikuliX IDE or your own application, that internally uses SikuliX features, you might get system popups, that tell you, that something is not allowed.

SikuliX internally uses mouse and keyboard actions and to find images, it has to take screenshots. These features have to be explicitly allowed for an application. The place to do it is in `System Preferences -> Security & Privacy`.

Generally the application running the SikuliX features must be allowed for:
- Java 8: the java executable running from a Terminal window
- Java 9+: (recommended Java 11) the Terminal app running Java/SikuliX from a Terminal window 
- the development app (IntelliJ IDEA, NetNeans, ...), if you run the stuff from there
- a private application, if you have packed the SikuliX features inside an app package (Automator, JarBundler, ...)

**Be aware:**<br>
Currently the **SikuliX IDE cannot be run by double-clicking the jar-file**. If you do so, the critical features will not be allowed and there is no way to allow them. You must run the IDE in one of the above ways, to have a chance to allow the features. It is planned, to have an application `SikulixIDE`.<br>
The same goes for private jar files, you have built containing SikuliX features.

### How to get on the road running SikuliX from a Terminal window
At the command prompt use<br>
`java -jar <path-to>/sikulixide....jar <optional parameters>`<br>
to start/use the SikuliX IDE.<br>
You might as well pack this into an executable shell script, that can be run by double-click.

**TODO** Java 11: You have to allow `Terminal.app` to use the mentioned features<br>
**TODO** Java 8: You have to allow `the java executable` to use the mentioned features

**These are the steps to get a clean situation**

- in any case stop the Terminal app completely (Quit!)

- when you want to run the SikuliX IDE from a Terminal using Java 8
  - first in SysPrefs remove all entries with the name java (using - button)
  - then use the + button to add java again: in the file dialog navigate to the respective java executable (..../bin/java)

- when you want to run the SikuliX IDE from a Terminal using Java 11+
  - first in SysPrefs remove the entry with the name Terminal (using - button)
  - then use the + button to add Terminal again: in the file dialog navigate to the Terminal.app

- Then do this in both cases
  - do the above steps for Accessibility and Screenrecording
  - start a Terminal window
  - run the Java command to start the SikuliX IDE

[A discussion about the complete approach](https://github.com/RaiMan/SikuliX1/issues/429)

### When running from inside a development application**<br>
**TODO** You have to allow the dev app `YouNameIt.app` to use the mentioned features

### When building and running a self-created application**
There are tools available to create a macOS application, that then can be used to run the SikuliX IDE.
<br>**Automator** the macOS utility can be used by packing a shell script into an `SikulixIDE.app`.
<br>**[JarBundler](https://github.com/UltraMixer/JarBundler)** is an example for tools targeting more complex app implementations based on Java jars.
<br>**TODO** You have to allow the self-created app `YouNameIt.app` to use the mentioned features

### The macOS popups you get if not allowed

**The left one (Accessibility ...)** you get, when SikuliX starts up (mouse usage is checked internally). After that it takes some seconds until the SikuliX IDE window appears - so be patient. When using the button `Open System Preferences` the active application should already be in the list, but unchecked. So just switch it on. Stop and restart the running application.

**The right one (Screen Recording)** comes up, when you press the screenshot button in the SikulkiX IDE. You will get an empty screen (background only), so simply press `ESC` to get back to the IDE. Now you should allow screen recording. Stop and restart the running application.
<br>**Be aware:** You have to do this in any case, since otherwise the SikuliX find operations will not work and will not trigger the popup.

![](https://github.com/RaiMan/SikuliX-Docs/blob/master/src/main/resources/docs/source/_images/SysPref-SecPriv-5.png)
***
... the `System Preferences`

![](https://github.com/RaiMan/SikuliX-Docs/blob/master/src/main/resources/docs/source/_images/SysPref-SecPriv-1.png)

... and the tab `Privacy` at `Security & Privacy`

![](https://github.com/RaiMan/SikuliX-Docs/blob/master/src/main/resources/docs/source/_images/SysPref-SecPriv-2.png)
