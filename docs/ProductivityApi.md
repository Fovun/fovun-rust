# \ProductivityApi

All URIs are relative to *https://app.fovun.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**clone_automation_rule**](ProductivityApi.md#clone_automation_rule) | **POST** /api/v1/accounts/{account_id}/automation_rules/{automation_rule_id}/clone | Clone an automation rule
[**create_automation_rule**](ProductivityApi.md#create_automation_rule) | **POST** /api/v1/accounts/{account_id}/automation_rules | Create an automation rule
[**create_canned_response**](ProductivityApi.md#create_canned_response) | **POST** /api/v1/accounts/{account_id}/canned_responses | Create a canned response
[**create_custom_attribute_definition**](ProductivityApi.md#create_custom_attribute_definition) | **POST** /api/v1/accounts/{account_id}/custom_attribute_definitions | Create a custom attribute
[**create_label**](ProductivityApi.md#create_label) | **POST** /api/v1/accounts/{account_id}/labels | Create a label
[**create_macro**](ProductivityApi.md#create_macro) | **POST** /api/v1/accounts/{account_id}/macros | Create a macro
[**delete_automation_rule**](ProductivityApi.md#delete_automation_rule) | **DELETE** /api/v1/accounts/{account_id}/automation_rules/{automation_rule_id} | Delete an automation rule
[**delete_canned_response**](ProductivityApi.md#delete_canned_response) | **DELETE** /api/v1/accounts/{account_id}/canned_responses/{canned_response_id} | Delete a canned response
[**delete_custom_attribute_definition**](ProductivityApi.md#delete_custom_attribute_definition) | **DELETE** /api/v1/accounts/{account_id}/custom_attribute_definitions/{custom_attribute_id} | Delete a custom attribute
[**delete_label**](ProductivityApi.md#delete_label) | **DELETE** /api/v1/accounts/{account_id}/labels/{label_id} | Delete a label
[**delete_macro**](ProductivityApi.md#delete_macro) | **DELETE** /api/v1/accounts/{account_id}/macros/{macro_id} | Delete a macro
[**get_automation_rule**](ProductivityApi.md#get_automation_rule) | **GET** /api/v1/accounts/{account_id}/automation_rules/{automation_rule_id} | Show an automation rule
[**get_custom_attribute_definition**](ProductivityApi.md#get_custom_attribute_definition) | **GET** /api/v1/accounts/{account_id}/custom_attribute_definitions/{custom_attribute_id} | Show a custom attribute
[**get_label**](ProductivityApi.md#get_label) | **GET** /api/v1/accounts/{account_id}/labels/{label_id} | Show a label
[**get_macro**](ProductivityApi.md#get_macro) | **GET** /api/v1/accounts/{account_id}/macros/{macro_id} | Show a macro
[**list_automation_rules**](ProductivityApi.md#list_automation_rules) | **GET** /api/v1/accounts/{account_id}/automation_rules | List automation rules
[**list_canned_responses**](ProductivityApi.md#list_canned_responses) | **GET** /api/v1/accounts/{account_id}/canned_responses | List canned responses
[**list_custom_attribute_definitions**](ProductivityApi.md#list_custom_attribute_definitions) | **GET** /api/v1/accounts/{account_id}/custom_attribute_definitions | List custom attributes
[**list_labels**](ProductivityApi.md#list_labels) | **GET** /api/v1/accounts/{account_id}/labels | List labels
[**list_macros**](ProductivityApi.md#list_macros) | **GET** /api/v1/accounts/{account_id}/macros | List macros
[**update_canned_response**](ProductivityApi.md#update_canned_response) | **PATCH** /api/v1/accounts/{account_id}/canned_responses/{canned_response_id} | Update a canned response
[**update_label**](ProductivityApi.md#update_label) | **PATCH** /api/v1/accounts/{account_id}/labels/{label_id} | Update a label
[**update_macro**](ProductivityApi.md#update_macro) | **PATCH** /api/v1/accounts/{account_id}/macros/{macro_id} | Update a macro



## clone_automation_rule

> models::CloneAutomationRuleResponse clone_automation_rule(account_id, automation_rule_id)
Clone an automation rule

Requires the `automations:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**automation_rule_id** | **String** |  | [required] |

### Return type

[**models::CloneAutomationRuleResponse**](CloneAutomationRuleResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_automation_rule

> models::CreateAutomationRuleResponse create_automation_rule(account_id, create_automation_rule_request)
Create an automation rule

Requires the `automations:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**create_automation_rule_request** | [**CreateAutomationRuleRequest**](CreateAutomationRuleRequest.md) |  | [required] |

### Return type

[**models::CreateAutomationRuleResponse**](CreateAutomationRuleResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_canned_response

> models::CannedResponse create_canned_response(account_id, create_canned_response_request)
Create a canned response

Requires the `canned_responses:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**create_canned_response_request** | [**CreateCannedResponseRequest**](CreateCannedResponseRequest.md) |  | [required] |

### Return type

[**models::CannedResponse**](CannedResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_custom_attribute_definition

> models::CustomAttributeDefinition create_custom_attribute_definition(account_id, create_custom_attribute_definition_request)
Create a custom attribute

Requires the `custom_attributes:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**create_custom_attribute_definition_request** | [**CreateCustomAttributeDefinitionRequest**](CreateCustomAttributeDefinitionRequest.md) |  | [required] |

### Return type

[**models::CustomAttributeDefinition**](CustomAttributeDefinition.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_label

> models::Label create_label(account_id, create_label_request)
Create a label

Requires the `labels:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**create_label_request** | [**CreateLabelRequest**](CreateLabelRequest.md) |  | [required] |

### Return type

[**models::Label**](Label.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_macro

> models::CreateMacroResponse create_macro(account_id, macro_input)
Create a macro

Requires the `macros:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**macro_input** | [**MacroInput**](MacroInput.md) |  | [required] |

### Return type

[**models::CreateMacroResponse**](CreateMacroResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_automation_rule

> delete_automation_rule(account_id, automation_rule_id)
Delete an automation rule

Requires the `automations:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**automation_rule_id** | **String** |  | [required] |

### Return type

 (empty response body)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_canned_response

> delete_canned_response(account_id, canned_response_id)
Delete a canned response

Requires the `canned_responses:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**canned_response_id** | **String** |  | [required] |

### Return type

 (empty response body)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_custom_attribute_definition

> delete_custom_attribute_definition(account_id, custom_attribute_id)
Delete a custom attribute

Requires the `custom_attributes:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**custom_attribute_id** | **String** |  | [required] |

### Return type

 (empty response body)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_label

> delete_label(account_id, label_id)
Delete a label

Requires the `labels:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**label_id** | **String** |  | [required] |

### Return type

 (empty response body)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_macro

> delete_macro(account_id, macro_id)
Delete a macro

Requires the `macros:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**macro_id** | **String** |  | [required] |

### Return type

 (empty response body)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_automation_rule

> models::GetAutomationRuleResponse get_automation_rule(account_id, automation_rule_id)
Show an automation rule

Requires the `automations:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**automation_rule_id** | **String** |  | [required] |

### Return type

[**models::GetAutomationRuleResponse**](GetAutomationRuleResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_custom_attribute_definition

> models::CustomAttributeDefinition get_custom_attribute_definition(account_id, custom_attribute_id)
Show a custom attribute

Requires the `custom_attributes:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**custom_attribute_id** | **String** |  | [required] |

### Return type

[**models::CustomAttributeDefinition**](CustomAttributeDefinition.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_label

> models::Label get_label(account_id, label_id)
Show a label

Requires the `labels:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**label_id** | **String** |  | [required] |

### Return type

[**models::Label**](Label.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_macro

> models::GetMacroResponse get_macro(account_id, macro_id)
Show a macro

Requires the `macros:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**macro_id** | **String** |  | [required] |

### Return type

[**models::GetMacroResponse**](GetMacroResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_automation_rules

> models::ListAutomationRulesResponse list_automation_rules(account_id)
List automation rules

Requires the `automations:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |

### Return type

[**models::ListAutomationRulesResponse**](ListAutomationRulesResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_canned_responses

> Vec<models::CannedResponse> list_canned_responses(account_id)
List canned responses

Requires the `canned_responses:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |

### Return type

[**Vec<models::CannedResponse>**](CannedResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_custom_attribute_definitions

> Vec<models::CustomAttributeDefinition> list_custom_attribute_definitions(account_id, attribute_model)
List custom attributes

Requires the `custom_attributes:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**attribute_model** | Option<**String**> |  |  |

### Return type

[**Vec<models::CustomAttributeDefinition>**](CustomAttributeDefinition.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_labels

> models::ListLabelsResponse list_labels(account_id)
List labels

Requires the `labels:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |

### Return type

[**models::ListLabelsResponse**](ListLabelsResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_macros

> models::ListMacrosResponse list_macros(account_id)
List macros

Requires the `macros:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |

### Return type

[**models::ListMacrosResponse**](ListMacrosResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## update_canned_response

> models::CannedResponse update_canned_response(account_id, canned_response_id, update_canned_response_request)
Update a canned response

Requires the `canned_responses:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**canned_response_id** | **String** |  | [required] |
**update_canned_response_request** | [**UpdateCannedResponseRequest**](UpdateCannedResponseRequest.md) |  | [required] |

### Return type

[**models::CannedResponse**](CannedResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## update_label

> models::Label update_label(account_id, label_id, update_label_request)
Update a label

Requires the `labels:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**label_id** | **String** |  | [required] |
**update_label_request** | [**UpdateLabelRequest**](UpdateLabelRequest.md) |  | [required] |

### Return type

[**models::Label**](Label.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## update_macro

> models::UpdateMacroResponse update_macro(account_id, macro_id, macro_input)
Update a macro

Requires the `macros:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**macro_id** | **String** |  | [required] |
**macro_input** | [**MacroInput**](MacroInput.md) |  | [required] |

### Return type

[**models::UpdateMacroResponse**](UpdateMacroResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

