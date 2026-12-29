# \ChannelsApi

All URIs are relative to *https://app.fovun.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_channel_connect**](ChannelsApi.md#create_channel_connect) | **POST** /api/v1/accounts/{account_id}/channel_connects | Start connecting a channel
[**create_inbox**](ChannelsApi.md#create_inbox) | **POST** /api/v1/accounts/{account_id}/inboxes | Create an API channel inbox



## create_channel_connect

> models::CreateChannelConnect200Response create_channel_connect(account_id, create_channel_connect_request)
Start connecting a channel

Returns a one-time URL that takes a person through connecting a channel, ending in an inbox. Requires the `inboxes:write` scope.  The link has to open on Fovun rather than on the calling app, because Meta and Google validate against origins registered to Fovun. Open it in a browser and sign in there; it cannot be followed programmatically.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**create_channel_connect_request** | [**CreateChannelConnectRequest**](CreateChannelConnectRequest.md) |  | [required] |

### Return type

[**models::CreateChannelConnect200Response**](createChannelConnect_200_response.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_inbox

> models::Inbox create_inbox(account_id, create_inbox_request)
Create an API channel inbox

Requires the `inboxes:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**create_inbox_request** | [**CreateInboxRequest**](CreateInboxRequest.md) |  | [required] |

### Return type

[**models::Inbox**](Inbox.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

