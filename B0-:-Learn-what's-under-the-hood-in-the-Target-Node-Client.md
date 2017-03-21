## Target Node Client
Target Node Client is a very simple NodeJS library that eases the usage of Adobe Target Server to Server API in a NodeJS application. The library can be found [here](https://www.npmjs.com/package/@adobe/target-node-client). The library is not production ready yet, but it should be good enough for our server side testing use cases.

The current Target Node Client library exposes just a single function that is used to instantiate the client. The function takes an ```options``` JavaScript object that provides the necessary configurations. Here are the available configurations:

| Name | Required  | Default | Description  |
|---|---|---|---|
| client | Yes | None | Adobe Target client code |
| timeout | No  | 3000 | Request timeout in ms|
| host  | No | tt.omtrdc.net | Target Edge Host |
| secure  | No | true | Use HTTPS or HTTP |

## Executing requests
After figuring out the necessary configurations we can instantiate the client. Once client instance is created we can start firing requests against Adobe Target servers. To do that we have to invoke the ```execute()``` method passing a ```data``` payload object and optionally ```request``` and ```response```.

When executing requests against Adobe Target servers there are two modes of operations:
- with user tracking
- without user tracking

node.js SDK
- common functions
- how it works
- config

- Visitor ID
- Audience Manager
- A4T hits