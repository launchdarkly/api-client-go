# RequestTimeoutErrorRep

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Code** | **string** | Specific error code encountered | 
**Message** | **string** | Description of the error | 

## Methods

### NewRequestTimeoutErrorRep

`func NewRequestTimeoutErrorRep(code string, message string, ) *RequestTimeoutErrorRep`

NewRequestTimeoutErrorRep instantiates a new RequestTimeoutErrorRep object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewRequestTimeoutErrorRepWithDefaults

`func NewRequestTimeoutErrorRepWithDefaults() *RequestTimeoutErrorRep`

NewRequestTimeoutErrorRepWithDefaults instantiates a new RequestTimeoutErrorRep object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCode

`func (o *RequestTimeoutErrorRep) GetCode() string`

GetCode returns the Code field if non-nil, zero value otherwise.

### GetCodeOk

`func (o *RequestTimeoutErrorRep) GetCodeOk() (*string, bool)`

GetCodeOk returns a tuple with the Code field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCode

`func (o *RequestTimeoutErrorRep) SetCode(v string)`

SetCode sets Code field to given value.


### GetMessage

`func (o *RequestTimeoutErrorRep) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *RequestTimeoutErrorRep) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *RequestTimeoutErrorRep) SetMessage(v string)`

SetMessage sets Message field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


