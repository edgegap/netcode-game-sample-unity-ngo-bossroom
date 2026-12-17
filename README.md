# Boss Room sample on Edgegap

![Add Edgegap matchmaking and dedicated game servers to Unity's Boss Room sample built with Netcode for GameObjects.](Documentation/Images/card.webp)

> **New:** optional [Edgegap Matchmaker](https://docs.edgegap.com/learn/matchmaking) support (a Find Match panel on the main menu, off by default) and server self-stop. See [EDGEGAP.md](EDGEGAP.md) for local, Docker, Edgegap and matchmaker testing.

Create a dedicated server on Edgegap for Unity's [Boss Room sample](https://github.com/Unity-Technologies/com.unity.multiplayer.samples.coop). This sample does not require any Unity Gaming Services (UGS), Multiplay, or Relays to run. See guide for testing and customization in [Edgegap Learning Center](https://docs.edgegap.com/docs/sample-projects/unity-netcodes/unity-netcode-on-edgegap).

## Preparation
Build, containerize, upload and deploy the server from the [Edgegap Unity plugin](https://github.com/edgegap/buildtool-unity-plugin) (**Tools → Edgegap Server Hosting**), already installed in this project. Step by step: [EDGEGAP.md](EDGEGAP.md). Plugin basics: [getting started with servers](https://docs.edgegap.com/learn/unity-games/getting-started-with-servers).

## Set up with the API
The Edgegap side (registry, image push, app version, matchmaker) runs from one script that calls the [Edgegap API](https://docs.edgegap.com/); the dashboard is not needed. Build and containerize in the plugin first, then:

```powershell
$env:EDGEGAP_API_TOKEN = "token <your API token>"        # dashboard: User Settings > Tokens
./scripts/edgegap-setup.ps1 -Image ngo-bossroom:<tag>    # macOS / Linux: ./scripts/edgegap-setup.sh --image ngo-bossroom:<tag>
```

It creates your registry, logs in with short-lived credentials, pushes the image, deletes the credentials, creates the application and version (`gameport` 7777 UDP), then creates a free matchmaker from `matchmaker-config.json`, starts it and prints its URL and token. It is idempotent: run it again to push a new tag or restart the matchmaker. The raw API calls (curl) are in [EDGEGAP.md](EDGEGAP.md#set-up-with-the-api). Prefer clicking? The dashboard does the same.

## Sample Modifications
For this sample to run as dedicated server, we made the following changes:

- In `Assets/Scripts/ConnectionManagement/ConnectionMethod.cs`, the `SetConnectionPayload()` call in the `SetupHostConnectionAsync` function of the `ConnectionMethodIP` class was commented out, since the server is not a player.
- In `Assets/Scripts/ConnectionManagement/ConnectionState/StartingHostState.cs`, we changed `NetworkManager.StartHost()` with `NetworkManager.StartServer()` in the `StartHost` function.
- In `Assets/Scripts/Gameplay/GameplayObjects/Character/ClientCharacter.cs`, we commented out the `OnMovementStatusChanged()` call in the `OnNetworkSpawn` function.
- In `Assets/Scripts/ConnectionManagement/ConnectionState/HostingState.cs`, we commented out the following lines from the `GetConnectStatus` function in order to test the client from the editor.

```
if (connectionPayload.isDebug != Debug.isDebugBuild)
{
    return ConnectStatus.IncompatibleBuildType;
}
```

- We added `Assets/Scripts/EdgegapServerStarter.cs` with an empty gameObject to the `MainMenu` scene to automatically call `connectionManager.StartHostIp()` on server launch, using `0.0.0.0` as the address, and the value of the `ARBITRIUM_PORT_GAMEPORT_INTERNAL` environment variable as the port. Outside Edgegap (local runs, `docker run`), it uses port `9998` instead. The value used for the player name does not matter in this case.
- We added `Assets/Edgegap/` (Edgegap Unity SDK): the server stops its own deployment once the match is empty, and an optional Edgegap Matchmaker client. Details in [EDGEGAP.md](EDGEGAP.md).
