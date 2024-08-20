You may target the package to other environments. To do this, go through the following steps:
1. Go to the folder [dev-only/api-configs](https://github.com/opera-gaming/opera-unity-sdk/tree/main/dev-only/api-configs).
2. Find the settings file for the needed environment. For example, if you need to target the SDK to `stage`, take the file `ServerSettings_stage.asset`.
3. Open the project in Unity, create the folder "Resources" (read "Notes" section to know where) and copy the settings file into that folder.

4. Rename the file into "ServerSettings".

![image](https://github.com/opera-gaming/opera-unity-sdk/assets/93122583/03da570d-7fca-475e-a3dc-9a24fd2e4225)

5. Restart Unity to apply the new settings.

To go back to the default settings, remove the "Resources" folder and restart Unity.

# Notes

1. The given repository which is used for developing of this package is already targeted to `test` for conveniency - so we'll avoid working with `prod` when it's unnecessary.

2. The folder "Resources" could be located anywhere inside "Assets" folder and any of its subfolders. If you create this folder inside "Assets/OperaSDK" it will be ignored by git which probably could be useful in some scenarios. As for the given repository with the sample project, the "Resources" folder with the custom server settings was added to the "Assets" folder and therefore is tracked by git.

3. The safest way to copy files into the project is by using Unity Editor window, not through the file explorer of the operating system. The second option is also possible but the necessary meta data will not be created automatically in this case. So you need to be more careful.