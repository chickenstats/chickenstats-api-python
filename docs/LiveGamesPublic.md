# LiveGamesPublic


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**game_id** | **int** | NHL game ID, such as 2026020001. | 
**game_date** | **str** | Date of the game, such as 2026-12-08. | 
**home_team** | **str** | Three-letter code of the home team, such as NSH. | 
**away_team** | **str** | Three-letter code of the away team, such as DAL. | 
**game_state** | **str** | State of the game as the NHL API gives it, such as LIVE or FINAL. | 
**period** | **int** | The period being played. | 
**time_remaining** | **str** | Time left in the period, such as 12:34. | 
**home_score** | **int** | Goals scored by the home team. | 
**away_score** | **int** | Goals scored by the away team. | 
**last_updated** | **datetime** | When the live scraper last wrote this game. | 
**xg_status** | **str** | Whether this game&#39;s live xG is filled in: &#39;scored&#39;; &#39;disabled&#39;, when live xG scoring is switched off and the xG columns are null on purpose; or &#39;failed&#39;, when scoring was tried and did not finish, so the xG columns are null until the next change to the game is scored. Null for a game not scored since this field was added. | [optional] 

## Example

```python
from chickenstats_api.models.live_games_public import LiveGamesPublic

# TODO update the JSON string below
json = "{}"
# create an instance of LiveGamesPublic from a JSON string
live_games_public_instance = LiveGamesPublic.from_json(json)
# print the JSON string representation of the object
print(LiveGamesPublic.to_json())

# convert the object into a dict
live_games_public_dict = live_games_public_instance.to_dict()
# create an instance of LiveGamesPublic from a dict
live_games_public_from_dict = LiveGamesPublic.from_dict(live_games_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


