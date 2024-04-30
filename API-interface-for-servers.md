### For both registering new servers and logging in, do NOT lose this password cause then I have to manually change it

Path: `/server/login`

Header: `Content-type: application/json`

Body:
```json
{
  "login": <server login>: string,
  "password": <tmpoints password>: string,
  "currentMapUid": <the uid of the current map>: string,
  "currentMapAuthorTime": <author time of the current map in ms>: int,
  "playerLogins": <array of logins of currently online players>: [string]
}
```

Response (if OK):
```json
{
  "token": <authorization token, to be put in the Authorization header>: string,
  "players": <array of players and their completeable quests>:
    [{
      "login": <player login>: string,
      "points": <amount of points>: int,
      "completeableQuests": <array of quests>:
        [{
          "name": <unique name of the quest>: string,
          "description": <the thing to display to players what they should do>: string,
          "type": <type of the quest>: "FINISHES|AUTHOR|LOCAL|DEDI|MISC",
          "goal": <required amount/time/whatever to get>: int,
          "reward": <points awarded for completing>: int,
          "server": <login of the only server this quest can be completed on, null if can be completed on any server>: string,
          "id": <id of the quest, send this to tmpoints>: int
        }]
    }]
}
```

### Map changed

Path: `/server/map`

Headers (these apply for all other `/server` calls):
```http request
Content-type: application-json
Authorization: Bearer <token>
```

Body:
```json
{
  "currentMapUid": <uid>: string,
  "currentMapAuthorTime": <AT in ms>: int
}
```

Response: empty

### Player joined

Path: `/server/join/<player login>`

Response:
```json
{
  "login": <player login>: string,
  "points": <amount of points>: int,
  "completeableQuests": <array of quests>:
    [{
      "name": <unique name of the quest>: string,
      "description": <the thing to display to players what they should do>: string,
      "type": <type of the quest>: "FINISHES|AUTHOR|LOCAL|DEDI|MISC",
      "goal": <required amount/time/whatever to get>: int,
      "reward": <points awarded for completing>: int,
      "server": <login of the only server this quest can be completed on, null if can be completed on any server>: string,
      "id": <id of the quest, send this to tmpoints>: int
    }]  
}
```

### Player left

Path: `/server/leave/<player login>`

### Player finished

Path: `/server/finished/<player login>`

Body:
```json
{
  "time": <in ms>: int,
  "local": <which local record the player got>: int = 0,
  "dedi": <which dedimania record the player got>: int = 0,
  "improved": <did the player improve?>: bool = true
}
```

Response:
```json
{
  "player": <this again>:
    {
      "login": <player login>: string,
      "points": <amount of points>: int,
      "completeableQuests": <array of quests>:
        [{
          "name": <unique name of the quest>: string,
          "description": <the thing to display to players what they should do>: string,
          "type": <type of the quest>: "FINISHES|AUTHOR|LOCAL|DEDI|MISC",
          "goal": <required amount/time/whatever to get>: int,
          "reward": <points awarded for completing>: int,
          "server": <login of the only server this quest can be completed on, null if can be completed on any server>: string,
          "id": <id of the quest, send this to tmpoints>: int
        }]
    },
  "completedQuests": <array of quests completed by doing this finish>:
    [{
      "name": <unique name of the quest>: string,
      "description": <the thing to display to players what they should do>: string,
      "type": <type of the quest>: "FINISHES|AUTHOR|LOCAL|DEDI|MISC",
      "goal": <required amount/time/whatever to get>: int,
      "reward": <points awarded for completing>: int,
      "server": <login of the only server this quest can be completed on, null if can be completed on any server>: string,
      "id": <id of the quest, send this to tmpoints>: int
    }]
}
```

### Complete a non-mapfinish-based quest

Path: `/server/complete-misc/<player login>/<quest id>`

Response (it's the exact same):
```json
{
  "player": <this again>:
    {
      "login": <player login>: string,
      "points": <amount of points>: int,
      "completeableQuests": <array of quests>:
        [{
          "name": <unique name of the quest>: string,
          "description": <the thing to display to players what they should do>: string,
          "type": <type of the quest>: "FINISHES|AUTHOR|LOCAL|DEDI|MISC",
          "goal": <required amount/time/whatever to get>: int,
          "reward": <points awarded for completing>: int,
          "server": <login of the only server this quest can be completed on, null if can be completed on any server>: string,
          "id": <id of the quest, send this to tmpoints>: int
        }]
    },
  "completedQuests": <array of quests completed by doing this finish>:
    [{
      "name": <unique name of the quest>: string,
      "description": <the thing to display to players what they should do>: string,
      "type": <type of the quest>: "FINISHES|AUTHOR|LOCAL|DEDI|MISC",
      "goal": <required amount/time/whatever to get>: int,
      "reward": <points awarded for completing>: int,
      "server": <login of the only server this quest can be completed on, null if can be completed on any server>: string,
      "id": <id of the quest, send this to tmpoints>: int
    }]
}
```
