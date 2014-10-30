## Best Practices Guide

Just like any non-trivial system, Aeron has a set of best current practices associated with using it. This guide aims to provide the best
practices with running Aeron applications. It is hoped this document will be a living document.

### Settings

Aeron has many settings that can be used to tweak various aspects of operation. However, it should only be necessary to adjust these settings to
get the most out of the system. In most cases, the defaults should operate just fine and provide, if not optimal, at least a decent starting
point for further optimizations via resource tradeoffs.

Scattered out through the topics below, you will see some settings mentioned. This is not an exhaustive list of settings. For that, please
see the source or feel free to ask questions.

### Threading

Applications as well as the Media Driver may have a number of threads concerned with various aspects of Aeron operation.

#### Media Driver

A Media Driver, whether being run embedded or not, needs at least 1-3 threads to perform its operation. The system property `aeron.threading.mode`
controls how many threads a Media Driver instance needs to use for operation.

There are three main Agents in the driver:
1. __Conductor__: Responsible for reacting to client requests and house keeping duties as well as detecting loss, sending NAKs, rotating buffers, etc.
1. __Sender__: Responsible for shoveling messages from publishers to the network.
1. __Receiver__: Responsible for shoveling messages from the network to subscribers.

The value of `aeron.threading.mode` can be one of:

* `DEDICATED` is the default and dedicates one thread per Agent. 3 threads in total.
* `SHARED_NETWORK` shares a single thread for Sender and Receiver. 2 threads in total.
* `SHARED` shares all Agents on a single thread. 1 thread in total.

For performance, it is recommended to use `DEDICATED` as long as the number of busy threads is less than or equal to the number of spare cores
on the machine. If there is not enough cores to dedicate, then it is recommended to consider sharing some with `SHARED_NETWORK` or `SHARED`.

#### Idle Strategies

Within the Media Driver and possibly within some applications, Idle Strategies might be used to aid in specifying what Agent duty cycles should
do if/when work is not done. An Idle Strategy takes a param indicating how much work was done in the last duty cycle and handles idling in
various ways. You can specify your own idle strategies also.

There are a couple strategies of importance to understand.

1. `BusySpinIdleStrategy` uses a busy spin as an idle and will eat up CPU by default.
1. `BackOffIdleStrategy` uses a backoff strategy of spinning, yielding, and parking to be kinder to the CPU, but to be less responsive to activity
when idle for a little while.

The main difference in strategies is how responsive to changes should be the idler be when idle for a little bit of time and how much CPU
should be consumed when no work is being done. There is an inherent tradeoff to consider.

#### Media Driver Mains

There are a couple default Media Driver main functions provided for operation. A Media Driver may use one of these when used as a stand-alone
process.

1. `MediaDriver` is the default main and, by default, uses the `BackOffIdleStrategy` for idling. The `aeron.threading.mode` can be used to further
refine the threading model.
1. `LowLatencyMediaDriver` is the primary main for performance and uses the `BusySpinIdleStrategy` for Sender and Receiver Agents (at least). This
main function automatically uses `DEDICATED` threading mode.

#### Application Threads

Aeron applications have most of the threading requirements controlled by the application. However, there is a per `Aeron` instance background
thread, called the __ClientConductor__, that handles housekeeping and interacting with the Media Driver commands. This thread may be controlled by
the application via passing in an `Executor` or letting `Aeron` spin up its own `Thread`.

In many cases, this thread has very simple requirements and can be run on a dirty CPU. i.e. it doesn't need to have a dedicated CPU to function
well.

Subscriber applications have more requirements, however.

Subscribers must routinely call `Subscription.poll` to check for and deliver messages to the application. For lowest latency and highest throughput,
it is recommended to use a high frame limit for this call as well as `BusySpinIdleStrategy` or equivalent application control and dedicate a core
to reception. The `Agent` class could be used to encapsulate this behavior easily.

### MTU Considerations

The Aeron MTU value has impact on a lot of various things. The default MTU is set to a value that is a good tradeoff. However, it is suboptimal for
some use cases involving very large (> 4KB) messages and for maximizing throughput above everything else. Various checks during publication
and subscription/connection setup are done to verify a decent relationship with MTU. However, it is good to understand these relationships.

`aeron.mtu.length` on the Media Driver controls the size of the MTU of data frames. This value is communicated to the Aeron clients during registration.
So, applications do not have to concern themselves with the MTU value used by the Media Driver and use the same value.

An MTU value over the interface MTU will cause IP to fragment the datagram. This may increase the likelihood of loss under several circumstances.
If increasing the MTU over the interface MTU, consider various ways to increase the interface MTU first in preparation.

The MTU value indicates the largest message that Aeron will send as a single data frame. For this reason, the receiver in the Media Driver checks
during connection setup to verify that the sender MTU is too big for the temporary buffer it will use for reception. If too small, it will not complete
connection setup and will throw an exception that will print to the console of the Media Driver. If this message is seen, then please adjust
the `aeron.rcv.buffer.size` value to be the value of the MTU in use or larger.

MTU size also has implications for socket buffer sizing. Please see [below](#os-related-considerations).

### Buffering Considerations

`Aeron` instances in application, commonly referred to as "clients", communicate with Media Drivers via a set of buffers. The location of these buffers
is normally in the OS file system. By default, the `java.io.tmpdir` is used to hold these files. However, it can be advantageous to move them to other
places. The following properties control the directories that Media Drivers and `Aeron` instances use:

* `aeron.dir.conductor` is the location of buffers associated with housekeeping and requests/responses to/from Media Driver
* `aeron.dir.data` is the location of buffers associated with data to/from the Media Driver
* `aeron.dir.counters` is the location of buffers associated with monitoring variables, flow control counters, etc.

Bounds checks are done by the buffer primitives by default in Aeron. These do take up some CPU cycles, but normally are predicted out. However,
they can be total disabled by setting `aeron.disable.bounds.checks` to false.

The size of term buffers is controlled by `aeron.term.buffer.size` and `aeron.term.buffer.size.max`. The max is the max size that any senders
term buffers may be. If larger than this, an exception will be generated and shown on the Media Driver console. Setting the term buffer size
is mostly a concern for how far ahead a Publisher might be over Subscribers. As a quick and dirty measure, the a single term buffer is the
measure. For more details see [Flow Control](Flow-Control).

### Monitoring Considerations

Monitoring of various aspects of operation can be done by using the `AeronStat` utility to display the value of the various counters of the Media
Driver and clients. In addition, reading these counters [programmatically](Java-Programming-Guide#monitoring) is quite simple.

### Flow Control Considerations

[Flow Control](Flow-Control) is discussed in terms of how it functions. However, the implications for usage may not be obvious.

The Reciever Window is how much data a publisher can send immediately to a receiver. This window size 

Window size as function of term buffer size
Window size as a function of throughput
No implemented congestion control, so be careful of unrestrained flows on infrastructure

### OS Related Considerations

Loss possibility and SO_RCVBUF
MTU size vs. SO_SNDBUF vs. SO_RCVBUF
MTU size vs. OS interface MTU size
Window size vs. SO_RCVBUF

#### Linux

`/dev/shm` is the preferred location of the buffers used by the Media Driver and clients. The `SampleUtils.useSharedMemoryOnLinux` method
is a convenient way to set these settings.

SO_SNDBUF values

#### Windows

SO_SNDBUF values

#### Mac/Darwin

SO_SNDBUF values
