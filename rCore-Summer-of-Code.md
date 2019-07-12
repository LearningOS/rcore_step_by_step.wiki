## Students & TAs

| Github | Name | TA |
|--------|------|----|
|BalladeChan|陈英杰|陈嘉杰|
|chao_wu8@163.com|吴超|刘丰源|
|806998861@qq.com|贺鹏飞|潘庆霖|
|coolbacon|许雪松|潘庆霖|
|dragonfly-zh|赵龙飞|戴臻旸|
|835277397@qq.com|唐智健|王润基|
|hongji.chen@qq.com|陈鸿基|陈嘉杰|
|Zhenyanjie|甄艳洁|戴臻旸|
|Yourens|沈游人|王润基|
|MashPlant|李晨昊|刘丰源|
||黄淳祯|贾越凯|

## Labs

### Lab1：boot与中断
#### TA 陈嘉杰
step：

1. 独立可执行程序

2. 最小化内核

3. 格式化输出

4. Trap

5. 时钟中断

练习：

* 简单：修改时钟中断的频率，实现 1s 定时输出。
* 中等：在 panic 时输出函数调用栈信息。
* 中等：为 trap.asm 添加浮点寄存器的保存。
* 困难：获取启动时 bootloader 提供的 device tree 信息，解析内容并输出。

### Lab2：物理内存管理
#### TA 陈嘉杰 刘丰源
step：

1. 页表简介

2. 内存分配

练习：

* 简单：阅读 Cargo.toml 中的 `buddy-allocator = { git = "https://github.com/xy-plus/buddy-allocator" }` 代码，理解物理内存分配，了解内存分配算法。

* 中等：修改 Cargo.toml 中的 `buddy-allocator = { git = "https://github.com/xy-plus/buddy-allocator" }` ，参考示例代码，自己实现一个内存分配算法，用自己仓库的链接替换掉上述链接，同时为自己的代码实现正确性检察函数。

* 困难：当堆空间不足的时候，进行堆空间的扩张。

### Lab3：虚拟内存管理
#### TA 王润基 刘丰源
step：

1. 创建页表

练习：

* 超简单：阅读 riscv-privileged-v1.10: 4.3.2 Virtual Address Translation Process
* 简单：实现页表的基本操作（`map`, `unmap`, `translate_page`）
* 中等：实现延迟映射物理内存
* 困难：实现 页面置换 或 写时复制 机制

### Lab4：内核线程
#### TA 王润基 贾越凯
step：

1. 内核线程

2. 线程调度

练习：

* 简单：重写上下文切换函数
* 中等：重新实现一遍线程管理器
* 困难：实现一个基于 [Future](https://doc.rust-lang.org/core/future/trait.Future.html) 的执行调度框架

### Lab5：用户进程
#### TA 戴臻旸 贾越凯
step：

1. 用户进程的创建

2. 将内核服务提供给用户进程的接口

练习：

* 简单：实现 `fork()` 系统调用（只需实现 mm copy，其他部分使用（并不存在的）已有框架）
* 中等：实现用户态信号，可以只包含 SIGSEGV 作为示例
* 困难：实现类似 `clone()` 的系统调用，并在用户态实现类似 `pthread_create` 的函数

### Lab6：调度
#### TA 戴臻旸
step：

1. 内核内的调度算法

2. 调度子系统给用户程序的接口

练习：

* 简单：实现无优先级的 RR 调度
* 中等：实现有优先级的 Stride 调度、证明 Stride 调度的关键结论、实现 `nice(prio)` 系统调用
* 困难：修改调度框架，支持线程组：每个线程组可以设置自己的调度器.
  实现（例如）`sched_setscheduler(thr_id, policy, param)`.

似乎困难太困难了，那可以改成
* 困难：实现 CPU affinity

### Lab7：同步互斥
#### TA 潘庆霖
step：

练习：
* 简单：实现一个互斥锁Mutex，并将其用于协调多个线程的命令行输出
* 中等：在用户态运行“哲学家就餐问题”
* 困难：实现条件变量，并使用条件变量在用户态运行“哲学家就餐问题”

### Lab8：文件系统
#### TA 潘庆霖
step：

1. 文件系统

练习：

* 简单：实现只读文件SFS系统
* 中等：实现可读可写的SFS文件系统
* 困难：实现创建、删除文件的系统调用，能够在用户程序中创建删除文件

## rCore挑战项目
- [rCore挑战项目](https://github.com/rcore-os/rCore/wiki/Challenges)

如完成其中一个项目，可免试到清华大学计算机系操作系统课题组实习