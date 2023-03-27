## Add script to path  

> You installed something: (example is pdm)  
> ![image](https://user-images.githubusercontent.com/103452406/223106824-36dee6aa-154e-4107-b498-588c6846d1c1.png)  
> `WARNING: The script pdm is installed in '/home/koen/.local/bin' which is not on PATH.`  
> `  Consider adding this directory to PATH or, if you prefer to suppress this warning, use --no-warn-script-location.`  
  
[Source solution](https://superuser.com/questions/1372793/the-script-is-installed-in-directory-which-is-not-path)  


## PowerShell `running scripts is disabled on this system` 

```
.\.venv\Scripts\activate : File C:\Program Files\GitHub\art-to-music\.venv\Scripts\Activate.ps1  
cannot be loaded because running scripts is disabled on this system. For more information,  
see about_Execution_Policies at https:/go.microsoft.com/fwlink/?LinkID=135170.
At line:1 char:1
+ .\.venv\Scripts\activate
+ ~~~~~~~~~~~~~~~~~~~~~~~~
    + CategoryInfo          : SecurityError: (:) [], PSSecurityException
    + FullyQualifiedErrorId : UnauthorizedAccess
```
This is due to the Windows PowerShell execution policy being set to prevent untrusted scripts which can affect your Windows client environment. The default execution policy is “strict” on client operating systems like Windows 10 PC.  

- Open powershell **as administrator**  
- run the folowing `Set-ExecutionPolicy RemoteSigned`  

![image](https://user-images.githubusercontent.com/103452406/224710366-a6b333be-1667-4946-a41d-1cbb06556ebd.png)  
[stackoverflow](https://stackoverflow.com/questions/4037939/powershell-says-execution-of-scripts-is-disabled-on-this-system)  
---

## Uninstall all packets from pip  
[`pip uninstall -y (pip freeze)`](https://stackoverflow.com/questions/11248073/how-do-i-remove-all-packages-installed-by-pip) in the Windows Powershell    
