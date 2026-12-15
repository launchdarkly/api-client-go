# StopAutomatedReleaseAdaptiveTriggerInstruction

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Kind** | **string** |  | 
**ReleaseId** | **string** | The automated release the trigger stops when it fires. Choose a release that is running on the trigger&#39;s flag and environment. | 
**RuleId** | Pointer to **string** | The targeting rule whose in-progress release is stopped. Set this when the target is a rule. Leave it out when fallthrough is true. | [optional] 
**Fallthrough** | Pointer to **bool** | Whether stopAutomatedRelease targets the flag&#39;s default rule. Set this to true when the instruction does not include a ruleId. | [optional] 
**FinalizationBehavior** | **string** | How stopAutomatedRelease finishes the release. The only accepted value is rollBackAllPhases. | 

## Methods

### NewStopAutomatedReleaseAdaptiveTriggerInstruction

`func NewStopAutomatedReleaseAdaptiveTriggerInstruction(kind string, releaseId string, finalizationBehavior string, ) *StopAutomatedReleaseAdaptiveTriggerInstruction`

NewStopAutomatedReleaseAdaptiveTriggerInstruction instantiates a new StopAutomatedReleaseAdaptiveTriggerInstruction object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewStopAutomatedReleaseAdaptiveTriggerInstructionWithDefaults

`func NewStopAutomatedReleaseAdaptiveTriggerInstructionWithDefaults() *StopAutomatedReleaseAdaptiveTriggerInstruction`

NewStopAutomatedReleaseAdaptiveTriggerInstructionWithDefaults instantiates a new StopAutomatedReleaseAdaptiveTriggerInstruction object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetKind

`func (o *StopAutomatedReleaseAdaptiveTriggerInstruction) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *StopAutomatedReleaseAdaptiveTriggerInstruction) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *StopAutomatedReleaseAdaptiveTriggerInstruction) SetKind(v string)`

SetKind sets Kind field to given value.


### GetReleaseId

`func (o *StopAutomatedReleaseAdaptiveTriggerInstruction) GetReleaseId() string`

GetReleaseId returns the ReleaseId field if non-nil, zero value otherwise.

### GetReleaseIdOk

`func (o *StopAutomatedReleaseAdaptiveTriggerInstruction) GetReleaseIdOk() (*string, bool)`

GetReleaseIdOk returns a tuple with the ReleaseId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReleaseId

`func (o *StopAutomatedReleaseAdaptiveTriggerInstruction) SetReleaseId(v string)`

SetReleaseId sets ReleaseId field to given value.


### GetRuleId

`func (o *StopAutomatedReleaseAdaptiveTriggerInstruction) GetRuleId() string`

GetRuleId returns the RuleId field if non-nil, zero value otherwise.

### GetRuleIdOk

`func (o *StopAutomatedReleaseAdaptiveTriggerInstruction) GetRuleIdOk() (*string, bool)`

GetRuleIdOk returns a tuple with the RuleId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRuleId

`func (o *StopAutomatedReleaseAdaptiveTriggerInstruction) SetRuleId(v string)`

SetRuleId sets RuleId field to given value.

### HasRuleId

`func (o *StopAutomatedReleaseAdaptiveTriggerInstruction) HasRuleId() bool`

HasRuleId returns a boolean if a field has been set.

### GetFallthrough

`func (o *StopAutomatedReleaseAdaptiveTriggerInstruction) GetFallthrough() bool`

GetFallthrough returns the Fallthrough field if non-nil, zero value otherwise.

### GetFallthroughOk

`func (o *StopAutomatedReleaseAdaptiveTriggerInstruction) GetFallthroughOk() (*bool, bool)`

GetFallthroughOk returns a tuple with the Fallthrough field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFallthrough

`func (o *StopAutomatedReleaseAdaptiveTriggerInstruction) SetFallthrough(v bool)`

SetFallthrough sets Fallthrough field to given value.

### HasFallthrough

`func (o *StopAutomatedReleaseAdaptiveTriggerInstruction) HasFallthrough() bool`

HasFallthrough returns a boolean if a field has been set.

### GetFinalizationBehavior

`func (o *StopAutomatedReleaseAdaptiveTriggerInstruction) GetFinalizationBehavior() string`

GetFinalizationBehavior returns the FinalizationBehavior field if non-nil, zero value otherwise.

### GetFinalizationBehaviorOk

`func (o *StopAutomatedReleaseAdaptiveTriggerInstruction) GetFinalizationBehaviorOk() (*string, bool)`

GetFinalizationBehaviorOk returns a tuple with the FinalizationBehavior field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFinalizationBehavior

`func (o *StopAutomatedReleaseAdaptiveTriggerInstruction) SetFinalizationBehavior(v string)`

SetFinalizationBehavior sets FinalizationBehavior field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


