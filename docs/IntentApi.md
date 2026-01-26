# \IntentApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**define_the_intent_and_entities_intent_recognition_populate_post**](IntentApi.md#define_the_intent_and_entities_intent_recognition_populate_post) | **POST** /intent_recognition/populate | Define The Intent And Entities
[**recognize_intent_from_sentence_intent_recognition_get**](IntentApi.md#recognize_intent_from_sentence_intent_recognition_get) | **GET** /intent_recognition/ | Recognize Intent From Sentence
[**returns_the_instaled_engines_intent_recognition_installed_get**](IntentApi.md#returns_the_instaled_engines_intent_recognition_installed_get) | **GET** /intent_recognition/installed | Returns The Instaled Engines
[**train_or_reuse_the_intent_recognition_engine_intent_recognition_engine_post**](IntentApi.md#train_or_reuse_the_intent_recognition_engine_intent_recognition_engine_post) | **POST** /intent_recognition/engine | Train Or Reuse The Intent Recognition Engine



## define_the_intent_and_entities_intent_recognition_populate_post

> models::Created define_the_intent_and_entities_intent_recognition_populate_post(data)
Define The Intent And Entities

Set the current lang dataset

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**data** | [**Data**](Data.md) |  | [required] |

### Return type

[**models::Created**](Created.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## recognize_intent_from_sentence_intent_recognition_get

> models::RecognizedInput recognize_intent_from_sentence_intent_recognition_get(text)
Recognize Intent From Sentence

This will recognize the intent from a givin sentence and return the result parsed

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**text** | **String** |  | [required] |

### Return type

[**models::RecognizedInput**](Recognized-Input.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## returns_the_instaled_engines_intent_recognition_installed_get

> models::Installed returns_the_instaled_engines_intent_recognition_installed_get()
Returns The Instaled Engines

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::Installed**](Installed.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## train_or_reuse_the_intent_recognition_engine_intent_recognition_engine_post

> models::EngineTrain train_or_reuse_the_intent_recognition_engine_intent_recognition_engine_post(r#type)
Train Or Reuse The Intent Recognition Engine

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**r#type** | Option<[**models::EngineTrainType**](Models__EngineTrainType.md)> |  |  |[default to reuse]

### Return type

[**models::EngineTrain**](EngineTrain.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

