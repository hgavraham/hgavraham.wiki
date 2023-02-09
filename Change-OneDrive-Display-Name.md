Close OneDrive.

Rename the OneDrive folder.

(optional) Move the OneDrive folder to the desired location.

Open the registry (start menu >> search "regedit")

Modify the OneDrive folder or path in the following locations: (or follow @xoxox advice and search for "OneDrive - (company name)"

In HKEY_CURRENT_USER (HKCU) (6 locations)

HKCU\Software\Microsoft\OneDrive\Accounts\Business1\UserFolder
HKCU\Software\Microsoft\OneDrive\Accounts\Business1\DisplayName
HKCU\Software\Microsoft\OneDrive\Accounts\Business1\ScopeIdToMountPointPathCache\(ID)
HKCU\Software\Microsoft\OneDrive\Accounts\Business1\Tenants\(name)\DWORD-NAME(path)
HKCU\Software\SyncEngines\Providers\OneDrive\Bussiness(X)\MountPoint
HKCU\Software\SyncEngines\Providers\OneDrive\(ID)\MountPoint

In HKEY_LOCAL_MACHINE (HKLM) (2 locations)

HKLM\SOFTWARE\Microsoft\Security Center\Provider\CBP\(ID)\NAMESPACE - DONT NEED TO CHANGE!
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\SyncRootManager\OneDrive!(ID)\DisplayNameResource
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\SyncRootManager\OneDrive!(ID)\TenantName
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\SyncRootManager\OneDrive!(ID)\UserSyncRoots\(SID)

Open the following location: %UserProfile%\AppData\Local\Microsoft\OneDrive\settings\Business(X)

Locate the (ID).ini file (usually it's the 2nd file) and edit it (right click >> edit)

Locate the OneDrive path in the first line (in the value of the libraryScope parameter) and modify it to be as the new path. Then save the file.

Open OneDrive.

 

Disclaimer: Using Registry Editor incorrectly can cause serious problems that may require you to reinstall your operating system. Microsoft cannot guarantee that problems resulting from the incorrect use of Registry Editor can be solved. Use Registry Edit at your own risk.


https://answers.microsoft.com/en-us/msoffice/forum/all/change-default-name-for-onedrive-for-business/1ad74ad8-b660-48dc-b841-7113f8d75bd8