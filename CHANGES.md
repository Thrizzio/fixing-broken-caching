# Changes.md

## Overview

The application used an in-memory caching layer to reduce database queries. While this improved performance, several issues caused stale data, inconsistent responses, memory growth, and unpredictable behavior.

The caching implementation was analyzed and refactored to improve correctness, reliability, and maintainability.

---

# Issues Identified

## 1. Cache Not Invalidated After Data Changes

### Problem

When a task was deleted, the corresponding cache entries were not removed.

As a result:

* Deleted tasks continued appearing in API responses.
* The cached task list contained outdated data.
* Individual task endpoints could return tasks that no longer existed in the database.

### Example

After deleting task `5`:

```js
cache = {
  "tasks:list": [...task5...],
  "task_5": {...}
}
```

Both cache entries remained even though the database record was deleted.

### Fix

Added cache invalidation after delete operations:

```js
cache.delete(`task_${id}`);
cache.delete('tasks:list');
```

The cache is now refreshed automatically on the next request.

---

## 2. Poor Cache Key Design

### Problem

The application used a generic cache key:

```js
const cacheKey = 'global_data_key';
```

This approach does not scale and can cause collisions when additional resources are introduced.

### Fix

Introduced namespaced cache keys:

```js
tasks:list
task_<id>
```

Examples:

```js
tasks:list
task_1
task_2
```

This makes cache entries easier to manage and prevents accidental overwrites.

---

## 3. Promise Objects Stored in Cache

### Problem

The application cached the unresolved Prisma query promise:

```js
const tasksPromise = prisma.task.findMany();
cache.set(cacheKey, tasksPromise);
```

Instead of storing actual task data, the cache stored a Promise object.

This resulted in inconsistent API responses and incorrect cache behavior.

### Fix

Resolved the database query before caching:

```js
const tasks = await prisma.task.findMany();
cache.set(cacheKey, tasks);
```

The cache now stores actual task data instead of Promise objects.

---

## 4. Null Values Cached Permanently

### Problem

When a task did not exist, Prisma returned:

```js
null
```

The application cached this null value:

```js
cache.set(cacheKey, null);
```

Subsequent requests always returned the cached null value even if the task was later created.

### Fix

Added a null check before caching:

```js
if (!task) {
  return res.status(404).json({
    message: 'Task not found'
  });
}
```

Only valid task objects are now stored in the cache.

---

## 5. Missing Cache Invalidation After Create Operations

### Problem

After creating a new task, the cached task list remained unchanged.

Users continued receiving outdated task lists until the cache was manually cleared.

### Fix

Invalidated the task list cache after successful task creation:

```js
cache.delete('tasks:list');
```

The next request rebuilds the cache using fresh database data.

---

## 6. Incorrect HTTP Status Codes

### Problem

The API returned incorrect status codes for several operations.

Examples:

```js
POST -> 200
DELETE -> 204 with JSON body
```

This does not follow HTTP conventions.

### Fix

Updated responses to use proper status codes:

| Operation          | Status Code |
| ------------------ | ----------- |
| GET Success        | 200         |
| POST Success       | 201         |
| DELETE Success     | 204         |
| Resource Not Found | 404         |
| Server Error       | 500         |

Examples:

```js
res.status(201).json(newTask);
```

```js
res.status(204).send();
```

---

## 7. Missing Cache Expiration (TTL)

### Problem

Cache entries remained in memory forever.

Over time:

* Memory usage continuously increased.
* Stale data remained available indefinitely.
* Long-running servers accumulated unnecessary cache entries.

### Fix

Added TTL (Time To Live) support to cache entries.

Each cached value now expires automatically after a configured duration.

Benefits:

* Prevents memory leaks.
* Reduces stale data.
* Improves long-term reliability.

---

## 8. Errors Were Swallowed

### Problem

Errors were logged but never returned to the client.

Example:

```js
catch (err) {
  console.log(err);
}
```

This caused requests to hang indefinitely.

### Fix

Implemented proper error handling and ensured that requests always receive a response.

Example:

```js
return res.status(500).json({
  message: 'Internal Server Error'
});
```

---

# Refactoring Improvements

## Cache Logic Moved to a Dedicated Service

Caching responsibilities were separated from route handlers.

Benefits:

* Cleaner controller code.
* Easier testing.
* Easier future maintenance.
* Reusable caching functionality.

---

# Result

After implementing the fixes:

* Deleted tasks no longer appear in responses.
* Newly created tasks are immediately visible.
* Invalid responses are not cached.
* Cache keys are organized and predictable.
* Memory usage is controlled through TTL.
* HTTP responses follow proper standards.
* API behavior is consistent and reliable.

The caching layer now improves performance without sacrificing correctness or data consistency.
