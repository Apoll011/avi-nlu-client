# InputIntent

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**r#type** | Option<**Type**> |  (enum: intent) | [optional][default to Intent]
**name** | **String** | Unique name for the intent | 
**utterances** | **Vec<String>** | Training examples showing different ways users might express this intent | 
**slots** | Option<[**Vec<models::InputSlot>**](InputSlot.md)> | Slots to extract from utterances matching this intent | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


