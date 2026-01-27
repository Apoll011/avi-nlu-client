# Data1Inner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**r#type** | Option<**String**> | Type identifier for intent objects | [optional][default to intent]
**name** | **String** | Unique name for the intent | 
**values** | [**Vec<models::ValuesInner>**](ValuesInner.md) | List of entity values. Can be strings or lists of synonyms (first item is canonical value) | 
**automatically_extensible** | Option<**bool**> | Whether the engine can recognize values similar to but not exactly matching the provided values | [optional][default to true]
**use_synonyms** | Option<**bool**> | Whether to use synonym matching for entity resolution | [optional][default to true]
**matching_strictness** | Option<**f64**> | Strictness of entity matching (0.0 to 1.0). Higher values require closer matches | [optional][default to 1.0]
**utterances** | **Vec<String>** | Training examples showing different ways users might express this intent | 
**slots** | Option<[**Vec<models::InputSlot>**](InputSlot.md)> | Slots to extract from utterances matching this intent | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


