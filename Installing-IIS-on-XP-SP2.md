<!-- Name: InstallingIISOnXPSP2 -->
<!-- Version: 1 -->
<!-- Last-Modified: 2007/10/17 11:35:56 -->
<!-- Author: clinton -->
# Installing IIS on XP SP 2

... if you upgraded to SP2.[[br]]

I found the solution on this blog: http://www.kevinyank.com/blog/archives/installing-iis-after-service-pack-2 [[br]]

But the shortcut is to do this at the command prompt:[[br]]

`esentutl /p %windir%\security\database\secedit.sdb` [[br]]

Which seems to repair a corrupt security database, which seems to occur when you upgrade to SP2. Dumb Microsoft.
