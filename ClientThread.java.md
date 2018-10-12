# ClientThread Class
## Constructor
|   |   |
|---|---|
| ClientThread(_String_, _Socket_, _Server_)<br> | _Creates a new ClientThread object with the first argument as the name of the ClientThread, the second argument as the associated client Socket, and the third argument with the Server object passed down_ |

## Methods
|   |   |   |
|---|---|---|
| void  | run()  | _Override of the `Thread` class run() method_  |
| void  | CommandHandler(_String_)  | _Handles the commands_  |
| String  | getThreadname()  | _Returns the threadname of the ClientThread_  |
| String  | getPlayerName()  | _Returns the name of the player currently attached to the ClientThread_  |
| void  | setLobby(_Lobby_)  | _Sets the attached Lobby object of the ClientThread_  |
| void  | sendText(_String_)  | _Writes a string to the socket output of the ClientThread (Send a string to a client)_  |