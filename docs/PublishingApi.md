# \PublishingApi

All URIs are relative to *https://app.fovun.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_post**](PublishingApi.md#create_post) | **POST** /api/v1/accounts/{account_id}/posting/posts | Schedule a post
[**delete_post**](PublishingApi.md#delete_post) | **DELETE** /api/v1/accounts/{account_id}/posting/posts/{post_id} | Delete a post
[**find_post_slot**](PublishingApi.md#find_post_slot) | **GET** /api/v1/accounts/{account_id}/posting/posts/find_slot/{integration_id} | Find the next free slot
[**get_integration_analytics**](PublishingApi.md#get_integration_analytics) | **GET** /api/v1/accounts/{account_id}/posting/analytics/{integration_id} | Channel analytics
[**get_integrations_connected**](PublishingApi.md#get_integrations_connected) | **GET** /api/v1/accounts/{account_id}/posting/integrations/is_connected | Check a connection is live
[**get_post**](PublishingApi.md#get_post) | **GET** /api/v1/accounts/{account_id}/posting/posts/{post_id} | Read one post
[**get_post_statistics**](PublishingApi.md#get_post_statistics) | **GET** /api/v1/accounts/{account_id}/posting/posts/{post_id}/statistics | Post statistics
[**list_integrations**](PublishingApi.md#list_integrations) | **GET** /api/v1/accounts/{account_id}/posting/integrations | List connected social accounts
[**list_media**](PublishingApi.md#list_media) | **GET** /api/v1/accounts/{account_id}/posting/media | List uploaded media
[**list_posting_notifications**](PublishingApi.md#list_posting_notifications) | **GET** /api/v1/accounts/{account_id}/posting/notifications | Publishing notifications
[**list_posts**](PublishingApi.md#list_posts) | **GET** /api/v1/accounts/{account_id}/posting/posts | List posts
[**list_posts_missing_content**](PublishingApi.md#list_posts_missing_content) | **GET** /api/v1/accounts/{account_id}/posting/posts/missing_content | Posts with no content yet
[**update_post_attachments**](PublishingApi.md#update_post_attachments) | **PUT** /api/v1/accounts/{account_id}/posting/posts/{post_id}/attachments | Replace post attachments
[**update_post_date**](PublishingApi.md#update_post_date) | **PUT** /api/v1/accounts/{account_id}/posting/posts/{post_id}/date | Reschedule a post
[**update_post_release_id**](PublishingApi.md#update_post_release_id) | **PUT** /api/v1/accounts/{account_id}/posting/posts/{post_id}/release_id | Record the platform post id
[**update_post_settings**](PublishingApi.md#update_post_settings) | **PUT** /api/v1/accounts/{account_id}/posting/posts/{post_id}/settings | Replace post settings
[**update_post_status**](PublishingApi.md#update_post_status) | **PUT** /api/v1/accounts/{account_id}/posting/posts/{post_id}/status | Change a post state



## create_post

> Vec<models::CreatePost200ResponseInner> create_post(account_id, create_post_request)
Schedule a post

Creates a post on one or more connected accounts. Requires the `posts:write` scope.  `type` decides what happens. `draft` stores it with nothing scheduled, `schedule` queues it for `date`, and `now` publishes immediately, which cannot be undone.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**create_post_request** | [**CreatePostRequest**](CreatePostRequest.md) |  | [required] |

### Return type

[**Vec<models::CreatePost200ResponseInner>**](createPost_200_response_inner.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_post

> delete_post(account_id, post_id)
Delete a post

Removes a post. One that has already published is removed from Fovun only and stays on the social network. Requires the `posts:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**post_id** | **String** |  | [required] |

### Return type

 (empty response body)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## find_post_slot

> models::FindPostSlotResponse find_post_slot(account_id, integration_id)
Find the next free slot

Requires the `posts:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**integration_id** | **String** |  | [required] |

### Return type

[**models::FindPostSlotResponse**](FindPostSlotResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_integration_analytics

> Vec<models::GetIntegrationAnalyticsResponseInner> get_integration_analytics(account_id, integration_id)
Channel analytics

Requires the `social_accounts:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**integration_id** | **String** |  | [required] |

### Return type

[**Vec<models::GetIntegrationAnalyticsResponseInner>**](GetIntegrationAnalyticsResponse_inner.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_integrations_connected

> models::GetIntegrationsConnectedResponse get_integrations_connected(account_id)
Check a connection is live

Requires the `social_accounts:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |

### Return type

[**models::GetIntegrationsConnectedResponse**](GetIntegrationsConnectedResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_post

> models::GetPostResponse get_post(account_id, post_id)
Read one post

Requires the `posts:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**post_id** | **String** |  | [required] |

### Return type

[**models::GetPostResponse**](GetPostResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_post_statistics

> models::GetPostStatisticsResponse get_post_statistics(account_id, post_id)
Post statistics

Requires the `posts:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**post_id** | **String** |  | [required] |

### Return type

[**models::GetPostStatisticsResponse**](GetPostStatisticsResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_integrations

> Vec<models::ListIntegrationsResponseInner> list_integrations(account_id)
List connected social accounts

Requires the `social_accounts:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |

### Return type

[**Vec<models::ListIntegrationsResponseInner>**](ListIntegrationsResponse_inner.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_media

> models::ListMediaResponse list_media(account_id, page)
List uploaded media

Requires the `uploads:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**page** | Option<**String**> |  |  |

### Return type

[**models::ListMediaResponse**](ListMediaResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_posting_notifications

> Vec<models::ListPostingNotificationsResponseInner> list_posting_notifications(account_id, since)
Publishing notifications

Requires the `posts:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**since** | Option<**String**> |  |  |

### Return type

[**Vec<models::ListPostingNotificationsResponseInner>**](ListPostingNotificationsResponse_inner.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_posts

> models::ListPostsResponse list_posts(account_id, start_date, end_date)
List posts

Requires the `posts:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**start_date** | Option<**String**> |  |  |
**end_date** | Option<**String**> |  |  |

### Return type

[**models::ListPostsResponse**](ListPostsResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_posts_missing_content

> Vec<models::Post> list_posts_missing_content(account_id)
Posts with no content yet

Requires the `posts:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |

### Return type

[**Vec<models::Post>**](Post.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## update_post_attachments

> models::Post update_post_attachments(account_id, post_id, update_post_attachments_request)
Replace post attachments

Requires the `posts:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**post_id** | **String** |  | [required] |
**update_post_attachments_request** | [**UpdatePostAttachmentsRequest**](UpdatePostAttachmentsRequest.md) |  | [required] |

### Return type

[**models::Post**](Post.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## update_post_date

> models::Post update_post_date(account_id, post_id, update_post_date_request)
Reschedule a post

Requires the `posts:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**post_id** | **String** |  | [required] |
**update_post_date_request** | [**UpdatePostDateRequest**](UpdatePostDateRequest.md) |  | [required] |

### Return type

[**models::Post**](Post.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## update_post_release_id

> models::Post update_post_release_id(account_id, post_id, update_post_release_id_request)
Record the platform post id

Requires the `posts:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**post_id** | **String** |  | [required] |
**update_post_release_id_request** | [**UpdatePostReleaseIdRequest**](UpdatePostReleaseIdRequest.md) |  | [required] |

### Return type

[**models::Post**](Post.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## update_post_settings

> models::Post update_post_settings(account_id, post_id, update_post_settings_request)
Replace post settings

Requires the `posts:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**post_id** | **String** |  | [required] |
**update_post_settings_request** | [**UpdatePostSettingsRequest**](UpdatePostSettingsRequest.md) |  | [required] |

### Return type

[**models::Post**](Post.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## update_post_status

> models::Post update_post_status(account_id, post_id, update_post_status_request)
Change a post state

Requires the `posts:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**post_id** | **String** |  | [required] |
**update_post_status_request** | [**UpdatePostStatusRequest**](UpdatePostStatusRequest.md) |  | [required] |

### Return type

[**models::Post**](Post.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

