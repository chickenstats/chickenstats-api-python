# LinesGame


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**game_id** | **int** | NHL game ID, such as 2023020001. | [optional] 
**period** | **int** | Period, such as 1, 2 or 3; 4 and up are overtime. Null on a whole-game row. | [optional] 
**toi** | **float** |  | [optional] 
**gf** | **int** |  | [optional] [default to 0]
**ga** | **int** |  | [optional] [default to 0]
**gf_adj** | **float** |  | [optional] [default to 0]
**ga_adj** | **float** |  | [optional] [default to 0]
**hdgf** | **int** |  | [optional] [default to 0]
**hdga** | **int** |  | [optional] [default to 0]
**base_xgf** | **float** |  | [optional] [default to 0]
**base_xga** | **float** |  | [optional] [default to 0]
**base_xgf_adj** | **float** |  | [optional] [default to 0]
**base_xga_adj** | **float** |  | [optional] [default to 0]
**context_xgf** | **float** |  | [optional] [default to 0]
**context_xga** | **float** |  | [optional] [default to 0]
**context_xgf_adj** | **float** |  | [optional] [default to 0]
**context_xga_adj** | **float** |  | [optional] [default to 0]
**xgf** | **float** |  | [optional] [default to 0]
**xga** | **float** |  | [optional] [default to 0]
**xgf_adj** | **float** |  | [optional] [default to 0]
**xga_adj** | **float** |  | [optional] [default to 0]
**sf** | **int** |  | [optional] [default to 0]
**sa** | **int** |  | [optional] [default to 0]
**sf_adj** | **float** |  | [optional] [default to 0]
**sa_adj** | **float** |  | [optional] [default to 0]
**hdsf** | **int** |  | [optional] [default to 0]
**hdsa** | **int** |  | [optional] [default to 0]
**ff** | **int** |  | [optional] [default to 0]
**fa** | **int** |  | [optional] [default to 0]
**ff_adj** | **float** |  | [optional] [default to 0]
**fa_adj** | **float** |  | [optional] [default to 0]
**hdff** | **int** |  | [optional] [default to 0]
**hdfa** | **int** |  | [optional] [default to 0]
**cf** | **int** |  | [optional] [default to 0]
**ca** | **int** |  | [optional] [default to 0]
**cf_adj** | **float** |  | [optional] [default to 0]
**ca_adj** | **float** |  | [optional] [default to 0]
**bsf** | **int** |  | [optional] [default to 0]
**bsa** | **int** |  | [optional] [default to 0]
**bsf_adj** | **float** |  | [optional] [default to 0]
**bsa_adj** | **float** |  | [optional] [default to 0]
**msf** | **int** |  | [optional] [default to 0]
**msa** | **int** |  | [optional] [default to 0]
**msf_adj** | **float** |  | [optional] [default to 0]
**msa_adj** | **float** |  | [optional] [default to 0]
**hdmsf** | **int** |  | [optional] [default to 0]
**hdmsa** | **int** |  | [optional] [default to 0]
**teammate_block** | **int** |  | [optional] [default to 0]
**teammate_block_adj** | **float** |  | [optional] [default to 0]
**opp_teammate_block** | **int** |  | [optional] 
**opp_teammate_block_adj** | **float** |  | [optional] 
**give** | **int** |  | [optional] 
**take** | **int** |  | [optional] 
**ozs** | **int** |  | [optional] 
**nzs** | **int** |  | [optional] 
**dzs** | **int** |  | [optional] 
**otf** | **int** |  | [optional] 
**hf** | **int** |  | [optional] [default to 0]
**ht** | **int** |  | [optional] [default to 0]
**ozf** | **int** |  | [optional] [default to 0]
**nzf** | **int** |  | [optional] [default to 0]
**dzf** | **int** |  | [optional] [default to 0]
**fow** | **int** |  | [optional] [default to 0]
**fol** | **int** |  | [optional] [default to 0]
**ozfw** | **int** |  | [optional] [default to 0]
**ozfl** | **int** |  | [optional] [default to 0]
**nzfw** | **int** |  | [optional] [default to 0]
**nzfl** | **int** |  | [optional] [default to 0]
**dzfw** | **int** |  | [optional] [default to 0]
**dzfl** | **int** |  | [optional] [default to 0]
**pent0** | **int** |  | [optional] [default to 0]
**pent2** | **int** |  | [optional] [default to 0]
**pent4** | **int** |  | [optional] [default to 0]
**pent5** | **int** |  | [optional] [default to 0]
**pent10** | **int** |  | [optional] [default to 0]
**pend0** | **int** |  | [optional] [default to 0]
**pend2** | **int** |  | [optional] [default to 0]
**pend4** | **int** |  | [optional] [default to 0]
**pend5** | **int** |  | [optional] [default to 0]
**pend10** | **int** |  | [optional] [default to 0]
**season** | **int** |  | [optional] 
**session** | **str** |  | [optional] 
**team** | **str** |  | [optional] 
**opp_team** | **str** |  | [optional] 
**strength_state** | **str** |  | [optional] 
**score_state** | **str** |  | [optional] 
**forwards_api_id** | **str** |  | [optional] 
**defense_api_id** | **str** |  | [optional] 
**own_goalie_api_id** | **int** |  | [optional] 
**opp_forwards_api_id** | **str** |  | [optional] 
**opp_defense_api_id** | **str** |  | [optional] 
**opp_goalie_api_id** | **int** |  | [optional] 
**forwards** | **str** | Names of the row&#39;s team&#39;s forwards on the ice, as in forwards_api_id. | [optional] 
**defense** | **str** | Names of the row&#39;s team&#39;s defensemen on the ice, as in defense_api_id. | [optional] 
**own_goalie** | **str** | Name of the row&#39;s team&#39;s goalie, own_goalie_api_id. | [optional] 
**opp_forwards** | **str** | Names of the opposing forwards on the ice, as in opp_forwards_api_id. | [optional] 
**opp_defense** | **str** | Names of the opposing defensemen on the ice, as in opp_defense_api_id. | [optional] 
**opp_goalie** | **str** | Name of the opposing goalie, opp_goalie_api_id. | [optional] 
**game_date** | **str** | Date of the game, such as 2023-10-10. | [optional] 

## Example

```python
from chickenstats_api.models.lines_game import LinesGame

# TODO update the JSON string below
json = "{}"
# create an instance of LinesGame from a JSON string
lines_game_instance = LinesGame.from_json(json)
# print the JSON string representation of the object
print(LinesGame.to_json())

# convert the object into a dict
lines_game_dict = lines_game_instance.to_dict()
# create an instance of LinesGame from a dict
lines_game_from_dict = LinesGame.from_dict(lines_game_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


