# PbpFile


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** | Signed GET URL to the parquet file. | 
**expires_at** | **datetime** | When the URL stops working. | 
**season** | **int** | Season in the file, such as 20232024. | 
**rows** | **int** | Rows in the file. | 
**bytes** | **int** | Size of the file in bytes. | 
**updated_at** | **datetime** | When the file was written. | 

## Example

```python
from chickenstats_api.models.pbp_file import PbpFile

# TODO update the JSON string below
json = "{}"
# create an instance of PbpFile from a JSON string
pbp_file_instance = PbpFile.from_json(json)
# print the JSON string representation of the object
print(PbpFile.to_json())

# convert the object into a dict
pbp_file_dict = pbp_file_instance.to_dict()
# create an instance of PbpFile from a dict
pbp_file_from_dict = PbpFile.from_dict(pbp_file_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


