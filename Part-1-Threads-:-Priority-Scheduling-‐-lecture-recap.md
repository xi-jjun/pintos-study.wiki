# Lecture Recap
## Priority in PintOS
- range : `PRI_MIN(==0)` to `PRI_MAX(=63)`
  - The larger the number, the higher priority.
  - default : `PRI_DEFAULT(==31)`
- `PintOS` sets the initial priority when thread is created by `thread_create ()`.
- priority set/get functions
  - `void thread_set_priority (int new_priority)`
  - `int thread_get_prioirty (void)`
  - Neither of them is being used yet.

