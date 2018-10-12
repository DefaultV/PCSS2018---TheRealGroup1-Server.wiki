# ClientThread Class
## Methods
|   |   |   |
|---|---|---|
| void  | CreateLobby(_ClientThread_, _String_)  | _Creates a new `Lobby` object with a ClientThread to assign to the new lobby and a string name_  |
| void  | SetLobby(_ClientThread_, _String_)  | _Assigns a ClientThread to a Lobby with a specific name_  |
| Lobby  | GetLobbyByName(_String_)  | _Returns a Lobby by a string name_  |
| ClientThread  | GetClientByName(_String_)  | _Returns a ClientThread by string name_  |
| void  | DeleteLobby(_String_)  | _Deletes a lobby by a string name_  |
| void  | LeaveLobby(_ClientThread_, _String_)  | _Removes a ClientThread from a Lobby by the Lobbys string name_  |