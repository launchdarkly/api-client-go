# ApplicationViewCollectionRep

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Items** | Pointer to [**[]ApplicationViewSummaryRep**](ApplicationViewSummaryRep.md) | The views linked to the application | [optional] 
**TotalCount** | Pointer to **int32** | The number of views linked to the application | [optional] 

## Methods

### NewApplicationViewCollectionRep

`func NewApplicationViewCollectionRep() *ApplicationViewCollectionRep`

NewApplicationViewCollectionRep instantiates a new ApplicationViewCollectionRep object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewApplicationViewCollectionRepWithDefaults

`func NewApplicationViewCollectionRepWithDefaults() *ApplicationViewCollectionRep`

NewApplicationViewCollectionRepWithDefaults instantiates a new ApplicationViewCollectionRep object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetItems

`func (o *ApplicationViewCollectionRep) GetItems() []ApplicationViewSummaryRep`

GetItems returns the Items field if non-nil, zero value otherwise.

### GetItemsOk

`func (o *ApplicationViewCollectionRep) GetItemsOk() (*[]ApplicationViewSummaryRep, bool)`

GetItemsOk returns a tuple with the Items field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetItems

`func (o *ApplicationViewCollectionRep) SetItems(v []ApplicationViewSummaryRep)`

SetItems sets Items field to given value.

### HasItems

`func (o *ApplicationViewCollectionRep) HasItems() bool`

HasItems returns a boolean if a field has been set.

### GetTotalCount

`func (o *ApplicationViewCollectionRep) GetTotalCount() int32`

GetTotalCount returns the TotalCount field if non-nil, zero value otherwise.

### GetTotalCountOk

`func (o *ApplicationViewCollectionRep) GetTotalCountOk() (*int32, bool)`

GetTotalCountOk returns a tuple with the TotalCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalCount

`func (o *ApplicationViewCollectionRep) SetTotalCount(v int32)`

SetTotalCount sets TotalCount field to given value.

### HasTotalCount

`func (o *ApplicationViewCollectionRep) HasTotalCount() bool`

HasTotalCount returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


