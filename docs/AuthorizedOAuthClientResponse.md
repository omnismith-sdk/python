# AuthorizedOAuthClientResponse

Summary of an external OAuth/MCP client currently authorized by the authenticated user.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**client_id** | **str** | OAuth client identifier | 
**client_name** | **str** | Human-readable display name of the OAuth client | 
**scopes** | **List[str]** | Granted OAuth scopes | 
**project_ids** | **List[UUID]** | Project UUIDs the user granted this client access to | 
**authorized_at** | **datetime** | ISO 8601 timestamp when the user first authorized this client | 
**last_used_at** | **datetime** | ISO 8601 timestamp of the most recent token issuance or refresh for this client | 

## Example

```python
from omnismith_sdk.models.authorized_o_auth_client_response import AuthorizedOAuthClientResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AuthorizedOAuthClientResponse from a JSON string
authorized_o_auth_client_response_instance = AuthorizedOAuthClientResponse.from_json(json)
# print the JSON string representation of the object
print(AuthorizedOAuthClientResponse.to_json())

# convert the object into a dict
authorized_o_auth_client_response_dict = authorized_o_auth_client_response_instance.to_dict()
# create an instance of AuthorizedOAuthClientResponse from a dict
authorized_o_auth_client_response_from_dict = AuthorizedOAuthClientResponse.from_dict(authorized_o_auth_client_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


