# AdaptiveTriggerInstruction

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Kind** | **string** |  | 
**VariationId** | **string** | The variation to serve. | 
**RuleId** | Pointer to **string** | The targeting rule whose in-progress release is stopped. Set this when the target is a rule. Leave it out when fallthrough is true. | [optional] 
**ReleaseId** | **string** | The automated release the trigger stops when it fires. Choose a release that is running on the trigger&#39;s flag and environment. | 
**Fallthrough** | Pointer to **bool** | Whether stopAutomatedRelease targets the flag&#39;s default rule. Set this to true when the instruction does not include a ruleId. | [optional] 
**FinalizationBehavior** | **string** | How stopAutomatedRelease finishes the release. The only accepted value is rollBackAllPhases. | 

## Methods

### NewAdaptiveTriggerInstruction

`func NewAdaptiveTriggerInstruction(kind string, variationId string, releaseId string, finalizationBehavior string, ) *AdaptiveTriggerInstruction`

NewAdaptiveTriggerInstruction instantiates a new AdaptiveTriggerInstruction object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAdaptiveTriggerInstructionWithDefaults

`func NewAdaptiveTriggerInstructionWithDefaults() *AdaptiveTriggerInstruction`

NewAdaptiveTriggerInstructionWithDefaults instantiates a new AdaptiveTriggerInstruction object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetKind

`func (o *AdaptiveTriggerInstruction) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *AdaptiveTriggerInstruction) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *AdaptiveTriggerInstruction) SetKind(v string)`

SetKind sets Kind field to given value.


### GetVariationId

`func (o *AdaptiveTriggerInstruction) GetVariationId() string`

GetVariationId returns the VariationId field if non-nil, zero value otherwise.

### GetVariationIdOk

`func (o *AdaptiveTriggerInstruction) GetVariationIdOk() (*string, bool)`

GetVariationIdOk returns a tuple with the VariationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVariationId

`func (o *AdaptiveTriggerInstruction) SetVariationId(v string)`

SetVariationId sets VariationId field to given value.


### GetRuleId

`func (o *AdaptiveTriggerInstruction) GetRuleId() string`

GetRuleId returns the RuleId field if non-nil, zero value otherwise.

### GetRuleIdOk

`func (o *AdaptiveTriggerInstruction) GetRuleIdOk() (*string, bool)`

GetRuleIdOk returns a tuple with the RuleId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRuleId

`func (o *AdaptiveTriggerInstruction) SetRuleId(v string)`

SetRuleId sets RuleId field to given value.

### HasRuleId

`func (o *AdaptiveTriggerInstruction) HasRuleId() bool`

HasRuleId returns a boolean if a field has been set.

### GetReleaseId

`func (o *AdaptiveTriggerInstruction) GetReleaseId() string`

GetReleaseId returns the ReleaseId field if non-nil, zero value otherwise.

### GetReleaseIdOk

`func (o *AdaptiveTriggerInstruction) GetReleaseIdOk() (*string, bool)`

GetReleaseIdOk returns a tuple with the ReleaseId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReleaseId

`func (o *AdaptiveTriggerInstruction) SetReleaseId(v string)`

SetReleaseId sets ReleaseId field to given value.


### GetFallthrough

`func (o *AdaptiveTriggerInstruction) GetFallthrough() bool`

GetFallthrough returns the Fallthrough field if non-nil, zero value otherwise.

### GetFallthroughOk

`func (o *AdaptiveTriggerInstruction) GetFallthroughOk() (*bool, bool)`

GetFallthroughOk returns a tuple with the Fallthrough field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFallthrough

`func (o *AdaptiveTriggerInstruction) SetFallthrough(v bool)`

SetFallthrough sets Fallthrough field to given value.

### HasFallthrough

`func (o *AdaptiveTriggerInstruction) HasFallthrough() bool`

HasFallthrough returns a boolean if a field has been set.

### GetFinalizationBehavior

`func (o *AdaptiveTriggerInstruction) GetFinalizationBehavior() string`

GetFinalizationBehavior returns the FinalizationBehavior field if non-nil, zero value otherwise.

### GetFinalizationBehaviorOk

`func (o *AdaptiveTriggerInstruction) GetFinalizationBehaviorOk() (*string, bool)`

GetFinalizationBehaviorOk returns a tuple with the FinalizationBehavior field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFinalizationBehavior

`func (o *AdaptiveTriggerInstruction) SetFinalizationBehavior(v string)`

SetFinalizationBehavior sets FinalizationBehavior field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


