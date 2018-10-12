# Game Class
## Constructor
|   |   |
|---|---|
| Game(_List&lt;ClientThread&gt;_)<br> | _Creates a new Game object with a list of > ClientThreads_  |

## Methods
|   |   |   |
|---|---|---|
| String  | GetRules()  | _Gets the rules of the game_  |
| List&lt;ClientThread&gt;  | GetPlayers()  | _Gets the list of players_  |
| void  | SetPlaying(_boolean_)  | _Sets whether the game is ongoing or not_  |
| boolean  | isPlaying()  | _Returns whether or not the game is ongoing or not_  |
| void  | Broadcast(_String_)  | _Broadcasts a string to all clients in the game_  |
| void  | SetAction(_Player_, _Action_)  | _Sets and broadcasts a players action in the game_ **DEPRECATED**  |
| void  | SetSaying(_Player_, _String_)  | _Sets and broadcasts a players chat-message in a specific range_ **DEPRECATED**  |
