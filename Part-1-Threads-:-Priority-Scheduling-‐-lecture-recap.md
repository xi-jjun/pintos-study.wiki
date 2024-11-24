# Lecture Recap
lecture video link : https://www.youtube.com/watch?v=myO2bs5LMak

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

### Semaphore in `PintOS`
```c
/* A counting semaphore. */
struct semaphore 
  {
    unsigned value;             /* Current value. */
    struct list waiters;        /* List of waiting threads. */
  };
```

```c
void sema_init (struct semaphore *sema, unsigned value);
// init `semaphore` to the given `value`.

void sema_down (struct semaphore *sema);
// Request the `semaphore`. If it acquired the `semaphore`, then decrease the `value` by `.

void sema_up (struct semaphore *sema);
// Release the `semaphore` and increase the `value` by 1.
```

### Lock in `PintOS`
```c
/* Lock. */
struct lock 
  {
    struct thread *holder;      /* Thread holding lock (for debugging). */
    struct semaphore semaphore; /* Binary semaphore controlling access. */
  };
```

```c
void lock_init (struct lock *lock);
// init the `lock` data structure.

void lock_acquire (struct lock *lock);
// Request the `lock`.

void lock_release (struct lock *lock);
// Release the `lock`.
```

### Condition variable in `PintOS`
```c
struct condition 
  {
    struct list waiters;        /* List of waiting threads. */
  };
```

```c
void cond_init (struct condition *cond);
// init the condition variable data structure.

void cond_wait (struct condition *, struct lock *);
// Wait for signal by the condition variable.

void cond_signal (struct condition *, struct lock *);
// Send a signal to thread of the highest priority waiting in the condition variable.

void cond_broadcast (struct condition *, struct lock *);
// Send a signal to all threads waiting in the condition variable.
```
[what is condition variable](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-cv.pdf)

There are functions to modify:
```c
// Modify to insert thread at `waiters` list in order of priority.
void sema_down (..)
void cond_wait (..)

// Sort the waiters list in order of priority.
void sema_up (..)
void cond_signal (..)
```

## Priority Inversion
The situation where thread of the higher priority waits thread of the lower priority.
<img width="770" alt="image" src="https://github.com/user-attachments/assets/383fd937-9b86-4bd7-a8f8-c0f499b3163d">

## Priority Donation
Inherit its priority to the lock holder.
<img width="770" alt="image" src="https://github.com/user-attachments/assets/26d9a781-86ae-42c5-912d-aca359fa6177">


## References
- [What is condition variable](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-cv.pdf)