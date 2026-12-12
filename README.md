## Async
Async manages a pool of Actors so you can run `ModuleScript` functions in parallel and collect the results—no messaging boilerplate required. Built for compute-heavy workloads like linear algebra, procedural generation, batched raycasts, and data processing.

[Download the latest release](https://github.com/chan4one/async/releases/latest)

### API

```luau
threads = async.new(moduleScript: ModuleScript, threads: number?)
```
Initializes the worker pool. The passed `ModuleScript` must export a `main` function:

```luau
local module = {}

function module.main(position: vector, direction: vector)
	return workspace:Raycast(position, direction)
end

return module
```

There are two ways to run parallel work:
1. **`dispatch` + `await`** — when you need the return values.
2. **`call`** — fire-and-forget when you don't.

### Dispatch & Await
```luau
threads:dispatch(ID: any, ...any)
const results = threads:await()
```
Queues a job under `ID` (acting as the key where its results will be grouped). Calling `await()` executes all queued jobs and yields until every worker finishes.

```luau
const threads = async.new(script.Parent.ModuleScript, 8)

threads:dispatch(0, vector.create(-5, 10, 2), vector.create(0, -100, 0))

const results = threads:await()
print(results[0])
```
```luau
{
	[1] = RaycastResult{Baseplate @ -5, 8, 2; normal = 0, 1, 0; material = Grass}
}
```

### Call
```luau
threads:call(...any)
```
Executes `module.main` in parallel like `dispatch`, without queuing or returning results.

### Broadcast
```luau
threads:broadcast(...any)
```
Shares data across all worker Actors at once—useful when passing the same static arguments across repeated `dispatch` or `call` jobs. To listen for broadcasted data, define `module.sync` in your worker `ModuleScript`:

```luau
local module = {}
local sharedData = nil

function module.sync(...any)
	sharedData = ...
end

return module
```
