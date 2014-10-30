## Java Programming Guide

The Aeron API is designed to be as simple as possible and no simpler. In this guide, we will walk through a
set of applications demonstrating specific points as we do. The entire applications can be found in the locations
below.

* [BasicPublisher](https://github.com/real-logic/Aeron/blob/master/aeron-samples/src/main/java/uk/co/real_logic/aeron/samples/BasicPublisher.java)
* [BasicSubscriber](https://github.com/real-logic/Aeron/blob/master/aeron-samples/src/main/java/uk/co/real_logic/aeron/samples/BasicSubscriber.java)
* [AeronStat](https://github.com/real-logic/Aeron/blob/master/aeron-samples/src/main/java/uk/co/real_logic/aeron/samples/AeronStat.java)
* [Ping](https://github.com/real-logic/Aeron/blob/master/aeron-samples/src/main/java/uk/co/real_logic/aeron/samples/Ping.java)
* [Pong](https://github.com/real-logic/Aeron/blob/master/aeron-samples/src/main/java/uk/co/real_logic/aeron/samples/Pong.java)

NOTE: The javadoc is the definitive source of documentation. Please consider this guide as only a starting point.

### Embedded Media Driver

The Aeron Media Driver can be run standalone and handle many applications. However, in some situations, it is desirable to run
the media driver within the application.

In this case, a `MediaDriver` can be instantiated in the process. Only a single one is needed, but it does require some
resources as discussed [here](Best-Practices-Guide).

When running an embedded media driver, it is recommended to set the following via system properties or directly via `MediaDriver.Context`
passed into `MediaDriver.launch`:

* Buffer Locations should point to a specific location as to not interfere with other Media Driver instances and
* Threading Modes should be considered carefully as they will be spawned within the parent process.

An example of starting up an embedded Media Driver.

```java
final MediaDriver driver = MediaDriver.launch();
```

### Aeron

Aeron client applications need to coordinate operation with a running Media Driver. Either an embedded one or one that is standalone. This interaction handles creating `Publication`s and `Subscription`s and housekeeping. The interaction point for the application
is the `Aeron` class.

```java
final Aeron aeron = Aeron.connect(new Aeron.Context());
```

Settings for the instance may be changed via an `Aeron.Context` instance that is passed into the `Aeron.connect` method. As mentioned [here](Best-Practices-Guide#application-threads), an `Executor` may be passed to this method to have the `ClientConductor` thread use said `Executor`.

#### Event Handling

`Aeron` instances have a set of handlers that might be called for some events. The application can specify these handlers via
the `Aeron.Context` instance used to create the instance.

* `Aeron.Context.errorHandler` lets the application specify a lambda to call when errors/exceptions occur.
* `Aeron.Context.newConnectionHandler` specifies a lambda to call when new connections are encountered.
* `Aeron.Context.inactiveConnectionHandler` specifies a lambda to call when a connection becomes inactive.

These handlers are called from the `ClientConductor` thread.

From `BasicSubscriber`:
```java
final Aeron.Context ctx = new Aeron.Context()
    .newConnectionHandler(SamplesUtil::printNewConnection)
    .inactiveConnectionHandler(SamplesUtil::printInactiveConnection);
```

### DirectBuffer

Accessing and modifying buffers that Aeron uses for sending and receiving of messages is done via a set of
interfaces.

* [`DirectBuffer`](https://github.com/real-logic/Aeron/blob/master/aeron-common/src/main/java/uk/co/real_logic/aeron/common/DirectBuffer.java)
* [`MutableDirectBuffer`](https://github.com/real-logic/Aeron/blob/master/aeron-common/src/main/java/uk/co/real_logic/aeron/common/MutableDirectBuffer.java)

The methods should look familiar to anyone you uses `ByteBuffer` regularly. However, it extends and provides a more appropriate
implementation for efficient handling of data layout.

In many cases, the use of [`UnsafeBuffer`](https://github.com/real-logic/Aeron/blob/master/aeron-common/src/main/java/uk/co/real_logic/aeron/common/concurrent/UnsafeBuffer.java)
will allow for the most efficient operation. To be useful, a `ByteBuffer`, `byte[]`, etc. must be wrapped. Once wrapped, then mutation or access of the underlying
data can be done.

From `BasicPublisher`, putting some bytes into a buffer:
```java
private static final UnsafeBuffer BUFFER = new UnsafeBuffer(ByteBuffer.allocateDirect(256));

...

    final String message = "Hello World! " + i;
    BUFFER.putBytes(0, message.getBytes());
```

For a subscriber, grabbing some bytes from a buffer:
```java
(buffer, offset, length, header) ->
{
	final byte[] data = new byte[length];
	buffer.getBytes(offset, data);
	...
}
```

### Subscription

An application that desires to listen to data needs to use a [channel and stream](Protocol-Specification#terminology) to listen on.

From `BasicSubscriber`, listen on channel `udp://localhost:40123` and stream 10 and call `dataHandler` on each message:
```java
final DataHandler dataHandler = printStringMessage(10);
final Aeron aeron = Aeron.connect(new Aeron.Context());
final Subscription subscription = aeron.addSubscription("udp://localhost:40123", 10, dataHandler));
```

NOTE: The `Aeron.addSubscription` method will block until the Media Driver acknowledges the request or a timeout occurs.

#### DataHandler

Messages arrive into `Subscription` instances via `DataHandler` method calls. This interface is a functional interface.
The arguments are:

* buffer holding the data
* offset indicating the offset in the buffer that starts the message
* length of the message
* header holding the metadata of the message

Example of printing the contents of a message as a string along with some metadata:
```java
(buffer, offset, length, header) ->
{
    final byte[] data = new byte[length];
    buffer.getBytes(offset, data);

    System.out.println(
        String.format(
            "message to stream %d from session %x (%d@%d) <<%s>>",
            header.streamId(), header.sessionId(), length, offset, new String(data)));
};
```

#### Polling

Subscribing applications totally control when data is delivered to the [DataHandler](#datahandler) methods via the `Subscription.poll`
method. When called, this method determines if there is any messages to deliver and delivers them via the `DataHandler` interface up
to the limit of the number of messages to deliver before returning.

Example of polling for new messages with a per poll limit of 10 messages and an [Idle Streategy](Best-Practices-Guide#idle-strategies):
```java
final IdleStrategy idleStrategy = new BackoffIdleStrategy(
    100, 10, TimeUnit.MICROSECONDS.toNanos(1), TimeUnit.MICROSECONDS.toNanos(100));

while (...)
{
    final int fragmentsRead = subscription.poll(10);
    idleStrategy.idle(fragmentsRead);
}
```

#### Message Reassembly

`Publication` instances automatically fragment large messages into data frames that Aeron sends. `Subscription` instances that desire
these fragments to be reassembled prior to delivery to the `DataHandler` can use an instance of `FragmentAssemblyAdapter` to do this.

```java
final DataHandler dataHandler = printStringMessage(10);
final Subscription subscription = aeron.addSubscription("udp://localhost:40123", 10, new FragmentAssemblyAdapter(dataHandler)));
```

NOTE: Reassembly has been shown to be minimal impact to latency. But not _totally_ negligible. If the lowest latency is desired, then
limiting message sizes to MTU size is a good practice.

### Publication

An application that desires to send data needs to specify a [channel and stream](Protocol-Specification#terminology) to send to.

From `Basicpublisher`, send to channel `udp://localhost:40123` and stream 10:
```java
final Aeron aeron = Aeron.connect(new Aeron.Context());
final Publication publication = aeron.addPublication("udp://localhost:40123", 10))
```

NOTE: The `Aeron.addPublication` method will block until the Media Driver acknowledges the request or a timeout occurs.

Afterward, the application is free to send data via the `Publication.offer` method.

```java
private static final UnsafeBuffer BUFFER = new UnsafeBuffer(ByteBuffer.allocateDirect(256));

...
final String message = "Hello World! ";
BUFFER.putBytes(0, message.getBytes());

final boolean result = publication.offer(BUFFER, 0, message.getBytes().length);
```

#### Handling Back Pressure

Aeron has built in back pressure for a publisher. It will not allow a publisher to send data that exceeds proscribed flow control
limits.

When calling `Publication.offer` a return value of `true` indicates the message was sent. A return value of `false` indicates the
message was not sent, but can be retried if desired.

The ways that an application may handle back pressure are, by necessity, dependent on the application semantics. Here are a few
options. This is __not__ and exhaustive list.

* Retry until success. Keep calling `Publication.offer` until it succeeds. This may spin or have some sort
of idle strategy. Many examples do this.
* Ignore failure and continue. Ignore that the data didn't send and move on. This is usually appropriate for situations where
the data being sent has some lifetime and it would be better to not send stale data.
* Retry until success or timeout. As normal retry with or without some sort of idle strategy but with a timeout attached.
* Retry asynchrnously. Retry periodically, but instead of idling, do some other work.

The needs of an application, or system, are quite complex. The common use case is one of non-blocking offer, though. Out of
this more complex scenarios may be developed.

### Monitoring

The Aeron Media Driver and the status of various buffers may be monitored outside of the driver via the counter files in use
by the driver. Below is an example application that reads this data and prints it periodically.

```java
public class AeronStat
{
    public static void main(final String[] args) throws Exception
    {
        SamplesUtil.useSharedMemoryOnLinux();

        final File labelsFile = CommonContext.newDefaultLabelsFile();
        final File valuesFile = CommonContext.newDefaultValuesFile();

        System.out.println("Labels file " + labelsFile);
        System.out.println("Values file " + valuesFile);

        final MappedByteBuffer labelsByteBuffer = IoUtil.mapExistingFile(labelsFile, "labels");
        final MappedByteBuffer valuesByteBuffer = IoUtil.mapExistingFile(valuesFile, "values");

        final UnsafeBuffer valuesBuffer = new UnsafeBuffer(valuesByteBuffer);
        final CountersManager countersManager = new CountersManager(new UnsafeBuffer(labelsByteBuffer), valuesBuffer);

        final AtomicBoolean running = new AtomicBoolean(true);
        SigInt.register(() -> running.set(false));

        while (running.get())
        {
            final double timestamp = System.nanoTime() / 1000_000_000.0d;

            countersManager.forEach(
                (id, label) ->
                {
                    final int offset = CountersManager.counterOffset(id);
                    final long value = valuesBuffer.getLongVolatile(offset);

                    System.out.println(String.format("[%f] %d:\t%s: %,d", timestamp, id, label, value));
                });

            Thread.sleep(1000);
        }
    }
}
```

The `AeronStat` application above does the following:

1. Find labels and values files in the file system
1. Map the files into `MappedByteBuffer` instances
1. Use an `UnsafeBuffer` to read the values
1. use a CountersManager` to grab context for the values and labels.
1. Set up a `SigInt` to handle control-C out of the application
1. While running, in a loop do the following:
    1. Grab the time
    1. For each counter, grab it's value and print out a line with the timestamp, label, and value.
