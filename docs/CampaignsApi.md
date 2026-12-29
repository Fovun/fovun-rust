# \CampaignsApi

All URIs are relative to *https://app.fovun.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_campaign**](CampaignsApi.md#create_campaign) | **POST** /api/v1/accounts/{account_id}/campaigns | Create a campaign
[**create_sla_policy**](CampaignsApi.md#create_sla_policy) | **POST** /api/v1/accounts/{account_id}/sla_policies | Create an SLA policy
[**delete_campaign**](CampaignsApi.md#delete_campaign) | **DELETE** /api/v1/accounts/{account_id}/campaigns/{campaign_id} | Delete a campaign
[**delete_sla_policy**](CampaignsApi.md#delete_sla_policy) | **DELETE** /api/v1/accounts/{account_id}/sla_policies/{sla_policy_id} | Delete an SLA policy
[**get_campaign**](CampaignsApi.md#get_campaign) | **GET** /api/v1/accounts/{account_id}/campaigns/{campaign_id} | Show a campaign
[**get_sla_policy**](CampaignsApi.md#get_sla_policy) | **GET** /api/v1/accounts/{account_id}/sla_policies/{sla_policy_id} | Show an SLA policy
[**list_campaigns**](CampaignsApi.md#list_campaigns) | **GET** /api/v1/accounts/{account_id}/campaigns | List campaigns
[**list_sla_policies**](CampaignsApi.md#list_sla_policies) | **GET** /api/v1/accounts/{account_id}/sla_policies | List SLA policies
[**update_campaign**](CampaignsApi.md#update_campaign) | **PATCH** /api/v1/accounts/{account_id}/campaigns/{campaign_id} | Update a campaign
[**update_sla_policy**](CampaignsApi.md#update_sla_policy) | **PATCH** /api/v1/accounts/{account_id}/sla_policies/{sla_policy_id} | Update an SLA policy



## create_campaign

> models::Campaign create_campaign(account_id, create_campaign_request)
Create a campaign

Requires the `campaigns:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**create_campaign_request** | [**CreateCampaignRequest**](CreateCampaignRequest.md) |  | [required] |

### Return type

[**models::Campaign**](Campaign.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_sla_policy

> models::CreateSlaPolicyResponse create_sla_policy(account_id, create_sla_policy_request)
Create an SLA policy

Requires the `sla:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**create_sla_policy_request** | [**CreateSlaPolicyRequest**](CreateSlaPolicyRequest.md) |  | [required] |

### Return type

[**models::CreateSlaPolicyResponse**](CreateSlaPolicyResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_campaign

> delete_campaign(account_id, campaign_id)
Delete a campaign

Requires the `campaigns:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**campaign_id** | **String** |  | [required] |

### Return type

 (empty response body)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_sla_policy

> delete_sla_policy(account_id, sla_policy_id)
Delete an SLA policy

Requires the `sla:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**sla_policy_id** | **String** |  | [required] |

### Return type

 (empty response body)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_campaign

> models::Campaign get_campaign(account_id, campaign_id)
Show a campaign

Requires the `campaigns:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**campaign_id** | **String** |  | [required] |

### Return type

[**models::Campaign**](Campaign.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_sla_policy

> models::GetSlaPolicyResponse get_sla_policy(account_id, sla_policy_id)
Show an SLA policy

Requires the `sla:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**sla_policy_id** | **String** |  | [required] |

### Return type

[**models::GetSlaPolicyResponse**](GetSlaPolicyResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_campaigns

> Vec<models::Campaign> list_campaigns(account_id)
List campaigns

Requires the `campaigns:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |

### Return type

[**Vec<models::Campaign>**](Campaign.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_sla_policies

> models::ListSlaPoliciesResponse list_sla_policies(account_id)
List SLA policies

Requires the `sla:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |

### Return type

[**models::ListSlaPoliciesResponse**](ListSlaPoliciesResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## update_campaign

> models::Campaign update_campaign(account_id, campaign_id, update_campaign_request)
Update a campaign

Requires the `campaigns:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**campaign_id** | **String** |  | [required] |
**update_campaign_request** | [**UpdateCampaignRequest**](UpdateCampaignRequest.md) |  | [required] |

### Return type

[**models::Campaign**](Campaign.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## update_sla_policy

> models::UpdateSlaPolicyResponse update_sla_policy(account_id, sla_policy_id, update_sla_policy_request)
Update an SLA policy

Requires the `sla:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**sla_policy_id** | **String** |  | [required] |
**update_sla_policy_request** | [**UpdateSlaPolicyRequest**](UpdateSlaPolicyRequest.md) |  | [required] |

### Return type

[**models::UpdateSlaPolicyResponse**](UpdateSlaPolicyResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

