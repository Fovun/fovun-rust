# \AiApi

All URIs are relative to *https://app.fovun.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**add_assistant_inbox**](AiApi.md#add_assistant_inbox) | **POST** /api/v1/accounts/{account_id}/captain/assistants/{assistant_id}/inboxes | Put an assistant on an inbox
[**ask_assistant**](AiApi.md#ask_assistant) | **POST** /api/v1/accounts/{account_id}/captain/assistants/{assistant_id}/playground | Ask an assistant something
[**bulk_update_assistant_responses**](AiApi.md#bulk_update_assistant_responses) | **POST** /api/v1/accounts/{account_id}/captain/bulk_actions | Approve FAQs in bulk
[**create_api_tool**](AiApi.md#create_api_tool) | **POST** /api/v1/accounts/{account_id}/captain/api_tools | Create an action tool
[**create_assistant**](AiApi.md#create_assistant) | **POST** /api/v1/accounts/{account_id}/captain/assistants | Create an assistant
[**create_assistant_response**](AiApi.md#create_assistant_response) | **POST** /api/v1/accounts/{account_id}/captain/assistant_responses | Create an FAQ
[**create_copilot_message**](AiApi.md#create_copilot_message) | **POST** /api/v1/accounts/{account_id}/captain/copilot_threads/{copilot_thread_id}/copilot_messages | Say something to the copilot
[**create_copilot_thread**](AiApi.md#create_copilot_thread) | **POST** /api/v1/accounts/{account_id}/captain/copilot_threads | Start a copilot thread
[**create_copilot_upload**](AiApi.md#create_copilot_upload) | **POST** /api/v1/accounts/{account_id}/captain/direct_uploads | Upload a copilot attachment
[**create_document**](AiApi.md#create_document) | **POST** /api/v1/accounts/{account_id}/captain/documents | Add a document
[**create_mcp_server**](AiApi.md#create_mcp_server) | **POST** /api/v1/accounts/{account_id}/captain/mcp_servers | Add a connector
[**create_mcp_server_authorize_url**](AiApi.md#create_mcp_server_authorize_url) | **POST** /api/v1/accounts/{account_id}/captain/mcp_servers/{mcp_server_id}/authorize_url | Where to authorize a connector
[**create_scenario**](AiApi.md#create_scenario) | **POST** /api/v1/accounts/{account_id}/captain/assistants/{assistant_id}/scenarios | Create a scenario
[**deauthorize_mcp_server**](AiApi.md#deauthorize_mcp_server) | **DELETE** /api/v1/accounts/{account_id}/captain/mcp_servers/{mcp_server_id}/deauthorize | Forget a connector's authorization
[**delete_api_tool**](AiApi.md#delete_api_tool) | **DELETE** /api/v1/accounts/{account_id}/captain/api_tools/{api_tool_id} | Delete an action tool
[**delete_assistant**](AiApi.md#delete_assistant) | **DELETE** /api/v1/accounts/{account_id}/captain/assistants/{assistant_id} | Delete an assistant
[**delete_assistant_response**](AiApi.md#delete_assistant_response) | **DELETE** /api/v1/accounts/{account_id}/captain/assistant_responses/{response_id} | Delete an FAQ
[**delete_document**](AiApi.md#delete_document) | **DELETE** /api/v1/accounts/{account_id}/captain/documents/{document_id} | Delete a document
[**delete_mcp_server**](AiApi.md#delete_mcp_server) | **DELETE** /api/v1/accounts/{account_id}/captain/mcp_servers/{mcp_server_id} | Delete a connector
[**delete_playground_session**](AiApi.md#delete_playground_session) | **DELETE** /api/v1/accounts/{account_id}/captain/assistants/{assistant_id}/playground_sessions/{playground_session_id} | Delete a playground run
[**delete_scenario**](AiApi.md#delete_scenario) | **DELETE** /api/v1/accounts/{account_id}/captain/assistants/{assistant_id}/scenarios/{scenario_id} | Delete a scenario
[**get_api_tool**](AiApi.md#get_api_tool) | **GET** /api/v1/accounts/{account_id}/captain/api_tools/{api_tool_id} | Show an action tool
[**get_assistant**](AiApi.md#get_assistant) | **GET** /api/v1/accounts/{account_id}/captain/assistants/{assistant_id} | Show an assistant
[**get_assistant_response**](AiApi.md#get_assistant_response) | **GET** /api/v1/accounts/{account_id}/captain/assistant_responses/{response_id} | Show an FAQ
[**get_document**](AiApi.md#get_document) | **GET** /api/v1/accounts/{account_id}/captain/documents/{document_id} | Show a document
[**get_mcp_server**](AiApi.md#get_mcp_server) | **GET** /api/v1/accounts/{account_id}/captain/mcp_servers/{mcp_server_id} | Show a connector
[**get_playground_session**](AiApi.md#get_playground_session) | **GET** /api/v1/accounts/{account_id}/captain/assistants/{assistant_id}/playground_sessions/{playground_session_id} | Show a playground run
[**get_scenario**](AiApi.md#get_scenario) | **GET** /api/v1/accounts/{account_id}/captain/assistants/{assistant_id}/scenarios/{scenario_id} | Show a scenario
[**get_voice**](AiApi.md#get_voice) | **GET** /api/v1/accounts/{account_id}/gradium/voices/{voice_uid} | Show a voice
[**get_voice_preview**](AiApi.md#get_voice_preview) | **GET** /api/v1/accounts/{account_id}/gradium/voices/{voice_uid}/preview | Hear a voice
[**interrupt_copilot_thread**](AiApi.md#interrupt_copilot_thread) | **POST** /api/v1/accounts/{account_id}/captain/copilot_threads/{copilot_thread_id}/interrupt | Interrupt the copilot
[**list_api_tools**](AiApi.md#list_api_tools) | **GET** /api/v1/accounts/{account_id}/captain/api_tools | List action tools
[**list_assistant_inboxes**](AiApi.md#list_assistant_inboxes) | **GET** /api/v1/accounts/{account_id}/captain/assistants/{assistant_id}/inboxes | An assistant's inboxes
[**list_assistant_responses**](AiApi.md#list_assistant_responses) | **GET** /api/v1/accounts/{account_id}/captain/assistant_responses | List FAQs
[**list_assistant_tools**](AiApi.md#list_assistant_tools) | **GET** /api/v1/accounts/{account_id}/captain/assistants/tools | Available tools
[**list_assistants**](AiApi.md#list_assistants) | **GET** /api/v1/accounts/{account_id}/captain/assistants | List assistants
[**list_copilot_messages**](AiApi.md#list_copilot_messages) | **GET** /api/v1/accounts/{account_id}/captain/copilot_threads/{copilot_thread_id}/copilot_messages | Read a copilot thread
[**list_copilot_threads**](AiApi.md#list_copilot_threads) | **GET** /api/v1/accounts/{account_id}/captain/copilot_threads | List copilot threads
[**list_documents**](AiApi.md#list_documents) | **GET** /api/v1/accounts/{account_id}/captain/documents | List documents
[**list_flows**](AiApi.md#list_flows) | **GET** /api/v1/accounts/{account_id}/flows | List flows
[**list_mcp_server_resources**](AiApi.md#list_mcp_server_resources) | **GET** /api/v1/accounts/{account_id}/captain/mcp_servers/{mcp_server_id}/resources | A connector's resources and prompts
[**list_mcp_server_tools**](AiApi.md#list_mcp_server_tools) | **GET** /api/v1/accounts/{account_id}/captain/mcp_servers/{mcp_server_id}/tools | A connector's tools
[**list_mcp_servers**](AiApi.md#list_mcp_servers) | **GET** /api/v1/accounts/{account_id}/captain/mcp_servers | List connectors
[**list_playground_sessions**](AiApi.md#list_playground_sessions) | **GET** /api/v1/accounts/{account_id}/captain/assistants/{assistant_id}/playground_sessions | List playground runs
[**list_scenarios**](AiApi.md#list_scenarios) | **GET** /api/v1/accounts/{account_id}/captain/assistants/{assistant_id}/scenarios | An assistant's scenarios
[**list_voice_agents**](AiApi.md#list_voice_agents) | **GET** /api/v1/accounts/{account_id}/voice_agents | List voice agents
[**list_voice_filters**](AiApi.md#list_voice_filters) | **GET** /api/v1/accounts/{account_id}/gradium/voices/facets | Voice filters
[**list_voices**](AiApi.md#list_voices) | **GET** /api/v1/accounts/{account_id}/gradium/voices | List voices
[**remove_assistant_inbox**](AiApi.md#remove_assistant_inbox) | **DELETE** /api/v1/accounts/{account_id}/captain/assistants/{assistant_id}/inboxes/{inbox_id} | Take an assistant off an inbox
[**test_api_tool**](AiApi.md#test_api_tool) | **POST** /api/v1/accounts/{account_id}/captain/api_tools/test | Try an action tool
[**test_mcp_server_connection**](AiApi.md#test_mcp_server_connection) | **POST** /api/v1/accounts/{account_id}/captain/mcp_servers/test_connection | Try a connector before saving it
[**test_mcp_server_tool**](AiApi.md#test_mcp_server_tool) | **POST** /api/v1/accounts/{account_id}/captain/mcp_servers/{mcp_server_id}/test_tool | Call a connector's tool
[**update_api_tool**](AiApi.md#update_api_tool) | **PATCH** /api/v1/accounts/{account_id}/captain/api_tools/{api_tool_id} | Update an action tool
[**update_assistant**](AiApi.md#update_assistant) | **PATCH** /api/v1/accounts/{account_id}/captain/assistants/{assistant_id} | Give an assistant a voice
[**update_assistant_response**](AiApi.md#update_assistant_response) | **PATCH** /api/v1/accounts/{account_id}/captain/assistant_responses/{response_id} | Update an FAQ
[**update_mcp_server**](AiApi.md#update_mcp_server) | **PATCH** /api/v1/accounts/{account_id}/captain/mcp_servers/{mcp_server_id} | Change who may use a connector
[**update_playground_session**](AiApi.md#update_playground_session) | **PATCH** /api/v1/accounts/{account_id}/captain/assistants/{assistant_id}/playground_sessions/{playground_session_id} | Rename a playground run
[**update_scenario**](AiApi.md#update_scenario) | **PATCH** /api/v1/accounts/{account_id}/captain/assistants/{assistant_id}/scenarios/{scenario_id} | Update a scenario



## add_assistant_inbox

> models::AddAssistantInboxResponse add_assistant_inbox(account_id, assistant_id, add_assistant_inbox_request)
Put an assistant on an inbox

Requires the `ai_agents:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**assistant_id** | **String** |  | [required] |
**add_assistant_inbox_request** | [**AddAssistantInboxRequest**](AddAssistantInboxRequest.md) |  | [required] |

### Return type

[**models::AddAssistantInboxResponse**](AddAssistantInboxResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## ask_assistant

> models::AskAssistantResponse ask_assistant(account_id, assistant_id, ask_assistant_request)
Ask an assistant something

Requires the `ai_agents:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**assistant_id** | **String** |  | [required] |
**ask_assistant_request** | [**AskAssistantRequest**](AskAssistantRequest.md) |  | [required] |

### Return type

[**models::AskAssistantResponse**](AskAssistantResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## bulk_update_assistant_responses

> Vec<models::ListAssistantResponsesResponsePayloadInner> bulk_update_assistant_responses(account_id, bulk_update_assistant_responses_request)
Approve FAQs in bulk

Requires the `ai_agents:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**bulk_update_assistant_responses_request** | [**BulkUpdateAssistantResponsesRequest**](BulkUpdateAssistantResponsesRequest.md) |  | [required] |

### Return type

[**Vec<models::ListAssistantResponsesResponsePayloadInner>**](ListAssistantResponsesResponse_payload_inner.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_api_tool

> models::CreateApiToolResponse create_api_tool(account_id, create_api_tool_request)
Create an action tool

Requires the `ai_agents:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**create_api_tool_request** | [**CreateApiToolRequest**](CreateApiToolRequest.md) |  | [required] |

### Return type

[**models::CreateApiToolResponse**](CreateApiToolResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_assistant

> models::CreateAssistantResponse create_assistant(account_id, create_assistant_request)
Create an assistant

Requires the `ai_agents:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**create_assistant_request** | [**CreateAssistantRequest**](CreateAssistantRequest.md) |  | [required] |

### Return type

[**models::CreateAssistantResponse**](CreateAssistantResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_assistant_response

> models::CreateAssistantResponseResponse create_assistant_response(account_id, create_assistant_response_request)
Create an FAQ

Requires the `ai_agents:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**create_assistant_response_request** | [**CreateAssistantResponseRequest**](CreateAssistantResponseRequest.md) |  | [required] |

### Return type

[**models::CreateAssistantResponseResponse**](CreateAssistantResponseResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_copilot_message

> models::CreateCopilotMessageResponse create_copilot_message(account_id, copilot_thread_id, create_copilot_message_request)
Say something to the copilot

Requires the `ai_agents:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**copilot_thread_id** | **String** |  | [required] |
**create_copilot_message_request** | [**CreateCopilotMessageRequest**](CreateCopilotMessageRequest.md) |  | [required] |

### Return type

[**models::CreateCopilotMessageResponse**](CreateCopilotMessageResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_copilot_thread

> models::CreateCopilotThreadResponse create_copilot_thread(account_id, create_copilot_thread_request)
Start a copilot thread

Requires the `ai_agents:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**create_copilot_thread_request** | [**CreateCopilotThreadRequest**](CreateCopilotThreadRequest.md) |  | [required] |

### Return type

[**models::CreateCopilotThreadResponse**](CreateCopilotThreadResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_copilot_upload

> models::CreateCopilotUploadResponse create_copilot_upload(account_id, create_copilot_upload_request)
Upload a copilot attachment

Reachable by no scope: this endpoint refuses a developer app key.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**create_copilot_upload_request** | [**CreateCopilotUploadRequest**](CreateCopilotUploadRequest.md) |  | [required] |

### Return type

[**models::CreateCopilotUploadResponse**](CreateCopilotUploadResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_document

> models::CreateDocumentResponse create_document(account_id, create_document_request)
Add a document

Requires the `ai_agents:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**create_document_request** | [**CreateDocumentRequest**](CreateDocumentRequest.md) |  | [required] |

### Return type

[**models::CreateDocumentResponse**](CreateDocumentResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_mcp_server

> models::CreateMcpServerResponse create_mcp_server(account_id, create_mcp_server_request)
Add a connector

Requires the `ai_agents:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**create_mcp_server_request** | [**CreateMcpServerRequest**](CreateMcpServerRequest.md) |  | [required] |

### Return type

[**models::CreateMcpServerResponse**](CreateMcpServerResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_mcp_server_authorize_url

> models::CreateMcpServerAuthorizeUrlResponse create_mcp_server_authorize_url(account_id, mcp_server_id)
Where to authorize a connector

Requires the `ai_agents:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**mcp_server_id** | **String** |  | [required] |

### Return type

[**models::CreateMcpServerAuthorizeUrlResponse**](CreateMcpServerAuthorizeUrlResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_scenario

> models::CreateScenarioResponse create_scenario(account_id, assistant_id, create_scenario_request)
Create a scenario

Requires the `ai_agents:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**assistant_id** | **String** |  | [required] |
**create_scenario_request** | [**CreateScenarioRequest**](CreateScenarioRequest.md) |  | [required] |

### Return type

[**models::CreateScenarioResponse**](CreateScenarioResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## deauthorize_mcp_server

> deauthorize_mcp_server(account_id, mcp_server_id)
Forget a connector's authorization

Requires the `ai_agents:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**mcp_server_id** | **String** |  | [required] |

### Return type

 (empty response body)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_api_tool

> delete_api_tool(account_id, api_tool_id)
Delete an action tool

Requires the `ai_agents:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**api_tool_id** | **String** |  | [required] |

### Return type

 (empty response body)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_assistant

> delete_assistant(account_id, assistant_id)
Delete an assistant

Requires the `ai_agents:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**assistant_id** | **String** |  | [required] |

### Return type

 (empty response body)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_assistant_response

> delete_assistant_response(account_id, response_id)
Delete an FAQ

Requires the `ai_agents:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**response_id** | **String** |  | [required] |

### Return type

 (empty response body)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_document

> delete_document(account_id, document_id)
Delete a document

Requires the `ai_agents:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**document_id** | **String** |  | [required] |

### Return type

 (empty response body)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_mcp_server

> delete_mcp_server(account_id, mcp_server_id)
Delete a connector

Requires the `ai_agents:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**mcp_server_id** | **String** |  | [required] |

### Return type

 (empty response body)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_playground_session

> delete_playground_session(account_id, assistant_id, playground_session_id)
Delete a playground run

Requires the `ai_agents:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**assistant_id** | **String** |  | [required] |
**playground_session_id** | **String** |  | [required] |

### Return type

 (empty response body)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_scenario

> delete_scenario(account_id, assistant_id, scenario_id)
Delete a scenario

Requires the `ai_agents:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**assistant_id** | **String** |  | [required] |
**scenario_id** | **String** |  | [required] |

### Return type

 (empty response body)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_api_tool

> models::GetApiToolResponse get_api_tool(account_id, api_tool_id)
Show an action tool

Requires the `ai_agents:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**api_tool_id** | **String** |  | [required] |

### Return type

[**models::GetApiToolResponse**](GetApiToolResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_assistant

> models::GetAssistantResponse get_assistant(account_id, assistant_id)
Show an assistant

Requires the `ai_agents:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**assistant_id** | **String** |  | [required] |

### Return type

[**models::GetAssistantResponse**](GetAssistantResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_assistant_response

> models::GetAssistantResponseResponse get_assistant_response(account_id, response_id)
Show an FAQ

Requires the `ai_agents:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**response_id** | **String** |  | [required] |

### Return type

[**models::GetAssistantResponseResponse**](GetAssistantResponseResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_document

> models::GetDocumentResponse get_document(account_id, document_id)
Show a document

Requires the `ai_agents:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**document_id** | **String** |  | [required] |

### Return type

[**models::GetDocumentResponse**](GetDocumentResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_mcp_server

> models::GetMcpServerResponse get_mcp_server(account_id, mcp_server_id)
Show a connector

Requires the `ai_agents:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**mcp_server_id** | **String** |  | [required] |

### Return type

[**models::GetMcpServerResponse**](GetMcpServerResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_playground_session

> models::GetPlaygroundSessionResponse get_playground_session(account_id, assistant_id, playground_session_id)
Show a playground run

Requires the `ai_agents:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**assistant_id** | **String** |  | [required] |
**playground_session_id** | **String** |  | [required] |

### Return type

[**models::GetPlaygroundSessionResponse**](GetPlaygroundSessionResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_scenario

> models::GetScenarioResponse get_scenario(account_id, assistant_id, scenario_id)
Show a scenario

Requires the `ai_agents:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**assistant_id** | **String** |  | [required] |
**scenario_id** | **String** |  | [required] |

### Return type

[**models::GetScenarioResponse**](GetScenarioResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_voice

> models::GetVoiceResponse get_voice(account_id, voice_uid)
Show a voice

Requires the `ai_agents:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**voice_uid** | **String** |  | [required] |

### Return type

[**models::GetVoiceResponse**](GetVoiceResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_voice_preview

> std::path::PathBuf get_voice_preview(account_id, voice_uid)
Hear a voice

Requires the `ai_agents:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**voice_uid** | **String** |  | [required] |

### Return type

[**std::path::PathBuf**](std::path::PathBuf.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: audio/wav

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## interrupt_copilot_thread

> interrupt_copilot_thread(account_id, copilot_thread_id)
Interrupt the copilot

Requires the `ai_agents:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**copilot_thread_id** | **String** |  | [required] |

### Return type

 (empty response body)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_api_tools

> models::ListApiToolsResponse list_api_tools(account_id)
List action tools

Requires the `ai_agents:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |

### Return type

[**models::ListApiToolsResponse**](ListApiToolsResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_assistant_inboxes

> models::ListAssistantInboxesResponse list_assistant_inboxes(account_id, assistant_id)
An assistant's inboxes

Requires the `ai_agents:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**assistant_id** | **String** |  | [required] |

### Return type

[**models::ListAssistantInboxesResponse**](ListAssistantInboxesResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_assistant_responses

> models::ListAssistantResponsesResponse list_assistant_responses(account_id)
List FAQs

Requires the `ai_agents:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |

### Return type

[**models::ListAssistantResponsesResponse**](ListAssistantResponsesResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_assistant_tools

> Vec<models::ListAssistantToolsResponseInner> list_assistant_tools(account_id)
Available tools

Requires the `ai_agents:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |

### Return type

[**Vec<models::ListAssistantToolsResponseInner>**](ListAssistantToolsResponse_inner.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_assistants

> models::ListAssistantsResponse list_assistants(account_id)
List assistants

Requires the `ai_agents:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |

### Return type

[**models::ListAssistantsResponse**](ListAssistantsResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_copilot_messages

> models::ListCopilotMessagesResponse list_copilot_messages(account_id, copilot_thread_id)
Read a copilot thread

Requires the `ai_agents:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**copilot_thread_id** | **String** |  | [required] |

### Return type

[**models::ListCopilotMessagesResponse**](ListCopilotMessagesResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_copilot_threads

> models::ListCopilotThreadsResponse list_copilot_threads(account_id)
List copilot threads

Requires the `ai_agents:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |

### Return type

[**models::ListCopilotThreadsResponse**](ListCopilotThreadsResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_documents

> models::ListDocumentsResponse list_documents(account_id)
List documents

Requires the `ai_agents:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |

### Return type

[**models::ListDocumentsResponse**](ListDocumentsResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_flows

> Vec<serde_json::Value> list_flows(account_id)
List flows

Deprecated. This endpoint still answers, but the feature behind it is not live. Do not build on it.  Requires the `flows:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |

### Return type

[**Vec<serde_json::Value>**](serde_json::Value.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_mcp_server_resources

> models::ListMcpServerResourcesResponse list_mcp_server_resources(account_id, mcp_server_id)
A connector's resources and prompts

Requires the `ai_agents:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**mcp_server_id** | **String** |  | [required] |

### Return type

[**models::ListMcpServerResourcesResponse**](ListMcpServerResourcesResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_mcp_server_tools

> models::ListMcpServerToolsResponse list_mcp_server_tools(account_id, mcp_server_id)
A connector's tools

Requires the `ai_agents:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**mcp_server_id** | **String** |  | [required] |

### Return type

[**models::ListMcpServerToolsResponse**](ListMcpServerToolsResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_mcp_servers

> models::ListMcpServersResponse list_mcp_servers(account_id)
List connectors

Requires the `ai_agents:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |

### Return type

[**models::ListMcpServersResponse**](ListMcpServersResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_playground_sessions

> models::ListPlaygroundSessionsResponse list_playground_sessions(account_id, assistant_id)
List playground runs

Requires the `ai_agents:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**assistant_id** | **String** |  | [required] |

### Return type

[**models::ListPlaygroundSessionsResponse**](ListPlaygroundSessionsResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_scenarios

> models::ListScenariosResponse list_scenarios(account_id, assistant_id)
An assistant's scenarios

Requires the `ai_agents:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**assistant_id** | **String** |  | [required] |

### Return type

[**models::ListScenariosResponse**](ListScenariosResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_voice_agents

> list_voice_agents(account_id)
List voice agents

Deprecated. This endpoint still answers, but the feature behind it is not live. Do not build on it.  Requires the `voice_agents:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |

### Return type

 (empty response body)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_voice_filters

> models::ListVoiceFiltersResponse list_voice_filters(account_id)
Voice filters

Requires the `ai_agents:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |

### Return type

[**models::ListVoiceFiltersResponse**](ListVoiceFiltersResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_voices

> Vec<models::ListVoicesResponseInner> list_voices(account_id, limit)
List voices

Requires the `ai_agents:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**limit** | Option<**String**> |  |  |

### Return type

[**Vec<models::ListVoicesResponseInner>**](ListVoicesResponse_inner.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## remove_assistant_inbox

> remove_assistant_inbox(account_id, assistant_id, inbox_id)
Take an assistant off an inbox

Requires the `ai_agents:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**assistant_id** | **String** |  | [required] |
**inbox_id** | **String** |  | [required] |

### Return type

 (empty response body)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## test_api_tool

> models::TestApiToolResponse test_api_tool(account_id, test_api_tool_request)
Try an action tool

Requires the `ai_agents:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**test_api_tool_request** | [**TestApiToolRequest**](TestApiToolRequest.md) |  | [required] |

### Return type

[**models::TestApiToolResponse**](TestApiToolResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## test_mcp_server_connection

> test_mcp_server_connection(account_id, test_mcp_server_connection_request)
Try a connector before saving it

Requires the `ai_agents:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**test_mcp_server_connection_request** | [**TestMcpServerConnectionRequest**](TestMcpServerConnectionRequest.md) |  | [required] |

### Return type

 (empty response body)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## test_mcp_server_tool

> models::TestMcpServerToolResponse test_mcp_server_tool(account_id, mcp_server_id, test_mcp_server_tool_request)
Call a connector's tool

Requires the `ai_agents:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**mcp_server_id** | **String** |  | [required] |
**test_mcp_server_tool_request** | [**TestMcpServerToolRequest**](TestMcpServerToolRequest.md) |  | [required] |

### Return type

[**models::TestMcpServerToolResponse**](TestMcpServerToolResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## update_api_tool

> models::UpdateApiToolResponse update_api_tool(account_id, api_tool_id, update_api_tool_request)
Update an action tool

Requires the `ai_agents:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**api_tool_id** | **String** |  | [required] |
**update_api_tool_request** | [**UpdateApiToolRequest**](UpdateApiToolRequest.md) |  | [required] |

### Return type

[**models::UpdateApiToolResponse**](UpdateApiToolResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## update_assistant

> models::UpdateAssistantResponse update_assistant(account_id, assistant_id, update_assistant_request)
Give an assistant a voice

Requires the `ai_agents:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**assistant_id** | **String** |  | [required] |
**update_assistant_request** | [**UpdateAssistantRequest**](UpdateAssistantRequest.md) |  | [required] |

### Return type

[**models::UpdateAssistantResponse**](UpdateAssistantResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## update_assistant_response

> models::UpdateAssistantResponseResponse update_assistant_response(account_id, response_id, update_assistant_response_request)
Update an FAQ

Requires the `ai_agents:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**response_id** | **String** |  | [required] |
**update_assistant_response_request** | [**UpdateAssistantResponseRequest**](UpdateAssistantResponseRequest.md) |  | [required] |

### Return type

[**models::UpdateAssistantResponseResponse**](UpdateAssistantResponseResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## update_mcp_server

> models::UpdateMcpServerResponse update_mcp_server(account_id, mcp_server_id, update_mcp_server_request)
Change who may use a connector

Requires the `ai_agents:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**mcp_server_id** | **String** |  | [required] |
**update_mcp_server_request** | [**UpdateMcpServerRequest**](UpdateMcpServerRequest.md) |  | [required] |

### Return type

[**models::UpdateMcpServerResponse**](UpdateMcpServerResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## update_playground_session

> models::UpdatePlaygroundSessionResponse update_playground_session(account_id, assistant_id, playground_session_id, update_playground_session_request)
Rename a playground run

Requires the `ai_agents:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**assistant_id** | **String** |  | [required] |
**playground_session_id** | **String** |  | [required] |
**update_playground_session_request** | [**UpdatePlaygroundSessionRequest**](UpdatePlaygroundSessionRequest.md) |  | [required] |

### Return type

[**models::UpdatePlaygroundSessionResponse**](UpdatePlaygroundSessionResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## update_scenario

> models::UpdateScenarioResponse update_scenario(account_id, assistant_id, scenario_id, update_scenario_request)
Update a scenario

Requires the `ai_agents:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**assistant_id** | **String** |  | [required] |
**scenario_id** | **String** |  | [required] |
**update_scenario_request** | [**UpdateScenarioRequest**](UpdateScenarioRequest.md) |  | [required] |

### Return type

[**models::UpdateScenarioResponse**](UpdateScenarioResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

