# Windows instructions

## Create a public/private Key

`ssh-keygen -t rsa -b 4096 -C me@example.com`

You will be prompted for the name. 

### Name Options
1. Leave it blank and a c:\users\\%profilename%\id_rsa file with no exection is created (default SSH private key storage).
2. Provide a Name with no extention
3. Provide a full path.  By convention c:\users\\%profilename%\\.ssh\ should contain all your personal keys. These paths may not be visible in windows explorer (due to the dot at the start of the folder name.

You will be prompted for a passphase.

### Passphase Options
1. Leave it blank, and you will not be prompted for passphase when using it. BUT anyone can then use the key is compromised.
2. Provide a passphase, where normal password 

## Windows Cheatsheet
`ssh -V`

`Get-Service | select -property name,starttype`

`Get-Service ssh-agent`

`Set-Service -Name ssh-agent -StartupType Manual`

`Set-Service -Name ssh-agent -StartupType Automatic`

`ssh-add {identifier}_{EncryptionType}`

`VsCode C:\Users\%profilename%\.ssh\id_rsa.pub`

Path to the windows openssh executables

`explorer C:\Windows\System32\OpenSSH\`

## References
[GIT with SSH](https://dev.to/bdbch/setting-up-ssh-and-git-on-windows-10-2khk)

[Troubleshooting Windows OpenSSH](https://github.com/PowerShell/Win32-OpenSSH/issues/1133)

[Microsoft OpenSSH overview](https://docs.microsoft.com/en-us/windows-server/administration/openssh/openssh_overview)

[Powershell OpenSSH Wiki](https://github.com/powershell/Win32-OpenSSH/wiki)

[OpenSSH on Windows 1709 walkthrough](https://devblogs.microsoft.com/powershell/using-the-openssh-beta-in-windows-10-fall-creators-update-and-windows-server-1709/)
