# InputIntent

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kind** | Option<**Kind**> |  (enum: intent) | [optional][default to Intent]
**r#type** | Option<**String**> | Type identifier for intent objects | [optional][default to intent]
**name** | **String** | Unique name for the intent | 
**utterances** | **Vec<String>** | Training examples showing different ways users might express this intent | 
**slots** | Option<[**Vec<models::InputSlot>**](InputSlot.md)> | Slots to extract from utterances matching this intent | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


