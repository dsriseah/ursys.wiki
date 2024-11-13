New to URSYS in 2024 is the **Dataset** architecture for managing a set of related data collections under one address.

A **Dataset** consists of several **DataBins** that have a unique `binID` name and a `binType`. A client application can request a particular Dataset by specifying its `dataURI` and authentication credentials. After the dataset request succeeds, the client can then perform CRUD, Search, and Query operations on any given DataBin by specifying its `binID` and `binOperation`. The authentication credentials are embedded into the protocol and stored in a **Session** object.

The API for Datasets is exposed through the modules **sna-dataclient.ts** and **sna-dataserver.mts**. Synchronization is maintained from the server's instance of the loaded dataset with the client's copy. From the client's perspective, data mutations use a **write followed by notify** pattern that is accessible through an URSYS `EventMachine` pub/sub interface. Data reads, by comparison, use **read from cached dataset** which is guaranteed to be "up to date" at time of request. 

## TODO LIST

#### example-sna server.mts
- [ ] loads sna-dataserver as SNA_MOD
- [ ] invokes SNA_Start() 

#### sna-dataserver.mts
- [ ] exports SNA_MOD PreConfig and PreHook
- [ ] enables 'SYNC:SRV_DATA' and 'SYNC:SRV_DSET'
- [ ] receives dataURI from configured project info
- [ ] can load or generate manifest from dataURI
- [ ] can initialize dataset from manifest
- [ ] can manage multiple datasets loaded
- [ ] can load dataset object from disk
- [ ] can serialize dataset object to disk
- [ ] implements DATASET and DATA operations through protocol

#### app.ts
- [ ] prompts for login creds
- [ ] successfully authenticates websocket
- [ ] receives dataURI, authToken from appserver
- [ ] saves session dataURI, authToken, userID
- [ ] loads sna-dataclient as an SNA_MOD
- [ ] loads dc-comments as an SNA_MOD
- [ ] invokes SNA_Start() to kick stuff off

#### sna-dataclient.ts
- [ ] exports SNA_MOD PreHook 'NET:DATASET'
- [ ] can get session dataURI
- [ ] can submit session authToken to request dataset
- [ ] can determine sync mode from response
- [ ] can initialize dataset instance from getDataset()
- [ ] sets SYNC:CLI_DATA sync protocl depending on sync mode
- [ ] provides means to select dataset by dataURI
- [ ] provides CRUDQ interface for dataset and its databins
- [ ] provides eventmachine notify pubsub 

#### dc-comments.ts
- [ ] exports SNA_MOD PreHook 'LOAD_DATA'
- [ ] select dataURI and open 'comments' ItemList 
- [ ] provide methods for performing comment data manipulation
- [ ] provide eventmachine notify pubsub