# CreateWorkspaceViewRequest

Payload for adding a new view / pane to a workspace

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**template_id** | **str** | Target template UUID or slug defining entity schema bound to this view pane | 
**name** | **str** | Display label for the view pane tab or header (e.g. \&quot;Telegram Channel Hub\&quot;, \&quot;All Pipeline\&quot;) | 
**filter_groups** | **List[List[WorkspaceViewFilter]]** | Grouped OR-of-AND filter conditions applied to entities in this view: conditions inside a group are AND-ed, groups are OR-ed. &#x60;[]&#x60; applies no filter, &#x60;[[a, b]]&#x60; is &#x60;a AND b&#x60;, &#x60;[[a], [b, c]]&#x60; is &#x60;a OR (b AND c)&#x60;. Each condition has &#x60;{field, operator, value, is_active}&#x60;. Non-canonical operators, flat arrays, empty groups, or invalid value shapes are refused with 422. | [optional] 
**search_string** | **str** | Initial search query string applied to entities in this view | [optional] 
**search_mode** | **str** | Search execution mode (keyword text search or semantic vector similarity search) | [optional] [default to 'keyword']
**sort** | [**CreateWorkspaceViewRequestSort**](CreateWorkspaceViewRequestSort.md) |  | [optional] 
**display_mode** | **str** | Presentation layout type for entity records (table or card grid) | [optional] [default to 'table']
**displayed_columns** | **List[str]** | List of attribute UUIDs or slugs to display as columns in table mode (e.g. [\&quot;title\&quot;, \&quot;platform\&quot;, \&quot;status\&quot;, \&quot;scheduled_date\&quot;]) | [optional] 
**pane_order** | **int** | Display sequence index of this pane within the workspace layout | [optional] 
**group_by** | **str** | Attribute slug or UUID to split the records into collapsible sections by, one per value, each with its own count and pages (e.g. \&quot;platform\&quot;). Must be a list, reference, string, number, boolean, date or datetime attribute of the bound template. Cannot be combined with search_mode \&quot;semantic\&quot;. Null or omitted renders a flat list. | [optional] 

## Example

```python
from omnismith_sdk.models.create_workspace_view_request import CreateWorkspaceViewRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CreateWorkspaceViewRequest from a JSON string
create_workspace_view_request_instance = CreateWorkspaceViewRequest.from_json(json)
# print the JSON string representation of the object
print(CreateWorkspaceViewRequest.to_json())

# convert the object into a dict
create_workspace_view_request_dict = create_workspace_view_request_instance.to_dict()
# create an instance of CreateWorkspaceViewRequest from a dict
create_workspace_view_request_from_dict = CreateWorkspaceViewRequest.from_dict(create_workspace_view_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


