# 1. Task types
## 1.1. Task as function

You can declare void function, without parameters. Later you pass this to scheduler.

```c++
void fun() {
//do sth
}
```

## 1.2. Task as class

Other way is declare class, which inherit interface `TaskClassInterface`.

```c++
class TaskClassInterface {
public:
    /**
     * @brief Execute class method
     */
    virtual void execute() = 0;
};
```

This class have only one method, which was called by scheduler when task is calling. You must insert your all code, which you want to run to method `void execute()`.

```c++
class NewClass: public TaskClassInterface {
public:
    void execute() {
//do sth
    }
}
```

# 2. Register tasks
## 2.1. Repeatable task
### 2.1.1. Task on main thread

```c++
    /**
     * Adding new task to que.
     * @param interval Interval of calling passed function.
     * @param execFun Address for function to call (execute).
     * @param canSkipped Call can be skipped when is delayed.
     * @param isBlocking if true all tasks run on thread must end before start this task.
     * @param endAfter Ending after seconds. If 0 never ending.
     */
    void addNewTask(chrono::seconds interval, void (*execFun)(), bool canSkipped = true, bool isBlocking = false,
                    chrono::seconds endAfter = 0s);

    /**
     * Adding new task to que.
     * @param interval Interval of calling passed function.
     * @param clss Address to class which was expanded by TaskClassInterface where was method to calling.
     * @param canSkipped Call can be skipped when is delayed.
     * @param isBlocking if true all tasks run on thread must end before start this task.
     * @param endAfter Ending after seconds. If 0 never ending.
     */
    void addNewTask(chrono::seconds interval, TaskClassInterface *clss, bool canSkipped = true, bool isBlocking = false,
                    chrono::seconds endAfter = 0s);
```

### 2.1.2. Task run on thread

```c++
    /**
     * Adding new task running on thread to que.
     * @param interval Interval of calling passed function.
     * @param execFun Address for function to call (execute).
     * @param canSkipped Call can be skipped when is delayed.
     * @param isBlocking if true all tasks run on thread must end before start this task.
     * @param endAfter Ending after seconds. If 0 never ending.
     */
    void addNewTaskOnThread(chrono::seconds interval, void (*execFun)(), bool canSkipped = true,
                            bool isBlocking = false, chrono::seconds endAfter = 0s);

    /**
     * Adding new task running on thread to que.
     * @param interval Interval of calling passed function.
     * @param clss Address to class which was expanded by TaskClassInterface where was method to calling.
     * @param canSkipped Call can be skipped when is delayed.
     * @param isBlocking if true all tasks run on thread must end before start this task.
     * @param endAfter Ending after seconds. If 0 never ending.
     */
    void addNewTaskOnThead(chrono::seconds interval, TaskClassInterface *clss, bool canSkipped = true,
                           bool isBlocking = false, chrono::seconds endAfter = 0s);
```

## 2.2. Task calling at
### 2.1.1. Task on main thread

```c++
    /**
     * Add new task executing addTask specific time
     * @param timeToExecute Time when task must be executed (from passed date only was used hour, minute, and second)
     * @param execFun Address for function to call (execute).
     * @param skippOtherTasks Skipping other periodic task, when this task was executing (checked can't skipped too) default true
     * @param isBlocking if true all tasks run on thread must end before start this task.
     */
    void addNewTaskCallingAt(system_clock_time timeToExecute, void (*execFun)(), bool skippOtherTasks = true,
                             bool isBlocking = false);

    /**
     * Add new task executing addTask specific time
     * @param timeToExecute Time when task must be executed (from passed date only was used hour, minute, and second)
     * @param clss Address to class which was expanded by TaskClassInterface where was method to calling.
     * @param skippOtherTasks Skipping other periodic task, when this task was executing (checked can't skipped too) default true
     * @param isBlocking if true all tasks run on thread must end before start this task.
     */
    void addNewTaskCallingAt(system_clock_time timeToExecute, TaskClassInterface *clss, bool skippOtherTasks = true,
                             bool isBlocking = false);

    /**
     * Add new task executing addTask specific time
     * @param timeToExecute Time when task must be executed (from passed date only was used hour, minute, and second)
     * @param execFun Address for function to call (execute).
     * @param skippOtherTasks Skipping other periodic task, when this task was executing (checked can't skipped too) default true
     * @param isBlocking if true all tasks run on thread must end before start this task.
     */
    void addNewTaskCallingAt(time_t timeToExecute, void (*execFun)(), bool skippOtherTasks = true,
                             bool isBlocking = false);

    /**
     * Add new task executing addTask specific time
     * @param timeToExecute Time when task must be executed (from passed date only was used hour, minute, and second)
     * @param clss Address to class which was expanded by TaskClassInterface where was method to calling.
     * @param skippOtherTasks Skipping other periodic task, when this task was executing (checked can't skipped too) default true
     * @param isBlocking if true all tasks run on thread must end before start this task.
     */
    void addNewTaskCallingAt(time_t timeToExecute, TaskClassInterface *clss, bool skippOtherTasks = true,
                             bool isBlocking = false);

    /**
     * Add new task executing addTask specific time
     * @param hour Hour when task must be executed.
     * @param minute Minute when task must be executed.
     * @param second Second when task must be executed.
     * @param execFun Address for function to call (execute).
     * @param skippOtherTasks Skipping other periodic task, when this task was executing (checked can't skipped too) default true
     * @param isBlocking if true all tasks run on thread must end before start this task.
     */
    void addNewTaskCallingAt(unsigned short hour, unsigned short minute, unsigned short second, void (*execFun)(),
                             bool skippOtherTasks = true, bool isBlocking = false);

    /**
     * Add new task executing addTask specific time
     * @param hour Hour when task must be executed.
     * @param minute Minute when task must be executed.
     * @param second Second when task must be executed.
     * @param clss Address to class which was expanded by TaskClassInterface where was method to calling.
     * @param skippOtherTasks Skipping other periodic task, when this task was executing (checked can't skipped too) default true
     * @param isBlocking if true all tasks run on thread must end before start this task.
     */
    void addNewTaskCallingAt(unsigned short hour, unsigned short minute, unsigned short second,
                             TaskClassInterface *clss, bool skippOtherTasks = true, bool isBlocking = false);
```

### 2.1.2. Task run on thread

```c++
    /**
     * Add new task executing addTask running on thread on specific time
     * @param timeToExecute Time when task must be executed (from passed date only was used hour, minute, and second)
     * @param execFun Address for function to call (execute).
     * @param skippOtherTasks Skipping other periodic task, when this task was executing (checked can't skipped too) default true
     * @param isBlocking if true all tasks run on thread must end before start this task.
     */
    void addNewTaskOnThreadCallingAt(system_clock_time timeToExecute, void (*execFun)(), bool skippOtherTasks = true,
                                     bool isBlocking = false);

    /**
     * Add new task executing addTask running on thread on specific time
     * @param timeToExecute Time when task must be executed (from passed date only was used hour, minute, and second)
     * @param clss Address to class which was expanded by TaskClassInterface where was method to calling.
     * @param skippOtherTasks Skipping other periodic task, when this task was executing (checked can't skipped too) default true
     * @param isBlocking if true all tasks run on thread must end before start this task.
     */
    void addNewTaskOnThreadCallingAt(system_clock_time timeToExecute, TaskClassInterface *clss,
                                     bool skippOtherTasks = true, bool isBlocking = false);

    /**
     * Add new task executing addTask running on thread on specific time
     * @param timeToExecute Time when task must be executed (from passed date only was used hour, minute, and second)
     * @param execFun Address for function to call (execute).
     * @param skippOtherTasks Skipping other periodic task, when this task was executing (checked can't skipped too) default true
     * @param isBlocking if true all tasks run on thread must end before start this task.
     */
    void addNewTaskOnThreadCallingAt(time_t timeToExecute, void (*execFun)(), bool skippOtherTasks = true,
                                     bool isBlocking = false);

    /**
     * Add new task executing addTask running on thread on specific time
     * @param timeToExecute Time when task must be executed (from passed date only was used hour, minute, and second)
     * @param clss Address to class which was expanded by TaskClassInterface where was method to calling.
     * @param skippOtherTasks Skipping other periodic task, when this task was executing (checked can't skipped too) default true
     * @param isBlocking if true all tasks run on thread must end before start this task.
     */
    void addNewTaskOnThreadCallingAt(time_t timeToExecute, TaskClassInterface *clss, bool skippOtherTasks = true,
                                     bool isBlocking = false);

    /**
     * Add new task executing addTask running on thread on specific time
     * @param hour Hour when task must be executed.
     * @param minute Minute when task must be executed.
     * @param second Second when task must be executed.
     * @param execFun Address for function to call (execute).
     * @param skippOtherTasks Skipping other periodic task, when this task was executing (checked can't skipped too) default true
     * @param isBlocking if true all tasks run on thread must end before start this task.
     */
    void addNewTaskOnThreadCallingAt(unsigned short hour, unsigned short minute, unsigned short second,
                                     void (*execFun)(), bool skippOtherTasks = true, bool isBlocking = false);

    /**
     * Add new task executing addTask running on thread on specific time
     * @param hour Hour when task must be executed.
     * @param minute Minute when task must be executed.
     * @param second Second when task must be executed.
     * @param clss Address to class which was expanded by TaskClassInterface where was method to calling.
     * @param skippOtherTasks Skipping other periodic task, when this task was executing (checked can't skipped too) default true
     * @param isBlocking if true all tasks run on thread must end before start this task.
     */
    void addNewTaskOnThreadCallingAt(unsigned short hour, unsigned short minute, unsigned short second,
                                     TaskClassInterface *clss, bool skippOtherTasks = true, bool isBlocking = false);
```




