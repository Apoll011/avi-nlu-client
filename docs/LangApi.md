# \LangApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**extract_datetime_lang_parse_extract_datetime_get**](LangApi.md#extract_datetime_lang_parse_extract_datetime_get) | **GET** /lang/parse/extract_datetime | Extract Datetime
[**extract_duration_lang_parse_extract_duration_get**](LangApi.md#extract_duration_lang_parse_extract_duration_get) | **GET** /lang/parse/extract_duration | Extract Duration
[**extract_number_lang_parse_extract_number_get**](LangApi.md#extract_number_lang_parse_extract_number_get) | **GET** /lang/parse/extract_number | Extract Number
[**extract_numbers_lang_parse_extract_numbers_get**](LangApi.md#extract_numbers_lang_parse_extract_numbers_get) | **GET** /lang/parse/extract_numbers | Extract Numbers
[**is_fractional_lang_parse_is_fractional_get**](LangApi.md#is_fractional_lang_parse_is_fractional_get) | **GET** /lang/parse/is_fractional | Is Fractional
[**lang_base_lang_get**](LangApi.md#lang_base_lang_get) | **GET** /lang/ | Lang Base
[**nice_duration_lang_format_nice_duration_get**](LangApi.md#nice_duration_lang_format_nice_duration_get) | **GET** /lang/format/nice_duration | Nice Duration
[**nice_number_lang_format_nice_number_get**](LangApi.md#nice_number_lang_format_nice_number_get) | **GET** /lang/format/nice_number | Nice Number
[**nice_relative_time_lang_format_nice_relative_time_get**](LangApi.md#nice_relative_time_lang_format_nice_relative_time_get) | **GET** /lang/format/nice_relative_time | Nice Relative Time
[**nice_time_lang_format_nice_time_get**](LangApi.md#nice_time_lang_format_nice_time_get) | **GET** /lang/format/nice_time | Nice Time
[**normalize_lang_parse_normalize_get**](LangApi.md#normalize_lang_parse_normalize_get) | **GET** /lang/parse/normalize | Normalize
[**pronounce_number_lang_format_pronounce_number_get**](LangApi.md#pronounce_number_lang_format_pronounce_number_get) | **GET** /lang/format/pronounce_number | Pronounce Number



## extract_datetime_lang_parse_extract_datetime_get

> serde_json::Value extract_datetime_lang_parse_extract_datetime_get(text, lang)
Extract Datetime

Extracts date and time information from a sentence.  Parses many of the common ways that humans express dates and times, including relative dates like \"5 days from today\", \"tomorrow', and \"Tuesday\".  Vague terminology are given arbitrary values, like:     - morning = 8 AM     - afternoon = 3 PM     - evening = 7 PM  If a time isn't supplied or implied, the function defaults to 12 AM  Args:     text (str): the text to be interpreted     lang (str): the BCP-47 code for the language to use, None uses default  Returns:     [:obj:`datetime`, :obj:`str`]: 'datetime' is the extracted date         as a datetime object in the local timezone.         'leftover_string' is the original phrase with all date and time         related keywords stripped out. See examples for further         clarification          Returns 'None' if no date or time related text is found.  Examples:      >>> extract_datetime(     ... \"What is the weather like the day after tomorrow?\",     ... datetime(2017, 6, 30, 00, 00)     ... )     [datetime.datetime(2017, 7, 2, 0, 0), 'what is weather like']      >>> extract_datetime(     ... \"Set up an appointment 2 weeks from Sunday at 5 pm\",     ... datetime(2016, 2, 19, 00, 00)     ... )     [datetime.datetime(2016, 3, 6, 17, 0), 'set up appointment']      >>> extract_datetime(     ... \"Set up an appointment\",     ... datetime(2016, 2, 19, 00, 00)     ... )     None

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**text** | [**serde_json::Value**](SerdeJson__Value.md) |  | [required] |
**lang** | Option<[**serde_json::Value**](SerdeJson__Value.md)> |  |  |[default to ]

### Return type

[**serde_json::Value**](serde_json::Value.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## extract_duration_lang_parse_extract_duration_get

> serde_json::Value extract_duration_lang_parse_extract_duration_get(text, lang)
Extract Duration

Convert an english phrase into a number of seconds  Convert things like:  * \"10 minute\" * \"2 and a half hours\" * \"3 days 8 hours 10 minutes and 49 seconds\"  into an int, representing the total number of seconds.  The words used in the duration will be consumed, and the remainder returned.  As an example, \"set a timer for 5 minutes\" would return ``(300, \"set a timer for\")``.  Args:     text (str): string containing a duration     lang (str, optional): an optional BCP-47 language code, if omitted                           the default language will be used.  Returns:     (timedelta, str):                 A tuple containing the duration and the remaining text                 not consumed in the parsing. The first value will                 be None if no duration is found. The text returned                 will have whitespace stripped from the ends.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**text** | [**serde_json::Value**](SerdeJson__Value.md) |  | [required] |
**lang** | Option<[**serde_json::Value**](SerdeJson__Value.md)> |  |  |[default to ]

### Return type

[**serde_json::Value**](serde_json::Value.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## extract_number_lang_parse_extract_number_get

> serde_json::Value extract_number_lang_parse_extract_number_get(text, short_scale, ordinals, lang)
Extract Number

Takes in a string and extracts a number.  Args:     text (str): the string to extract a number from     short_scale (bool): Use \"short scale\" or \"long scale\" for large         numbers -- over a million.  The default is short scale, which         is now common in most English speaking countries.         See https://en.wikipedia.org/wiki/Names_of_large_numbers     ordinals (bool): consider ordinal numbers, e.g. third=3 instead of 1/3     lang (str, optional): an optional BCP-47 language code, if omitted                           the default language will be used. Returns:     (int, float or False): The number extracted or False if the input                            text contains no numbers

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**text** | [**serde_json::Value**](SerdeJson__Value.md) |  | [required] |
**short_scale** | Option<[**serde_json::Value**](SerdeJson__Value.md)> |  |  |[default to true]
**ordinals** | Option<[**serde_json::Value**](SerdeJson__Value.md)> |  |  |[default to false]
**lang** | Option<[**serde_json::Value**](SerdeJson__Value.md)> |  |  |[default to ]

### Return type

[**serde_json::Value**](serde_json::Value.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## extract_numbers_lang_parse_extract_numbers_get

> serde_json::Value extract_numbers_lang_parse_extract_numbers_get(text, short_scale, ordinals, lang)
Extract Numbers

Takes in a string and extracts a list of numbers.  Args:     text (str): the string to extract a number from     short_scale (bool): Use \"short scale\" or \"long scale\" for large         numbers -- over a million.  The default is short scale, which         is now common in most English speaking countries.         See https://en.wikipedia.org/wiki/Names_of_large_numbers     ordinals (bool): consider ordinal numbers, e.g. third=3 instead of 1/3     lang (str, optional): an optional BCP-47 language code, if omitted                           the default language will be used. Returns:     list: list of extracted numbers as floats, or empty list if none found

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**text** | **String** |  | [required] |
**short_scale** | Option<**bool**> |  |  |[default to true]
**ordinals** | Option<**bool**> |  |  |[default to false]
**lang** | Option<**String**> |  |  |[default to ]

### Return type

[**serde_json::Value**](serde_json::Value.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## is_fractional_lang_parse_is_fractional_get

> serde_json::Value is_fractional_lang_parse_is_fractional_get(input_str, short_scale, lang)
Is Fractional

This function takes the given text and checks if it is a fraction. Used by most of the number exractors.  Will return False on phrases that *contain* a fraction. Only detects exact matches. To pull a fraction from a string, see extract_number()  Args:     input_str (str): the string to check if fractional     short_scale (bool): use short scale if True, long scale if False     lang (str, optional): an optional BCP-47 language code, if omitted                           the default language will be used. Returns:     (bool) or (float): False if not a fraction, otherwise the fraction

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**input_str** | [**serde_json::Value**](SerdeJson__Value.md) |  | [required] |
**short_scale** | Option<[**serde_json::Value**](SerdeJson__Value.md)> |  |  |[default to true]
**lang** | Option<[**serde_json::Value**](SerdeJson__Value.md)> |  |  |[default to ]

### Return type

[**serde_json::Value**](serde_json::Value.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## lang_base_lang_get

> serde_json::Value lang_base_lang_get()
Lang Base

### Parameters

This endpoint does not need any parameter.

### Return type

[**serde_json::Value**](serde_json::Value.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## nice_duration_lang_format_nice_duration_get

> serde_json::Value nice_duration_lang_format_nice_duration_get(duration, lang, speech)
Nice Duration

Convert duration in seconds to a nice spoken timespan  Examples:    duration = 60  ->  \"1:00\" or \"one minute\"    duration = 163  ->  \"2:43\" or \"two minutes forty three seconds\"  Args:     duration: time, in seconds     lang (str, optional): an optional BCP-47 language code, if omitted                           the default language will be used.     speech (bool): format for speech (True) or display (False)  Returns:     str: timespan as a string

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**duration** | **i32** |  | [required] |
**lang** | Option<[**serde_json::Value**](SerdeJson__Value.md)> |  |  |[default to ]
**speech** | Option<[**serde_json::Value**](SerdeJson__Value.md)> |  |  |[default to true]

### Return type

[**serde_json::Value**](serde_json::Value.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## nice_number_lang_format_nice_number_get

> serde_json::Value nice_number_lang_format_nice_number_get(number, lang, speech, denominators)
Nice Number

Format a float to human readable functions  This function formats a float to human understandable functions. Like 4.5 becomes 4 and a half for speech and 4 1/2 for text Args:     number (int or float): the float to format     lang (str, optional): an optional BCP-47 language code, if omitted                           the default language will be used.     speech (bool): format for speech (True) or display (False)     denominators (iter of ints): denominators to use, default [1 .. 20] Returns:     (str): The formatted string.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**number** | [**serde_json::Value**](SerdeJson__Value.md) |  | [required] |
**lang** | Option<[**serde_json::Value**](SerdeJson__Value.md)> |  |  |[default to ]
**speech** | Option<[**serde_json::Value**](SerdeJson__Value.md)> |  |  |[default to true]
**denominators** | Option<[**serde_json::Value**](SerdeJson__Value.md)> |  |  |[default to []]

### Return type

[**serde_json::Value**](serde_json::Value.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## nice_relative_time_lang_format_nice_relative_time_get

> serde_json::Value nice_relative_time_lang_format_nice_relative_time_get(when, relative_to, lang)
Nice Relative Time

Create a relative phrase to roughly describe the period between two datetimes.  Examples are \"25 seconds\", \"tomorrow\", \"7 days\".  Note: The reported period is currently limited to a number of days. Longer       periods such as multiple weeks or months will be reported in days.  Args:     when (datetime): Local timezone     relative_to (datetime): Baseline for relative time, default is now()     lang (str, optional): Defaults to \"en-us\". Returns:     str: Relative description of the given time

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**when** | [**serde_json::Value**](SerdeJson__Value.md) |  | [required] |
**relative_to** | Option<[**serde_json::Value**](SerdeJson__Value.md)> |  |  |
**lang** | Option<[**serde_json::Value**](SerdeJson__Value.md)> |  |  |

### Return type

[**serde_json::Value**](serde_json::Value.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## nice_time_lang_format_nice_time_get

> serde_json::Value nice_time_lang_format_nice_time_get(dt, lang, speech, use_24hour, use_ampm)
Nice Time

Format a time to a comfortable human format  For example, generate 'five thirty' for speech or '5:30' for text display.  Args:     dt (datetime): date to format (assumes already in local timezone)     lang (str, optional): an optional BCP-47 language code, if omitted                           the default language will be used.     speech (bool): format for speech (default/True) or display (False)     use_24hour (bool): output in 24-hour/military or 12-hour format     use_ampm (bool): include the am/pm for 12-hour format     variant (string): alternative time system to be used, string must                       match language specific mappings Returns:     (str): The formatted time string

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**dt** | Option<[**serde_json::Value**](SerdeJson__Value.md)> |  |  |
**lang** | Option<[**serde_json::Value**](SerdeJson__Value.md)> |  |  |[default to ]
**speech** | Option<[**serde_json::Value**](SerdeJson__Value.md)> |  |  |[default to true]
**use_24hour** | Option<[**serde_json::Value**](SerdeJson__Value.md)> |  |  |[default to false]
**use_ampm** | Option<[**serde_json::Value**](SerdeJson__Value.md)> |  |  |[default to false]

### Return type

[**serde_json::Value**](serde_json::Value.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## normalize_lang_parse_normalize_get

> serde_json::Value normalize_lang_parse_normalize_get(text, lang, remove_articles)
Normalize

Prepare a string for parsing  This function prepares the given text for parsing by making numbers consistent, getting rid of contractions, etc.  Args:     text (str): the string to normalize     lang (str, optional): an optional BCP-47 language code, if omitted                           the default language will be used.     remove_articles (bool): whether to remove articles (like 'a', or                             'the'). True by default.  Returns:     (str): The normalized string.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**text** | [**serde_json::Value**](SerdeJson__Value.md) |  | [required] |
**lang** | Option<[**serde_json::Value**](SerdeJson__Value.md)> |  |  |[default to ]
**remove_articles** | Option<[**serde_json::Value**](SerdeJson__Value.md)> |  |  |[default to true]

### Return type

[**serde_json::Value**](serde_json::Value.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## pronounce_number_lang_format_pronounce_number_get

> serde_json::Value pronounce_number_lang_format_pronounce_number_get(number, lang, places)
Pronounce Number

Convert a number to it's spoken equivalent  For example, '5' would be 'five'  Args:     number: the number to pronounce     lang (str, optional): an optional BCP-47 language code, if omitted                           the default language will be used.     places (int): number of decimal places to express, default 2 Returns:     (str): The pronounced number

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**number** | **i32** |  | [required] |
**lang** | Option<[**serde_json::Value**](SerdeJson__Value.md)> |  |  |[default to ]
**places** | Option<[**serde_json::Value**](SerdeJson__Value.md)> |  |  |[default to 2]

### Return type

[**serde_json::Value**](serde_json::Value.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

