# CreatePostRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**r#type** | **Type** | draft stores it unscheduled, schedule queues it for date, now publishes immediately. (enum: draft, schedule, now) | 
**date** | **String** | When to publish, ISO 8601. Required even for a draft. | 
**short_link** | **bool** | Rewrite links in the content as short links. | 
**tags** | [**Vec<models::CreatePostRequestTagsInner>**](CreatePostRequestTagsInner.md) | Send an empty array when there are none. | 
**order** | Option<**String**> |  | [optional]
**inter** | Option<**f64**> | Minutes between the parts of a thread. | [optional]
**posts** | Option<[**Vec<models::CreatePostRequestPostsInner>**](CreatePostRequestPostsInner.md)> | One entry per connected account. Required unless type is draft. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


