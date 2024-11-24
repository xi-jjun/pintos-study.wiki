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

## Implementation of Priority Scheduling
We like to maintain the `ready_list` sorted respectively thread's priority.

When u insert the thread after creating thread, put the thread in the order of priority. 
--> This is going to be very expensive.

When the thread is added to the `ready_list`, compare priority of new thread and priority of the current thread. If the priority of the new thread is higher, call `schedule ()`. (The current thread yields CPU)

```c
tid_t
thread_create (const char *name, int priority,
               thread_func *function, void *aux) 
{
  ...

  /* Add to run queue. */
  thread_unblock (t);

  // Compare the priorities of the currently running thread
  // and the newly inserted one.
  // Yield the CPU if the newly one has higher priority then current one.
  // Implement here...

  return tid;
}
```

There are other things to modify:
```c
void thread_unblock (struct thread *t);
// --> When the thread is unblocked, it is inserted to `ready_list` in the priority order.

void thread_yield (void);
// --> The current thread yields CPU and it is inserted to `ready_list` in priority order.

void thread_set_priority (int new_priority);
// --> Set priority of the current thread.
// --> Reorder the `ready_list`.
```

```c
void
thread_unblock (struct thread *t) 
{
  enum intr_level old_level;

  ASSERT (is_thread (t));

  old_level = intr_disable ();
  ASSERT (t->status == THREAD_BLOCKED);
  // list_push_back (&ready_list, &t->elem); // remove
  list_insert_ordered (&ready_list, &t->elem, cmp_priority, NULL); // add this

  t->status = THREAD_READY;
  intr_set_level (old_level);
}
```

## Synchronization Primitives

And change the synchronization primitives
- Lock
- Semaphore
- Condition variable

--> Wake up the waiting thread with respect to the thread's priority.

### AS-IS : Lock is acquired by FIFO
<img width="730" alt="image" src="https://github.com/user-attachments/assets/181c19c9-6697-4fc0-93ca-9e2e1e9720da">

### TO-BE : Lock is acquired by thread's priority
<img width="730" alt="image" src="https://github.com/user-attachments/assets/41779e35-3366-48af-b4e7-751f387fbe34">
