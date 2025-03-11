**DataObjAdapter** (`abstract-dataobj-adapter.ts`) is the mediator between the Dataset API and the underlying storage mechanism used to persist data between sessions. It is an abstract class used by XXX
```ts
// manifest
abstract getManifest(dataURI): Promise<UR_ManifestObj>
// whole dataset
abstract readDatasetObj(dataURI): Promise<DS_DatasetObj>
abstract writeDatasetObj(dataURI, datasetObj): Promise<any>
// dataset bins
abstract readDataBinObj(dataURI, binID): Promise<any>
abstract writeDataBinObj(dataURI, bindID, dataObj): Promise<any>
```

**DataBin** (`abstract-data-databin.ts`) is the template class for implementing a "collection of objects with unique ids" in the DATASET paradigm. To implement a new databin type, you extend this class.
```ts
// universal collection methods
abstract add(items): { added, error }
abstract read(ids?): { items, error }
abstract update(items): { updated, error }
abstract replace(items): { replaced, skipped, error}
abstract write(items): { added, updated, error }
abstract deletelDs(ids): { deleted, error }
abstract delete(items): { deleted, error }
abstract clear(): void
abstract get(ids): any[]

// universal find/query
abstract find(searchCriteria): items
abstract query(searchCriteria): RecordSet

// built-in notification system
on(eventName, eventListenerFunc): OpResult
off(eventName, eventListenerFunc): OpResult
notify(eventName, dataObj): OpResult
```

**DatasetAdapter** (`abstract-dataset-adapter.ts`) is a client-side bridge that converts Dataset API calls to whatever a dataset server requires. In our default implementation, this is using URSYS messages `SYNC:SRV_DSET` and `SYNC:SRV_DATA`. It's used by SNA DataClient to send/receive commands.
```ts

selectDataset(dataURI): Promise<DatasetRes> // make this dataset available to me
execDataset(datasetReq): Promise<DatasetRes> // client req dataset operation
getDataObj(dataURI?): Promise<DatasetObj> // fetch the whole dataset object
syncData(syncReq): Promise<DataSyncRes> // normal databin operation
handleError(errData): Promise<any> // generic error handler?
```
The list of syncData request operations mirror the DataBin API
```
ADD      UPDATE   WRITE   DELETE   REPLACE
CLEAR    GET      FIND    QUERY
```
The list of execDataset requests mirror ops for whole Dataset API
```
LOAD             UNLOAD          PERSIST  
GET_MANIFEST     GET_DATA
```