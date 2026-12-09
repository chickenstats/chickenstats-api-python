# PredGoalRow


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**game_id** | **int** |  | [optional] 
**event_idx** | **int** |  | [optional] 
**season** | **int** |  | [optional] 
**session** | **str** |  | [optional] 
**event** | **str** |  | [optional] 
**period** | **int** |  | [optional] 
**period_seconds** | **int** |  | [optional] 
**player_1_api_id** | **int** |  | [optional] 
**base_xg** | **float** |  | [optional] 
**context_xg** | **float** |  | [optional] 
**pred_goal** | **float** |  | [optional] 
**player_1** | **str** |  | [optional] 
**game_date** | **str** |  | [optional] 

## Example

```python
from chickenstats_api.models.pred_goal_row import PredGoalRow

# TODO update the JSON string below
json = "{}"
# create an instance of PredGoalRow from a JSON string
pred_goal_row_instance = PredGoalRow.from_json(json)
# print the JSON string representation of the object
print(PredGoalRow.to_json())

# convert the object into a dict
pred_goal_row_dict = pred_goal_row_instance.to_dict()
# create an instance of PredGoalRow from a dict
pred_goal_row_from_dict = PredGoalRow.from_dict(pred_goal_row_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


