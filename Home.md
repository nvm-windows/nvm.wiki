> [!CAUTION]
> This wiki is for version 1.x.x. Version 2 has a [dedicated documentation website](https://docs.nvm-windows.com).

---

> [!NOTE]
> If you're trying to troubleshoot a problem, see the [common issues](https://github.com/coreybutler/nvm-windows/wiki/Common-Issues) page.

So you've decided to try out NVM for Windows, or at least learn more about it. Awesome. You can [hack on it](https://github.com/coreybutler/nvm/wiki/Hacking) or [build from source](https://github.com/coreybutler/nvm/wiki/Build-Yourself) if you want to.

**Installation**

The easiest way to get started is to use the installer. This is found in the [releases](https://github.com/coreybutler/nvm/releases). The file is called `nvm-setup.zip`, which contains `nvm-setup.exe`.

_Manual Installation_

If you need to install manually, there is a separate download called `nvm-noinstall.zip`. You should also uninstall any existing versions of node.js.

1. [Download nvm-noinstall.zip](https://github.com/coreybutler/nvm/releases). Extract this to the directory where NVM should be "installed". The default directory used by the installer is `C:\Users\<username>\AppData\Roaming\nvm`, but you can use whatever you like.

  The zip archive contains three files, including `nvm.exe`, `elevate.vbs`, and `elevate.cmd`. All three of these are required for NVM to function properly. The "elevate" scripts help elevate administrative permissions for actions that require it. This is a critical component for switching between versions of node.js.

  > NVM for Windows "switches" versions of node.js by updating a symlink, using the `mklink` command.
  > The symlink is recreated to point to whichever version of node.js should run. This process requires
  > elevated administrative permissions.

2. Update the system environment variables.

  There are two system environment variables that need to be created, and one that needs to be modified.

  First, add a new environment variable called `NVM_HOME`. This should be set to the directory from step 1. If you used the default, this would be `C:\Users\<username>\AppData\Roaming\nvm`.

  Second, add a new environment variable called `NVM_SYMLINK`. This should be set to the path that will be used to identify which version of node.js is running. **THIS DIRECTORY SHOULD NOT EXIST**. It will automatically be created and maintained by NVM. 

  Finally, update the system path by appending `%NVM_HOME%;%NVM_SYMLINK%` to the end. The result should look something like:

  ![Env Vars](http://coreybutler.github.io/nvm-windows/images/EnvVars.png)

  **User Variables**: While not _explicitly_ required, these same changes can be applied to the user environment variables as well. This can simplify use of nvm in the console without restarting Windows.

3. Create `settings.txt` in the installation directory.

  NVM for Windows stores configuration details in a simple text file. The [example settings.txt](https://github.com/coreybutler/nvm/tree/master/examples) contains an example that will work with the latest version.

  The key attributes of this file are:

  - root: This is the installation directory where the files were extracted (`NVM_HOME`).
  - path: This is the symlink directory defined in `NVM_SYMLINK`.
  - proxy: Set this to "none". If you need to use a proxy, it can be modified using nvm from the command line.
  - arch: This should be `32` or `64` based on whether Windows is running as a 32-bit or 64-bit application.

4. Test it, possibly restart.

  If you chose **not** to set the user environment variables in step 2, you may need to restart Windows in order for it to recognize NVM in the path. If you did set the user environment variables, you don't need to do anything else.

  Type `nvm` in the console window. It should show the help menu. This is confirmation that NVM for Windows is successfully installed. Congrats, you did it by hand!

**Uninstall**

Have a look at the installation path - `C:\Users\[username]\AppData\Roaming\nvm` is the default path. In this folder you'll find unins000.exe. Double-click it and agree to removing NVM and all Node-versions in the following steps.

If you do not see this file, you can uninstall manually with the following steps (done in no particular order):

1. Remove the root installation directory (`NVM_HOME`). This will remove all versions of Node, npm, and the core NVM for Windows files.
1. Remove the symlink (`NVM_SYMLINK`). This only exists if you've installed at least one version of Node with NVM for Windows.
1. Clear/delete the environment variables (`NVM_HOME` and `NVM_SYMLINK`).

For 99.999% of people, that's it.

For the .001%, if you specified any registry values, they should be removed. Most people don't define registry values when installing manually, so it's unlikely this would be required. You'd confidently know if you needed to do this. The code for the official uninstaller (that ships with the automated installer) can be found [here](https://github.com/coreybutler/nvm-windows/blob/master/nvm.iss#L206-L254).