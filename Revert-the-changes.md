# Revert changes from the previous script  

Following below step to disable the WinRM and remove the firewall setting after the CA scan is finished

1. Copy the below script to target desktop and saved as `revert.bat` file
2. Launch CMD as administrator
3. Type `cd c:\Users\(username)\Desktop` to go to the path
4. Type `.\revert.bat` and run the script 

```
@echo off
REM This script reverses the changes made by the previous script.

REM Check if the script is running with administrative privileges
net session >nul 2>&1
if %errorLevel% neq 0 (
    echo This script must be run as an administrator.
    pause
    exit /b 1
)

REM Delete the firewall rule that was added
netsh advfirewall firewall delete rule name="WinRM (TCP-In)"

REM Disable WinRM
winrm set winrm/config/service/auth @{Basic="false"}
winrm set winrm/config/service @{AllowUnencrypted="false"}
winrm set winrm/config/winrs @{MaxMemoryPerShellMB="0"}
winrm quickconfig -undo

REM Restart the WinRM service
net stop winrm
net start winrm

echo WinRM has been disabled successfully and the firewall rule has been removed.
pause
```