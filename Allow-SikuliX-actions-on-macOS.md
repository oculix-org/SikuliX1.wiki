### Background

On newer macOS versions when using the SikuliX IDE or your own application, that internally uses SikuliX features, you might get system popups, that tell you, that something is not allowed.

SikuliX internally uses mouse and keyboard actions and to find images, it has to take screenshots. These features have to be explicitly allowed for an application. The place to do it is in `System Preferences -> Security & Privacy`.

Generally the application running the SikuliX features must be allowed:
- the Terminal app, if you run java from a command line 
- the development app (IntelliJ IDEA, NetNeans, ...), if you run the stuff from there
- a private application, if you have packed the SikuliX features somehow inside an app package (Automator, JarBundler, ...)

**Be aware:**<br>
Currently the **SikuliX IDE cannot be run by double-clicking the jar-file**. If you do so, the critical features will not be allowed and there is no way to allow them. You must run the IDE in one of the above ways, to have a chance to allow the features. It is planned, to have an application `SikulixIDE`.<br>
The same goes for private jar files, you have built containing SikuliX features.

### How to get on the road

**Run from a Terminal window**<br>
At the command prompt use `java -jar <path-to>/sikulixide....jar <optional parameters>` to start/use the SikuliX IDE.

***
... the `System Preferences`

![](https://github.com/RaiMan/SikuliX-Docs/blob/master/src/main/resources/docs/source/_images/SysPref-SecPriv-1.png)

... and the tab `Privacy` at `Security & Privacy`

![](https://github.com/RaiMan/SikuliX-Docs/blob/master/src/main/resources/docs/source/_images/SysPref-SecPriv-2.png)

![](https://github.com/RaiMan/SikuliX-Docs/blob/master/src/main/resources/docs/source/_images/SysPref-SecPriv-5.png)