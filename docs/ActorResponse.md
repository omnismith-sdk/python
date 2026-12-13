# ActorResponse

Structured attribution identifying the principal that initiated a write or event

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kind** | **str** | Principal category | 
**id** | **str** | Principal identifier (user UUID, OAuth client id, \&quot;assistant\&quot;, token UUID, automation UUID, or inbound endpoint UUID) | 
**name** | **str** | Human-readable principal display name (user email, OAuth client name, \&quot;Assistant\&quot;, token name, automation name, or inbound endpoint name) | 

## Example

```python
from omnismith_sdk.models.actor_response import ActorResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ActorResponse from a JSON string
actor_response_instance = ActorResponse.from_json(json)
# print the JSON string representation of the object
print(ActorResponse.to_json())

# convert the object into a dict
actor_response_dict = actor_response_instance.to_dict()
# create an instance of ActorResponse from a dict
actor_response_from_dict = ActorResponse.from_dict(actor_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


