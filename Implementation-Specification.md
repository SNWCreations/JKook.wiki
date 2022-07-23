# JKook 实现规范 & 参考

此文档是为准备编写 JKook 的实现的开发者准备的。

## 需要的知识

开发一个 JKook 的实现，需要您对以下内容有深入了解：

* ClassLoader 的使用、基本原理
* Java 网络编程

## JKook 实现 的生命周期 & 细节

见下图:

![](https://pic.imgdb.cn/item/62ce791cf54cd3f937d5419b.png)

## 如何加载一个 Bot ？

看看 `snw.jkook.bot` 包。

有两个类很重要，`BaseBot` 和 `BotClassLoader` 。

这两个类，前者表示一个 Bot ，后者用于加载一个 Bot (是 `BotLoader` 的标准实现) 。

后者使用了 SnakeYAML 解析目标 JAR 内的 `bot.yml` 。符合 [JKook 机器人格式规范](https://github.com/SNWCreations/JKook/wiki/Bot-Format) 。

* 若想定义全新的 JKook Bot 格式，请自行实现 `Bot` 和 `BotLoader` 类。***但我们不推荐这样做！***

很容易看出 `BotClassLoader` 是一个 `abstract` 类。

有一个方法是 `abstract` 的，且等待你实现的，它的签名如下:

```java
protected abstract <T extends Bot> T construct(
    Class<T> cls,
    BotDescription description,
    String token
) throws Exception;
```

为什么这个是 abstract 的呢？

这你就要看 `BaseBot` 的构造器了，其签名如下:

```java
public BaseBot(
    String token,
    File configFile,
    File dataFolder,
    HttpAPI httpAPI,
    BotDescription description,
    File file
) 
```

其中 `HttpAPI` 是一个 `interface` ，需要你的实现提供，所以 `BotClassLoader` 也就是一个 `abstract` 的类了 (因为 API 没有 HttpAPI 的实现，*那不是 JKook API 该做的*)。

实现了 `BotClassLoader` ，你的 JKook 实现也就完成了第一步。

## JKook 内元素的实现

请着重看 snw.jkook.entity 包，这个包下面有大量的描述 Kook 内事物的元素。

实现它们吧。*除了 snw.jkook.entity.abilities 包。*

但是有一些方法不是纯提供数据的方法，而且做出操作的方法。

对于这些，如果你还没开始写 Http 处理部分，就先写 TODO 注释吧。

## Http 处理

尽可能减少 Http 请求，能缓存的就缓存。

另外，尽量别给调用方返回 `null` ，如果请求出错，就抛出异常吧。

**一个好的 Http 基础模块是整个实现的灵魂，因此请认真实现！**

## CardMessage

这部分并没有什么特别的内容，你只是需要在 `TextChannel#sendComponent()` 方法做好特判，然后序列化，最后发送。
