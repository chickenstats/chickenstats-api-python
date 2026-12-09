# RosterPublic


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**season** | **int** |  | [optional] 
**session** | **str** |  | [optional] 
**game_id** | **int** |  | [optional] 
**api_id** | **int** |  | [optional] 
**team** | **str** |  | [optional] 
**jersey** | **int** |  | [optional] 
**position** | **str** |  | [optional] 
**starter** | **int** |  | [optional] 
**rookie** | **int** | 1 for a rookie. | [optional] 
**captain** | **int** | 1 for the captain. | [optional] 
**alternate_captain** | **int** | 1 for an alternate captain. | [optional] 
**status** | **str** |  | [optional] 
**active** | **int** | 1 for a player on the active roster. | [optional] 
**player_name** | **str** | The player&#39;s name, such as FILIP FORSBERG. | [optional] 
**eh_id** | **str** | The player&#39;s Evolving Hockey ID, such as FILIP.FORSBERG. | [optional] 
**game_date** | **str** | Date of the game, such as 2023-10-10. | [optional] 

## Example

```python
from chickenstats_api.models.roster_public import RosterPublic

# TODO update the JSON string below
json = "{}"
# create an instance of RosterPublic from a JSON string
roster_public_instance = RosterPublic.from_json(json)
# print the JSON string representation of the object
print(RosterPublic.to_json())

# convert the object into a dict
roster_public_dict = roster_public_instance.to_dict()
# create an instance of RosterPublic from a dict
roster_public_from_dict = RosterPublic.from_dict(roster_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


