New to URSYS in 2024 is the **Dataset** architecture for managing a set of related data collections under one address.

A **Dataset** consists of several **DataBins** that have a unique `binID` name and a `binType`. A client application can request a particular Dataset by specifying its `dataURI` and authentication credentials. After the dataset request succeeds, the client can then perform CRUD, Search, and Query operations on any given DataBin by specifying its `binID` and `binOperation`. The authentication credentials are embedded into the protocol and stored in a **Session** object.

The API for Datasets is exposed through the modules **sna-dataclient.ts** and **sna-dataserver.mts**. Synchronization is maintained from the server's instance of the loaded dataset with the client's copy. From the client's perspective, data mutations use a **write followed by notify** pattern that is accessible through an URSYS `EventMachine` pub/sub interface. Data reads, by comparison, use **read from cached dataset** which is guaranteed to be "up to date" at time of request. 




---
<details>
<summary>

### ToDo List
</summary>

#### @run-sna.mts
- [X] uses SNA to build a project directory
- [X] SNA.Build() scans for .mts files for server
- [X] SNA.Build() scans for .ts files for web client

#### server.mts
- [X] loads SNA server module
- [X] invokes SNA.Start() 

#### sna-node.mts
- [X] registers sna-dataserver SNA_MOD
- [X] implements SNA_Start() export as Start()

#### sna-dataserver
- [X] exports SNA_MOD PreHook for 'EXPRESS_READY'
- [X] handles 'SYNC:SRV_DATA' and 'SYNC:SRV_DSET'
- [X] receives dataURI from configured project info
- [X] can load or generate manifest from dataURI
- [X] can initialize dataset from manifest
- [X] can manage multiple datasets loaded
- [X] can load dataset object from disk
- [X] can serialize dataset object to disk
- [X] implements DATASET and DATA operations through protocol

#### app.ts
- [X] imports SNA client module
- [ ] prompts for login creds
- [ ] successfully authenticates websocket
- [ ] receives dataURI, authToken from appserver
- [ ] saves session dataURI, authToken, userID
- [X] registers dc-comments as an SNA_MOD
- [X] invokes SNA.Start() to kick stuff off

#### sna-web.ts

- [X] registers sna-dataclient as an SNA_MOD
- [X] hook DOM_READY for SNA_NetConnect()
- [X] hook NET_CONNECT for hot module reloading
- [X] implements SNA_Start() export as Start()

#### sna-dataclient

- [X] exports SNA_MOD PreHook for 'NET_DATASET'
- [ ] can get session dataURI
- [ ] can submit session authToken to request dataset
- [ ] can determine syncmode from response
- [X] can initialize dataset instance from getDataset()
- [ ] handle SYNC:CLI_DATA protocol conditionally syncmode
- [X] provides means to select dataset by dataURI
- [X] provides CRUDQ interface for dataset and its databins
- [ ] provides eventmachine notify pubsub 

#### dc-comments
- [X] exports SNA_MOD PreHook for 'LOAD_DATA'
- [X] exports SNA_MOD PreConfig to receive GlobalConfig
- [X] select dataURI and open 'comments' ItemList 
- [ ] provide methods for performing comment data manipulation
- [ ] provide eventmachine notify pubsub

</details>