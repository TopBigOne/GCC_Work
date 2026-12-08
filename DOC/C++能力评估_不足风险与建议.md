# C++ 能力评估：不足、风险与建议

> 评估时间：2026-12-08
> 评估依据：本仓库 2024-06 ~ 2026-10 的提交记录，以及以下代码：
> `CPP/mmap`（mmap_wrapper、stage4 环形队列、stage8 benchmark）、`C20_Coroutines/LearnCoroutine`（Task<T>）、
> `CPP/DesignPatterns/1_singleton`、`CPP/std_move`、`Interview/ISocket`。

**总体定位：中级，正往中高级走。** 系统编程方向的底子好，比较欠缺的是独立设计和完成一个完整项目的经验。

---

## 一、不足

### 1. 知识点多，工程量小
- 80 多个目录里，大部分是单个知识点的 demo（`std_move`、`std_bind`、`fseek`、`memset`……）。
- 几乎没有几千行规模、需要长期维护和迭代的项目。
- `tinyrenderer` 是照着现成教程做的，看不出独立设计能力。

### 2. 没有测试，也没用排查工具
- 没有引入 GoogleTest、Catch2 之类的单元测试框架。
- 没有开过 AddressSanitizer、ThreadSanitizer、UBSan。
- 仓库里已经有无锁队列、共享内存、fork 这类容易藏 bug 的代码，却没有工具去验证它们是否正确。

### 3. 模板和泛型编程练得少
- 用过 `std::forward` 和模板显式实例化，但 concepts、SFINAE、可变参数模板、自己写类型萃取（type traits）基本没有涉及。
- 这是从中级走到高级的一道坎。

### 4. 代码细节问题

| 位置 | 问题 | 说明 |
|---|---|---|
| `Interview/ISocket/ISocket_Server/main.cpp` | 错误处理缺失 | `bind` 失败直接 `return 0`；`listen`、`accept`、`write` 都没检查返回值；socket 没有 `close` |
| 同上 | 头文件缺失 | 用了 `memset`、`strlen`，却没有 `#include <cstring>`，换个平台或编译器可能编译不过 |
| `CPP/mmap/src/stage4/stage4_shared_mem.h` RingBuffer | 缺少无锁断言 | 跨进程用 `std::atomic`，前提是它是无锁实现。应该加上 `static_assert(std::atomic<uint32_t>::is_always_lock_free)` |
| `CPP/DesignPatterns/1_singleton/lazy_singleton.h` | 裸 `new`，线程不安全 | 作为对比示例可以接受；实际项目里应该首选 Meyers 单例（局部 static） |

### 5. 仓库卫生
- `build/`、`cmake-build-debug/`、`.idea/`、`.DS_Store` 都没写进 `.gitignore`，`git status` 里一大片未跟踪文件。

---

## 二、风险

### 1. 早期代码和近期代码的水平差距很大
- 2024 年的 socket 代码几乎不做错误处理；2026 年的 mmap 代码则有完整的 Doxygen 注释、规范的 RAII 和移动语义。
- 如果近期代码有不少是 AI 协助写的，那仓库体现的是**读懂、驾驭**代码的能力，不一定是**独立写出来**的能力。
- 面试或代码评审时，这种风格突变很容易引来追问细节。答不上来，反而会减分。

### 2. 懂原理和能写对之间有距离
- 无锁队列、协程对称转移这些知识，看懂了和从零写对是两回事。没有测试和 TSan 验证，就没法确认自己真的写对了。

### 3. 只有知识点、没有项目，会影响简历的说服力
- 知识点 demo 很难证明自己能处理模块划分、接口设计、错误传播、性能取舍这些实际工程问题。

---

## 三、建议（按优先级）

### P0：脱离 AI，从零重写核心代码
- 挑 `RingBuffer` 和 `Task<T>`，关掉 AI 和参考资料，从零重写一遍。
- 写不出来或写错的地方，就是需要补的真实短板。

### P1：做一个能跑起来的完整小项目（几千行左右）
- 推荐：基于 epoll（Linux）或 kqueue（macOS），加上自己写的协程 `Task`，做一个 echo 或 HTTP 服务器。
- 这样可以把现有的 socket、RAII、协程、无锁队列串到一起，从知识点变成一个系统。
- 要求：设计好模块边界，统一错误处理，写 README 说明架构。

### P2：补上测试和 sanitizer
- 引入 GoogleTest 或 Catch2，先给 `RingBuffer`、`MmapRegion`、`FileDescriptor` 写单元测试。
- CMake 里加一个开启 sanitizer 的构建选项：
  ```cmake
  option(ENABLE_TSAN "Enable ThreadSanitizer" OFF)
  if(ENABLE_TSAN)
      add_compile_options(-fsanitize=thread -g)
      add_link_options(-fsanitize=thread)
  endif()
  ```
- 用 TSan 跑多线程版的环形队列，用 ASan 跑 mmap 各阶段的代码。

### P3：系统练一遍模板和泛型编程
- 依次练习可变参数模板、SFINAE / `enable_if`、C++20 concepts。
- 练手题：自己实现简化版的 `std::function`、`std::optional`、`std::variant`。

### P4：读一个优秀开源项目的源码
- 可选：muduo（网络库）、cppcoro（协程）、folly 的某个模块。
- 对照自己的写法找差距，重点看接口设计和错误处理。

### P5：顺手把仓库整理干净
- 在根目录加 `.gitignore`，忽略 `build/`、`cmake-build-*/`、`.idea/`、`.DS_Store`、`.cache/`。
- 补齐 `ISocket` 的错误处理和头文件，作为一次复习。

---

## 四、检验标准

做到下面几条，就可以认为到了中高级水平：

- [ ] 不借助 AI，能独立写出正确的 SPSC 无锁队列，并且通过 TSan 测试
- [ ] 有一个独立完成、几千行规模、带测试和 README 的项目
- [ ] 能独立实现简化版的 `std::function` 或 `std::optional`
- [ ] 能讲清楚自己项目里每一处内存序、所有权转移、异常安全的设计理由
