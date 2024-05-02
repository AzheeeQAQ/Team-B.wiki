This script is the core script that handles the logic of the game, all the mechanics about the game are in this script [FightManager](https://github.com/Jordan-Teaching-Technologist/Team-B/blob/main/Assets/Scripts/UIEvents/FightManager.cs). 

This script is mounted on the **fight** empty game object on the GameScene. This script has logic executed only by the **MasterClient** and many remote calls (RPC).

## Initialisation of this script
This script contains several variables, starting with the spawn point for Human and Cheese camp and the SkillBalls. They are a series of empty game objects that have been set up in the GameScene, with only their **Transform** component referenced to instantiate these game characters.

In **Awake** function, the miniMap's PhotonView and a HashSet, HumanPlayerActorNumber has been prepared for the game start. Also, the winning conditions have been reset. After that,  only the **MasterClient** executes the `AssignRoles` function.

### AssignRoles
In this function, `PhotonNetwork.PlayerList` to get the number of players and determine the number of Human players. Then randomly determine which players in the room will be the Human players and the remaining players will be play as Cheese and synchronise their properties with the `CustiomProperties` settings. Once the properties have been set, Photon's `OnRoomPropertiesUpdate` callback is triggered to spawn these players.

### SpawnPlayers
This function will be called when the `OnRoomPropertiesUpdate` callback is triggered.

``` C#
GameObject playerObject;
Transform spawnPoint;
Vector3 spawnPos;
string prefabName;
byte interestGroup;
```

This is an attribute that every character has, and to simplify the code.
1. First, determine if they are a human player by `_humanPlayerActorNumbers.Contains(PhotonNetwork.LocalPlayer.ActorNumber)`. 

2. Then to get their respective spawnPoint, and get their Transform component by `spawnPos = spawnPoint.position`;. 

3. Finally, the character instantiates by `playerObject = PhotonNetwork.Instantiate(prefabName, spawnPos, Quaternion.identity); `

4. Remaining to carry out their mini-map setup has Cinimachine the virtual camera to follow, assigning different voice channels as well as player names to display.

``` C#
        // minimap icon display
        _miniMapPhotonView.RPC("AddPlayerIconRPC", RpcTarget.All, playerObject.GetComponent<PhotonView>().ViewID);

        if (_humanPlayerActorNumbers.Contains(PhotonNetwork.LocalPlayer.ActorNumber))
        {
            SetupHumanCamera(playerObject);
        }

        // camera follow
        _vc.Follow = playerObject.transform.Find("PlayerRoot").transform;

        // display the player name
        PlayerNameDisplay nameDisplay = playerObject.GetComponentInChildren<PlayerNameDisplay>();
        if (nameDisplay != null)
        {
            nameDisplay.photonView.RPC("SetPlayerNameRPC", RpcTarget.AllBuffered, playerName);
        }

        // voice channel interest group
        Recorder recorder = playerObject.GetComponent<Recorder>();
        if (recorder != null)
        {
            recorder.InterestGroup = interestGroup;
        }
```
This is how the character is instantiated.

## SkillBalls generation

## RPCs
