NVM for Windows only supports what Microsoft supports. At the time of this writing, that is Windows 11 and Windows 2019+. As a matter of policy, we will not answer community requests for support below this version. If your organization absolutely needs this, contact support@author.io to arrange a custom enterprise agreement.

> [!TIP]
> While Windows 10 is not officially supported, we still test version 2 on it for each release. Functionally, it "works on our machines". There are some visual differences which are inconsequential to functionality. For example, Node.js installations log each progress line as they complete instead of displaying the tidy spinner/progress meter shown on Windows 11. The differences are primarily in how powershell/cmd operate. The core functionality works though. This is a use-at-your-own-risk situation though.

---

> [!WARNING]
> The following is outdated, retained for historical purposes.

NVM for Windows doesn't support anything Microsoft doesn't support in their mainstream support line. Windows 7 reached EOL (End of Life) on [January 1, 2015](https://support.microsoft.com/en-us/lifecycle/search/default.aspx?alpha=windows%207). Windows 8 reached EOL on [January 12, 2016](https://support.microsoft.com/en-us/lifecycle/search?alpha=windows%208) with no extended support. Windows 8.1 reached EOL on January 9, 2018.

**Why would you do that when so many people still use Windows 7?**

This is an open source project primarily run by one guy who doesn't get paid a dime to do it. Microsoft deprecates operating systems because they are hard to support and require ALOT of manpower. The number of variations in older versions of Windows is exceptionally high. Think about how many hotfixes affect the OS, how many changes are released each week, etc. Third party application development has also caused an enormous number of variations (think Antivirus, desktop managers, AD Group Policy Management, etc).

This is why they offer extended support contracts, _for a hefty price_.

**But I really need to run this on Windows 7 or earlier!**

If Windows 7 (or earlier) support is critical to you or your organization, there are two options. 

**Option 1:** Contribute the changes yourself. I won't put it in the core code base, but I am open to keeping a 100% community-maintained branch for older versions of the operating system. That's what open source is for.

**Option 2:** I consult for a living. If you'd like a paid support plan or contract, make me an offer. If I am unavailable, you can still sponsor development and I'll help find someone capable of doing the work.