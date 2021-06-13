
**Question** Why am I getting an Invalid temporary id?

**Answer**. The Todoist API uses a cache.   Frequently, when task creation files the cache has an invalid project or task id.

You will see a dialog like this:

<kbd>![Task Creation Error](images/TaskCreationError.png)</kbd>

To fix this on OS X, manually delete <pre>${HOME}/.todoist-sync</pre>

