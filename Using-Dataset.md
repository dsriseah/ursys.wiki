_work in progress, ursys library changes underway_

To Initialize the Dataset system from an application, you can attach to it when the app starts up.
```ts
import { SNA, DATACLIENT } from 'ursys/web';
const datasetConfig = {
  dataURI: 'sri.org:bucket-123/sna-app/project-one',
  syncMode: 'sync'
}
SNA.SetAppConfig({ dataset: datasetConfig });
await SNA.Start();
```
This is the current way that the dataclient is configured to connect with a dataserver. After the SNA application lifecycle reaches `APP_READY`, other modules can access the DATACLIENT to perform queries.

Setting Data
```ts
const dummy_data = await fetch('./data.json');
let res: OpResult;
res = await DATACLIENT.SetDataFromObject(dummy_data);
if (res.error) throw Error(res.error);
```

Force Autosave
```ts
let res: OpResult;
res = await DATACLIENT.Persist();
```

Subscribe to Data Updates
```ts
let res: OpResult
res = await DATACLIENT.Subscribe('comment', ( evtName, data ) => {});
if (res.error) throw Error(res.error);
```

Configuring Dataclient Manually
```ts
Configure(dataURI, dataSyncOptions) - set dataURI and how local client will sync 
Activate() - initialized the local dataset, fetching from REMOTE if exists
SetDataFromObject(dataSetObj):Promise<OpResult> - initialize local dataset (no sync)
Persist() - if REMOTE exists, execDataset({dataURI, op: 'PERSIST'})

Working with Collections (called "bins")
```ts
Get(binID, ids[])
Add(binID, items[])
Update(binID, items[])
Write(binID, items[])
Delete(binID, items[])
DeleteIDs(binID, ids[])
Replace(binID, items)
Clear(binID)
```
Finding and Querying
```ts
Find(binID, searchCriteria) : Items[]
Query(binID, queryriteria) : RecordSet
```

