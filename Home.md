# Multithreading-vs-MultiProcessing
Multithreading and multiprocessing are used to optimised and parallelised workflow to speed up performance.

### Rules of thumb
I/O bound job → multithreading.

CPU bound job →multiprocessing
### Multiprocessing
Multiprocessing run the processes in separated memory space. Therefore memory is allocated to each process when spawn. This is the overhead of multiprocess, and it take longer to spawn as compare to multithread. Modern computer these days should have plenty of RAM to overcome this issue. The below code is to run `f(x)` 10 times, simultaneously. Keep in mind that each process is running independently from each other. Because we had cloned `f(x)` to each memory space.
```
from multiprocessing import Pool
def f(x):
    while True:
        x = x+1
  
if __name__ =='__main__':
    p = Pool(processes=10)
    p.map(f, range(10))
    p.close()
```
You can create as many `processes` as you like to fully utilise all CPUs.