# UpdateWorkspaceViewRequest

Payload for updating workspace view / pane configuration

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Updated display label for the view pane tab or header | [optional] 
**filter_groups** | **List[List[WorkspaceViewFilter]]** | Grouped OR-of-AND filter conditions applied to entities in this view: conditions inside a group are AND-ed, groups are OR-ed. &#x60;[]&#x60; applies no filter, &#x60;[[a, b]]&#x60; is &#x60;a AND b&#x60;, &#x60;[[a], [b, c]]&#x60; is &#x60;a OR (b AND c)&#x60;. Each condition has &#x60;{field, operator, value, is_active}&#x60;. Non-canonical operators, flat arrays, empty groups, or invalid value shapes are refused with 422. Omit to keep the current filter groups; pass &#x60;[]&#x60; to clear them. | [optional] 
**search_string** | **str** | Updated search query string applied to entities in this view | [optional] 
**search_mode** | **str** | Updated search execution mode (keyword or semantic) | [optional] 
**sort** | [**UpdateWorkspaceViewRequestSort**](UpdateWorkspaceViewRequestSort.md) |  | [optional] 
**display_mode** | **str** | Updated presentation layout mode (table or grid) | [optional] 
**displayed_columns** | **List[str]** | Updated list of attribute UUIDs or slugs to display as columns in table mode (e.g. [\&quot;title\&quot;, \&quot;platform\&quot;, \&quot;status\&quot;, \&quot;scheduled_date\&quot;]) | [optional] 
**pane_order** | **int** | Updated display sequence index within the workspace layout | [optional] 
**group_by** | **str** | Attribute slug or UUID to split the records into collapsible sections by, one per value, each with its own count and pages (e.g. \&quot;platform\&quot;). Must be a list, reference, string, number, boolean, date or datetime attribute of the bound template. Cannot be combined with search_mode \&quot;semantic\&quot;. Omit to keep the current grouping; null clears it (flat list). | [optional] 

## Example

```python
from omnismith_sdk.models.update_workspace_view_request import UpdateWorkspaceViewRequest

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateWorkspaceViewRequest from a JSON string
update_workspace_view_request_instance = UpdateWorkspaceViewRequest.from_json(json)
# print the JSON string representation of the object
print(UpdateWorkspaceViewRequest.to_json())

# convert the object into a dict
update_workspace_view_request_dict = update_workspace_view_request_instance.to_dict()
# create an instance of UpdateWorkspaceViewRequest from a dict
update_workspace_view_request_from_dict = UpdateWorkspaceViewRequest.from_dict(update_workspace_view_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


