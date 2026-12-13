# ListProjectInboundEndpoints200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[ProjectInboundEndpointResponse]**](ProjectInboundEndpointResponse.md) |  | [optional] 

## Example

```python
from omnismith_sdk.models.list_project_inbound_endpoints200_response import ListProjectInboundEndpoints200Response

# TODO update the JSON string below
json = "{}"
# create an instance of ListProjectInboundEndpoints200Response from a JSON string
list_project_inbound_endpoints200_response_instance = ListProjectInboundEndpoints200Response.from_json(json)
# print the JSON string representation of the object
print(ListProjectInboundEndpoints200Response.to_json())

# convert the object into a dict
list_project_inbound_endpoints200_response_dict = list_project_inbound_endpoints200_response_instance.to_dict()
# create an instance of ListProjectInboundEndpoints200Response from a dict
list_project_inbound_endpoints200_response_from_dict = ListProjectInboundEndpoints200Response.from_dict(list_project_inbound_endpoints200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


