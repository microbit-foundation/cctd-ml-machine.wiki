Stores in svelte are essential for interactive pages and no less in ML-Machine.

## Stores

At the core of ML-Machine is the Stores object. Located in `Stores.ts` the object provide all of the essential system objects that runs the ML-Machine website. 

```js
const classifier = stores.getClassifier();
const gestures = stores.getGestures();
const engine = stores.getEngine();
$: liveData = stores.liveData;
```