## Display player's custom name

[PlayerNameDisplay](https://github.com/Jordan-Teaching-Technologist/Team-B/blob/main/Assets/Scripts/Player/PlayerNameDisplay.cs)used for display player's custom name by RPC call. 

`SetPlayerNameRPC(string name)`

Additionally, keep the display component always face to camera.


## Mini-Map Manager
[Mini-Map Manager](https://github.com/Jordan-Teaching-Technologist/Team-B/blob/main/Assets/Scripts/Gamemanager/MiniMapController.cs) used to create player mini-map icons and hidden icons. It is also implemented by the RPC call. When a player is instantiated, the icon type is determined by detecting local or networked players.

``` C#
public void AddPlayerIcon(GameObject player)
{
    string playerType = player.GetComponent<PhotonView>().Owner.CustomProperties["PlayerType"] as string;
    PhotonView playerPv = player.GetComponent<PhotonView>();
    if (playerType == _localPlayerType)
    {
        GameObject iconPrefab = playerPv.IsMine ? localPlayerIconPrefab : networkPlayerIconPrefab;
        _playerIcon = Instantiate(iconPrefab, minimapRect).GetComponent<RectTransform>();
        _playerIcons[player] = _playerIcon;
    }
}

```