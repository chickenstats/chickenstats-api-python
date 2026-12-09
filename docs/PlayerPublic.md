# PlayerPublic


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**api_id** | **int** |  | [optional] 
**eh_id** | **str** |  | [optional] 
**name** | **str** | The player&#39;s name, such as FILIP FORSBERG. | [optional] 
**position** | **str** |  | [optional] 
**shoots** | **str** | A skater&#39;s shooting hand, L or R. | [optional] 
**catches** | **str** | A goalie&#39;s catching hand, L or R. | [optional] 
**birth_date** | **date** | Date of birth. | [optional] 
**birth_city** | **str** | City of birth. | [optional] 
**birth_state_province** | **str** | State or province of birth. | [optional] 
**birth_country** | **str** | Country of birth. | [optional] 
**nationality** | **str** | Nationality. | [optional] 
**height** | **float** | Height in inches. | [optional] 
**weight** | **int** | Weight in pounds. | [optional] 

## Example

```python
from chickenstats_api.models.player_public import PlayerPublic

# TODO update the JSON string below
json = "{}"
# create an instance of PlayerPublic from a JSON string
player_public_instance = PlayerPublic.from_json(json)
# print the JSON string representation of the object
print(PlayerPublic.to_json())

# convert the object into a dict
player_public_dict = player_public_instance.to_dict()
# create an instance of PlayerPublic from a dict
player_public_from_dict = PlayerPublic.from_dict(player_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


