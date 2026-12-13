# ProjectInboundEndpointResponse

Project-level summary of an inbound webhook endpoint including template metadata and delivery health.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **UUID** |  | 
**name** | **str** |  | 
**template_id** | **UUID** |  | 
**template_name** | **str** |  | 
**template_slug** | **str** |  | 
**mode** | **str** |  | 
**preset** | **str** |  | 
**enabled** | **bool** |  | 
**url** | **str** |  | 
**last_delivery** | [**ProjectInboundEndpointResponseLastDelivery**](ProjectInboundEndpointResponseLastDelivery.md) |  | 
**last_signature_failure_at** | **datetime** |  | 

## Example

```python
from omnismith_sdk.models.project_inbound_endpoint_response import ProjectInboundEndpointResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ProjectInboundEndpointResponse from a JSON string
project_inbound_endpoint_response_instance = ProjectInboundEndpointResponse.from_json(json)
# print the JSON string representation of the object
print(ProjectInboundEndpointResponse.to_json())

# convert the object into a dict
project_inbound_endpoint_response_dict = project_inbound_endpoint_response_instance.to_dict()
# create an instance of ProjectInboundEndpointResponse from a dict
project_inbound_endpoint_response_from_dict = ProjectInboundEndpointResponse.from_dict(project_inbound_endpoint_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


