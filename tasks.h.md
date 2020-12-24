# tasks.h

tasks.h is the header containing the task system, which is used to offload long running or numerous normally blocking tasks.

all functions/types/macros declared in types.h start with **TYPES_**

## macros

`TASKS_LIMIT`

a macro defining the allocated size of the tasklist in number of tasks. dynamic allocation will come eventually.

default: 1024
***
`TPS`

a macro defining the ticks per second of all tasklists. per-list tickspeed will come eventually.

default: 30

## types

`TASKS_taskid`

a type for storing the id of a task. currently unused.
***
`TASKS_taskfunc`

an internal type. used for function pointers. equivalent to `(*int)(void*, void*, void*)`.
***
`TASKS_task`

a struct used to store task metadata.

`TASKS_taskfunc funcptr`: the function to be run as the task.

`void *affected`: a pointer to the target of the task. passed as parameter 1 of `funcptr`

`void *extraA`: an extra pointer. passed as parameter 2 of `funcptr`

`void *extraB`: an extra pointer. passed as parameter 3 of `funcptr`

`SDL_bool valid`: stores whether a task needs completion.

`SDL_bool inprogress`: stores whether a task is currently being completed.

`TASKS_taskid id`: unused. set to the index in the tasklist.

`unsigned long tick`: the tick for this to be completed on. used for task scheduling.
***
`TASKS_taskstore`

a struct to store tasks and automatically complete them.

`TASKS_task tasklist[TASKS_LIMIT]`: an array of all tasks in the store.

`int numtasks`: the number of remaining tasks that need to be completed this tick. used to make sure each tick is completed before advancing.

`unsigned long tick`: the current tick of the store. used for timing logic.

`SDL_bool safe`: whether it is safe to complete tasks. used to update data about the store while assuring no tasks are running.

`SDL_Thread * Athread`: stores a thread used to complete tasks.

`SDL_Thread * Bthread`: stores a thread used to complete tasks.

`SDL_Thread * Facilitator`: stores the thread used to manage timing of tasks.

`SDL_bool exit`: used to notify threads of the store's termination.

`unsigned char ready`: used to discern whether the store is operational. each thread should increment it by one while running and decrement it upon their stop.
## functions

`int facilitate(void *in)`

the default facilitator thread function.

`void *in`: a pointer to the store this thread is a part of.
***
`int handle(void* in)`

the default handler thread function

`void *in`: a pointer to the store this thread is a part of.
***
`TASKS_taskstore *TASKS_newstore()`

allocates memory for, starts the threads of, and returns a pointer to a new taskstore.
***
`int TASKS_pushtask(TASKS_taskstore *store, TASKS_taskfunc func, void *target, void *paramA, void *paramB, int delay)`

ill finish this later