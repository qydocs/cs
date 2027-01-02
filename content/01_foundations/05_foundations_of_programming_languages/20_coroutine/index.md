+++
title = "协程"
date = 2027-01-02
draft = false
weight = 20
bookCollapseSection = false
bookHidden = true
+++

## 模型 {#模型}

Run -&gt; Suspend -&gt; Resume -&gt; Run -&gt; ... -&gt; Complete <br/>

协程与普通函数最大的区别就是可以暂停 <br/>

---


## C++ 中的协程 {#c-plus-plus-中的协程}

C++ 协程还在发展, 语言层面现在还没有开箱即用的协程框架. 需要由库提供 <br/>

---


## Asio 协程 {#asio-协程}

1.  Task <br/>
    `asio::awaitable<T>` 表示一个协程任务, 可以产生 T 类型的结果 <br/>
2.  启动 <br/>
    `asio::co_spawn()` 将协程提交到指定的执行环境, 启动其执行. <br/>
3.  `asio::use_awaitable` 告诉 Asio 使用 awaitable 方式处理完成结果 <br/>

