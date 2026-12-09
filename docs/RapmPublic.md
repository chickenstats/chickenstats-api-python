# RapmPublic


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | api_id, season, R and situation, joined by dashes: 8476887-20232024-R-EV. | [optional] 
**api_id** | **int** | The player&#39;s NHL API ID, such as 8476887. | [optional] 
**season** | **int** | Season, such as 20232024. 0 is the career, a minutes-weighted mean. | [optional] 
**session** | **str** | R: scores are fit on the regular season only. | [optional] 
**situation** | **str** | EV for even strength, PP for the power play, SH for shorthanded. | [optional] 
**team** | **str** | The player&#39;s team: for a traded player, the one he played most for. | [optional] 
**pos** | **str** | The player&#39;s position, such as C, L, R or D. | [optional] 
**pos2** | **str** | F for a forward, D for a defenseman. | [optional] 
**toi_minutes** | **float** | Minutes on the ice behind the offensive coefficients. | [optional] 
**def_toi_minutes** | **float** | Minutes on the ice behind the defensive coefficients. | [optional] 
**rapm_off** | **float** | Offensive RAPM on context xG: his effect on his team&#39;s. Higher is better. | [optional] 
**rapm_def** | **float** | Defensive RAPM on context xG: his effect on the opponents&#39;. Lower is better. | [optional] 
**off_coeff_corsi** | **float** | Offensive RAPM on shot attempts: his effect on his team&#39;s. Higher is better. | [optional] 
**off_coeff_goals** | **float** | Offensive RAPM on goals: his effect on his team&#39;s. Higher is better. | [optional] 
**def_coeff_corsi** | **float** | Defensive RAPM on shot attempts: his effect on the opponents&#39;. Lower is better. | [optional] 
**def_coeff_goals** | **float** | Defensive RAPM on goals: his effect on the opponents&#39;. Lower is better. | [optional] 
**metric_for_context_xg** | **float** | His team&#39;s context xG with him on the ice. | [optional] 
**metric_against_context_xg** | **float** | The opponents&#39; context xG with him on the ice. | [optional] 
**metric_diff_context_xg** | **float** | Context xG for minus against with him on the ice. | [optional] 
**metric_for_corsi** | **float** | His team&#39;s shot attempts with him on the ice. | [optional] 
**metric_against_corsi** | **float** | The opponents&#39; shot attempts with him on the ice. | [optional] 
**metric_diff_corsi** | **float** | Shot attempts for minus against with him on the ice. | [optional] 
**metric_for_goals** | **float** | His team&#39;s goals with him on the ice. | [optional] 
**metric_against_goals** | **float** | The opponents&#39; goals with him on the ice. | [optional] 
**metric_diff_goals** | **float** | Goals for minus against with him on the ice. | [optional] 
**on_ice_for_60_context_xg** | **float** | His team&#39;s context xG per 60 minutes with him on the ice. | [optional] 
**on_ice_against_60_context_xg** | **float** | The opponents&#39; context xG per 60 minutes with him on the ice. | [optional] 
**on_ice_diff_60_context_xg** | **float** | Context xG for minus against per 60 minutes with him on the ice. | [optional] 
**on_ice_for_60_corsi** | **float** | His team&#39;s shot attempts per 60 minutes with him on the ice. | [optional] 
**on_ice_against_60_corsi** | **float** | The opponents&#39; shot attempts per 60 minutes with him on the ice. | [optional] 
**on_ice_diff_60_corsi** | **float** | Shot attempts for minus against per 60 minutes with him on the ice. | [optional] 
**on_ice_for_60_goals** | **float** | His team&#39;s goals per 60 minutes with him on the ice. | [optional] 
**on_ice_against_60_goals** | **float** | The opponents&#39; goals per 60 minutes with him on the ice. | [optional] 
**on_ice_diff_60_goals** | **float** | Goals for minus against per 60 minutes with him on the ice. | [optional] 
**total_rapm_context_xg** | **float** | Offensive minus defensive RAPM on context xG: his net effect. | [optional] 
**total_rapm_corsi** | **float** | Offensive minus defensive RAPM on shot attempts: his net effect. | [optional] 
**total_rapm_goals** | **float** | Offensive minus defensive RAPM on goals: his net effect. | [optional] 
**off_coeff_context_xg_z** | **float** | off_coeff_context_xg as a z-score within pos2, season and situation. | [optional] 
**off_coeff_corsi_z** | **float** | off_coeff_corsi as a z-score within pos2, season and situation. | [optional] 
**off_coeff_goals_z** | **float** | off_coeff_goals as a z-score within pos2, season and situation. | [optional] 
**def_coeff_context_xg_z** | **float** | def_coeff_context_xg as a z-score within pos2, season and situation. | [optional] 
**def_coeff_corsi_z** | **float** | def_coeff_corsi as a z-score within pos2, season and situation. | [optional] 
**def_coeff_goals_z** | **float** | def_coeff_goals as a z-score within pos2, season and situation. | [optional] 
**metric_for_context_xg_z** | **float** | metric_for_context_xg as a z-score within pos2, season and situation. | [optional] 
**metric_against_context_xg_z** | **float** | metric_against_context_xg as a z-score within pos2, season and situation. | [optional] 
**metric_diff_context_xg_z** | **float** | metric_diff_context_xg as a z-score within pos2, season and situation. | [optional] 
**metric_for_corsi_z** | **float** | metric_for_corsi as a z-score within pos2, season and situation. | [optional] 
**metric_against_corsi_z** | **float** | metric_against_corsi as a z-score within pos2, season and situation. | [optional] 
**metric_diff_corsi_z** | **float** | metric_diff_corsi as a z-score within pos2, season and situation. | [optional] 
**metric_for_goals_z** | **float** | metric_for_goals as a z-score within pos2, season and situation. | [optional] 
**metric_against_goals_z** | **float** | metric_against_goals as a z-score within pos2, season and situation. | [optional] 
**metric_diff_goals_z** | **float** | metric_diff_goals as a z-score within pos2, season and situation. | [optional] 
**on_ice_for_60_context_xg_z** | **float** | on_ice_for_60_context_xg as a z-score within pos2, season and situation. | [optional] 
**on_ice_against_60_context_xg_z** | **float** | on_ice_against_60_context_xg as a z-score within pos2, season and situation. | [optional] 
**on_ice_diff_60_context_xg_z** | **float** | on_ice_diff_60_context_xg as a z-score within pos2, season and situation. | [optional] 
**on_ice_for_60_corsi_z** | **float** | on_ice_for_60_corsi as a z-score within pos2, season and situation. | [optional] 
**on_ice_against_60_corsi_z** | **float** | on_ice_against_60_corsi as a z-score within pos2, season and situation. | [optional] 
**on_ice_diff_60_corsi_z** | **float** | on_ice_diff_60_corsi as a z-score within pos2, season and situation. | [optional] 
**on_ice_for_60_goals_z** | **float** | on_ice_for_60_goals as a z-score within pos2, season and situation. | [optional] 
**on_ice_against_60_goals_z** | **float** | on_ice_against_60_goals as a z-score within pos2, season and situation. | [optional] 
**on_ice_diff_60_goals_z** | **float** | on_ice_diff_60_goals as a z-score within pos2, season and situation. | [optional] 
**total_rapm_context_xg_z** | **float** | total_rapm_context_xg as a z-score within pos2, season and situation. | [optional] 
**total_rapm_corsi_z** | **float** | total_rapm_corsi as a z-score within pos2, season and situation. | [optional] 
**total_rapm_goals_z** | **float** | total_rapm_goals as a z-score within pos2, season and situation. | [optional] 
**player** | **str** | The player&#39;s name, such as FILIP FORSBERG. | [optional] 
**eh_id** | **str** | The player&#39;s Evolving Hockey ID, such as FILIP.FORSBERG. | [optional] 

## Example

```python
from chickenstats_api.models.rapm_public import RapmPublic

# TODO update the JSON string below
json = "{}"
# create an instance of RapmPublic from a JSON string
rapm_public_instance = RapmPublic.from_json(json)
# print the JSON string representation of the object
print(RapmPublic.to_json())

# convert the object into a dict
rapm_public_dict = rapm_public_instance.to_dict()
# create an instance of RapmPublic from a dict
rapm_public_from_dict = RapmPublic.from_dict(rapm_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


