# ListConversationsResponseDataPayloadInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**meta** | Option<[**models::ConversationMeta**](ConversationMeta.md)> |  | [optional]
**id** | Option<**i32**> |  | [optional]
**messages** | Option<[**Vec<models::ListConversationsResponseDataPayloadInnerMessagesInner>**](ListConversationsResponseDataPayloadInnerMessagesInner.md)> |  | [optional]
**account_id** | Option<**i32**> |  | [optional]
**uuid** | Option<**String**> |  | [optional]
**additional_attributes** | Option<**serde_json::Value**> |  | [optional]
**agent_last_seen_at** | Option<**i32**> |  | [optional]
**assignee_last_seen_at** | Option<**i32**> |  | [optional]
**can_reply** | Option<**bool**> |  | [optional]
**contact_last_seen_at** | Option<**i32**> |  | [optional]
**custom_attributes** | Option<**serde_json::Value**> |  | [optional]
**inbox_id** | Option<**i32**> |  | [optional]
**labels** | Option<**Vec<serde_json::Value>**> |  | [optional]
**muted** | Option<**bool**> |  | [optional]
**snoozed_until** | Option<**String**> |  | [optional]
**status** | Option<**String**> |  | [optional]
**created_at** | Option<**i32**> |  | [optional]
**updated_at** | Option<**f64**> |  | [optional]
**timestamp** | Option<**i32**> |  | [optional]
**first_reply_created_at** | Option<**i32**> |  | [optional]
**unread_count** | Option<**i32**> |  | [optional]
**last_non_activity_message** | Option<[**models::ListConversationsResponseDataPayloadInnerLastNonActivityMessage**](ListConversationsResponseDataPayloadInnerLastNonActivityMessage.md)> |  | [optional]
**last_activity_at** | Option<**i32**> |  | [optional]
**priority** | Option<**String**> |  | [optional]
**waiting_since** | Option<**i32**> |  | [optional]
**sla_policy_id** | Option<**String**> |  | [optional]
**sla_events** | Option<**Vec<serde_json::Value>**> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


