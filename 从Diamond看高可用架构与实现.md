"分布式"已经成为了目前互联网架构的代名词，CAP理论告诉我们，任何一个分布式系统不可能同时满足以下三种特性：

一致性C，数据多个副本保持数据一致性的特性
可用性A，对于用户的每一个操作请求总是能在有限的时间内返回结果
分区容错性P，除非是整个网络都故障，否则在分区发生故障的情况下仍然需要保证对外提供的服务满足一致性和可用性。
这三个基本要求，至多只能满足两项：

![](https://github.com/cugfy/java-study/blob/master/CAP.jpg)

CAP

各种中间件的设计都基于自身特点都在三者之间进行权衡而进行选择，但是无论如何抉择可用性A是一定要的，试想一个不可用或者低可用性的系统如何给用户使用？这意味着用户用着用着可能就会获取不到数据，这是无法容忍的，因此分布式系统都是基于CA或者基于AP进行选择，而基于AP的系统又占了绝大多数。

Diamond作为阿里内部广泛使用的配置中心，选择了AP而部分牺牲了C，带着问题去学习Diamond，总结一下Diamond是如何部分牺牲一致性而满足了可用性与分区容错性的。 

对于AP的理解及面临的问题
既然Diamond是牺牲了部分的一致性换来了可用性+分区容错性，可用性、分区容错性感觉是两个会混淆的感念，那首先说一下我对可用性和分区容错性的理解：

可用性，指的是用户请求有响应，但是响应未必是对的，比如提示“系统繁忙，请稍后再试”
分区容错性，指的是集群内的某一台/多台服务器出现宕机的情况下，仍然有其他服务器可以提供服务
但是追求可用性+分区容错性需要牺牲部分一致性，因此我理解Diamond的设计最后追求的是：1天24小时，1年365天，无论用户何时请求，最终（容忍一定程度的延时）都会拿到正确的数据。

当可用性+分区容错性都满足时，综合起来我认为这个系统是一个具备高可用性的系统，那么一个高可用的系统会面临哪些问题，用图表示一下个人理解：

![](https://github.com/cugfy/java-study/blob/master/%E9%AB%98%E5%8F%AF%E7%94%A8%E9%9D%A2%E4%B8%B4%E7%9A%84%E9%97%AE%E9%A2%98.jpg)

高可用面临的问题

接下来分析一下Diamond是如何满足系统高可用性的。

 

高可用解决方案----NIO多路复用
假设有1000个请求同时向服务器获取数据，按照传统BIO的解决方案，应该是：

![](https://github.com/cugfy/java-study/blob/master/BIO.png)

即一条线程对应一个Socket，线程必须等待Socket数据传输完毕才能够处理数据，这样一来处理1000个并发的话：

线程开多了，带来的以下几个影响将会导致用户请求变慢甚至服务器宕机
占据大量应用内存资源
大量的线程上下文切换带来的时间消耗
有限的服务器带宽被打满
线程开少了，那么必然会有请求得不到处理而导致没有响应
无论如何，最终表现出来的就是，用户拿不到数据，即失去了可用性。

改用NIO的方案之后，线程模型变为：

![](https://github.com/cugfy/java-study/blob/master/NIO.png)

即线程不再一对一管Socket是否就绪了，而是有一个专门的线程去负责监听Socket就绪事件，只有就绪Socket中的数据才会被交给线程去进行处理，这样可以大大地提升请求处理效率，让少量线程满足更高的并发。目前主流的中间件几乎都使用的是NIO的模型，例如Redis、Tomcat（Tomcat6之后支持）、Jetty、dubbo等等。

其实这个并不是Diamond本身的设计特性而是服务器本身的支持，只是感觉把这个作为一个比较重要的点作为开头，分享一下自己的理解。

 

高可用解决方案----轻量级、减少外部依赖
假设有中间件1、中间件2，它们的架构分别为：

![](https://github.com/cugfy/java-study/blob/master/%E9%AB%98%E5%8F%AF%E7%94%A8%E4%BE%9D%E8%B5%96.jpg)

![](https://github.com/cugfy/java-study/blob/master/%E5%B0%91%E4%BE%9D%E8%B5%96.jpg)

在中间件1、中间件2提供差不多功能的情况下，哪种方案是更好的方案？我认为中间件2会是更好的选择，因为它依赖的外部模块更少，更少的依赖意味着外部组件故障导致的服务不可用的概率越低。

接着看一下Diamond整体的架构设计：

![](https://github.com/cugfy/java-study/blob/master/diamond%E6%9E%B6%E6%9E%84%E5%9B%BE.png)

从图上看，Diamond本身只依赖两个外部组件：

地址服务器且地址服务器做了集群部署，地址服务器接收Diamond服务器的上线、自动发现Diamond的下线，整个过程对Diamond客户端完全透明，Diamond客户端只需要从地址服务器上拉Diamond服务器的地址即可
MySql，存储配置数据，且MySql本身做了主备，一旦Master故障马上可以切换Slave继续提供服务
当所有地址服务器的节点全不可用且MySql主备服务器全部不可用时（实际这种概率是很低的），Diamond服务才会丧失部分功能，具体体现在：

客户端可能请求到宕机的Diamond服务器
配置数据可读不可写
从架构角度，尽可能减小了外部组件对Diamond的影响。

 

高可用解决方案----多活架构
也是架构、运维层面的问题，可以想象，集群部署在机房里面，那么机房断电怎么办？光纤被挖断怎么办？虽然概率很低，但还是有可能发生的，比如：

2015年5月27日下午5点左右，萧山某地区光纤被挖断导致部分用户无法使用支付宝2小时左右
2013年7月22日上海市政府在施工的情况下挖断两路光缆导致微信华东数据中心出现故障，虽然请求做了分流，但是最终6小时时间才全部修复
出现以上问题表现出来的就是可用性的问题，高可用应当意味着假如在机房出现问题的情况下，所有用户的请求依然不会被影响。

在这块我没有专门的实践经验，基于自己的学习和与其他技术朋友交流的经验，大致知道处理这个问题比较简单的方案有：

同城多活，即在同一个城市有两个机房，数据来了按一定规则进行分配，反正最终通过异步复制保证两个机房上数据完全一样即可
异地多活，和上面的方式一样，无非是在多个地方部署机房
对于上面两种方式来说，各有优缺点：

光在真空中传播的速度是30万公里/s，在光纤中传播的速度大约是20万公里/s，再加上传输中各种设备的处理问题，实际速度更慢，因此异地多活主要问题是数据同步的问题，如果只是上述问题倒还好，如果发生网络抖动或者线路丢包，那可能延迟就在几秒到几十秒了。同城多活则基本可以解决这个问题，在一个城市两个地区搭建机房，基本可以达到近似一个机房的效果
小概率事件，同城多活问题没法应对的是极端情况，例如2003年8月14美加大停电、卡特琳娜飓风导致的新奥尔良全城被水淹等
按照我的理解，虽然同城机房全部发生故障是极端情况、小概率事件，但是一旦发生了就会导致服务全部不可用，这是无法容忍的。因此有能力的还是做异地多活，虽然会失去部分的一致性但是换来的是高可用，只要保证业务上那些一致性强的数据不要使用Diamond即可。

看一下Diamond在集群部署上是怎么做的：

![](https://github.com/cugfy/java-study/blob/master/diamond%E9%9B%86%E7%BE%A4%E9%83%A8%E7%BD%B2.png)

多活架构

这块我不是很专业，从图上大致可以看到，从集群部署角度上，Diamond做了两个数据中心、3个单元，任何一个机房的故障都可以把流量切到其他地方去，不影响整体使用。

 

高可用解决方案----去中心化
什么是中心化，什么是去中心化，说一下我的理解。

假设有1,2,3三条数据，三台服务器，中心化的一种简单做法是：

![](https://github.com/cugfy/java-study/blob/master/%E4%B8%AD%E5%BF%83%E5%8C%96.jpg)

即数据分布在3台服务器上，请求只会请求到中心节点，由中心节点根据请求决定是否去其他节点捞取数据。这种做法的优缺点非常明显：

优点是数据分布在所有服务器上，减轻了存储压力，且所有数据从节点1去取可以保证数据的强一致性
缺点也很明显，所有请求落到中心节点，无论中心节点并发量太大还是其他什么原因，只要发生故障，将导致服务不可用，当然这种情况下可以通过分布式一致性算法例如Paxos重新选举中心节点，但是治标不治本，只是换了一个中心节点而已，该有的问题还是有
那什么是去中心化，简单做法是：

![](https://github.com/cugfy/java-study/blob/master/%E5%8E%BB%E4%B8%AD%E5%BF%83%E5%8C%96.jpg)

即数据在所有服务器上有冗余，每台服务器都具有独立提供服务的能力，请求可以任意发送到单台服务器上。这种做法的优缺点是：

优点1是保证了高可用性，任意一台服务器的宕机都不影响集群提供服务的能力
优点2是有了水平扩展的能力，在请求量不断增大的情况下，只需要通过增加服务器的办法，就可以减少每台服务器上的请求量
缺点1是每个节点都存储了全部数据必然导致内存压力变大，Java应用可以通过增大应用内存并加大老年代占比，并对数据加入LRU、FIFO等数据淘汰机制来解决这个问题
缺点2是影响数据的强一致性，例如数据写到节点1，在节点1将数据同步到节点2之前，某个请求就从节点2请求数据了，那么这个请求拿到的数据一定不是最新的
所以，为了高可用性，Diamond选择牺牲强一致性而只保证最终一致性，即数据最终一定在所有服务器上是一致的，因此需要强一致性模型的业务并不适合使用Diamond。

源码我们可看ConfigService，在数据写入某台服务器之后会执行notifyConfigInfoChange方法：


```
public void notifyConfigInfoChange(String dataId, String group) {
    Enumeration<?> enu = nodeProperties.propertyNames();
    while (enu.hasMoreElements()) {
        String address = (String) enu.nextElement();
        if (address.contains(SystemConfig.LOCAL_IP)) {
            continue;
        }
        String urlString = generateNotifyConfigInfoPath(dataId, group, address);
        final String result = invokeURL(urlString);
        log.info("通知节点" + address + "分组信息改变：" + result);
    }
}
```

即拿到所有集群地址，除开自己外，挨个发送HTTP请求，告知group+dataId数据发生了变更。

 

高可用解决方案----完备的容灾机制
容灾机制也是保障系统高可用的一种重要解决方案，即在机器发生故障时，系统的可用性基本不受到影响，这就需要数据在系统中有多个副本，这样一旦某个环节发生故障，可以按照指定的顺序，去副本中查询数据。

首先是Diamond客户端的容灾，Diamond-Client2的版本应该只提供了DiamondManager+ManagerListener获取数据的变化，而Diamond3的版本提供了主动获取配置数据的API，可以对客户端整个容灾方式看的比较清楚。

首先看一下Diamond客户端容灾方案：

Diamond客户端容灾

这么画是因为客户端一定是先从本地容灾目录中读取数据，然后到底是才Diamond服务端还是本地缓存中获取数据的顺序是可选的，可通过com.taobao.diamond.common.Constants进行配置。先读取Diamond服务端那么保证的是数据一定是最新的，读取成功把数据写入本地缓存目录；先读取本地缓存那么保证的是速度（省略了一次请求），但是数据可能会有短暂延迟，默认顺序是先读取的Diamond服务端。

以默认读取顺序为例，代码实现在DiamondEnv类中：
```
private String getConfigInner(String tenant, String dataId, String group, long timeoutMs) throws DiamondException {
	group = null2defaultGroup(group);
	ParamUtils.checkKeyParam(dataId, group);
	if (MockServer.isTestMode()) {
		return MockServer.getConfigInfo(dataId, group, this);
	}
	// 优先使用本地配置
	String content = LocalConfigInfoProcessor.getFailover(this, dataId, group, tenant);
	if (content != null) {
		log.warn(getName(), "[get-config] get failover ok, dataId={}, group={}, tenant={}, config={}", dataId,
				group, tenant, ContentUtils.truncateContent(content));
		return content;
	}

	try {
		return ClientWorker.getServerConfig(this, dataId, group, tenant, timeoutMs);
	} catch (DiamondException ioe) {
		if (DiamondException.NO_RIGHT == ioe.getErrCode()) {
			throw ioe;
		}
		log.warn("Diamond-0003",
				LoggerHelper.getErrorCodeStr("Diamond", "Diamond-0003", "环境问题", "get from server error"));
		log.warn(getName(), "[get-config] get from server error, dataId={}, group={}, tenant={}, msg={}", dataId,
				group, tenant, ioe.toString());
	}

	log.warn(getName(), "[get-config] get snapshot ok, dataId={}, group={}, tenant={}, config={}", dataId, group,
			tenant, ContentUtils.truncateContent(content));
	return LocalConfigInfoProcessor.getSnapshot(this, dataId, group, tenant);
}
```
无论如何一定会先读取本地容灾目录，但是这个目录一般情况下一定是空的，在这种情况下依然读取一次的原因还是为了保障高可用性。当Diamond服务端不可用，本地缓存本删除的情况下那么任何请求都无法获取配置数据，此时有了容灾目录，可以通过手动往容灾目录中放置文件的方式来保证请求一定能够读取到配置数据。

总结起来，即客户端有三层配置获取方式：

容灾目录获取配置
Diamond服务端获取配置
本地缓存目录获取配置
Diamond服务端获取配置的方式比较简单，上面介绍过了数据库做了主备，实际上服务端也做了本地文件的读取，这样最终用一张图总结起来整个Diamond的容灾机制就是：

Diamond容灾

整个Diamond的容灾机制对我们平时开发系统是有启发的我认为，可以从中借鉴，通过一份数据---多个副本的方式，保证即使某些环节出问题了，依然可以正常提供服务。

 

高可用解决方案----API限流
业务应用系统由于负载能力有限，因此为了防止非预期的请求对系统压力过大而拖垮应用系统，一个设计良好的API应当充分考虑到限流的问题，对API进行限流虽然降低了服务接口的访问频率和并发量，却换取服务接口和业务应用系统的高可用。

API限流，通常有两种做法：

按照一定规则例如账号、IP等在Nginx层面进行限流
服务端限流，常用的限流算法有漏桶算法与令牌桶算法，像令牌桶算法Guava里面的RateLimiter提供了现成的实现
Diamond的限流文档可参考http://mw.alibaba-inc.com/products/diamondserver/_book/limit.html?spm=a1zco.8292286.0.0.bQeJl7，总结起来Diamond的限流是基于Nginx的limit_req模块的，限流Key为IP+URL+DataId+Group，限流的粒度到了每一个IP的每一个最小配置。具体限流指标为：

Diamond限流

从业务上讲，一旦写被限流，那么写将会失败，但是读被限流，依然可以从本地读取数据。

 

后记
感觉对想在高可用方面有深耕的技术人员来说，通过Diamond入手是个不错的选择，因为Diamond整个客户端+服务端的代码相对简单，但在高可用方面做得比较完备。

本文对高可用架构以及Diamond如何做高可用写了一些自己浅薄的看法，实际上一个高可用的系统，可以采取的做法还有分流、服务降级、熔断等，这块未来将结合具体的中间件谈下自己的理解。