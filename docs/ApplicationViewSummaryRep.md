# ApplicationViewSummaryRep

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ViewKey** | **string** | Key of the view | 
**ViewName** | Pointer to **string** | Name of the view | [optional] 
**ProjectKey** | **string** | Key of the project the view belongs to | 
**AutoLinkEnabled** | Pointer to **bool** | Whether observations for the application are automatically linked to the view | [optional] 

## Methods

### NewApplicationViewSummaryRep

`func NewApplicationViewSummaryRep(viewKey string, projectKey string, ) *ApplicationViewSummaryRep`

NewApplicationViewSummaryRep instantiates a new ApplicationViewSummaryRep object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewApplicationViewSummaryRepWithDefaults

`func NewApplicationViewSummaryRepWithDefaults() *ApplicationViewSummaryRep`

NewApplicationViewSummaryRepWithDefaults instantiates a new ApplicationViewSummaryRep object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetViewKey

`func (o *ApplicationViewSummaryRep) GetViewKey() string`

GetViewKey returns the ViewKey field if non-nil, zero value otherwise.

### GetViewKeyOk

`func (o *ApplicationViewSummaryRep) GetViewKeyOk() (*string, bool)`

GetViewKeyOk returns a tuple with the ViewKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetViewKey

`func (o *ApplicationViewSummaryRep) SetViewKey(v string)`

SetViewKey sets ViewKey field to given value.


### GetViewName

`func (o *ApplicationViewSummaryRep) GetViewName() string`

GetViewName returns the ViewName field if non-nil, zero value otherwise.

### GetViewNameOk

`func (o *ApplicationViewSummaryRep) GetViewNameOk() (*string, bool)`

GetViewNameOk returns a tuple with the ViewName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetViewName

`func (o *ApplicationViewSummaryRep) SetViewName(v string)`

SetViewName sets ViewName field to given value.

### HasViewName

`func (o *ApplicationViewSummaryRep) HasViewName() bool`

HasViewName returns a boolean if a field has been set.

### GetProjectKey

`func (o *ApplicationViewSummaryRep) GetProjectKey() string`

GetProjectKey returns the ProjectKey field if non-nil, zero value otherwise.

### GetProjectKeyOk

`func (o *ApplicationViewSummaryRep) GetProjectKeyOk() (*string, bool)`

GetProjectKeyOk returns a tuple with the ProjectKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectKey

`func (o *ApplicationViewSummaryRep) SetProjectKey(v string)`

SetProjectKey sets ProjectKey field to given value.


### GetAutoLinkEnabled

`func (o *ApplicationViewSummaryRep) GetAutoLinkEnabled() bool`

GetAutoLinkEnabled returns the AutoLinkEnabled field if non-nil, zero value otherwise.

### GetAutoLinkEnabledOk

`func (o *ApplicationViewSummaryRep) GetAutoLinkEnabledOk() (*bool, bool)`

GetAutoLinkEnabledOk returns a tuple with the AutoLinkEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutoLinkEnabled

`func (o *ApplicationViewSummaryRep) SetAutoLinkEnabled(v bool)`

SetAutoLinkEnabled sets AutoLinkEnabled field to given value.

### HasAutoLinkEnabled

`func (o *ApplicationViewSummaryRep) HasAutoLinkEnabled() bool`

HasAutoLinkEnabled returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


