# JavaScript Fundamentals - Assignment 1.1

## Part C: Event Loop

### Predicted Output

1. 1 sync start
2. 2 sync inside async fn (before first await)
3. 2b sync end
4. 4 microtask: promise.then
5. 5 microtask: queueMicrotask
6. 5b microtask: after await
7. 3 nextTick
8. 6 macrotask: setTimeout 0
9. 7 macrotask: setImmediate

### Actual Output

The actual output is recorded after running
node src/event-loop.js.

Note: setTimeout and setImmediate can execute
in different orders when called from the main module.

### Why can the order change?

Node.js uses an event loop. The execution order
of setTimeout(0) and setImmediate() from the
main module can vary depending on event-loop timing.

## Short Answers

### 1. CJS vs ESM

CommonJS uses require() and module.exports,
while ES Modules use import and export.

ESM supports top-level await, whereas CommonJS
does not support it.

### 2. Why doesn't await block the thread?

Await pauses the execution of the current async
function until the Promise settles. It does not
block the JavaScript main thread. Other work
can continue while waiting.

### 3. Why do microtasks run before setTimeout(0)?

Microtasks are processed after the current
JavaScript execution finishes and before the
event loop proceeds to the next timer task.
Therefore, Promise callbacks and queueMicrotask
usually execute before setTimeout(0).