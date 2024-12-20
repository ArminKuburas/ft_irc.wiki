Schema summary of how IRC Server flow works.

The left side of the diagram represents the running Server. The right part two irssi clients.

``` bash
.
├── SERVER
├── init
├── listen/
│   └── <<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<< /connect 127.0.0.1 PASS (irssi A)
├── >> accept connection/
│   └── <<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<< PRIVMSG FriendUser :Hey, how are you? (irssi A)
├── read(buffer)
├── rawMessage = std::string(buffer)
├── Message msg(rawMessage)
├── cmd = msg.getCommand()
└── switch(cmd)/
    ├── case 'JOIN':/
    │   └── Server.join(msg)
    ├── case 'PRIVMSG'/
    │   └── Server.privmsg(msg)
    ├── ...
    ├── >> :CoolUser123!user@host PRIVMSG FriendUser :Hey, how are you?
    └── >>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>> < CoolUser123 > Hey, how are you? (irssi B)
```

Example of initial handling of server and client connection

``` bash
# Examples of first interactions
<-----------------------------------------/connect 127.0.0.1 PORT [PASS] #sent from irssi
<< CAP LS 302        #what server actually receives
# what server returns
>> :server.name CAP * LS :multi-prefix away-notify account-notify message-tags # normal server
>> :server.name CAP * LS :  
                                                   # our no feature server
#after negotiation irssi >> server
<< NICK YourNickname
<< USER username 0 * :Real Name

#return from server if OK irssi << server
>>:server.name 001 CoolUser123 :Welcome to the IRC Network CoolUser123!myusername@your.hostname
```

Commands to implement

| **COMMAND** | **Description**                                      | **Mandatory** | **Nice to have** | **Not needed** |
| ----------- | ---------------------------------------------------- | :-----------: | :--------------: | :------------: |
| NICK        | Set user nickname                                    |       x       |                  |                |
| USER        | Set user info (for initial registration)             |       x       |                  |                |
| PASS        | Authenticate with a password                         |       x       |                  |                |
| PRIVMSG     | Send private messages to users/channels              |       x       |                  |                |
| JOIN        | Join a channel                                       |       x       |                  |                |
| PART        | Leave a channel                                      |       x       |                  |                |
| QUIT        | Disconnect from the server                           |       x       |                  |                |
| PING        | Keep alive message to check connection               |               |        x         |                |
| PONG        | Response to PING command                             |               |        x         |                |
| NOTICE      | Send a message without auto-replies                  |               |                  |       x        |
| WHO         | Query the list of users on a channel                 |               |        x         |                |
| WHOIS       | Query information about a specific user              |               |        x         |                |
| WHOWAS      | Query info about a recently disconnected user        |               |                  |       x        |
| LIST        | List all available channels                          |               |        x         |                |
| OPER        | Log in as an IRC operator                            |               |                  |       x        |
| KICK        | Eject a client from the channel                      |       x       |                  |                |
| INVITE      | Invite a client to a channel                         |       x       |                  |                |
| TOPIC       | Change or view the channel topic                     |       x       |                  |                |
| MODE        | Change channel mode (i, t, k, o, i)                  |       x       |                  |                |
| KILL        | Forcefully disconnect a user                         |               |                  |       x        |
| REHASH      | Reload server configuration                          |               |                  |       x        |
| RESTART     | Restart the server                                   |               |                  |       x        |
| WALLOPS     | Send a global message to all operators               |               |                  |       x        |
| DIE         | Shut down the server                                 |               |                  |       x        |
| SERVER      | Establish a connection between two servers           |               |                  |       x        |
| SQUIT       | Disconnect a linked server                           |               |                  |       x        |
| LINKS       | Display a list of linked servers                     |               |                  |       x        |
| TRACE       | Trace the route of a user or server connection       |               |                  |       x        |
| STATS       | Get server statistics                                |               |        x         |                |
| ADMIN       | Get administrative information about a server        |               |                  |       x        |
| INFO        | Get information about the server software and uptime |               |                  |       x        |


