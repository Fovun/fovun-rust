# \ConversationsApi

All URIs are relative to *https://app.fovun.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_contact**](ConversationsApi.md#create_contact) | **POST** /api/v1/accounts/{account_id}/contacts | Create a contact
[**create_conversation**](ConversationsApi.md#create_conversation) | **POST** /api/v1/accounts/{account_id}/conversations | Create a conversation
[**create_message**](ConversationsApi.md#create_message) | **POST** /api/v1/accounts/{account_id}/conversations/{conversation_id}/messages | Send a message
[**delete_contact**](ConversationsApi.md#delete_contact) | **DELETE** /api/v1/accounts/{account_id}/contacts/{contact_id} | Delete a contact
[**delete_inbox**](ConversationsApi.md#delete_inbox) | **DELETE** /api/v1/accounts/{account_id}/inboxes/{inbox_id} | Delete an inbox
[**delete_message**](ConversationsApi.md#delete_message) | **DELETE** /api/v1/accounts/{account_id}/conversations/{conversation_id}/messages/{message_id} | Delete a message
[**get_contact**](ConversationsApi.md#get_contact) | **GET** /api/v1/accounts/{account_id}/contacts/{contact_id} | Show a contact
[**get_conversation**](ConversationsApi.md#get_conversation) | **GET** /api/v1/accounts/{account_id}/conversations/{conversation_id} | Show a conversation
[**get_conversation_meta**](ConversationsApi.md#get_conversation_meta) | **GET** /api/v1/accounts/{account_id}/conversations/meta | Conversation counts
[**get_inbox**](ConversationsApi.md#get_inbox) | **GET** /api/v1/accounts/{account_id}/inboxes/{inbox_id} | Show an inbox
[**list_contact_conversations**](ConversationsApi.md#list_contact_conversations) | **GET** /api/v1/accounts/{account_id}/contacts/{contact_id}/conversations | A contact's conversations
[**list_contacts**](ConversationsApi.md#list_contacts) | **GET** /api/v1/accounts/{account_id}/contacts | List contacts
[**list_conversations**](ConversationsApi.md#list_conversations) | **GET** /api/v1/accounts/{account_id}/conversations | List conversations
[**list_inboxes**](ConversationsApi.md#list_inboxes) | **GET** /api/v1/accounts/{account_id}/inboxes | List inboxes
[**list_messages**](ConversationsApi.md#list_messages) | **GET** /api/v1/accounts/{account_id}/conversations/{conversation_id}/messages | List messages
[**search_contacts**](ConversationsApi.md#search_contacts) | **GET** /api/v1/accounts/{account_id}/contacts/search | Search contacts
[**toggle_conversation_priority**](ConversationsApi.md#toggle_conversation_priority) | **POST** /api/v1/accounts/{account_id}/conversations/{conversation_id}/toggle_priority | Set conversation priority
[**toggle_conversation_status**](ConversationsApi.md#toggle_conversation_status) | **POST** /api/v1/accounts/{account_id}/conversations/{conversation_id}/toggle_status | Resolve a conversation
[**update_contact**](ConversationsApi.md#update_contact) | **PUT** /api/v1/accounts/{account_id}/contacts/{contact_id} | Update a contact
[**update_inbox**](ConversationsApi.md#update_inbox) | **PATCH** /api/v1/accounts/{account_id}/inboxes/{inbox_id} | Update an inbox



## create_contact

> models::CreateContactResponse create_contact(account_id, create_contact_request)
Create a contact

Requires the `contacts:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**create_contact_request** | [**CreateContactRequest**](CreateContactRequest.md) |  | [required] |

### Return type

[**models::CreateContactResponse**](CreateContactResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_conversation

> models::Conversation create_conversation(account_id, create_conversation_request)
Create a conversation

Requires the `conversations:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**create_conversation_request** | [**CreateConversationRequest**](CreateConversationRequest.md) |  | [required] |

### Return type

[**models::Conversation**](Conversation.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_message

> models::Message create_message(account_id, conversation_id, create_message_request)
Send a message

Requires the `messages:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**conversation_id** | **String** |  | [required] |
**create_message_request** | [**CreateMessageRequest**](CreateMessageRequest.md) |  | [required] |

### Return type

[**models::Message**](Message.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_contact

> delete_contact(account_id, contact_id)
Delete a contact

Requires the `contacts:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**contact_id** | **String** |  | [required] |

### Return type

 (empty response body)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_inbox

> models::DeleteInboxResponse delete_inbox(account_id, inbox_id)
Delete an inbox

Requires the `inboxes:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**inbox_id** | **String** |  | [required] |

### Return type

[**models::DeleteInboxResponse**](DeleteInboxResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_message

> models::Message delete_message(account_id, conversation_id, message_id)
Delete a message

Requires the `messages:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**conversation_id** | **String** |  | [required] |
**message_id** | **String** |  | [required] |

### Return type

[**models::Message**](Message.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_contact

> models::GetContactResponse get_contact(account_id, contact_id)
Show a contact

Requires the `contacts:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**contact_id** | **String** |  | [required] |

### Return type

[**models::GetContactResponse**](GetContactResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_conversation

> models::Conversation get_conversation(account_id, conversation_id)
Show a conversation

Requires the `conversations:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**conversation_id** | **String** |  | [required] |

### Return type

[**models::Conversation**](Conversation.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_conversation_meta

> models::GetConversationMetaResponse get_conversation_meta(account_id)
Conversation counts

Requires the `conversations:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |

### Return type

[**models::GetConversationMetaResponse**](GetConversationMetaResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_inbox

> models::Inbox get_inbox(account_id, inbox_id)
Show an inbox

Requires the `inboxes:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**inbox_id** | **String** |  | [required] |

### Return type

[**models::Inbox**](Inbox.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_contact_conversations

> models::ListContactConversationsResponse list_contact_conversations(account_id, contact_id)
A contact's conversations

Requires the `contacts:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**contact_id** | **String** |  | [required] |

### Return type

[**models::ListContactConversationsResponse**](ListContactConversationsResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_contacts

> models::ListContactsResponse list_contacts(account_id)
List contacts

Requires the `contacts:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |

### Return type

[**models::ListContactsResponse**](ListContactsResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_conversations

> models::ListConversationsResponse list_conversations(account_id)
List conversations

Requires the `conversations:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |

### Return type

[**models::ListConversationsResponse**](ListConversationsResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_inboxes

> models::ListInboxesResponse list_inboxes(account_id)
List inboxes

Requires the `inboxes:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |

### Return type

[**models::ListInboxesResponse**](ListInboxesResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_messages

> models::ListMessagesResponse list_messages(account_id, conversation_id)
List messages

Requires the `messages:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**conversation_id** | **String** |  | [required] |

### Return type

[**models::ListMessagesResponse**](ListMessagesResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## search_contacts

> models::SearchContactsResponse search_contacts(account_id, q)
Search contacts

Requires the `contacts:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**q** | Option<**String**> |  |  |

### Return type

[**models::SearchContactsResponse**](SearchContactsResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## toggle_conversation_priority

> toggle_conversation_priority(account_id, conversation_id, toggle_conversation_priority_request)
Set conversation priority

Requires the `conversations:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**conversation_id** | **String** |  | [required] |
**toggle_conversation_priority_request** | [**ToggleConversationPriorityRequest**](ToggleConversationPriorityRequest.md) |  | [required] |

### Return type

 (empty response body)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## toggle_conversation_status

> models::ToggleConversationStatusResponse toggle_conversation_status(account_id, conversation_id, toggle_conversation_status_request)
Resolve a conversation

Requires the `conversations:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**conversation_id** | **String** |  | [required] |
**toggle_conversation_status_request** | [**ToggleConversationStatusRequest**](ToggleConversationStatusRequest.md) |  | [required] |

### Return type

[**models::ToggleConversationStatusResponse**](ToggleConversationStatusResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## update_contact

> models::UpdateContactResponse update_contact(account_id, contact_id, update_contact_request)
Update a contact

Requires the `contacts:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**contact_id** | **String** |  | [required] |
**update_contact_request** | [**UpdateContactRequest**](UpdateContactRequest.md) |  | [required] |

### Return type

[**models::UpdateContactResponse**](UpdateContactResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## update_inbox

> models::Inbox update_inbox(account_id, inbox_id, update_inbox_request)
Update an inbox

Requires the `inboxes:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**inbox_id** | **String** |  | [required] |
**update_inbox_request** | [**UpdateInboxRequest**](UpdateInboxRequest.md) |  | [required] |

### Return type

[**models::Inbox**](Inbox.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

