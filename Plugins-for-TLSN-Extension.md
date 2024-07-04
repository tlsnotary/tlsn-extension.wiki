TLSN Extension has a [plug-in system](https://extism.org/docs/concepts/plug-in-system) that safely extends the functionality of the extension.

## What can you do with plugins?

A plugin can add new custom features to the extension using its built-in host functions:
- request private information from the browser, such as cookies and headers of one or more hostnames.
- submit new notarization request using the [prove](https://github.com/tlsnotary/tlsn-js/blob/main/src/tlsn.ts#L48-L89) method in [tlsn-js](https://www.npmjs.com/package/tlsn-js)
- redirect a browsing window

New features/abilities will be added based on feedback from developers. Please reach out to us in [Discord](https://discord.gg/9XwESXtcN7)

## Templates

[tlsn-plugin-boilerplate](https://github.com/tlsnotary/tlsn-plugin-boilerplate/tree/main) contains a few examples of working plugins.

## Configuration JSON

A plugin must include a configuration JSON file that describe its behavior and permissions. 

```ts
{
  "title": "Twitter Profile",                 // name of the plugin
  "description": "Proof of profile name",     // description of the plugin's purpose
  "icon": "data:image/png;base64,...",        // OPTIONAL a base-64 string image containing the icon of the plugin
  "steps": StepConfig[],                      // An array describing the look and behavior of the Step UI described below
  "hostFunctions": ["redirect", "notarize"],  // the plugin will have access to this array of host functions
  "cookies": ["api.x.com"],                   // the plugin will have access to all cookies cached by the extension from these hosts
  "headers": ["api.x.com"],                   // the plugin will have access to all headers cached by the extension from these hosts
  "requests": RequestObject[],                // list of requests that the plugin is allowed to make
  "notaryUrls": ["https://my-notary.dev"],    // list of notary that the plugin is allowed to use
  "proxyUrls": ["https://my-proxy.dev"],      // list of websocket proxy that the plugin is allowed to use
}
```