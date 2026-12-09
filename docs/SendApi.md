# SendApi

All URIs are relative to *https://api.mail.hostinger.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**sendEmail**](#sendemail) | **POST** /api/v1/mailboxes/{mailboxResourceId}/send | Send email|

# **sendEmail**
> sendEmail(v1SendRequest)

Send a message from the managed mailbox. The message is accepted for delivery and dispatched within a few seconds; a copy is saved to INBOX.Sent once it is sent. A delivery failure after acceptance is not reported on this call.

### Example

```typescript
import {
    SendApi,
    Configuration,
    V1SendRequest
} from '@hostinger/mail-sdk';

const configuration = new Configuration();
const apiInstance = new SendApi(configuration);

let mailboxResourceId: string; //Resource ID of the managed mailbox the bearer token is authorized for. (default to undefined)
let v1SendRequest: V1SendRequest; //

const { status, data } = await apiInstance.sendEmail(
    mailboxResourceId,
    v1SendRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **v1SendRequest** | **V1SendRequest**|  | |
| **mailboxResourceId** | [**string**] | Resource ID of the managed mailbox the bearer token is authorized for. | defaults to undefined|


### Return type

void (empty response body)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**204** | Message accepted for delivery. It is dispatched within a few seconds and then saved to the sent folder; a delivery failure is not reported on this call. |  -  |
|**401** | Missing or invalid credentials. |  -  |
|**403** | Token is not authorized to manage the requested mailbox. |  -  |
|**422** | Request payload failed validation. &#x60;params&#x60; maps field name to an array of error messages. |  -  |
|**429** | Rate limit exceeded. When the &#x60;Retry-After&#x60; header is present, wait that many seconds before retrying. |  * Retry-After - Seconds to wait before the next request. <br>  |
|**500** | Server-side failure. |  -  |
|**502** | Upstream service is unavailable or returned an unexpected response. |  -  |
|**504** | Upstream service did not respond within the configured timeout. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

