**The complete approach is [currently evaluated again](https://github.com/RaiMan/SikuliX1/issues/429)**

### Background

On newer macOS versions when using the SikuliX IDE or your own application, that internally uses SikuliX features, you might get system popups, that tell you, that something is not allowed.

SikuliX internally uses mouse and keyboard actions and to find images, it has to take screenshots. These features have to be explicitly allowed for an application. The place to do it is in `System Preferences -> Security & Privacy`.

Generally the application running the SikuliX features must be allowed:
- the Terminal app, if you run java from a command line 
- the development app (IntelliJ IDEA, NetNeans, ...), if you run the stuff from there
- a private application, if you have packed the SikuliX features inside an app package (Automator, JarBundler, ...)

**Be aware:**<br>
Currently the **SikuliX IDE cannot be run by double-clicking the jar-file**. If you do so, the critical features will not be allowed and there is no way to allow them. You must run the IDE in one of the above ways, to have a chance to allow the features. It is planned, to have an application `SikulixIDE`.<br>
The same goes for private jar files, you have built containing SikuliX features.

### How to get on the road

**Run from a Terminal window**<br>
At the command prompt use<br>
`java -jar <path-to>/sikulixide....jar <optional parameters>`<br>
to start/use the SikuliX IDE.<br>
You might as well pack this into an executable shell script, that can be run by double-click.<br>
**TODO** You have to allow `Terminal.app` to use the mentioned features

**Run from inside of a development application**<br>
**TODO** You have to allow the dev app `YouNameIt.app` to use the mentioned features

**Build and use a self-created application**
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
