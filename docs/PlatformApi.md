# \PlatformApi

All URIs are relative to *https://app.fovun.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_agent_bot**](PlatformApi.md#create_agent_bot) | **POST** /api/v1/accounts/{account_id}/agent_bots | Create an agent bot
[**create_custom_filter**](PlatformApi.md#create_custom_filter) | **POST** /api/v1/accounts/{account_id}/custom_filters | Create a saved filter
[**create_dashboard_app**](PlatformApi.md#create_dashboard_app) | **POST** /api/v1/accounts/{account_id}/dashboard_apps | Create a dashboard app
[**create_webhook**](PlatformApi.md#create_webhook) | **POST** /api/v1/accounts/{account_id}/webhooks | Create a webhook
[**delete_agent_bot**](PlatformApi.md#delete_agent_bot) | **DELETE** /api/v1/accounts/{account_id}/agent_bots/{agent_bot_id} | Delete an agent bot
[**delete_custom_filter**](PlatformApi.md#delete_custom_filter) | **DELETE** /api/v1/accounts/{account_id}/custom_filters/{custom_filter_id} | Delete a saved filter
[**delete_dashboard_app**](PlatformApi.md#delete_dashboard_app) | **DELETE** /api/v1/accounts/{account_id}/dashboard_apps/{dashboard_app_id} | Delete a dashboard app
[**delete_webhook**](PlatformApi.md#delete_webhook) | **DELETE** /api/v1/accounts/{account_id}/webhooks/{webhook_id} | Delete a webhook
[**get_account**](PlatformApi.md#get_account) | **GET** /api/v1/accounts/{account_id} | Show the account
[**get_agent_bot**](PlatformApi.md#get_agent_bot) | **GET** /api/v1/accounts/{account_id}/agent_bots/{agent_bot_id} | Show an agent bot
[**get_agent_reports**](PlatformApi.md#get_agent_reports) | **GET** /api/v2/accounts/{account_id}/reports/agents | Agent report
[**get_conversation_reports**](PlatformApi.md#get_conversation_reports) | **GET** /api/v2/accounts/{account_id}/reports/conversations | Conversation report
[**get_custom_filter**](PlatformApi.md#get_custom_filter) | **GET** /api/v1/accounts/{account_id}/custom_filters/{custom_filter_id} | Show a saved filter
[**get_dashboard_app**](PlatformApi.md#get_dashboard_app) | **GET** /api/v1/accounts/{account_id}/dashboard_apps/{dashboard_app_id} | Show a dashboard app
[**get_report_summary**](PlatformApi.md#get_report_summary) | **GET** /api/v2/accounts/{account_id}/reports/summary | Account report summary
[**get_unread_notification_count**](PlatformApi.md#get_unread_notification_count) | **GET** /api/v1/accounts/{account_id}/notifications/unread_count | Unread notification count
[**list_agent_bots**](PlatformApi.md#list_agent_bots) | **GET** /api/v1/accounts/{account_id}/agent_bots | List agent bots
[**list_audit_logs**](PlatformApi.md#list_audit_logs) | **GET** /api/v1/accounts/{account_id}/audit_logs | List audit logs
[**list_custom_filters**](PlatformApi.md#list_custom_filters) | **GET** /api/v1/accounts/{account_id}/custom_filters | List saved filters
[**list_dashboard_apps**](PlatformApi.md#list_dashboard_apps) | **GET** /api/v1/accounts/{account_id}/dashboard_apps | List dashboard apps
[**list_integration_apps**](PlatformApi.md#list_integration_apps) | **GET** /api/v1/accounts/{account_id}/integrations/apps | List integration apps
[**list_notifications**](PlatformApi.md#list_notifications) | **GET** /api/v1/accounts/{account_id}/notifications | List notifications
[**list_webhooks**](PlatformApi.md#list_webhooks) | **GET** /api/v1/accounts/{account_id}/webhooks | List webhooks
[**search_all**](PlatformApi.md#search_all) | **GET** /api/v1/accounts/{account_id}/search | Search everything
[**search_all_contacts**](PlatformApi.md#search_all_contacts) | **GET** /api/v1/accounts/{account_id}/search/contacts | Search contacts
[**search_all_conversations**](PlatformApi.md#search_all_conversations) | **GET** /api/v1/accounts/{account_id}/search/conversations | Search conversations
[**search_all_messages**](PlatformApi.md#search_all_messages) | **GET** /api/v1/accounts/{account_id}/search/messages | Search messages
[**update_dashboard_app**](PlatformApi.md#update_dashboard_app) | **PATCH** /api/v1/accounts/{account_id}/dashboard_apps/{dashboard_app_id} | Update a dashboard app
[**update_webhook**](PlatformApi.md#update_webhook) | **PATCH** /api/v1/accounts/{account_id}/webhooks/{webhook_id} | Update a webhook



## create_agent_bot

> models::AgentBot create_agent_bot(account_id, create_agent_bot_request)
Create an agent bot

Requires the `agents:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**create_agent_bot_request** | [**CreateAgentBotRequest**](CreateAgentBotRequest.md) |  | [required] |

### Return type

[**models::AgentBot**](AgentBot.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_custom_filter

> create_custom_filter(account_id, create_custom_filter_request)
Create a saved filter

Requires the `search:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**create_custom_filter_request** | [**CreateCustomFilterRequest**](CreateCustomFilterRequest.md) |  | [required] |

### Return type

 (empty response body)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_dashboard_app

> create_dashboard_app(account_id, create_dashboard_app_request)
Create a dashboard app

Requires the `dashboard_apps:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**create_dashboard_app_request** | [**CreateDashboardAppRequest**](CreateDashboardAppRequest.md) |  | [required] |

### Return type

 (empty response body)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_webhook

> models::CreateWebhookResponse create_webhook(account_id, create_webhook_request)
Create a webhook

Requires the `webhooks:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**create_webhook_request** | [**CreateWebhookRequest**](CreateWebhookRequest.md) |  | [required] |

### Return type

[**models::CreateWebhookResponse**](CreateWebhookResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_agent_bot

> delete_agent_bot(account_id, agent_bot_id)
Delete an agent bot

Requires the `agents:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**agent_bot_id** | **String** |  | [required] |

### Return type

 (empty response body)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_custom_filter

> delete_custom_filter(account_id, custom_filter_id)
Delete a saved filter

Requires the `search:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**custom_filter_id** | **String** |  | [required] |

### Return type

 (empty response body)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_dashboard_app

> delete_dashboard_app(account_id, dashboard_app_id)
Delete a dashboard app

Requires the `dashboard_apps:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**dashboard_app_id** | **String** |  | [required] |

### Return type

 (empty response body)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_webhook

> delete_webhook(account_id, webhook_id)
Delete a webhook

Requires the `webhooks:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**webhook_id** | **String** |  | [required] |

### Return type

 (empty response body)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_account

> models::GetAccountResponse get_account(account_id)
Show the account

Requires the `accounts:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |

### Return type

[**models::GetAccountResponse**](GetAccountResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_agent_bot

> models::AgentBot get_agent_bot(account_id, agent_bot_id)
Show an agent bot

Requires the `agents:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**agent_bot_id** | **String** |  | [required] |

### Return type

[**models::AgentBot**](AgentBot.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_agent_reports

> get_agent_reports(account_id)
Agent report

Requires the `reports:read` scope.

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
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_conversation_reports

> get_conversation_reports(account_id, r#type, since, until)
Conversation report

Requires the `reports:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**r#type** | Option<**String**> |  |  |
**since** | Option<**String**> |  |  |
**until** | Option<**String**> |  |  |

### Return type

 (empty response body)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_custom_filter

> get_custom_filter(account_id, custom_filter_id)
Show a saved filter

Requires the `search:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**custom_filter_id** | **String** |  | [required] |

### Return type

 (empty response body)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_dashboard_app

> get_dashboard_app(account_id, dashboard_app_id)
Show a dashboard app

Requires the `dashboard_apps:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**dashboard_app_id** | **String** |  | [required] |

### Return type

 (empty response body)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_report_summary

> get_report_summary(account_id, metric, r#type, since, until)
Account report summary

Requires the `reports:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**metric** | Option<**String**> |  |  |
**r#type** | Option<**String**> |  |  |
**since** | Option<**String**> |  |  |
**until** | Option<**String**> |  |  |

### Return type

 (empty response body)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_unread_notification_count

> get_unread_notification_count(account_id)
Unread notification count

Requires the `notifications:read` scope.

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
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_agent_bots

> Vec<models::AgentBot> list_agent_bots(account_id)
List agent bots

Requires the `agents:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |

### Return type

[**Vec<models::AgentBot>**](AgentBot.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_audit_logs

> models::ListAuditLogsResponse list_audit_logs(account_id)
List audit logs

Requires the `audit_logs:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |

### Return type

[**models::ListAuditLogsResponse**](ListAuditLogsResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_custom_filters

> Vec<serde_json::Value> list_custom_filters(account_id, filter_type)
List saved filters

Requires the `search:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**filter_type** | Option<**String**> |  |  |

### Return type

[**Vec<serde_json::Value>**](serde_json::Value.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_dashboard_apps

> Vec<serde_json::Value> list_dashboard_apps(account_id)
List dashboard apps

Requires the `dashboard_apps:read` scope.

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


## list_integration_apps

> models::ListIntegrationAppsResponse list_integration_apps(account_id)
List integration apps

Requires the `integrations:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |

### Return type

[**models::ListIntegrationAppsResponse**](ListIntegrationAppsResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_notifications

> list_notifications(account_id)
List notifications

Requires the `notifications:read` scope.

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
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_webhooks

> models::ListWebhooksResponse list_webhooks(account_id)
List webhooks

Requires the `webhooks:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |

### Return type

[**models::ListWebhooksResponse**](ListWebhooksResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## search_all

> search_all(account_id, q)
Search everything

Requires the `search:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**q** | Option<**String**> |  |  |

### Return type

 (empty response body)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## search_all_contacts

> models::SearchAllContactsResponse search_all_contacts(account_id, q)
Search contacts

Requires the `search:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**q** | Option<**String**> |  |  |

### Return type

[**models::SearchAllContactsResponse**](SearchAllContactsResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## search_all_conversations

> search_all_conversations(account_id, q)
Search conversations

Requires the `search:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**q** | Option<**String**> |  |  |

### Return type

 (empty response body)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## search_all_messages

> search_all_messages(account_id, q)
Search messages

Requires the `search:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**q** | Option<**String**> |  |  |

### Return type

 (empty response body)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## update_dashboard_app

> update_dashboard_app(account_id, dashboard_app_id)
Update a dashboard app

Requires the `dashboard_apps:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**dashboard_app_id** | **String** |  | [required] |

### Return type

 (empty response body)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## update_webhook

> models::UpdateWebhookResponse update_webhook(account_id, webhook_id, update_webhook_request)
Update a webhook

Requires the `webhooks:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**webhook_id** | **String** |  | [required] |
**update_webhook_request** | [**UpdateWebhookRequest**](UpdateWebhookRequest.md) |  | [required] |

### Return type

[**models::UpdateWebhookResponse**](UpdateWebhookResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

