# \HelpCenterApi

All URIs are relative to *https://app.fovun.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_article**](HelpCenterApi.md#create_article) | **POST** /api/v1/accounts/{account_id}/portals/{portal_slug}/articles | Create an article
[**create_category**](HelpCenterApi.md#create_category) | **POST** /api/v1/accounts/{account_id}/portals/{portal_slug}/categories | Create a category
[**create_portal**](HelpCenterApi.md#create_portal) | **POST** /api/v1/accounts/{account_id}/portals | Create a portal
[**delete_article**](HelpCenterApi.md#delete_article) | **DELETE** /api/v1/accounts/{account_id}/portals/{portal_slug}/articles/{article_id} | Delete an article
[**delete_category**](HelpCenterApi.md#delete_category) | **DELETE** /api/v1/accounts/{account_id}/portals/{portal_slug}/categories/{category_id} | Delete a category
[**delete_portal**](HelpCenterApi.md#delete_portal) | **DELETE** /api/v1/accounts/{account_id}/portals/{portal_slug} | Delete a portal
[**get_article**](HelpCenterApi.md#get_article) | **GET** /api/v1/accounts/{account_id}/portals/{portal_slug}/articles/{article_id} | Show an article
[**get_category**](HelpCenterApi.md#get_category) | **GET** /api/v1/accounts/{account_id}/portals/{portal_slug}/categories/{category_id} | Show a category
[**get_portal**](HelpCenterApi.md#get_portal) | **GET** /api/v1/accounts/{account_id}/portals/{portal_slug} | Show a portal
[**list_articles**](HelpCenterApi.md#list_articles) | **GET** /api/v1/accounts/{account_id}/portals/{portal_slug}/articles | List articles
[**list_categories**](HelpCenterApi.md#list_categories) | **GET** /api/v1/accounts/{account_id}/portals/{portal_slug}/categories | List categories
[**list_portals**](HelpCenterApi.md#list_portals) | **GET** /api/v1/accounts/{account_id}/portals | List portals
[**update_article**](HelpCenterApi.md#update_article) | **PUT** /api/v1/accounts/{account_id}/portals/{portal_slug}/articles/{article_id} | Update an article
[**update_category**](HelpCenterApi.md#update_category) | **PATCH** /api/v1/accounts/{account_id}/portals/{portal_slug}/categories/{category_id} | Update a category
[**update_portal**](HelpCenterApi.md#update_portal) | **PATCH** /api/v1/accounts/{account_id}/portals/{portal_slug} | Update a portal



## create_article

> models::CreateArticleResponse create_article(account_id, portal_slug, create_article_request)
Create an article

Requires the `knowledge_base:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**portal_slug** | **String** |  | [required] |
**create_article_request** | [**CreateArticleRequest**](CreateArticleRequest.md) |  | [required] |

### Return type

[**models::CreateArticleResponse**](CreateArticleResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_category

> models::CreateCategoryResponse create_category(account_id, portal_slug, create_category_request)
Create a category

Requires the `knowledge_base:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**portal_slug** | **String** |  | [required] |
**create_category_request** | [**CreateCategoryRequest**](CreateCategoryRequest.md) |  | [required] |

### Return type

[**models::CreateCategoryResponse**](CreateCategoryResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_portal

> models::Portal create_portal(account_id, create_portal_request)
Create a portal

Requires the `knowledge_base:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**create_portal_request** | [**CreatePortalRequest**](CreatePortalRequest.md) |  | [required] |

### Return type

[**models::Portal**](Portal.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_article

> delete_article(account_id, portal_slug, article_id)
Delete an article

Requires the `knowledge_base:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**portal_slug** | **String** |  | [required] |
**article_id** | **String** |  | [required] |

### Return type

 (empty response body)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_category

> delete_category(account_id, portal_slug, category_id)
Delete a category

Requires the `knowledge_base:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**portal_slug** | **String** |  | [required] |
**category_id** | **String** |  | [required] |

### Return type

 (empty response body)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_portal

> delete_portal(account_id, portal_slug)
Delete a portal

Requires the `knowledge_base:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**portal_slug** | **String** |  | [required] |

### Return type

 (empty response body)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_article

> models::GetArticleResponse get_article(account_id, portal_slug, article_id)
Show an article

Requires the `knowledge_base:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**portal_slug** | **String** |  | [required] |
**article_id** | **String** |  | [required] |

### Return type

[**models::GetArticleResponse**](GetArticleResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_category

> models::GetCategoryResponse get_category(account_id, portal_slug, category_id)
Show a category

Requires the `knowledge_base:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**portal_slug** | **String** |  | [required] |
**category_id** | **String** |  | [required] |

### Return type

[**models::GetCategoryResponse**](GetCategoryResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_portal

> models::Portal get_portal(account_id, portal_slug)
Show a portal

Requires the `knowledge_base:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**portal_slug** | **String** |  | [required] |

### Return type

[**models::Portal**](Portal.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_articles

> models::ListArticlesResponse list_articles(account_id, portal_slug)
List articles

Requires the `knowledge_base:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**portal_slug** | **String** |  | [required] |

### Return type

[**models::ListArticlesResponse**](ListArticlesResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_categories

> models::ListCategoriesResponse list_categories(account_id, portal_slug)
List categories

Requires the `knowledge_base:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**portal_slug** | **String** |  | [required] |

### Return type

[**models::ListCategoriesResponse**](ListCategoriesResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_portals

> models::ListPortalsResponse list_portals(account_id)
List portals

Requires the `knowledge_base:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |

### Return type

[**models::ListPortalsResponse**](ListPortalsResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## update_article

> models::UpdateArticleResponse update_article(account_id, portal_slug, article_id, update_article_request)
Update an article

Requires the `knowledge_base:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**portal_slug** | **String** |  | [required] |
**article_id** | **String** |  | [required] |
**update_article_request** | [**UpdateArticleRequest**](UpdateArticleRequest.md) |  | [required] |

### Return type

[**models::UpdateArticleResponse**](UpdateArticleResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## update_category

> models::UpdateCategoryResponse update_category(account_id, portal_slug, category_id, update_category_request)
Update a category

Requires the `knowledge_base:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**portal_slug** | **String** |  | [required] |
**category_id** | **String** |  | [required] |
**update_category_request** | [**UpdateCategoryRequest**](UpdateCategoryRequest.md) |  | [required] |

### Return type

[**models::UpdateCategoryResponse**](UpdateCategoryResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## update_portal

> models::Portal update_portal(account_id, portal_slug, update_portal_request)
Update a portal

Requires the `knowledge_base:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**portal_slug** | **String** |  | [required] |
**update_portal_request** | [**UpdatePortalRequest**](UpdatePortalRequest.md) |  | [required] |

### Return type

[**models::Portal**](Portal.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

