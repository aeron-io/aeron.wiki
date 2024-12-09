See the [Change Log](Change-Log) and [Aeron Premium Change Log](Aeron-Premium-Change-Log) for what has gone into each release.

## How do I use Aeron?

1. [Java Programming Guide](Java-Programming-Guide)
1. [C++11 Programming Guide](Cpp-Programming-Guide)
1. [Running Samples](Running-Samples)
1. [Best Practices Guide](Best-Practices-Guide)
1. [Monitoring and Debugging](Monitoring-and-Debugging)
1. [Configuration Options](Configuration-Options)
1. [Channel Specific Configuration](Channel-Configuration)
1. [Response Channels](Response-Channels)
1. [Client Concurrency Model](Client-Concurrency-Model)
1. [Thread Utilisation](Thread-Utilisation)
1. [Message Delivery Assurances](Message-Delivery-Assurances)
1. [Aeron Archive (Durable/Persistent Streams)](Aeron-Archive)
1. [Multiple Destination Publications & Subscriptions](Multiple-Destinations)
1. [Name Resolution](Name-Resolution)
1. [Cluster Tutorial](Cluster-Tutorial)
1. [Troubleshooting](Troubleshooting)

## How does Aeron work?

1. [Transport Protocol Specification](Transport-Protocol-Specification)
1. [Design Overview](Design-Overview)
1. [Data Structures](Data-Structures)
1. [Design Principles](Design-Principles)
1. [Flow and Congestion Control](Flow-And-Congestion-Control)
1. [Media Driver Operation](Media-Driver-Operation)
1. [C Media Driver Operation](C-Media-Driver-Operation)

## How do I hack on Aeron?

1. [Hacking on Aeron](Hacking-on-Aeron)
1. [Performance Testing](Performance-Testing)
1. [Building Aeron](Building-Aeron)

## Guides and Blogs

1. [Aeron Docs](https://aeron.io/docs/).
1. [Aeron Guide](https://io7m.com/documents/aeron-guide/) by Mark Raynsford.
1. [Flow Control in Aeron](https://bad-concurrency.blogspot.com/2020/03/flow-control-in-aeron.html) by Mike Barker.
1. [Aeron Driver Name Resolution](https://bad-concurrency.blogspot.com/2020/04/i-heard-rumour.html) by Mike Barker.

## FAQ

1.  __Q__: What does the name, Aeron, mean?

    __A__: In Celtic mythology, [Aeron](http://en.wikipedia.org/wiki/Aeron_(Celtic_mythology)) is the
    god of battle or slaughter. It can be given as a name to a girl or a boy and means “battle ending”. It's the name of this project... and the name of a 
    [chair](http://www.hermanmiller.com/products/seating/performance-work-chairs/aeron-chairs.html).

1.  __Q__: Why? Isn't TCP enough for anyone?

    __A__: There is a need for low latency transport protocols for capital markets use cases. TCP is not
    suitable for low latency due to the tradeoff between bandwidth usage after loss and responsiveness.
    In addition, modifying TCP congestion control to make a different tradeoff is fraught with peril.
    The API provided by TCP in the form of BSD sockets is not suited well to applications that require
    message boundaries to be preserved as is most non-file transfer use cases, which is, well, pretty much
    everything in a low latency environment. Also, TCP does not support reliable multicast communication.
    All these combine to make TCP a very very poor choice as a transport protocol for low latency applications.

1.  __Q__: Isn't this a brokered architecture? Isn't that bad for latency?

    __A__: Yes, it is a brokered architecture. However, it is unlike traditional brokered architectures
    in a number of ways. First, the driver only communicates via shared memory with clients.
    Secondly, the driver uses dedicated threads on lock-free & wait-free data structures for sending and
    receiving. Third, the use case primarily is one of those threads being pinned to dedicated CPUs to avoid
    cache pollution and scheduling jitter. And Fourth, the driver can be embedded into an application
    if desired. Fundamentally, the difference is that whether isolated by threads or processes, the
    application is separated from the protocol driver logic via core-to-core communication over lock-free
    & wait-free data structures.

1.  __Q__: The [protocol specification](Transport-Protocol-Specification) says that Little Endian is used for byte order
    of fields. Network order is always Big Endian. Why doesn't Aeron use Big Endian?

    __A__: The primary latency sensitive systems in use today are Little Endian. Adding unnecessary byte
    reversal would be wasteful. Adding conditional checks for byte ordering to frames would be wasteful.
    If the need arises in the future, highly doubtful, to be conditionally Big Endian, then the Version
    field would be used to hold a Big Endian field bit flag.

1.  __Q__: Why aren't streams identified with Strings instead of numbers?

    __A__: This is pure efficiency. Handling of strings in some languages is prohibitively expensive. Aeron
    tries to be as efficient as possible and provide the basic functionality that more complex systems can
    be composed with. If desired, the application, or a library, could provide String to Stream ID lookup.

1.  __Q__: When using the built in fragmentation support, is there a maximum limit to the message length?

    __A__: Messages need to be contiguous when stored in the log/term buffers. Therefore message length must be
    less than the term length. We have chosen a limit of 1/8th the term buffer length for maximum message length.
    This is a compromise to limit fragmentation under concurrent publication. Messages larger than this should be 
    chunked before publication to Aeron.

1.  __Q__: Why only support for Java 8?

    __A__: Some of the core algorithms for the log and broadcast buffers require access to the Fences API and the   new Unsafe intrinsics for `getAndAdd()` that are implemented as LOCK XADD on x86.

1.  __Q__: How does release numbering work?

    __A__: Aeron will follow a `<Major>.<Minor>.<Patch>` release numbering scheme.  
    **Major Release**: Major API change that can possibly be breaking.  
    **Minor Release**: Significant new features that are API extending and preserving.  
    **Patch Release**: Bugfixes and feature refinement.  

1.  __Q__: My build is failing, what can be wrong?

    __A__: Early versions of Java 8 have bugs that can generate incorrect code. Please use the latest version of Java 8 with an absolute minimum of 1.8.0_65. Aeron is tested and supported on Java 8, 11, and 17.

1.  __Q__: Aeron seems slow on Mac OS, why is that?

    __A__: Mac OS does not have a concept of `/dev/shm` so the Aeron directory is created on a normal disc. Which means that access to the metadata requires disc access whereas on Linux `/dev/shm` is used by default and therefore no disc access occurs.
    
    You can create a RAM disc in Mac OS and place Aeron directory there. See [Best-Practices-Guide#macdarwin](https://github.com/real-logic/aeron/wiki/Best-Practices-Guide#macdarwin) on how to do that.
