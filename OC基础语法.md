### self/super
[iOS Objective-C 中的 self 与 super](https://www.jianshu.com/p/b0694644b1e4)

### atomic
[从源代码理解atomic为什么不是线程安全](https://cloud.tencent.com/developer/article/1445940)

>注：文章提到的`结果可能是[10000,20000]之间的某个值`表述有误，可以为20000以内的任意值。

>atomic 修饰的 property，getter 和 setter 都加锁了，而且是同一个锁，因此任一时刻，有且仅有一个线程，可以访问 getter 和 setter。    
>atomic 之前是用自旋锁 OSSpinLock 实现的，由于存在优先级反转的问题（低优先级线程加锁，又来了个高优先级的线程被cpu优先执行，但是需要等低优先级线程解锁，而低优先级线程无法执行，造成死锁），iOS 10 后改用 os_unfair_lock 实现了。    
>atomic只能保证读写操作的原子性，不会出现写了一半就开始读取而造成的数据紊乱问题（读写安全）。    
>atomic是对整个对象（self）进行加锁，而且无法保证线程安全，基本不使用。    

### 集合
[iOS常用集合小结](https://www.jianshu.com/p/7237a6291bfd)