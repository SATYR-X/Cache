# High-Performance C++ Multi-Policy Cache

这是一个基于 C++17 开发的高性能线程安全缓存系统。本项目实现了多种经典的缓存淘汰算法，并提供了统一的接口进行性能对比测试。

## 🚀 实现策略

本项目实现了以下四种主流缓存算法：

* **LRU (Least Recently Used)**: 最近最少使用。
* **LFU (Least Frequently Used)**: 最不经常使用。引入了**平均访问频率老化机制**，解决了传统 LFU “长期占据频率高位”导致新热点难以进入的问题。
* **ARC (Adaptive Replacement Cache)**: 自适应缓存替换算法。介于 LRU 和 LFU 之间，能根据工作负载动态调整。
* **LRU-K**: LRU-K算法是对LRU算法的改进，基础的LRU算法被访问数据进入缓存队列只需要访问(put、get)一次就行，但是现在需要被访问k（大小自定义）次才能被放入缓存中，基础的LRU算法可以看成是LRU-1。

## 📦 编译与运行

### 环境要求
* 支持 C++17 的编译器 (如 GCC 7+, Clang 5+)
* Linux/Unix 环境

### 编译步骤
```bash
g++ -std=c++17 -Wall -Wextra test.cpp -o cache_test
