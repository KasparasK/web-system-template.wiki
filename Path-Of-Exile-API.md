[API Documentation](https://www.pathofexile.com/developer/docs/api-resources)

## Entity
Ladder<br>
* id (Required) - (string) The id (name) of the league for the ladder you want to retrieve.
* limit (Optional) - (int) Specifies the number of ladder entries to include. Default: 20, Max: 200.
* offset (Optional) - (int) Specifies the offset to the first ladder entry to include. Default: 0.
* type (Optional) - (string) Specifies the type of ladder, options: [league (default), pvp, labyrinth]
* track (Optional) - (bool) Adds unique IDs for each character returned. These can be used when name conflicts occur. Default: true
* accountName (Optional) - (string) League only: Filters by account name within the first 15000 results.
* difficulty (Optional) - (string) labyrinth only: Standard (1), Cruel (2) or Merciless (3)
* start (Optional) - (timestamp) Labyrinth only: Timestamp of the ladder you want.

## Restrictions
* limit - Min: 1, Max: 200.
* offset - Min: 0, Max: 14999.
* type - league (default), pvp, labyrinth=
* difficulty - Standard (1), Cruel (2) or Merciless (3)
* start - "2017-08-15T12:00:00.000Z" format
# API definition

## 5 HTTP Methods used:
GET whole ladder - api.pathofexile.com/ladders/{{ID}} <br>
GET offset entries - api.pathofexile.com/ladders/{{ID}}?offset={{OFFSET_ID}}<br>
GET get specific type of ladder - api.pathofexile.com/ladders/{{ID}}?type={{TYPE_NAME}}&difficulty={{DIFFICULTY_SETTING}} <br>
GET specific account details within the ladder api.pathofexile.com/ladders/{{ID}}?accountName={{ACCOUNT_ID}} <br>
GET specific number of ladder entries. Default: 20, Max: 200. - api.pathofexile.com/ladders/{{ID}}?limit={{ENTRIES_COUNT}} <br>
## URI
/ladders/{{ID}} <br>
/ladders/{{ID}}?offset={{OFFSET_ID}}<br>
/ladders/{{ID}}?type={{TYPE_NAME}}&difficulty={{DIFFICULTY_SETTING}} <br>
/ladders/{{ID}}?accountName={{ACCOUNT_ID}} <br>
/ladders/{{ID}}?limit={{ENTRIES_COUNT}} <br>
# UI definition

## UI structure definition
Main window will have a table with some amount of players in the ladder displayed. It will be possible to search for a player by name, or change what players are displayed.<br>
Hopefully it will be possible to click on a player in the table and view extended details
## Views
https://wireframe.cc/VqRdSw<br>
https://wireframe.cc/5cplxb