You may target the package to sandbox environment. To do this, go through the following steps:
1. Download this file: [ServerSettings.txt](https://github.com/user-attachments/files/16885583/ServerSettings.txt).
2. Change the extension of the file: rename it to "ServerSettings.asset".

Note to Mac users: even if you don't hide extensions, MacOS may still set its name to (...).asset.txt and hide the extension for this file. So please make sure that ".txt" extension has been actually deleted. 

3. Open the project in Unity, create the folder "Resources" (read "Notes" section to know where) and copy the settings file into that folder.

![334807407-03da570d-7fca-475e-a3dc-9a24fd2e4225](https://github.com/user-attachments/assets/032e39ac-2a4b-4d8d-8b80-88c314fff5e8)

4. Restart Unity to apply the new settings.

To go back to the default settings, remove the "Resources" folder and restart Unity.

# Notes

1. The folder "Resources" could be located anywhere inside "Assets" folder and any of its subfolders. If you create this folder inside "Assets/OperaSDK" it will be ignored by git which probably could be useful in some scenarios. As for the given repository with the sample project, the "Resources" folder with the custom server settings was added to the "Assets" folder and therefore is tracked by git.

2. The safest way to copy files into the project is by using Unity Editor window, not through the file explorer of the operating system. The second option is also possible but the necessary meta data will not be created automatically in this case. So you need to be more careful.