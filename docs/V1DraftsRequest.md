# V1DraftsRequest

Draft message payload. Every field is optional, so a draft can be saved before it has recipients, a subject or a body. The sender is always the mailbox address.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**to** | **Array&lt;string&gt;** | Primary recipient email addresses. | [optional] [default to undefined]
**displayName** | **string** | Sender display name shown in the From header alongside the mailbox address. | [optional] [default to undefined]
**cc** | **Array&lt;string&gt;** | Carbon-copy recipient email addresses. | [optional] [default to undefined]
**bcc** | **Array&lt;string&gt;** | Blind-carbon-copy recipient email addresses. | [optional] [default to undefined]
**subject** | **string** | Message subject line. | [optional] [default to undefined]
**text** | **string** | Plain-text body. text and html together are limited to 2 MiB. | [optional] [default to undefined]
**html** | **string** | HTML body. Inline images are referenced via cid: URLs matching attachment cid values. text and html together are limited to 2 MiB. | [optional] [default to undefined]
**attachments** | [**Array&lt;V1SendAttachment&gt;**](V1SendAttachment.md) | Files to attach, at most 100 and 30 MiB for the whole message. Inline images set cid; regular attachments omit it. | [optional] [default to undefined]

## Example

```typescript
import { V1DraftsRequest } from '@hostinger/mail-sdk';

const instance: V1DraftsRequest = {
    to,
    displayName,
    cc,
    bcc,
    subject,
    text,
    html,
    attachments,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
