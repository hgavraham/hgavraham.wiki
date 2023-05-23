### install exchange online management powershell and login
```powershell
Install-Module -Name ExchangeOnlineManagement -RequiredVersion 3.1.0
Import-Module ExchangeOnlineManagement
Connect-ExchangeOnline -UserPrincipalName <user@domain.co...>
```
### get list of all mailboxes
```powershell
Get-EXOMailbox | where {$_.RecipientType -eq "UserMailbox" -and $_.alias -notlike "DiscoverySearchMailbox*"} | select UserPrincipalName,Alias,PrimarySmtpAddress | ft -AutoSize
```

### Add calendar permission - powershell
1. locate the calender folder <br>
```powershell
(Get-MailboxFolderStatistics simon -FolderScope calendar | ? {$_.FolderType -eq 'Calendar'}).FolderPath
``` 
2. get the permission list of the calendar
```powershell
Get-MailboxFolderPermission simon:\"??? ???" | ft -autosize
```
3. set the permission to the user you want
```powershell
Get-MailboxFolderPermission <UserMailBox>:\<CalendarFolderName> -User <userGetThePermission> | Set-MailboxFolderPermission -AccessRights <ThePermission>
```