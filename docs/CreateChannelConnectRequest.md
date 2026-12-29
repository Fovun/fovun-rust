# CreateChannelConnectRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**channel_type** | Option<**ChannelType**> | The channel to connect. Ignored when inbox_id is given, because a reconnect takes its channel from the inbox. (enum: facebook, instagram, whatsapp, linkedin_page, linkedin_personal, gmail, youtube) | [optional]
**return_to** | **String** | Where the person lands afterwards. Must be inside the calling app's allowed return targets, set in Settings > Developers. | 
**inbox_id** | Option<**String**> | Reconnect this inbox instead of creating one. Must belong to this account. | [optional]
**client_id** | Option<**String**> | Names the developer app when the caller used a personal API key, which belongs to no app. Not needed on an OAuth token. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


