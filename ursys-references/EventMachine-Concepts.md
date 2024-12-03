The **EventMachine** class implements a basic pub/sub. It's loosely modeled on the NodeJS `EventEmitter class`. Note that this is not the same as a UI event, which contains UI-related context that is not necessary. 

```ts
// non-working example demonstrating WIP syntax
import { EventMachine } from 'class-event-machine.ts'
import type { EventHandler } from 'class-event-machine.ts'
// define emitter
const EM = new EventMachine('input');
function Subscribe(evtName:string, handler:EventHandler) {
  EM.on(evtName, handler);
}
// emit a random event
EM.emit('foo', { text: 'bar' });

export {
  Subscribe // subscribe to events from module
}
```