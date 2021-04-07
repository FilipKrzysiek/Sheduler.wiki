# 1. Scheduler with void functions

```c++
#include <iostream>
#include <unistd.h>
#include "Scheduler.h"
#include "Exception.h"

using namespace std;

void funA(){
    cout<<"FunA"<<endl;
}

void funB(){
    cout<<"FunB"<<endl;
}

int main(){
    try {
        Scheduler scheduler;
        scheduler.setEndWorkTimeAfter(5min);

        scheduler.addNewTask(5s, &funA, false, true, 2min);
        scheduler.addNewTask(6s, &funB, false, false);

        scheduler.run();
    } catch(Exception err){
        cout<<err.msg()<<endl;
    }

    cout<< "Ended"<<endl;

    return 0;
}
```