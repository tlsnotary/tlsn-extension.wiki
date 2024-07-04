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

#### Screenshot
![Screenshot 2024-07-04 at 2 22 00 PM](https://github.com/tlsnotary/tlsn-extension/assets/87639218/0dd1a3e5-e544-4c4b-902b-c94e2cf9a6a6)


## Provider API Method

### `client.getHistory(method, url, metadata)`

This method is used to request proof history from the extension.

#### Parameters
1. `method`: a glob pattern matching request method of the proof. (e.g. `get`, `{get,post}`, `*`)
2. `url`: a pattern matching request url of the proof. (e.g. `**`, `https://swapi.dev/**`)
3. `metadata`: an object containing glob patterns of matching metadata about the request. (e.g. `{id: "swapi-proof-1"}`)

#### Returns
A promise that resolves to an array of proof header data.
```ts
type ProofHeader = {
  id: string;
  method: string;
  notaryUrl: string;
  time: string;
  url: string;
  websocketProxyUrl: string;
}
```

#### Example
```ts
const proofs = await client.getHistory('*', '**', {id: '0x1234567890'});
```

#### Screenshot
![Screenshot 2024-07-04 at 2 41 56 PM](https://github.com/tlsnotary/tlsn-extension/assets/87639218/91d01b10-9887-43e9-b6b9-9538c27d355f)
