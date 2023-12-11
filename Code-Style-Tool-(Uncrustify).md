Tutorial Versions:
````
- Uncrustify Version 0.77.1
- IntelliJ IDEA Version 2023.3 (Community Edition)
	- Runtime Version: 17.0.9+7-b1087.7 amd64
	- Non-Bundled Plugins:
	- org.jetbrains.uncrustify (0.2)
	- Linux 6.2.0-37-generic
````

The tool used for code style is Uncrustify. This tutorial is based on version 0.77.1.
For the tool to function, a configuration file with the standards is required. The uncrustify.cfg file must be configured in the IDE so that when triggering code indentation, the standards are loaded. This file is located in the root of the project.

**[Configuration file](https://github.com/kielsonzinn/JFreecell/blob/main/uncrustify.cfg)**

To use the tool on Debian-based distributions, such as Ubuntu (Linux), installation must be done through the package manager with the following command:

```bash
sudo apt install uncrustify
```

This manual will illustrate how to configure the tool in the IntelliJ IDE in English:

Go to Settings > Tools > Uncrustify

In Executable, add the path to the tool:

![bin_path_uncrustify](https://github.com/andreruizrt/JFreecell/assets/36556771/14965546-7ab6-46ef-b458-f405d80b1058)

In the Configuration file:

```
[PROJECT_PATH]/JFreecell/uncrustify.cfg
```
Note: PROJECT_PATH should be replaced with the location where the project was placed.

Apply and OK.

#### Future Changes to the Standard
It is possible to apply modifications to the code-style standard directly through the IntelliJ IDE.

```
Settings > Code Style > Java
```

Here, it is possible to modify the model used by Uncrustify.