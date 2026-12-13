# WorkspaceViewFilterValue

A string for eq / neq / gt / gte / lt / lte / contains / not_contains; a non-empty list of strings for in / not_in; exactly `[lower, upper]` for between; null or omitted for is_empty / is_not_empty (or masked restricted fields).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------

## Example

```python
from omnismith_sdk.models.workspace_view_filter_value import WorkspaceViewFilterValue

# TODO update the JSON string below
json = "{}"
# create an instance of WorkspaceViewFilterValue from a JSON string
workspace_view_filter_value_instance = WorkspaceViewFilterValue.from_json(json)
# print the JSON string representation of the object
print(WorkspaceViewFilterValue.to_json())

# convert the object into a dict
workspace_view_filter_value_dict = workspace_view_filter_value_instance.to_dict()
# create an instance of WorkspaceViewFilterValue from a dict
workspace_view_filter_value_from_dict = WorkspaceViewFilterValue.from_dict(workspace_view_filter_value_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


