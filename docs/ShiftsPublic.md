# ShiftsPublic


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**season** | **int** |  | [optional] 
**session** | **str** |  | [optional] 
**game_id** | **int** |  | [optional] 
**api_id** | **int** |  | [optional] 
**team** | **str** |  | [optional] 
**shift_count** | **int** |  | [optional] 
**period** | **int** |  | [optional] 
**start_time_seconds** | **int** |  | [optional] 
**end_time_seconds** | **int** |  | [optional] 
**duration_seconds** | **int** |  | [optional] 
**goalie** | **int** |  | [optional] [default to 0]
**is_home** | **int** |  | [optional] 
**is_away** | **int** |  | [optional] 
**player_name** | **str** | The player&#39;s name, such as FILIP FORSBERG. | [optional] 
**eh_id** | **str** | The player&#39;s Evolving Hockey ID, such as FILIP.FORSBERG. | [optional] 
**game_date** | **str** | Date of the game, such as 2023-10-10. | [optional] 

## Example

```python
from chickenstats_api.models.shifts_public import ShiftsPublic

# TODO update the JSON string below
json = "{}"
# create an instance of ShiftsPublic from a JSON string
shifts_public_instance = ShiftsPublic.from_json(json)
# print the JSON string representation of the object
print(ShiftsPublic.to_json())

# convert the object into a dict
shifts_public_dict = shifts_public_instance.to_dict()
# create an instance of ShiftsPublic from a dict
shifts_public_from_dict = ShiftsPublic.from_dict(shifts_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


