# End Points

**WIP** all contents of this page are subject to change.

**Current API version**: `macv1` (all current endpoints will be behind the `macv1/` directory)

**Do:** Remeber [best-practices](https://blog.dreamfactory.com/best-practices-for-naming-rest-api-endpoints/#:~:text=In%20general%2C%20URIs%20should%20be,.example.com%2FgetUsers.) when naming API endpoints.

***

## user

**Endpoint URL**: `macv1/user`
### GET

**Payload**:
```json
{
  "steamID64": ["xyz", "abc"]
}
```
> The payload shall consist of a list of `steamID64` values

**Response**:
```json
{
  "players": [
    "abc": {
     "gamename": "x",
     "accountDetails": [
      "name": "x",
      "pfp": "x",
      "steamID": {
        "steamID1": "x",
        "steamID3": "x",
        "steamID64": "abc"
      },
      "vacBans": "x",
      ...Any Other info you can find
     ],
     "team": "RED"
     "isClient": false,
     "gameData": {
       "kills": 0,
       "deaths": 0,
       ...
     },
     "verdict": "Suspicious",
    }
  ],
  "errors": {
    "xyz": "Player not found in game."
  },
}
```
> The response shall contain a `players` object for each player that was both provided in the payload, and found in the game. And an `errors` object for each player that the back-end could not return a `players` object for

### POST

**Payload**:
```json
{
  "<steamID64>": {
    "verdict": "abc"
  } 
}
```
> The payload shall contain a key-object pair where the key is the steamID64 of a desired user, and the object contains a single element, a key-value pair of `"verdict": < verdict string >`. This updates the back-end entry for the verdict of that player (defined by the steamID64).

**Response**:
```json
{
  "errors": {}
}
```
> The response shall contain an errors object that would detail any errors encountered whilst trying to update the specified players stored data.

