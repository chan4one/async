## Async
Async manages a pool of Actors so you can run `ModuleScript` functions in parallel and collect the results—no messaging boilerplate required. Built for compute-heavy workloads like linear algebra, procedural generation, batched raycasts, and data processing.

[Download the latest release](https://github.com/chan4one/async/releases/latest)

## Getting started
### 1. Write a worker module

```luau
-- moduleScript.luau
local module = {}

-- Runs in parallel when dispatched or called
function module.main(position: vector, direction: vector)
	return workspace:Raycast(position, direction)
end

return module
```

> [!TIP]
> Design worker modules to process batches of values at once rather than single elements per call.

### 2. Create the thread pool

```luau
-- script.luau
const async = require(path) -- require the library
const pool = async.new(moduleScript, 6) -- default thread count is determined by bootstrap
```

For full Luau `--!strict` type safety on job IDs, arguments, and return types, cast the pool using the exported generic type `async<K, args..., rets...>`:

```luau
-- Typed as: ID = number, Arguments = (vector, vector), Returns = (RaycastResult?)
const pool = async.new(moduleScript, 8) :: async.async<number, (vector, vector), (RaycastResult?)>
```

> [!IMPORTANT]
> Thread count directly impacts performance. Benchmark different counts to find the optimal fit for your workload, or adjust it dynamically using `pool:resize(threads)`.

---

## 📖 API Documentation

### Schedule & Collect Work
Unlike earlier versions, buffers are now allocated automatically on dispatch and returned directly by `await()`, eliminating manual buffer creation and cleanup.

**Dispatch jobs** in parallel under a group ID:
```luau
pool:dispatch(id: K, ...: args...)
```
Queues a job in round-robin order across the worker pool. If `id` does not have a buffer yet, one is created automatically.

**Execute and await** all dispatched work:
```luau
const results = pool:await() -- returns {[K]: {{any}}}
```
Flushes all queued batches to the worker Actors, yields the current coroutine until every Actor finishes, and returns a dictionary mapping each `id` to an array of returned values.

```luau
pool:dispatch(0, Vector3.zero, Vector3.yAxis * -50)
pool:dispatch(0, Vector3.one, Vector3.yAxis * -50)

const results = pool:await()
print(results[0]) -- { RaycastResult1, RaycastResult2 }
```

> [!NOTE]
> `await()` automatically clears internal result buffers and resets scheduling indices once all workers complete—you do not need to manually clear buffers between cycles.

---

### Fire & Forget Work
When a parallel task does not need to return any values, use `call` to execute immediately without queuing into batches or allocating return buffers:

```luau
pool:call(...: args...)
```
Sends a `'call'` message directly to the next worker Actor in round-robin order.

---

### Sharing Data with Threads
To persist state inside your worker Actors across calls, define a `sync` handler in your worker module (or handle the `'sync'` actor message):

```luau
-- workerModule.luau
local module = {}
local worldSeed = 0

function module.sync(seed: number)
	worldSeed = seed
end

function module.main(x: number, z: number)
	return math.noise(x / 64, z / 64, worldSeed)
end

return module
```

Broadcast state to every Actor in the pool simultaneously using `broadcast`:

```luau
pool:broadcast(1337) -- sends 'sync' with arguments to all active workers
```

> [!TIP]
> Use `broadcast` when running repeated jobs with static configuration—it avoids re-serializing unchanged data on every `dispatch` or `call`.

---

### Pool Management

- **`pool:resize(threads: number)`**
  Dynamically scales the number of active worker Actors in the pool.
  ```luau
  const pool = async.new(script.Worker, 4)
  pool:resize(12) -- scales pool to 12 Actors
  ```
  > [!WARNING]
  > Resizing pools frequently incurs Actor creation/destruction overhead. Only resize when workload demands shift significantly.

---

## ✨ Best Practices

### 1. Pack data into Luau buffers
Crossing the VM boundary between Actors serializes arguments. Prefer fewer, larger batches over thousands of tiny dispatches, and pack numeric/vector data into a `buffer` whenever possible:

```luau
-- AVOID: Sending large arrays of tables or structs
pool:dispatch(1, largeTableOfVectors)

-- PREFER: Packing data into a compact Luau buffer
pool:dispatch(1, packedBuffer)
```

### 2. Distribute work evenly across Actors
`dispatch` distributes jobs round-robin (`_idx % alloc + 1`). Splitting a large dataset into chunks equal to your thread count ensures every Actor finishes at roughly the same time:

```luau
const threadCount = 8
const pool = async.new(script.Worker, threadCount) :: async.async<number, (number, number), (number)>

const totalItems = 10000
const chunkSize = math.ceil(totalItems / threadCount)

for id = 1, threadCount do
	const startIdx = (id - 1) * chunkSize + 1
	const endIdx = math.min(id * chunkSize, totalItems)
	if startIdx <= totalItems then
		pool:dispatch(id, startIdx, endIdx)
	end
end

const results = pool:await()
for id = 1, threadCount do
	const chunkOutput = results[id]
end
```

> [!IMPORTANT]
> Because `await()` packs results as workers finish, ordering within a single shared `id` is not guaranteed. Assign unique sequential `id` keys per chunk if output order matters.

### 3. Match Actor count to compute cost
More Actors do not always mean faster execution. Each Actor adds cross-VM messaging and memory overhead—scale up only when task execution time outweighs serialization cost.
