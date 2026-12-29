# CreatePostRequestPostsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**integration** | [**models::CreatePostRequestPostsInnerIntegration**](CreatePostRequestPostsInnerIntegration.md) |  | 
**value** | [**Vec<models::CreatePostRequestPostsInnerValueInner>**](CreatePostRequestPostsInnerValueInner.md) | One entry per part. Several entries make a thread. | 
**group** | Option<**String**> | Groups posts that publish together. | [optional]
**settings** | Option<**std::collections::HashMap<String, serde_json::Value>**> | Per-provider options keyed by __type, such as a subreddit for Reddit or a title for YouTube. Send {} when none are needed. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


