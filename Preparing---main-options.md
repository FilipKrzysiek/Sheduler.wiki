# 1. Available options
* set end work time
* setting delay between task (on declaring)
* declaring behavior on end all repeatable task in queue
* set max acceptable time between repeatable task

# 2. Options
## 2.1. End work time

Declaring when scheduler must end work is available in two options. Declare time or declare time how long must it work.

```c++
    /**
     * Set after how many minutes sheduler must end work. If not set sheduler never ending.
     * @param minutes Minutes from begin to end sheduler work
     */
    void setEndWorkTimeAfter(chrono::minutes minutes);
```

Declaring scheduler must end work past x minutes. Using `chrono`, you can pass another time unit.

```c++
    /**
     * Set datetime when sheduler muest end work. If not set sheduler never ending.
     * @param date Date when sheduler must end work time
     * @param getOnlyTime Get only time, not date of end work. Default get only time (true).
     */
    void setEndWorkTime(system_clock_time date, bool getOnlyTime = true);

    /**
     * Set datetime when scheduler must end work. If not set scheduler never ending.
     * @param hour Hour at scheduler must end work.
     * @param minute Minute of passed hour, when scheduler must end work.
     * @param second Second of passed minute, when scheduler must end work.
     * @param year Year when scheduler must end work (if not passed get this year).
     * @param month Month of passed year, when scheduler must end work (if not passed get this month).
     * @param day Day of passed month, when scheduler must end work (if not passed get this day).
     */
    void setEndWorkTime(unsigned short hour, unsigned short minute, unsigned short second,
                        unsigned short year = 65535, unsigned short month = 65535, unsigned short day = 65535);

    /**
     * Set datetime when scheduler muest end work. If not set scheduler never ending.
     * @param date Date when scheduler must end work time.
     * @param getOnlyTime Get only time, not date of end work. Default get only time (true).
     */
    void setEndWorkTime(time_t date, bool getOnlyTime = true);
```

To declare when scheduler must end work you can use `chrono`, `time_t` or pass date.

## 2.2. Delay between tasks

When you add to scheduler more than one repeatable task, all should start at the same time, and now we have all other task, than first, delayed. Default each task was at start have delays between as, and it is 1 second.

```c++
    /**
     * Set delay between tasks on theirs first run (that all task not started at the same time, because second, third...
     * task was delayed when they started).
     * Default 1s.
     * @param milliseconds time between tasks
     */
    void setDelayBetweenTasks(const chrono::milliseconds &delayBetweenTasks);
```

## 2.3. Behavior when all repeatable task end

When all repeatable task will end working (and there are no new one in queue), scheduler should end work, but what, when we have declared task calling at. We can change this behavior, to still working when repeatable queue is empty.

Default end when repeatable task queue is empty.

```c++
    /**
     * Set flag end when repeatable task queue is empty or repeatable task and static time task queue is empty.
     * Default ending when repeatable task queue is empty.
     * @param flg true - end when repeatable task queue is empty, false - end when repeatable and static time task queue is empty
     */
    void setEndWhenRepeatableEnd(bool flg);
```

## 2.3. Max acceptable time between repeatable task

Declaring what is max acceptable time between repeatable task. If time between task is higher, then declared, scheduler throw exception. This is security parameter, to notice when you have declared repeatable task repeating every 5s, but in queue there are gap which have 60min.

```c++
    /**
     * @brief Set max time gap between tasks. If time gap is higher than declared throw error.
     * @param minutes max value 70
     */
    void setMaxTimeGap(chrono::minutes minutes);
```


