This page is a reference for the TLSN Extension's Provider API. TLSN Extension injects the provider API into websites visited by its users using the `window.tlsn` provider object. 

## Connect to TLSN Extension

### `tlsn.connect()`

This method is used to request a website to be connected to the extension. Once a provider is connected, a website can use the provider API to suggest actions to the extension.

#### Parameters
None.

#### Returns
A promise that resolves to the full provider API object.

#### Example
```ts
const client = await tlsn.connect();
```
