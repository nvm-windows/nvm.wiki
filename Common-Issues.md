There are a couple of common issues folks run into. I try to fix them/accept PR's when possible, but there are a few things I've simply held off on. Why? I'm building a new version that's cross-platform compatible, and I'm trying to get infrastructure setup for things like auto-update.

In the meantime, here are some common issues and workarounds:

# Spaces in pathnames/installation root

This issue should be resolved as of version 1.1.8. Please note I'm woefully behind in cutting this new release, but am working on a new release process. In the meantime, it's possible to download the source or use a patched version from https://github.com/s-h-a-d-o-w/nvm-windows/releases (from the person who submitted the fix).

_If you are working with an older version..._

Some environments aren't picking up on space-escaping. If you're having problems with Windows recognizing NVM4W, try installing it on a path with no spaces, like `C:\nvm`. The same situation is relevant for the symlink path, so you may want to use something other than `C:\Program Files\nodejs` for the symlink root.

# Permissions

Windows requires elevated administrative privileges to perform specific functions or use special directories. For example, administrative privileges are required to write to anything in `C:\Program Files`. Elevated permissions are required to use Windows `mklink` command, which is responsible for the `nvm use` command.

There is no way around this, because it's a security feature of the operating system. Every program has to deal with this. Remember that NVM4W is basically an installer, so it needs installer-like permissions.

Several people have complained about this, and I'm sorry... but I'm not the guy to talk to about that. Your best bet is to reach out to Microsoft.

# Uninstall Existing Node Installation Before Installing NVM4W

The installer attempts to take over any existing installations of Node for you, but the process can be more complex than it appears. The most common source of problems is when users install NVM4W using a different account or with different permissions than those which are used to install prior versions. The bottom line is permissions for installing/uninstalling applications are quite strict and NVM4W may not be able to absorb prior installations.

**The best course of action is to uninstall prior versions of Node before installing NVM4W.** In some cases, you can uninstall prior versions afterwards, but the only reliable way I've consistently seen it work is by removing prior versions before installing NVM4W.

Depending on which version of Windows you have and how your desktop is setup, there can be issues with modifying a path in the registry for an application you don't control, user accounts associated with an existing app, roaming profiles, etc.

I only have a couple of versions of Windows to test on, but it's far from the complete Microsoft Windows catalog. Again, the one consistent solution that always seems to work is uninstalling Node before installing NVM4W.

# Upgrading NPM

If you are getting the following when attempting to upgrade your npm version, your best bet is to use this solution, https://github.com/felixrieseberg/npm-windows-upgrade:

`npm ERR! path C:\Program Files\nodejs\npm.cmd npm ERR! code EEXIST npm ERR! Refusing to delete C:\Program Files\nodejs\npm.cmd: is outside C:\Program Files\nodejs\node_modules\npm and not a link npm ERR! File exists: C:\Program Files\nodejs\npm.cmd npm ERR! Move it away, and try again.`

Some older versions of npm have hard coded paths that prevent automatic removal. Several users have found [manual workarounds](https://github.com/coreybutler/nvm-windows/issues/500#issuecomment-571619789) that work well.

# How do I use yarn with nvm-windows?

Yarn is an npm package. `npm install -g yarn` will install it. Remember, yarn is not officially released with Node.js, so this will need to be repeated for each new installation of Node.js.

# Special Terminal Shells

Per issue [#417](https://github.com/coreybutler/nvm-windows/issues/417), some shells do not respect UAC prompts (i.e. requesting administrator permissions). NVM for Windows cannot control how terminals work, and due to the sheer number of custom terminals available (mingw, cmder, ConEmu, cygwin, hyper, etc). Only official Windows terminals are supported (CMD and PowerShell). Bash for Windows support may come in the future.

If you are using a special terminal that does not respect UAC requests, you may see errors like this:

![mingw64](https://user-images.githubusercontent.com/34411735/51171128-f923f880-18a7-11e9-9b82-0a16396e012e.png)

# "The system cannot find the path specified"

If Windows cannot find NVM, try restarting the terminal/powershell first. If the issue persists, it may be due to a misconfiguration in the terminal. See this [stackoverflow answer](https://superuser.com/questions/727316/error-in-command-line-the-system-cannot-find-the-path-specified) for a possible fix.
