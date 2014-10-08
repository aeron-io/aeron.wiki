Welcome to the Aeron wiki!

Some handy links.

1. [Protocol Specification](Protocol-Specification)
1. [Design Overview](Design-Overview)
1. [Flow Control Semantics](Flow-Control)
1. [Media Driver Operation](Media-Driver-Operation)
1. [Hacking on Aeron](Hacking-on-Aeron)

FAQ

1.  __Q__: What does the name, Aeron, mean?

    __A__: In Celtic mythology, [Aeron](http://en.wikipedia.org/wiki/Aeron_(Celtic_mythology)) is the
    god of battle or slaughter. It's also the name of this project... and the name of a 
    [chair](http://www.hermanmiller.com/products/seating/performance-work-chairs/aeron-chairs.html).

1.  __Q__: Isn't this a brokered architecture? Isn't that bad for latency?

    __A__: Yes, it is a brokered architecture. However, it is unlike traditional brokered architectures
    in a number of ways. First, the driver only communicates via shared memory with clients.
    Secondly, the driver uses dedicated threads on lock-free & wait-free data structures for sending and
    receiving. Third, the use case primarily is one of those threads being pinned to dedicated CPUs to avoid
    cache polution and scheduling jitter. And Fourth, the driver can be embedded into an application
    if desired.
