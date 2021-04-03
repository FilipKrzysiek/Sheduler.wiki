# Welcome to the Scheduler wiki!

Scheduler library allow to create function or method calling on specific time or with set time gap. Single function call is task.

Features:
- calling task at specific time
- calling task every x seconds
- set time when task stop working
- set time when scheduler end work
- using `chrono`

There are a few types of tasks:
- calling at specific time
- calling every x seconds

Tasks types:
- pointer to function
- pointer to class with inheritance `TaskClassInterface`
