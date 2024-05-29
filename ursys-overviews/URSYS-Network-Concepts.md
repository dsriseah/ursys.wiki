This is an overview of the technical underpinnings of URSYS Networking (also called URNET). For developers not implementing the network infrastructure, the page [[Using URSYS Messages]] may be more useful.

## Technical Details

The `net` addon is a modular version of URSYS messaging (aka URNET), which is used to implement our asynchronous data passing between multiple webapps by using the server as the messaging hub. It's similar to other message-based systems like MQTT except that URNET provides a **transaction** call that returns data. 

URNET is one of the key pillars of our web application operations, allowing programmers without experience in network asynchronous programming to work with our data. URNET is the basis for our controllers, rendering system, and coordination between web applications. 

#### URNET Refresher

```ts
// EP is the "endpoint" that this code talks to
// using URNET's various network calls (there are local versions too)
EP.netCall('SRV:GET_DATA',{ key: 'foo' }).then( data => console.log('got data',data));
EP.netSend('NET:VOTE',{ pollName:'bananas', choice: 'ok I guess' });
EP.netSignal('NET:NOTICE', { status:'alive', name:'Felix' });
EP.netPing('NET:WHO_IS_THERE').then( uaddrs => console.log('list of addr',uaddrs));

// using URNET's message declaration to receive messages
// data return works only when netCall() is used to invoke the message
EP.registerMessage('SRV:GET_DATA', data => {
  // do something with incoming data, then return it to caller
  return { note: 'sri was here!', ...data };
});
```
>[!TIP]
`netCall`, `netPing`, and `netSend` are all asynchronous functions that return a Promise, so they can take advantage of `async/await`-style programming. `netSignal`, however, is a synchronous function. 

#### URNET Improvements

Old versions of URNET were delicately coded in Javascript, updated over four different projects over the past 10 years, and it was difficult to "reason" about. The new modular version of URNET is written in Typescript and removes many confusing structures. It also combining many intertwined modules of the old system into three new classes:

* **NetEndpoint** is the interface to URNET for both servers and clients
* **NetSocket** is an abstraction used to represent a connection link between clients and servers
* **NetPacket** is the message envelope that is passed through NetSockets

Because of the abstraction of `NetSocket`, to implement a new server type uses very similar code. 

Here is the relevant fragment of the **WebSocket Server** on NodeJS (using the `ws` library):
```ts
const EP = new NetEndpoint();
EP.configAsServer('SRV03'); // hardcode arbitrary server address
const WSS = new WebSocketServer(options, () => {
  WSS.on('connection', (client_link, request) => {
    const send = pkt => client_link.send(pkt.serialize());
    const close = () => client_link.close();
    const onData = data => {
      const returnPkt = EP._ingestClientMessage(data, client_sock);
      if (returnPkt) client_link.send(returnPkt.serialize());
    };
    const client_sock = new NetSocket(client_link, { send, close, onData });
    // check if this is a new socket
    if (EP.isNewSocket(client_sock)) {
      EP.addClient(client_sock);
      const uaddr = client_sock.uaddr;
      LOG(`${uaddr} client connected`);
    }
    client_link.on('message', onData);
    ...
  });
});
```

And this is the fragment establishing **client connection**, also using the NetEndpoint and NetSocket classes:
```ts
EP = new NetEndpoint();
SERVER_LINK = new WebSocket(wsURI);
SERVER_LINK.addEventListener('open', async () => {
  LOG(...PR('Connected to server'));
  const send = pkt => SERVER_LINK.send(pkt.serialize());
  const close = () => SERVER_LINK.close();
  const onData = event => EP._ingestServerMessage(event.data, client_sock);
  const client_sock = new NetSocket(SERVER_LINK, { send, close, onData });
  SERVER_LINK.addEventListener('message', onData);
  ...
}); 
```
In particular, these are the lines that are the **bridge** between the underlying socket tech and NetEndpoint:
```ts
  // WSS server managing connections 
  const send = pkt => client_link.send(pkt.serialize());
  const close = () => client_link.close();
  const onData = data => {
      const returnPkt = EP._ingestClientMessage(data, client_sock);
      if (returnPkt) client_link.send(returnPkt.serialize());
  };
  client_link.on('message', onData);

  // client using WebSocket SERVER_LINK
  const send = pkt => SERVER_LINK.send(pkt.serialize());
  const close = () => SERVER_LINK.close();
  const onData = event => EP._ingestServerMessage(event.data, client_sock);
  const client_sock = new NetSocket(SERVER_LINK, { send, close, onData });
  SERVER_LINK.addEventListener('message', onData);
```

For comparison, here are the same lines that are used in the Unix Domain Socket (UDS) version, which uses slightly different semantics (e.g. `write` instead of `send`) than ws WebSockets
```ts
  // UDS server managing connections
  const send = pkt => client_link.write(pkt.serialize());
  const close = () => {};
  const onData = data => {
    const returnPkt = EP._ingestClientMessage(data, socket);
    if (returnPkt) client_link.write(returnPkt.serialize());
  };
  const socket = new NetSocket(client_link, { send, close, onData });
  client_link.on('data', onData);
  
  // UDS client
  const send = pkt => SERVER_LINK.write(pkt.serialize());
  const close = ()=>{};
  const onData = data => EP._ingestServerMessage(data, client_sock);
  const client_sock = new NetSocket(SERVER_LINK, { send, close, onData });
  SERVER_LINK.on('data', onData);
```
>[!NOTE]
The methods `EP._ingestClientMessage` and `EP._ingestServerMessage` are intentioned named to suggest they are mirror functions, as the direction of the `send()` and `onData()` functions depends on whether you're a server or a client. This can be really confusing without the naming patterns here.

## Other NetSocket Details

The NetSocket class is our own abstraction of a connection object, consisting of: 
- `send` function
- `close` function
- `onData` function

However, you'll likely have to add additional **native** connection object event listeners. These are dependent on the type of connection, as WebSockets, WebSocketServers, Unix Domain Sockets, etc have different events and methods. 

Browsers can also introduce issues. We had an issue with Chrome not automatically send **close frames** on reload, so we have to use      
```js
window.addEventListener('beforeunload', () => {
  EP.disconnectAsClient();
});
```
to force the close. This doesn't happen in Firefox. 

<details>

<summary>Here's an <b>example of browser-side handling (taken from <tt>net/serve-http-app/client-http.ts</tt>)</b></summary>

```ts
/** create a client connection to the HTTP/WS server */
function Connect(): Promise<boolean> {
  const { wss_url } = HTTP_CLIENT_INFO;
  const promiseConnect = new Promise<boolean>(resolve => {
    LOG(...PR(`websocket connect to ${wss_url}`));
    SERVER_LINK = new WebSocket(wss_url);
    SERVER_LINK.addEventListener('open', async () => {
      LOG(...PR('Connected to server'));
      const send = pkt => SERVER_LINK.send(pkt.serialize());
      const onData = event => EP._ingestServerMessage(event.data, client_sock);
      const close = () => SERVER_LINK.close();
      const client_sock = new NetSocket(SERVER_LINK, { send, onData, close });
      SERVER_LINK.addEventListener('message', onData);
      SERVER_LINK.addEventListener('close', () => {
        LOG(...PR('server closed connection'));
        EP.disconnectAsClient();
      });
      // disconnect client on browser reload or close
      // needed on chrome, which doesn't appear to send a websocket closeframe
      window.addEventListener('beforeunload', () => {
        EP.disconnectAsClient();
      });
      // 2. start client; EP handles the rest
      const auth = { identity: 'my_voice_is_my_passport', secret: 'crypty' };
      const resdata = await EP.connectAsClient(client_sock, auth);
      if (DBG) LOG(...PR('EP.connectAsClient returned', resdata));
      if (resdata.error) {
        LOG.error(resdata.error);
        resolve(false);
        return;
      }
      // 3. register client with server
      const info = { name: 'UDSClient', type: 'client' };
      const regdata = await EP.registerClient(info);
      if (DBG) LOG(...PR('EP.registerClient returned', regdata));
      if (regdata.error) {
        LOG.error(regdata.error);
        resolve(false);
        return;
      }
      resolve(true);
    }); // end createConnection
  });
  return promiseConnect;
}
```

</details>


## Appendix: URNET Protocol Handshaking / Authentication

The new version of the URNET protocol now has an official way to **authenticate** and **register** client details, as well as a new **declare** for dynamically-changing aspects of Endpoints. These are special NetPacket types that are recognized by Endpoints configured as a server.

When a client connects to a server, the following steps are undertaken by the client:
1. It calls `EP.connectAsClient(client_sock, auth)` which sends an authentication packet to the server. On connection, the client now as an address but it is not yet able to send/receive messages. 
2. It calls `EP.registerClient(info)` to define what kind of client it is. After this step, the client is considered to to be connected to URNET and can send/receive data
3. If the client has messages it wants to register, it calls `EP.clientDeclare({msg_list})` to upload what messages it can receive. The server updates this information whenever it is received, so clients can change their message lists. 

Previously, there was no formal system for managing authentication and client registration, and it is now baked-into the connection logic. All other services can be implemented using regular messaging.

>[!TIP]
For those unfamiliar with URSYS, the messaging system does not rely on addresses to "target" a specific webapp. The message names themselves are considered the address. If there are multiple implementors of a message, all of them will receive it. If data is returned, you will receive an array of all the data from each implementor. In general, URSYS-based apps should be designed around logical message names and groups, not addresses and identities. 