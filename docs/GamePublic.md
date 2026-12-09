# GamePublic


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**game_id** | **int** |  | [optional] 
**season** | **int** |  | [optional] 
**session** | **str** |  | [optional] 
**game_date** | **str** |  | [optional] 
**start_time** | **str** |  | [optional] 
**start_time_utc** | **datetime** | Start of the game in UTC. | [optional] 
**game_state** | **str** |  | [optional] 
**game_schedule_state** | **str** | Schedule state as the NHL API gives it, such as OK or PPD. | [optional] 
**game_outcome** | **str** | How the game ended as the NHL API gives it: REG, OT or SO. | [optional] 
**home_team** | **str** |  | [optional] 
**away_team** | **str** |  | [optional] 
**home_score** | **int** |  | [optional] 
**away_score** | **int** |  | [optional] 
**venue** | **str** |  | [optional] 
**venue_location** | **str** | The venue&#39;s city. | [optional] 
**venue_timezone** | **str** |  | [optional] 
**neutral_site** | **int** |  | [optional] 

## Example

```python
from chickenstats_api.models.game_public import GamePublic

# TODO update the JSON string below
json = "{}"
# create an instance of GamePublic from a JSON string
game_public_instance = GamePublic.from_json(json)
# print the JSON string representation of the object
print(GamePublic.to_json())

# convert the object into a dict
game_public_dict = game_public_instance.to_dict()
# create an instance of GamePublic from a dict
game_public_from_dict = GamePublic.from_dict(game_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


