## Elevator pitch for Junction Points

On Windows, a *[NTFS junction point](https://en.wikipedia.org/wiki/NTFS_junction_point)* can generally be created and deleted without any special privileges; junction points were created as a safer alternative to directory symlinks.   If **nvm-windows** switched its implementation to use NTFS junction points, it could would be simpler, more usable, and present lower security risks.   

## The demo

Using NTFS junctions is really simple, this should give you the idea:

``` 

C:\demo>dir
 Volume in drive C has no label.
 Volume Serial Number is 4C7F-6408

 Directory of C:\demo

07/09/2016  02:34 PM    <DIR>          .
07/09/2016  02:34 PM    <DIR>          ..
07/09/2016  02:31 PM    <DIR>          version.1
07/09/2016  02:28 PM    <DIR>          version.2
               0 File(s)              0 bytes
               4 Dir(s)  350,868,033,536 bytes free

C:\demo>mklink /j nodejs version.1
Junction created for nodejs <<===>> version.1

C:\demo>type nodejs\test.txt
This is version 1's test.txt

C:\demo>
C:\demo>rd nodejs

C:\demo>mklink /j nodejs version.2
Junction created for nodejs <<===>> version.2

C:\demo>type nodejs\test.txt
This is version 2's test.txt
```

As can be seen below, a junction point presents a much more understandable directory listing
```
C:\demo>dir
 Volume in drive C has no label.
 Volume Serial Number is 4C7F-6408

 Directory of C:\demo

07/09/2016  02:35 PM    <DIR>          .
07/09/2016  02:35 PM    <DIR>          ..
07/09/2016  02:35 PM    <JUNCTION>     nodejs [C:\demo\version.2]
07/09/2016  02:31 PM    <DIR>          version.1
07/09/2016  02:28 PM    <DIR>          version.2
               0 File(s)              0 bytes
               5 Dir(s)  350,868,033,536 bytes free

```

## Completing the picture

Ideally, one user on a machine installing or removing **nvm-windows** or Node.js versions using the tool shouldn't effect any other user's experience on the same machine.   For this reason, installing junctions in C:\Program Files would still require and administrator.   But per-user tools can generally be installed under the path in the APPDATA environment variable, and that's where the per-user nvm junction point should be located.   Similarly user-specific NVM_HOME, NVM_SYMLINK and PATH environment variables are preferable to machine-wide ones.
