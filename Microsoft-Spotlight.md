#### Microsoft Images Spotlight location
```
"C:\Users\%username%\AppData\Local\Packages\Microsoft.Windows.ContentDeliveryManager_cw5n1h2txyewy\LocalState\Assets"
```
```
$files = Get-ChildItem "C:\Users\PortUser\AppData\Local\Packages\Microsoft.Windows.ContentDeliveryManager_cw5n1h2txyewy\LocalState\Assets" | select -ExpandProperty fullname

foreach($file in $files)
{
    $newname = $file + ".png"
    Rename-Item -Path $file -NewName $newname
    Write-Host ($newname).Split('\')[-1]
    Get-FileMetaData $newname | select Dimensions
    Rename-Item -Path $newname -NewName $file
}
```
```
explorer "C:\Users\PortUser\AppData\Local\Packages\Microsoft.Windows.ContentDeliveryManager_cw5n1h2txyewy\LocalState\Assets\"
```