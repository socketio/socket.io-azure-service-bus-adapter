# Socket.IO Azure Service Bus adapter

The `@socket.io/azure-service-bus-adapter` package allows broadcasting packets between multiple Socket.IO servers.

**Table of contents**

- [Supported features](#supported-features)
- [Installation](#installation)
- [Usage](#usage)
- [Options](#options)
- [License](#license)

## Supported features

| Feature                         | `socket.io` version | Support                                        |
| ------------------------------- | ------------------- | ---------------------------------------------- |
| Socket management               | `4.0.0`             | :white_check_mark: YES (since version `0.1.0`) |
| Inter-server communication      | `4.1.0`             | :white_check_mark: YES (since version `0.1.0`) |
| Broadcast with acknowledgements | `4.5.0`             | :white_check_mark: YES (since version `0.1.0`) |
| Connection state recovery       | `4.6.0`             | :x: NO                                         |
| Remote Emitter                  | `4.6.0`             | :white_check_mark: YES (since version `0.2.0`) |

## Installation

```
npm install @socket.io/azure-service-bus-adapter
```

## Adapter Usage

```js
import {
  ServiceBusClient,
  ServiceBusAdministrationClient,
} from "@azure/service-bus";
import { Server } from "socket.io";
import { createAdapter } from "@socket.io/azure-service-bus-adapter";

const connectionString = "Endpoint=...";

const serviceBusClient = new ServiceBusClient(connectionString);
const serviceBusAdminClient = new ServiceBusAdministrationClient(
  connectionString
);

const io = new Server({
  adapter: createAdapter(serviceBusClient, serviceBusAdminClient),
});

// wait for the creation of the pub/sub subscription
await io.of("/").adapter.init();

io.listen(3000);
```

### Options

| Name                 | Description                                                                                            | Default value |
| -------------------- | ------------------------------------------------------------------------------------------------------ | ------------- |
| `topicName`          | The name of the topic.                                                                                 | `socket.io`   |
| `topicOptions`       | The options used to create the topic.                                                                  | `-`           |
| `subscriptionPrefix` | The prefix of the subscription (one subscription will be created per Socket.IO server in the cluster). | `socket.io`   |
| `receiverOptions`    | The options used to create the subscription.                                                           | `-`           |
| `topicOptions`       | The options used to create the receiver.                                                               | `-`           |
| `heartbeatInterval`  | The number of ms between two heartbeats.                                                               | `5_000`       |
| `heartbeatTimeout`   | The number of ms without heartbeat before we consider a node down.                                     | `10_000`      |

## Emitter Usage

The adapter provides an `Emitter` class that can be used to emit events to all connected servers or clients in a specific namespace.

```js
const { Emitter } = require("socket-io-azure-service-bus-emitter");
const { ServiceBusClient } = require("@azure/service-bus");

const connectionString = process.env.AZURE_SERVICE_BUS_CONNECTION_STRING;
const topicName = "my-topic";

const sbClient = new ServiceBusClient(connectionString);
const sbSender = sbClient.createSender(topicName);

const sbEmitter = new Emitter(sbSender);

setInterval(() => {
  sbEmitter.emit("time", new Date());
}, 5000);
```

### Options

| Name       | Description                                                                                     | Default value |
| ---------- | ----------------------------------------------------------------------------------------------- | ------------- |
| `sbSender` | A `ServiceBusSender` instance from `@azure/service-bus` (**required**).                         | `-`           |
| `opts`     | Optional [`EmitterOptions`](#emitteroptions).                                                   | `-`           |
| `nsp`      | Optional namespace string (defaults to `"/"`). A leading `/` is automatically added if missing. | `"/"`         |

### EmitterOptions

```ts
interface EmitterOptions {
  topic?: string; // Topic name to be used on azure service bus, defaults to "socket.io"
  parser?: { encode: (msg: any) => any }; // defaults to @msgpack/msgpack
}
```

### Emitter Cheatsheet

```js
// sending to all clients
sbEmitter.emit(/* ... */);

// sending to all clients in 'room1'
sbEmitter.to("room1").emit(/* ... */);

// sending to all clients in 'room1' except those in 'room2'
sbEmitter.to("room1").except("room2").emit(/* ... */);

// sending to individual socket ID
sbEmitter.to(socketId).emit(/* ... */);

const nsp = sbEmitter.of("/admin");

// sending to all clients in the 'admin' namespace
nsp.emit(/* ... */);

// sending to 'notifications' room in 'admin' namespace
nsp.to("notifications").emit(/* ... */);
```

## License

[MIT](LICENSE)
