# Multithreading vs MultiProcessing
Multithreading and multiprocessing are used to optimised and parallelised workflow to speed up performance.

### Rule of thumb
I/O bound job → multithreading.

CPU bound job →multiprocessing




The limitation of multithreading is subject to global interpreter lock (GIL). You can create as many task as you like in multithreading; but it will only max out 1 CPU. Below code is duplicating the example from multiprocessing. We used `Threadpool` instead of `pool` this time. Keep in mind that this is a wrong coding practice, because we are overwriting `x` in the share memory space. This is to illustrate your CPU usage is maxing out at 8%(in my case).
```
from multiprocessing.dummy import Pool as Threadpool
def f(x):
    while True:
        x = x+1
    
if __name__=="__main__":
    p = Threadpool(10)
    p.map(f,range(10))
    p.close()
```
Usually, multithreading is used for input and output (I/O) bound processes. For example, waiting from a user input, downloading data from the internet and etc. Basically, we are trying to pass some task to the CPU during the waiting time. Just like how your boss would give you extra work to do while you are being too efficient while your colleague is trying to catch up.