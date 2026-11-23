# async

A lightweight, high-performance parallel Luau task scheduler and worker pool library for Roblox. Written by **swiftthereal**.

`async` abstracts away the boilerplate of managing `Actor` instances, `BindableEvent` communication, load balancing, and data aggregation—allowing you to run heavy computations across multiple threads with minimal overhead.

---

## ✨ Features

* **Automatic Load Balancing:** Automatically distributes tasks across worker `Actor` threads using a round-robin scheduler.
* **Bulked Packet Collection:** Aggregates returned data into designated memory buffers to minimize event overhead.
* **Dual Execution Modes:** Supports both **fire-and-forget** parallel execution (`:call`) and **scheduled batch processing** with result collection (`:schedule` + `:collect`).
* **State Broadcasting:** Easily push shared data or configuration updates to specific threads or the entire worker pool (`:push`).
* **Native Luau Optimized:** Built with `--!native` and `--!optimize 2` directives for maximum execution speed.

---

## 📦 Setup & Hierarchy

Because Roblox requires `Actor` instances to run code in parallel (`task.desynchronize()`), `async` relies on a specific internal hierarchy to clone and initialize worker threads.

Ensure your module is structured in Roblox Studio as follows:

```text
async (ModuleScript)
└── thread (Actor)
    ├── client (LocalScript) -- Disabled by default
    └── server (Script)      -- Disabled by default
```

### How the Worker (`thread`) Works
When `async.create(workerModule)` is called:
1. It creates a `Folder` inside the `async` script and sets an attribute named `module` pointing to your `workerModule`.
2. It creates a `BindableEvent` inside that folder to receive results back from the threads.
3. It clones the `thread` Actor $N$ times and enables either the `client` or `server` script depending on the current `RunService` context.

> **Note:** Your worker scripts (`client` / `server` inside the `thread` Actor) should bind to `Actor:BindToMessageParallel()` for `'schedule'`, `'call'`, and `'push'` messages, require the `module` attribute from their parent folder, and fire the parent folder's `BindableEvent` with `(dir, ...)` when completing scheduled tasks.

---

## 🚀 Quick Start

### 1. Create a Worker ModuleScript
This `ModuleScript` contains the actual logic that will run in parallel across your threads.

```lua
-- ReplicatedStorage.MathWorker (ModuleScript)
local MathWorker = {}

function MathWorker.heavyCalculation(x: number, y: number): number
	-- Simulate heavy math
	local result = 0
	for i = 1, 10000 do
		result += math.sin(x * i) * math.cos(y * i)
	end
	return result
end

return MathWorker
```

### 2. Schedule and Collect Results
Require `async`, initialize a pool with your worker module, allocate a buffer, schedule tasks, and collect the results.

```lua
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local async = require(ReplicatedStorage.async)
local MathWorker = ReplicatedStorage.MathWorker

-- Create a pool with 6 worker threads (6 is the default)
local pool = async.create(MathWorker, 6)

-- Create a buffer to store the output of our parallel tasks
pool:createBuffer("mathResults")

-- Schedule 100 tasks across the 6 threads
for i = 1, 100 do
	pool:schedule("mathResults", "heavyCalculation", i, i * 2)
end

-- Dispatch all scheduled tasks and yield the current thread until all finish
pool:collect()

-- Read the aggregated results
local results = pool:readBuffer("mathResults")
print(`Collected {#results} results! First result:`, results[1])

-- Clear the buffer for the next frame/batch
pool:clearBuffer("mathResults")
```

---

## 📖 API Reference

### Constructor & Thread Management

#### `async.create(moduleScript: ModuleScript, actors: number?)`
Initializes a new `async` thread pool.
* **`moduleScript`**: The `ModuleScript` containing the functions your worker threads will execute.
* **`actors`**: *(Optional)* The number of worker `Actor` instances to spawn. Defaults to `6`.
* **Returns**: `AsyncPool` object.

#### `pool:setThreads(actors: number)`
Destroys existing worker `Actor` instances and spawns a new pool of the specified size. Resets internal scheduling indices.

---

### Buffer Management

Buffers are tables stored in memory where results from `:schedule()` are deposited once `:collect()` finishes.

#### `pool:createBuffer(id: any)`
Allocates a new empty table buffer under the key `id`. Must be called before scheduling tasks to `id`.

#### `pool:readBuffer(id: any) -> {any}`
Returns the array of results stored in the buffer `id`. Call this after `:collect()`.

#### `pool:clearBuffer(id: any)`
Empties the contents of buffer `id` using `table.clear()`, keeping the buffer allocated for future reuse.

#### `pool:clearAllBuffers()`
Clears the contents of all allocated buffers without removing their references.

#### `pool:removeBuffer(id: any)`
Deletes the buffer `id` and removes its reference from memory (`nil`).

#### `pool:removeAllBuffers()`
Removes all buffers from memory.

#### `pool:default()`
Automatically creates a buffer for every active thread, indexed by their numeric thread ID (`1` through `actors`).

---

### Task Execution (With Results)

#### `pool:schedule(dir: any, ...)`
Queues a task to be executed on the next available worker thread (round-robin).
* **`dir`**: The buffer ID where the returned values will be stored.
* **`...`**: Arguments passed to your worker module (e.g., function name and parameters).
* *Note: Does not execute immediately; tasks are dispatched when `:collect()` is called.*

#### `pool:scheduleThread(idx: number, dir: any, ...)`
Queues a task specifically onto the worker thread at index `idx`.

#### `pool:collect()`
Dispatches all queued schedules to their respective threads simultaneously and **yields** the calling coroutine until every scheduled task has returned its data into the assigned buffers.

---

### Fire-and-Forget & Broadcasting (No Results)

#### `pool:call(...)`
Immediately dispatches a task to the next available worker thread in parallel. Does **not** expect a return value and does **not** require `:collect()`.

#### `pool:callThread(idx: number, ...)`
Immediately dispatches a fire-and-forget task to the specific worker thread at index `idx`.

#### `pool:push(...)`
Broadcasts data/state to **all** worker threads simultaneously (e.g., updating a shared map seed or configuration table across all actors).

#### `pool:pushThread(idx: number, ...)`
Broadcasts data/state to a specific worker thread at index `idx`.

---

## 💡 Advanced Usage Examples

### Broadcasting Shared State (`:push`)
If your parallel workers need read-only access to large world data (like terrain heightmaps or voxel grids) that updates occasionally, use `:push()` rather than passing the data into every `:schedule()` call.

```lua
local pool = async.create(TerrainWorker, 8)

-- Send the world seed and config to all 8 threads once
pool:push("updateConfig", {
	seed = 984123,
	amplitude = 45,
})

-- Now schedule chunk generation using only chunk coordinates
pool:createBuffer("chunks")
for x = -5, 5 do
	for z = -5, 5 do
		pool:schedule("chunks", "generateChunk", x, z)
	end
end

pool:collect()
local generatedChunks = pool:readBuffer("chunks")
```

### Fire-and-Forget Parallel Work (`:call`)
Use `:call()` when you want to offload work to another CPU core (such as raycasting batches or updating independent entities) without yielding the main thread.

```lua
-- Runs immediately in parallel without yielding
for _, enemy in enemies do
	pool:call("computePathfinding", enemy.Position, targetPosition)
end
```