# DraftsApi

All URIs are relative to *https://api.mail.hostinger.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**createDraft**](#createdraft) | **POST** /api/v1/mailboxes/{mailboxResourceId}/drafts | Create draft|
|[**updateDraft**](#updatedraft) | **PUT** /api/v1/mailboxes/{mailboxResourceId}/drafts/{uid} | Update draft|

# **createDraft**
> V1DraftsResource createDraft(v1DraftsRequest)

Save a message to the Drafts folder of the managed mailbox without sending it. Use it instead of sending when a person should review the message first: they open the draft in their mail client, edit it if needed and send it themselves. Nothing is delivered to the recipients. The response gives the uid and folder of the draft, which address it on the message endpoints.

### Example

```typescript
import {
    DraftsApi,
    Configuration,
    V1DraftsRequest
} from '@hostinger/mail-sdk';

const configuration = new Configuration();
const apiInstance = new DraftsApi(configuration);

let mailboxResourceId: string; //Resource ID of the managed mailbox the bearer token is authorized for. (default to undefined)
let v1DraftsRequest: V1DraftsRequest; //

const { status, data } = await apiInstance.createDraft(
    mailboxResourceId,
    v1DraftsRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **v1DraftsRequest** | **V1DraftsRequest**|  | |
| **mailboxResourceId** | [**string**] | Resource ID of the managed mailbox the bearer token is authorized for. | defaults to undefined|


### Return type

**V1DraftsResource**

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**201** | Draft saved. |  -  |
|**401** | Missing or invalid credentials. |  -  |
|**403** | Token is not authorized to manage the requested mailbox. |  -  |
|**404** | Resource not found. |  -  |
|**413** | Request is larger than the endpoint accepts. The &#x60;error&#x60; text names the limit that was exceeded. |  -  |
|**422** | Request payload failed validation. &#x60;params&#x60; maps field name to an array of error messages. |  -  |
|**429** | Rate limit exceeded. When the &#x60;Retry-After&#x60; header is present, wait that many seconds before retrying. |  * Retry-After - Seconds to wait before the next request. <br>  |
|**500** | Server-side failure. |  -  |
|**502** | Upstream service is unavailable or returned an unexpected response. |  -  |
|**507** | The mailbox is over its storage quota and cannot store the message. Free up space and retry. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **updateDraft**
> V1DraftsResource updateDraft(v1DraftsRequest)

Replace a draft in the Drafts folder of the managed mailbox with new content. The body is the complete new draft, not a patch: a field left out is empty in the result, attachments included. The draft gets a new uid, returned in the response, and the uid in the path stops existing, so use the returned uid for any later call. Nothing is delivered to the recipients.

### Example

```typescript
import {
    DraftsApi,
    Configuration,
    V1DraftsRequest
} from '@hostinger/mail-sdk';

const configuration = new Configuration();
const apiInstance = new DraftsApi(configuration);

let mailboxResourceId: string; //Resource ID of the managed mailbox the bearer token is authorized for. (default to undefined)
let uid: number; //UID of the draft to replace, as returned when it was created or last updated. (default to undefined)
let v1DraftsRequest: V1DraftsRequest; //

const { status, data } = await apiInstance.updateDraft(
    mailboxResourceId,
    uid,
    v1DraftsRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **v1DraftsRequest** | **V1DraftsRequest**|  | |
| **mailboxResourceId** | [**string**] | Resource ID of the managed mailbox the bearer token is authorized for. | defaults to undefined|
| **uid** | [**number**] | UID of the draft to replace, as returned when it was created or last updated. | defaults to undefined|


### Return type

**V1DraftsResource**

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Draft replaced. The response carries its new uid. |  -  |
|**401** | Missing or invalid credentials. |  -  |
|**403** | Token is not authorized to manage the requested mailbox. |  -  |
|**404** | Resource not found. |  -  |
|**413** | Request is larger than the endpoint accepts. The &#x60;error&#x60; text names the limit that was exceeded. |  -  |
|**422** | Request payload failed validation. &#x60;params&#x60; maps field name to an array of error messages. |  -  |
|**429** | Rate limit exceeded. When the &#x60;Retry-After&#x60; header is present, wait that many seconds before retrying. |  * Retry-After - Seconds to wait before the next request. <br>  |
|**500** | Server-side failure. |  -  |
|**502** | Upstream service is unavailable or returned an unexpected response. |  -  |
|**507** | The mailbox is over its storage quota and cannot store the message. Free up space and retry. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

