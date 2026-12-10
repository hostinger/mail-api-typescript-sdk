# V1DraftsDraft

Where a saved draft is stored. Use folder and uid with the message endpoints to read, move or delete it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**uid** | **number** | UID of the draft inside its folder. It changes every time the draft is updated. | [default to undefined]
**folder** | **string** | Path of the folder the draft was saved to. | [default to undefined]

## Example

```typescript
import { V1DraftsDraft } from '@hostinger/mail-sdk';

const instance: V1DraftsDraft = {
    uid,
    folder,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
