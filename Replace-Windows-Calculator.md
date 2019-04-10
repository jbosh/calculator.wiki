# Windows 7
*See [helpdeskgeek.com](http://helpdeskgeek.com/windows-7/windows-7-how-to-delete-files-protected-by-trustedinstaller/) if something goes wrong.*

You can replace the Windows calculator if you want.

Then you can hit the Windows Key and then type 'calc' and the calculator is up.

![](https://raw.githubusercontent.com/jbosh/calculator_wiki/master/Calc%20Install/Properites.png)

Right click on `calc.exe` and hit **Properties**.

![](https://raw.githubusercontent.com/jbosh/calculator_wiki/master/Calc%20Install/Security.PNG)

Go to the **Security Tab** and hit **Advanced**.

![](https://raw.githubusercontent.com/jbosh/calculator_wiki/master/Calc%20Install/Edit.PNG)

Hit **Edit** and make yourself the owner. Close every window and hit **Properties** on `calc.exe` again.

![](https://raw.githubusercontent.com/jbosh/calculator_wiki/master/Calc%20Install/Security2.PNG)

This time we're gonna edit permissions. Click on Users (that's you).

![](https://raw.githubusercontent.com/jbosh/calculator_wiki/master/Calc%20Install/Permissions.PNG)

Give full control to yourself. Hit okay.

![](https://raw.githubusercontent.com/jbosh/calculator_wiki/master/Calc%20Install/Rename.PNG)

Rename that shit to `calc.exe.bak`. Put Calculator.exe (this project) into calc.exe. Installation complete.

# Windows 10
1. Open powershell (as administrator)
2. `Get-AppxPackage *windowscalculator* | Remove-AppxPackage`
3. Restart computer