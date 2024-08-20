# Writing a Simple Code

When you save the game you need to use a special format for the file paths in order to use cloud saves. GxGames API has a helper function to provide the directory for your files:

```csharp
GxGames.GenerateDataPath()
```

This function returns a folder name with the following format:

```
/idbfs/<gameId>/
```

If the folder does not exist in the file system, it will be created automatically. "idbfs" is the name of the root folder which is used by Unity. "gameId" is the ID of your game on GX.Games. You should save your files inside this folder to make them visible for the cloud saves system. The function is plaftorm-specific and works only on WebGL.

Here is the usage example:

```csharp
private void Save(string score)
{
    // Taking the data path from GxGames. It may be null in some scenarios.
    // For example, if the game is currently running on Windows.
    // In this case, the game may use the default directory - Application.persistentDataPath,
    // or another directory on your choice.
    var directory = GxGames.GenerateDataPath() ?? Application.persistentDataPath;

    // Then, just writing the file to that directory.

    var filePath = Path.Combine(directory, "save");
    Debug.Log("Saving into: " + filePath);

    File.WriteAllText(filePath, score);

    if (Application.platform == RuntimePlatform.WebGLPlayer)
    {
        // Flush files. This function calls `FS.syncfs()` in the JavaScript part.
        // This step is specific for WebGL platform on Unity.
        // To get more information, refer to GX.Games sample project 
        // and the Unity documentation: https://docs.unity3d.com/2017.4/Documentation/Manual/webgl-debugging.html
        SyncFiles();
    }
}
```

# Getting query parameters

To test save paths locally, you’re going to need the “query parameters” (or URL parameters) that are passed into your game’s URL when it starts. You only ever need to do this for testing locally.

Without this step, the function `GenerateDataPath` will return an empty string because it would not be able to find a game ID. 

On Dev Portal, go into your game's page. Take the game ID from the address bar:

![347386220-59e62e1b-1250-4ad9-a5bb-02a6b504e318 (1)](https://github.com/user-attachments/assets/92d092cf-1d0f-4bad-b804-e6caed81b0b8)

Go to Unity and run your game on localhost. Open the link in the browser. You need to add the following text at the end of this link:

```
?game=<game ID>
```
`<game ID>` should be replaced with the ID you have just copied from the Dev Portal. The address bar should look like this:

![347386220-59e62e1b-1250-4ad9-a5bb-02a6b504e318 (1)](https://github.com/user-attachments/assets/c565fe0a-4c27-4be0-8720-4e4b4540ce75)

Then you should reopen the resulting URL.

Now you may go to the developer tools of your browser. Open IndexedDB. Make sure that the files are saved to the correct paths according to the GX.Games format described in the beginning of this article.

![347402595-d3e32c8b-e910-4c9f-b30d-41a7d2871994 (1)](https://github.com/user-attachments/assets/c4be6da4-9891-42e4-b77f-d3ddaa876205)

# Cloud Saves on GX.Games

If the game uses GX.Games-compatible format for the save files, the cloud system will manage the game's state automatically when it is running on its page on GX.Games. You do not need to do anything else on your side.

# Further Reading

Refer to [GxGames API](https://generated-docs.gx.games/unity/) for the detailed explanations of the API.