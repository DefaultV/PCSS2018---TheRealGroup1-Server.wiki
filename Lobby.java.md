# Lobby Class
## Constructor
|   |   |
|---|---|
| Lobby(_String_, _String_, _Server_)<br> | _Creates a new Lobby object with first argument as an id, second a name and third a `Server` object_ |

## Methods
|   |   |   |
|---|---|---|
| String  | GetId()  | _Returns the id of the Lobby_  |
| String  | GetLobbyName()  | _Returns the name of the Lobby_  |
| void  | SetGame(_Game_)  | _Attaches a Game object to the Lobby_  |
| Game  | GetGame()  | _Returns the attached Game object of the Lobby_  |
| void  | AddPlayerToList(_ClientThread_)  | _Adds a player to the attached ClientThread list of the Lobby_  |
| void  | RemovePlayerFromList(_ClientThread_)  | _Removes a player from the ClientThread list of the Lobby_  |
| int  | GetPlayerCount()  | _Returns the amount of players in the Lobby_  |
| void  | InitGame()  | _Initiates a new `Game` object and sets that object as the attached Game object_  |
|   |   |   |
|   |   |   |