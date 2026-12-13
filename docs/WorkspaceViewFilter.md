# WorkspaceViewFilter

One saved filter condition inside a workspace view filter group. The value shape follows the operator.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_field** | **str** | Attribute slug or UUID, a standard field (&#x60;id&#x60;, &#x60;created_at&#x60;, &#x60;updated_at&#x60;, &#x60;external_key&#x60;), a one-hop reference path &#x60;&lt;reference&gt;.&lt;attribute&gt;&#x60;, or &#x60;\&quot;__restricted__\&quot;&#x60; when hidden from the caller&#39;s role. | 
**operator** | **str** | Canonical filter operator: eq, neq, gt, gte, lt, lte, contains, not_contains, in, not_in, between, is_empty, is_not_empty | 
**value** | [**WorkspaceViewFilterValue**](WorkspaceViewFilterValue.md) |  | [optional] 
**is_active** | **bool** | Whether this filter condition is currently active in the saved view | [optional] [default to True]

## Example

```python
from omnismith_sdk.models.workspace_view_filter import WorkspaceViewFilter

# TODO update the JSON string below
json = "{}"
# create an instance of WorkspaceViewFilter from a JSON string
workspace_view_filter_instance = WorkspaceViewFilter.from_json(json)
# print the JSON string representation of the object
print(WorkspaceViewFilter.to_json())

# convert the object into a dict
workspace_view_filter_dict = workspace_view_filter_instance.to_dict()
# create an instance of WorkspaceViewFilter from a dict
workspace_view_filter_from_dict = WorkspaceViewFilter.from_dict(workspace_view_filter_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


