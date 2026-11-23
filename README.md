### async
async manages a pool of Actors so you can run ModuleScript functions in parallel and collect the results—no messaging boilerplate required. Built for compute-heavy workloads like linear algebra, procedural generation, batched raycasts, etc...

## Getting started
### 1. Write a worker module

```luau
-- moduleScript.luau
local module = {}

-- this module will perform a raycast in parallel and return it
function module.main(position: vector, direction: vector)
	return workspace:Raycast(position, direction)
end

return module
```

> [!TIP]
> Design module workers to process multiple values at once rather than one at a time.



### 2. Create the threads pool

```luau
-- script.luau
const async = require(path) -- require the library
const threads = async.create(module, threadCount: number?) -- default threadCount is 6
```
> [!IMPORTANT]
> Thread count directly impacts performance. Benchmark different `threadsCount` values to find the optimal fit for your workload, or adjust it dynamically using `async:setThreads(threads: number)`.

&ensp;
## 📖 API Documentation 
### Schedule work
**Allocate a result buffer** using a unique ID:
```luau
threads:createBuffer(id: any);
```
**Schedule jobs** to run in parallel against that buffer ID:
```luau
threads:schedule(id: any, ...any);
```
**Execute and synchronize** all scheduled work:
```luau
threads:collect();
```
**Read** the returned results:
```luau
print(threads:readBuffer(0))
--[[
    {
      ...
    }
]]
```
> [!NOTE]
> `readBuffer` always returns a table, even when only one value comes back. For a single result, use `threads:readBuffer(0)[1]`.


> [!CAUTION]
> Result buffers are not cleared automatically. Uncleared data persists across cycles and will remain in the buffer alongside new results during future schedule calls.
> ```luau
> -- call this after you read the data
> threads:clearBuffer(id: any);
> ```

&nbsp;
### Fire & Forget work
When a parallel task doesn't need to return any values, use fire-and-forget functions. By skipping result buffer allocation and synchronization, they run faster with minimal overhead.
```luau
threads:call(...any);
```

&nbsp;
### Sharing data with threads
To persist data inside your worker actors across calls, define a `push` function in your worker module:
```luau
-- This is just an example!
local module = {}
local stored_value = nil

function module.push(parameters: {[any]: any}, ...)
	stored_value = parameters
end

function module.main(...)
	-- Use stored_value to perform operations
end

return module
```
Broadcast state to all actors using `threads:push`:
```luau
threads:push({seed = 67}, ...); -- fires module.push to all the threads
```
> [!TIP]
> Use push when scheduling repeated jobs with static parameters—it avoids the overhead of re-sending unchanged data on every call.

&nbsp;
### Manual Thread Assignment
By default, `schedule` and `call` distribute jobs across your worker pool automatically. To target a specific actor by its `actorID`, use `scheduleThread` or `callThread`:

* **`threads:scheduleThread(actorID: number, id: any, ...)`**  
  Behaves like `schedule`, queueing a job for a specific actor and writing the output to the designated result buffer (`id`).

* **`threads:callThread(actorID: number, ...)`**  
  Behaves like `call`, executing a fire-and-forget task directly on the target actor without allocating a result buffer.

* **`threads:pushThread(actorID: number, ...)`**  
  Behaves like `push`, broadcasting data only for a specific actor.

> [!TIP]
> Use direct actor routing when your actors maintain isolated per-thread state (such as partitioned chunks or dedicated caches) and subsequent jobs must run on the exact same worker.


&nbsp;
### Additional Methods

* **`threads:default()`**  
  Pre-allocates a result buffer for every active actor (`1` through `threads.alloc`).
  
  ```luau
  const threads = async.create(script.foo, 4)
  threads:default()
  
  -- Equivalent to:
  for n = 1, threads.alloc do
  	threads:createBuffer(n)
  end
  ```

&ensp;
## ✨ Best Practices
### 1. Use buffers and send data smartly
Moving data between Actors has a cost. Prefer a few large jobs over thousands of tiny ones, and avoid passing large nested tables. Pack numeric data into a Luau buffer where you can, and send that instead:

```luau

-- DON'T SEND THIS
threads:schedule(id: any, table: {vector});

-- Pack all your vectors into a buffer and send that buffer to your threads
threads:schedule(id: any, buf: buffer);

```

### 2. Distribute work evenly
Parallelism only pays off when every Actor has something to do. If one Actor gets overloaded while the others sit idle, you lose most of the benefit.
`schedule` already balances jobs round-robin, so give it jobs of similar size. Split big workloads into equal chunks:

```luau
-- Allocate memory
local threadscount = threads.alloc
for n = 1, theadscount do
    threads:createBuffer(n)
end

-- Run work in parallel
local id = 1
local chunksize = math.ceil(#items / threadCount)
for n = 1, #items, chunksize do
    threads:schedule(id, n, math.min(i + chunkSize - 1, #items))
    id += 1
end
threads:collect()

-- Read the work
for n = 1, threads.alloc do
    local data = threads:read(n);
end

-- Clear the work
threads:clearAllBuffers(...)

```
> [!IMPORTANT]
> Parallel execution does not guarantee return order within a single buffer. Assign incremental buffer IDs to each task and read them back sequentially to preserve ordering.


### 3. Match the Actor count to the job
More Actors is not always better. Each one has overhead, so for small workloads a handful is plenty.

> [!NOTE]
> Scaling up actor count only improves performance when your workload is compute-bound—meaning execution time outweighs cross-VM memory transfer and cloning overhead.
