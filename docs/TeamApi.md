# \TeamApi

All URIs are relative to *https://app.fovun.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_assignment_policy**](TeamApi.md#create_assignment_policy) | **POST** /api/v1/accounts/{account_id}/assignment_policies | Create an assignment policy
[**create_team**](TeamApi.md#create_team) | **POST** /api/v1/accounts/{account_id}/teams | Create a team
[**create_team_member**](TeamApi.md#create_team_member) | **POST** /api/v1/accounts/{account_id}/teams/{team_id}/team_members | Add a team member
[**delete_assignment_policy**](TeamApi.md#delete_assignment_policy) | **DELETE** /api/v1/accounts/{account_id}/assignment_policies/{assignment_policy_id} | Delete an assignment policy
[**delete_team**](TeamApi.md#delete_team) | **DELETE** /api/v1/accounts/{account_id}/teams/{team_id} | Delete a team
[**get_assignment_policy**](TeamApi.md#get_assignment_policy) | **GET** /api/v1/accounts/{account_id}/assignment_policies/{assignment_policy_id} | Show an assignment policy
[**get_team**](TeamApi.md#get_team) | **GET** /api/v1/accounts/{account_id}/teams/{team_id} | Show a team
[**list_agents**](TeamApi.md#list_agents) | **GET** /api/v1/accounts/{account_id}/agents | List agents
[**list_assignment_policies**](TeamApi.md#list_assignment_policies) | **GET** /api/v1/accounts/{account_id}/assignment_policies | List assignment policies
[**list_assignment_policy_inboxes**](TeamApi.md#list_assignment_policy_inboxes) | **GET** /api/v1/accounts/{account_id}/assignment_policies/{assignment_policy_id}/inboxes | Inboxes on an assignment policy
[**list_custom_roles**](TeamApi.md#list_custom_roles) | **GET** /api/v1/accounts/{account_id}/custom_roles | List custom roles
[**list_team_members**](TeamApi.md#list_team_members) | **GET** /api/v1/accounts/{account_id}/teams/{team_id}/team_members | List team members
[**list_teams**](TeamApi.md#list_teams) | **GET** /api/v1/accounts/{account_id}/teams | List teams
[**update_assignment_policy**](TeamApi.md#update_assignment_policy) | **PATCH** /api/v1/accounts/{account_id}/assignment_policies/{assignment_policy_id} | Update an assignment policy
[**update_team**](TeamApi.md#update_team) | **PATCH** /api/v1/accounts/{account_id}/teams/{team_id} | Update a team



## create_assignment_policy

> models::AssignmentPolicy create_assignment_policy(account_id, create_assignment_policy_request)
Create an assignment policy

Requires the `assignment_policies:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**create_assignment_policy_request** | [**CreateAssignmentPolicyRequest**](CreateAssignmentPolicyRequest.md) |  | [required] |

### Return type

[**models::AssignmentPolicy**](AssignmentPolicy.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_team

> models::Team create_team(account_id, create_team_request)
Create a team

Requires the `teams:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**create_team_request** | [**CreateTeamRequest**](CreateTeamRequest.md) |  | [required] |

### Return type

[**models::Team**](Team.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_team_member

> Vec<models::Agent> create_team_member(account_id, team_id, create_team_member_request)
Add a team member

Requires the `teams:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**team_id** | **String** |  | [required] |
**create_team_member_request** | [**CreateTeamMemberRequest**](CreateTeamMemberRequest.md) |  | [required] |

### Return type

[**Vec<models::Agent>**](Agent.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_assignment_policy

> delete_assignment_policy(account_id, assignment_policy_id)
Delete an assignment policy

Requires the `assignment_policies:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**assignment_policy_id** | **String** |  | [required] |

### Return type

 (empty response body)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_team

> delete_team(account_id, team_id)
Delete a team

Requires the `teams:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**team_id** | **String** |  | [required] |

### Return type

 (empty response body)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_assignment_policy

> models::AssignmentPolicy get_assignment_policy(account_id, assignment_policy_id)
Show an assignment policy

Requires the `assignment_policies:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**assignment_policy_id** | **String** |  | [required] |

### Return type

[**models::AssignmentPolicy**](AssignmentPolicy.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_team

> models::Team get_team(account_id, team_id)
Show a team

Requires the `teams:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**team_id** | **String** |  | [required] |

### Return type

[**models::Team**](Team.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_agents

> Vec<models::Agent> list_agents(account_id)
List agents

Requires the `agents:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |

### Return type

[**Vec<models::Agent>**](Agent.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_assignment_policies

> Vec<models::AssignmentPolicy> list_assignment_policies(account_id)
List assignment policies

Requires the `assignment_policies:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |

### Return type

[**Vec<models::AssignmentPolicy>**](AssignmentPolicy.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_assignment_policy_inboxes

> models::ListAssignmentPolicyInboxesResponse list_assignment_policy_inboxes(account_id, assignment_policy_id)
Inboxes on an assignment policy

Requires the `assignment_policies:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**assignment_policy_id** | **String** |  | [required] |

### Return type

[**models::ListAssignmentPolicyInboxesResponse**](ListAssignmentPolicyInboxesResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_custom_roles

> Vec<serde_json::Value> list_custom_roles(account_id)
List custom roles

Requires the `custom_roles:read` scope.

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


## list_team_members

> Vec<serde_json::Value> list_team_members(account_id, team_id)
List team members

Requires the `teams:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**team_id** | **String** |  | [required] |

### Return type

[**Vec<serde_json::Value>**](serde_json::Value.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_teams

> Vec<models::Team> list_teams(account_id)
List teams

Requires the `teams:read` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |

### Return type

[**Vec<models::Team>**](Team.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## update_assignment_policy

> models::AssignmentPolicy update_assignment_policy(account_id, assignment_policy_id, update_assignment_policy_request)
Update an assignment policy

Requires the `assignment_policies:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**assignment_policy_id** | **String** |  | [required] |
**update_assignment_policy_request** | [**UpdateAssignmentPolicyRequest**](UpdateAssignmentPolicyRequest.md) |  | [required] |

### Return type

[**models::AssignmentPolicy**](AssignmentPolicy.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## update_team

> models::Team update_team(account_id, team_id, update_team_request)
Update a team

Requires the `teams:write` scope.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**team_id** | **String** |  | [required] |
**update_team_request** | [**UpdateTeamRequest**](UpdateTeamRequest.md) |  | [required] |

### Return type

[**models::Team**](Team.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

