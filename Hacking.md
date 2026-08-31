> [!CAUTION]
> This is the guide for the legacy v1 edition. See [docs.nvm-windows.com](https://docs.nvm-windows.com) for newer versions.

If you're thinking about hacking on NVM for Windows, please consider posting an issue or getting in touch with me. I'll accept most contributions, but it's worth letting me know before going to the effort.

Please note that this is my first Go app. I'm open to suggestions. Please contact me privately if you have a suggestion to improve the project.

# Hacking

First, NVM is written in Go, so you must [install Go](https://golang.org/doc/install) in order to hack on NVM. You'll also need to clone or fork the repository.

There is no Go-specific framework or structure since this is such a small app. However; there is a general approach and some key component that should be understood:

NVM is primarily a tool for installing multiple versions of node.js and hot-switching between these environments. As the [README](http://github.com/coreybutler/nvm) states, NVM uses a symlink approach to accomplish this.

**Define: Symlink Approach**

The symlink approach points a "virtual" directory to a known physical directory... kind of like a shortcut. For example, `C:\Program Files\nodejs` could point to `C:\Path\to\node\v0.10.10`. The target of the symlink can be changed, i.e. `C:\Path\to\node\v0.10.32`, but the original symlink path remains the same (`C:\Program Files\nodejs`). NVM hot-swaps the node.js environment by changing the _symlink target_.

**Using Node.js**

In order to use node, the symlink must be on the system path. By adding the symlink to the path, the operating system has a consistent location to find the node executable, even if NVM changes the target.

**Environment Variables**

In order to maintain a clean system, NVM for Windows creates two environment variables and appends them to the `PATH`. This is done _instead of_ adding the symlink directly to the `PATH`.

`NVM_HOME` contains the directory where NVM is installed. `NVM_SYMLINK` contain the path where the symlink should be created. Both of these are added to the `PATH`, as shown below:

![EnvVars](https://coreybutler.github.io/nvm-windows/images/EnvVars.png)

This approach is used to prevent pollution in the environment variables. This is particularly useful when the uninstaller is run. The uninstaller removes `NVM_HOME` and `NVM_SYMLINK` and does a find/replace on the `PATH` to remove these variables from it. This results in a clean and complete uninstall of NVM that doesn't leave any orphan environment variables.

**Beware of Permissions**

Some Windows executables/commands require special privileges. Sometimes it is not enough to have a user account with administrative. Even as an administrator, a user account needs to elevate it's privileges for specific operations. This is true for things like `mklink` (the command for creating a symlink), or for modifying anything in the `C:\Program Files` or `C:\Program Files(x86)` directories. When elevated privileges are required, Windows will typically open a prompt (UAC) to request access. This doesn't always work very well for command line applications though.

To resolve this, there are two scripts that accompany the main nvm executable. These are `elevate.vbs` and `elevate.cmd`. These helper scripts are capable of executing commands with elevated permissions with the caveat that the user must be an administrative account.

**settings.txt**

This file saves the pertinent information used to run NVM. You can see an [example](https://github.com/coreybutler/nvm/tree/master/examples).

_root_ refers to the directory that contains the various node.js installations. This defaults to, but _doesn't have to be the_ `NVM_HOME` _directory_. When a user runs `nvm install X.X.X`, a folder called `vX.X.X` is created in the root. All files are downloaded to this location.

_path_ refers to the symlink. This is deprecated.

_proxy_ refers to a proxy URL. Set this to "none" if no proxy should be used.

_arch_ refers to the preferred system architecture. It is impossible to change the actual system architecture, but this setting allows users to force a 32-bit version of node to run in a 64-bit environment.

**Installer**

NVM for Windows should provide a "it just works" experience. If it's not simple, we haven't done our job as developers. If you add a new feature that requires setup, please update the installer to support this.

# Building NVM for Windows

NVM for Windows is a straightforward Go app. Navigate to the `src` directory and type `go run nvm.go` to run it. This is the equivalent of typing `nvm` at the command line, so `go run nvm.go list` would be the same as `nvm list`. The key difference is you'll be using the source code.

To compile a full `nvm.exe`, you can type `go build nvm.go`. You typically won't need to do this if you use the build file (see below).

# Building the Installer

The NVM for Windows installer was built with [InnoSetup](http://www.jrsoftware.org/isinfo.php). If you have this installed, you can edit the installer by opening the `nvm.iss` file. It is also possible to edit with your favorite text editor.

In order to build the installer, the [project root](https://github.com/coreybutler/nvm/blob/master/nvm.iss#L9) must be changed. Use the directory you cloned the nvm repository into. You should also [update the version](https://github.com/coreybutler/nvm/blob/master/nvm.iss#L4) if you have made changes.

If you're using InnoSetup, you can compile and run the installer right from InnoSetup. It is also possible to use the tools in the `buildtools` directory to compile the installer, but if you're making changes to it, you should really be using InnoSetup.

If you make changes to the installer that require a plugin, you should get in touch with me. I will only accept contributions containing plugins if the plugins are available freely and are something I can quickly integrate into my workflow.

# Building a Release with the Build Script

Requires [goxc](https://github.com/laher/goxc):

A file called `build.bat` is available in the source code. This is the simplest way to build a release. Read the code (there's not too much), but here's what it does for you:

1. Retrieves the version number from the nvm.iss file (assumes it is on line 4) and creates a `dist` output directory. This directory will exist directly under the project root.
2. Configures the local Go environment and builds the `nvm.exe` file. This gets stored in the `bin` directory (directly under the project root).
3. Generates the `nvm-noinstall.zip`, which is available for those who want to [manually install NVM](https://github.com/coreybutler/nvm/wiki#manual-installation).
4. Compiles the installer using the build tools packaged in the repository.
5. Zips the installer (nvm-setup.zip) & removes the temporary files.

That's it. Those are the files you'll find on the release page.

# Validating Installation

To validate your installation, double check the environment variables. Two new environment variables should exist: `NVM_HOME` and `NVM_SYMLINK`. These are added to the `PATH` variable. Remember, they should look like:

![EnvVars](https://coreybutler.github.io/nvm-windows/images/EnvVars.png)

The `NVM_HOME` variable should point to the _NVM_ installation root, **not the Node root**! For example, the contents of this file will contain the `nvm.exe` file:

![NVM Installation Directory](https://coreybutler.github.io/nvm-windows/images/install-nvm-root.png)

The `NVM_SYMLINK` will point to a _symlink_ directory, not a physical directory. In other words, it will look like a shortcut:

![NVM Installation Directory](https://coreybutler.github.io/nvm-windows/images/install-symlink.png)

At this point, the `nvm` command should be available (may require restarting the terminal/shell in order for the shell to recognize the new `PATH` updates).

Next, execute `nvm root` to determine where your Node.js installation files are stored. This is normally defined during the installation process, but it can also be defined through the command line utility (run `nvm help` for details).

![Node Root Directory](https://coreybutler.github.io/nvm-windows/images/install-nvm-root-cmd.png)

Next, install a few versions of Node.js. They should appear in the root directory alongside the `elevate` scripts.

![Node Root Directory](https://coreybutler.github.io/nvm-windows/images/install-node-versions.png)

Each individual Node directory will look like:

![Node Root Directory](https://coreybutler.github.io/nvm-windows/images/install-specific-node-version.png)

Notice the presence of the `node.exe` file, the `node_modules` directory, and the `npm`/`npx` global commands. The other files in this screenshot are just global modules/tools I already had when this screenshot was taken (so you won't have these)... gulp, [metadoc](https://github.com/author/metadoc), [porthog](https://github.com/coreybutler/porthog), and [workspace/ws](https://github.com/coreybutler/workspace).

**NOTICE**: You may also see a `node32.exe` or a `node64.exe`. This is normal if you have install both 32-bit and 64-bit versions of a Node instance. The _active_ version is always called `node.exe`. The 32/64-bit executable is renamed to `node.exe` (and vice versa) when switching versions.