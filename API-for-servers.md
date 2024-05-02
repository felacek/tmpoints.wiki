### Log in and authenticate

Path: `/points/login`

Method: POST

Header: `Content-Type: application/json`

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
      "streak": <the player's current streak>: int,
      "completeableQuests": <array of quests>:
        [{
          "id": <id of the quest, send this to tmpoints>: int,
          "name": <unique name of the quest>: string,
          "description": <the thing to display to players what they should do>: string,
          "type": <type of the quest>: "FINISHES|AUTHOR|LOCAL|DEDI|MISC",
          "goal": <required amount/time/whatever to get>: int,
          "reward": <points awarded for completing>: int,
          "amount": <how many times total to complete the task to finish the quest>: int,
          "remaining": <how many times remaining to complete the task to finish the quest>: int,
          "server": <login of the only server this quest can be completed on, null if can be completed on any server>: string
        }]
    }]
}
```

### Map changed

Path: `/points/map`

Method: POST

Headers (these apply for all other `/points` calls thenceforward):
```http request
Content-Type: application/json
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

Path: `/points/join/<player login>`

Method: POST

Response:
```json
{
  "login": <player login>: string,
  "points": <amount of points>: int,
  "streak": <the player's current streak>: int,
  "completeableQuests": <array of quests>:
    [{
      "id": <id of the quest, send this to tmpoints>: int,
      "name": <unique name of the quest>: string,
      "description": <the thing to display to players what they should do>: string,
      "type": <type of the quest>: "FINISHES|AUTHOR|LOCAL|DEDI|MISC",
      "goal": <required amount/time/whatever to get>: int,
      "reward": <points awarded for completing>: int,
      "amount": <how many times total to complete the task to finish the quest>: int,
      "remaining": <how many times remaining to complete the task to finish the quest>: int,
      "server": <login of the only server this quest can be completed on, null if can be completed on any server>: string
    }]  
}
```

### Player left

Path: `/points/leave/<player login>`

Method: POST

### Player finished

Path: `/points/finished/<player login>`

Method: POST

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
      "streak": <the player's current streak>: int,
      "completeableQuests": <array of quests>:
        [{
          "id": <id of the quest, send this to tmpoints>: int,
          "name": <unique name of the quest>: string,
          "description": <the thing to display to players what they should do>: string,
          "type": <type of the quest>: "FINISHES|AUTHOR|LOCAL|DEDI|MISC",
          "goal": <required amount/time/whatever to get>: int,
          "reward": <points awarded for completing>: int,
          "amount": <how many times total to complete the task to finish the quest>: int,
          "remaining": <how many times remaining to complete the task to finish the quest>: int,
          "server": <login of the only server this quest can be completed on, null if can be completed on any server>: string
        }]
    },
  "completedQuests": <array of quests completed by doing this finish>:
    [{
      "id": <id of the quest, send this to tmpoints>: int,
      "name": <unique name of the quest>: string,
      "description": <the thing to display to players what they should do>: string,
      "type": <type of the quest>: "FINISHES|AUTHOR|LOCAL|DEDI|MISC",
      "goal": <required amount/time/whatever to get>: int,
      "reward": <points awarded for completing>: int,
      "amount": <how many times total to complete the task to finish the quest>: int,
      "remaining": <how many times remaining to complete the task to finish the quest>: int,
      "server": <login of the only server this quest can be completed on, null if can be completed on any server>: string
    }]
}
```

### Complete a non-mapfinish-based quest

Path: `/points/complete-misc/<player login>/<quest id>`

Method: POST

Response (it's the exact same):
```json
{
  "player": <this again>:
    {
      "login": <player login>: string,
      "points": <amount of points>: int,
      "streak": <the player's current streak>: int,
      "completeableQuests": <array of quests>:
        [{
          "id": <id of the quest, send this to tmpoints>: int,
          "name": <unique name of the quest>: string,
          "description": <the thing to display to players what they should do>: string,
          "type": <type of the quest>: "FINISHES|AUTHOR|LOCAL|DEDI|MISC",
          "goal": <required amount/time/whatever to get>: int,
          "reward": <points awarded for completing>: int,
          "amount": <how many times total to complete the task to finish the quest>: int,
          "remaining": <how many times remaining to complete the task to finish the quest>: int,
          "server": <login of the only server this quest can be completed on, null if can be completed on any server>: string
        }]
    },
  "completedQuests": <array of quests completed by doing this finish>:
    [{
      "id": <id of the quest, send this to tmpoints>: int,
      "name": <unique name of the quest>: string,
      "description": <the thing to display to players what they should do>: string,
      "type": <type of the quest>: "FINISHES|AUTHOR|LOCAL|DEDI|MISC",
      "goal": <required amount/time/whatever to get>: int,
      "reward": <points awarded for completing>: int,
      "amount": <how many times total to complete the task to finish the quest>: int,
      "remaining": <how many times remaining to complete the task to finish the quest>: int,
      "server": <login of the only server this quest can be completed on, null if can be completed on any server>: string
    }]
}
```
