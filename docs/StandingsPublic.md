# StandingsPublic


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**season** | **int** |  | 
**team** | **str** |  | 
**points** | **int** |  | [optional] 
**points_percentage** | **float** | Points as a share of the points available, such as 0.604. | [optional] 
**wins** | **int** |  | [optional] 
**losses** | **int** |  | [optional] 
**otl** | **int** | Losses in overtime or the shootout. | [optional] 
**games_played** | **int** |  | [optional] 
**goals_scored** | **int** | Goals scored. | [optional] 
**goals_against** | **int** |  | [optional] 
**streak** | **str** | The current streak, W, L or OT and its length, such as W3. | [optional] 
**last_updated** | **datetime** | When these standings were loaded. | [optional] 

## Example

```python
from chickenstats_api.models.standings_public import StandingsPublic

# TODO update the JSON string below
json = "{}"
# create an instance of StandingsPublic from a JSON string
standings_public_instance = StandingsPublic.from_json(json)
# print the JSON string representation of the object
print(StandingsPublic.to_json())

# convert the object into a dict
standings_public_dict = standings_public_instance.to_dict()
# create an instance of StandingsPublic from a dict
standings_public_from_dict = StandingsPublic.from_dict(standings_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


