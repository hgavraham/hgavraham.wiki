[Installing Windows Terminal Without The Microsoft Store](https://hackmd.io/@ss14/windows-terminal)

1. Go [here](https://github.com/microsoft/terminal/tags) and download the .msixbundle from the latest release.
2. Open a Powershell window in the directory where you download the file.
3. Type Add-AppxPackage (space) the full file-name you downloaded.
So for me it would be Add-AppxPackage Microsoft.WindowsTerminalPreview_1.7.572.0_8wekyb3d8bbwe.msixbundle
4. That’s it! Search for “Terminal” in your search bar and “Windows Terminal Preview” should show up.