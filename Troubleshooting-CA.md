Check that the target system IP is in Trusted Hosts;

`Get-Item WSMan:\localhost\Client\TrustedHosts`

Check to see you can connect to the target host IP on ports 5985 and 445;

`Test-NetConnection -ComputerName 192.168.41.165 -Port 5985 -InformationLevel Detailed`

`Test-NetConnection -ComputerName 192.168.41.165 -Port 445 -InformationLevel Detailed`

Check to see you can connect to the target host IP on the WinRM service;

`Test-WSMan -computername 192.168.41.165 -credential Administrator -Authentication negotiate`

 