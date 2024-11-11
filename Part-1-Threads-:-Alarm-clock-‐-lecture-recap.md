# Lecture recap
## 1. Current `timer_sleep()` implementation
### 1.1) for CPU cycle point of view
process switches `READY` state and `RUNNING` state to check if an alarm has triggered or not

--> It keeps crunching the CPU

### 1.2) for data structure point of view
![image](https://github.com/user-attachments/assets/f4c3753d-df83-472a-9e47-509d6282a6a3)

It keeps executing `ready_list` loop.

### 1.3) Additional notes : thread's `yield`
> Yields the CPU. The current thread is not put to sleep and may be scheduled again immediately at the scheduler's whim. [pintOS method docs](https://jhu-cs318.github.io/pintos-doxygen/html/thread_8c.html#aaa9229e0f462f60bb9550919fa3d7699)

> `yield` is an action that occurs in a computer program during multithreading, of forcing a processor to relinquish control of the current running thread, and sending it to the end of the running queue, of the same scheduling priority. [wikipedia: yield](https://en.wikipedia.org/wiki/Yield_(multithreading))

--> 프로세서가 현재 실행중인 thread를 잠시 중단하고, 다른 thread에게 CPU를 넘겨주는 동작의 메서드.

## 2. Alarm clock
objective : make `timer_sleep` more efficient

### 2.1) concept
![image](https://github.com/user-attachments/assets/21b92206-031b-40dc-a43a-20daa4a57122)

When a process calls the `timer_sleep()` method, 
- changes the caller thread's state to `BLOCKED`.
- insert thread to sleep queue.
- And `PintOS` is responsible for periodically checking timer interrupts to wake up threads as needed.

### 2.2) implementation requirements
1. `sleep queue` struct
2. `global tick`, `local tick`
    - `global tick` : minimum value of threads `local tick`
    - `local tick` : thread sleep duration. (add new field to `thread` structure)
3. `timer_interrupt ()`
    - determine which threads to wake up everytime when timer interrupt occurs.
    - for the thread to wake up, remove from sleep_list and insert it ready_list. (also change the state)

## 3. summary
functions to modify

1. `thread_init()` : add the code to initialize the sleep queue data structure
2. `timer_sleep()` : call the function that insert thread to the sleep queue
3. `timer_interrupt()` : at every tick, check whether some thread must wake up from sleep queue and call wake up function

functions to add

1. set thread state to blocked and wait after insert it to sleep queue
2. The function that find the thread to wake up from sleep queue and wake up it.
3. The function that save the minimum value of tick that threads have.
4. The function that return the minimum value of tick.


