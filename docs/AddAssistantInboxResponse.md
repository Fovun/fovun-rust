# AddAssistantInboxResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | Option<**i32**> |  | [optional]
**avatar_url** | Option<**String**> |  | [optional]
**channel_id** | Option<**i32**> |  | [optional]
**name** | Option<**String**> |  | [optional]
**channel_type** | Option<**String**> |  | [optional]
**contact_link** | Option<**String**> |  | [optional]
**greeting_enabled** | Option<**bool**> |  | [optional]
**greeting_message** | Option<**String**> |  | [optional]
**working_hours_enabled** | Option<**bool**> |  | [optional]
**enable_email_collect** | Option<**bool**> |  | [optional]
**csat_survey_enabled** | Option<**bool**> |  | [optional]
**csat_config** | Option<**serde_json::Value**> |  | [optional]
**enable_auto_assignment** | Option<**bool**> |  | [optional]
**auto_assignment_config** | Option<**serde_json::Value**> |  | [optional]
**out_of_office_message** | Option<**String**> |  | [optional]
**working_hours** | Option<[**Vec<models::CampaignInboxWorkingHoursInner>**](CampaignInboxWorkingHoursInner.md)> |  | [optional]
**timezone** | Option<**String**> |  | [optional]
**callback_webhook_url** | Option<**String**> |  | [optional]
**allow_messages_after_resolved** | Option<**bool**> |  | [optional]
**lock_to_single_conversation** | Option<**bool**> |  | [optional]
**sender_name_type** | Option<**String**> |  | [optional]
**business_name** | Option<**String**> |  | [optional]
**widget_color** | Option<**String**> |  | [optional]
**widget_style** | Option<**String**> |  | [optional]
**contact_channels** | Option<**Vec<serde_json::Value>**> |  | [optional]
**launcher_settings** | Option<**serde_json::Value**> |  | [optional]
**website_url** | Option<**String**> |  | [optional]
**hmac_mandatory** | Option<**bool**> |  | [optional]
**welcome_title** | Option<**String**> |  | [optional]
**welcome_tagline** | Option<**String**> |  | [optional]
**web_widget_script** | Option<**String**> |  | [optional]
**website_token** | Option<**String**> |  | [optional]
**selected_feature_flags** | Option<**Vec<String>**> |  | [optional]
**reply_time** | Option<**String**> |  | [optional]
**pre_chat_form_enabled** | Option<**bool**> |  | [optional]
**pre_chat_form_options** | Option<[**models::CampaignInboxPreChatFormOptions**](CampaignInboxPreChatFormOptions.md)> |  | [optional]
**continuity_via_email** | Option<**bool**> |  | [optional]
**enable_initial_message** | Option<**bool**> |  | [optional]
**initial_message_text** | Option<**String**> |  | [optional]
**initial_message_buttons** | Option<**Vec<serde_json::Value>**> |  | [optional]
**messaging_service_sid** | Option<**String**> |  | [optional]
**phone_number** | Option<**String**> |  | [optional]
**provider** | Option<**String**> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


