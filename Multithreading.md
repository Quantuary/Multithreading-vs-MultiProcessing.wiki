### Multithreading
Multithreading run parallel task on a shared memory space. The advantage of shared memory space is to reduce overhead. This mean both threads can read from the same object without creating a duplicate copy. However precautions have to be taken when writing an object back into memory. Below code is to run `f1(x)` and `f2(x)` in parallel. Both functions read from the same object `arr`.
```
import time
import threading
def f1(x):
    for n in x:
        print ('x: ',n)
        time.sleep(10)
 
def f2(x):
    for n in x:
        print ('x_square: ',n*n)
        time.sleep(2)

if __name__=="__main__":
    arr = range(5)
    t = time.time()
    
    t1= threading.Thread(target=f1, args=(arr,))
    t2= threading.Thread(target=f2, args=(arr,))
    t1.start()
    t2.start()
    t1.join() #ensure task is completed before moving to next step
    t2.join()
print("done in : ",time.time()-t)
```
![](https://cdn-images-1.medium.com/max/1000/1*gMYaMwTU8nRDQlV0JyaWJw.png)

Realised that `x` and `x_square` spawned next to each other at `0`. Then `x_square` has gone ahead to do the calculation without waiting for `x`. Of course there is better way of doing multithreading, if pending for `t1` to complete is not necessary. We simply removed the `t1.join()` and `t2.join()` and wrote the loop in the main area.
```
import time
import threading
def f1(x):
    print ('x: ',x)
    time.sleep(10)

def f2(x):
    print ('x_square: ',x*x)
    time.sleep(2)

if __name__=="__main__":
    t = time.time()
    for i in range(5):
        t1= threading.Thread(target=f1, args=(i,))
        t2= threading.Thread(target=f2, args=(i,))
        t1.start()
        t2.start()
print("done in : ",time.time()-t)
```
![](https://cdn-images-1.medium.com/max/1000/1*sxYNIZ0a9vqVJfVHmqzGfg.png)