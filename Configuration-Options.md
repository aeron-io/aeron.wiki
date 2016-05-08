Aeron provides a number of configuration options to control its behaviour at runtime. There are 3 major ways by which configuration options can be applied with the following order of precedence.

1. [Channel URI Params](Configuration-Options#channel-uri-params): Parameters applied to the end of the URI string when adding Publications or Subscriptions. 
1. [Context Object Properties](Configuration-Options#context-object-properties): Properties on the context object when creating the [Aeron Client](https://github.com/real-logic/Aeron/blob/master/aeron-client/src/main/java/io/aeron/Aeron.java) or [MediaDriver](https://github.com/real-logic/Aeron/blob/master/aeron-driver/src/main/java/io/aeron/driver/MediaDriver.java) programatically.
1. [System Properties](Configuration-Options#system-properties): Properties defined on the command line or loaded from properties files.

A full listing of [configurations options](Configuration-Options#options-list).

## Channel URI Params

When adding Publications or Subscriptions via the client, URI params can be appended to the [channel string](https://github.com/real-logic/Aeron/wiki/Channel-Configuration) which will override system wide configuration options. Over time more options will be available via this mechanism. For now the following are supported.

* **`ttl`**: Sets the Time To Live for multicast datagrams,
   e.g. `aeron:udp?endpoint=224.0.1.1:40456|ttl=16`

## Context Object Properties

The Aeron client and MediaDriver can be programmatically launched with a context object provided for configuration. If properties are set on the context object before it is concluded then they will take precedence over system properties. The [Aeron Client](https://github.com/real-logic/Aeron/blob/master/aeron-client/src/main/java/io/aeron/Aeron.java) and [MediaDriver](https://github.com/real-logic/Aeron/blob/master/aeron-driver/src/main/java/io/aeron/driver/MediaDriver.java) have their own context objects. Properties can be set via a fluent API and then passed in when launching the client or media driver.

Example of configuring a client.

```java
    final Aeron.Context ctx = new Aeron.Context();
    if (EMBEDDED_MEDIA_DRIVER)
    {
        ctx.aeronDirectoryName(driver.aeronDirectoryName());
    }

    try (final Aeron aeron = Aeron.connect(ctx);
         final Publication publication = aeron.addPublication(CHANNEL, STREAM_ID))
    {
        // use publication
    }
```

Example of configuring a driver.

```java
/**
 * Sample setup for a {@link MediaDriver} that is configured 
 * for low latency communications.
 */
public class LowLatencyMediaDriver
{
    public static void main(final String[] args) throws Exception
    {
        MediaDriver.loadPropertiesFiles(args);

        final MediaDriver.Context ctx = new MediaDriver.Context()
            .threadingMode(ThreadingMode.DEDICATED)
            .conductorIdleStrategy(new BackoffIdleStrategy(1, 1, 1, 1))
            .receiverIdleStrategy(new BusySpinIdleStrategy())
            .senderIdleStrategy(new BusySpinIdleStrategy());

        try (final MediaDriver ignored = MediaDriver.launch(ctx))
        {
            new SigIntBarrier().await();

            System.out.println("Shutdown Driver...");
        }
    }
}
```

## System Properties

The most common way of configuring Aeron is via systems properties. System properties can be set on the Java command line by prefixing the property with `-D` followed by the property name equals property value as in the following example

```
$ java -cp aeron-samples/build/libs/samples.jar \
    -Daeron.mtu.length=16384 \
    io.aeron.driver.MediaDriver
```

It is often more convenient packaging up a set of properties into a properties file. Aeron can load a list of properties files passed in as command line arguments to the MediaDriver. Each will be loaded in turn adding to the set of system properties. Some sample properties files are provided as [resources](https://github.com/real-logic/Aeron/tree/master/aeron-driver/src/main/resources) in the driver module.

The filenames will be treated as a URI and the driver will attempt to load the properties as resources, local files, and remotely via HTTP in that order. The following is an example of using multiple configuration properties.

```
$ java -cp aeron-samples/build/libs/samples.jar \
    -Daeron.mtu.length=16384 \
    io.aeron.driver.MediaDriver \
    aeron-throughput.properties \
    http://config.server.local/aeron-deployment.properties \
    ~/conf/aeron/my-test.properties
```

## Options List

<table>
    <tr>
        <th>Name</th>
        <th>Default</th>
        <th>Type</th>
        <th>Channel</th>
        <th>Context</th>
        <th>System</th>
    </tr>
    <tr>
        <td><b>aeron.dir</b></td>
        <td>java.io.tmp</td>
        <td>String</td>
        <td>N</td>
        <td>Y</td>
        <td>Y</td>
    </tr>
    <tr>
        <td colspan="6">
Base directory storing CnC, Publication, and Image log files. Clients and driver need to agree on this location to bootstrap.
        </td>
    </tr>   
</table>

### Aeron Base Directory
|Prop Name | aeron.dir
|---|---|
|Type| String
|Default| `NULL`
Base directory used for client/driver communication. Uses the value of system property `java.io.tmpdir` by default.

###Aeron Delete Directories on Exit
|Prop Name | aeron.dir.delete.on.exit
|---|---|
|Type| Boolean
|Default| False
Aeron will clean up directories created upon a driver closing.
##Driver Configuration Options

###Read Buffer Length
|Prop Name| aeron.rcv.buffer.length |
|---|---|
|Type| Integer
|Units| Bytes
|Default| 4096
Internal byte buffer length used for reads.
###Term Buffer Length
|Prop Name | aeron.term.buffer.length |
|---|---|
|Type| Integer
|Units| Bytes
|Default| 16 \* 1024 \* 1024
Used to set TERM buffer length on the Publication This buffer is created when a publication connects to a MediaDriver.  Need to configure at producers media driver to take  effect. Once TERM buffer is full, a new TERM buffer is allocated and TERM id is incremented.
###Term Buffer Max Length
|Prop Name | aeron.term.buffer.max.length
|---|---|
|Type| Integer
|Units| Bytes
|Default| 16 \* 1024 \* 1024
Used to set the maximum length buffer that is created when a subscriber connects to a publication.  The term buffer size is dictated by the publication, but if it exceeds that of the locally set TERM_BUFFER_MAX_LENGTH on subscribers MediaDriver, the subscriber will fail to connect to the publication. (Driver will log and send an error to the receiver app)
###Conductor Buffer Length
|Prop Name | aeron.conductor.buffer.length
|---|---|
|Type| Integer
|Units| Bytes
|Default| 1024 \* 1024 + RingBufferDescriptor.TRAILER_LENGTH
Length of the underlying ring buffer used for the conductor (control messages)
###To Clients Buffer Length
|Prop Name | aeron.clients.buffer.length
|---|---|
|Type| Integer
|Units| Bytes
|Default| 1024 \* 1024 + BroadcastBufferDescriptor.TRAILER_LENGTH
Length of the underlying ring buffer used for the driver broadcast buffer to the clients (data)
###Counter Buffer Length
|Prop Name | aeron.dir.counters.length
|---|---|
|Type| Integer
|Units| Bytes
|Default| 64 \* 1024 \* 1024
Length of the buffer used for the Aeron counters.  This is used for statistics.
###Initial Window Length
|Prop Name | aeron.rcv.initial.window.length
|---|---|
|Type| Integer
|Units| Bytes
|Default| 1024 * 128
Default initial window length for flow control sender to receiver purposes. Must be >= MTU. Used in a DriverConnection (off the wire to logbuffer)
###Status Message Timeout
|Prop Name | aeron.rcv.status.message.timeout
|---|---|
|Type| Long
|Units| Nanoseconds
|Default| 200000000 (200 milliseconds)
Maximum idle time between sending an SM.  Status messages are sent out upon certain events, or if no events occur, a status message will be sent out after this amount of time.
Events are every quarter term and when the termID changes (rolls over term boundary)
###Socket RCVBUF Length
|Prop Name | aeron.socket.so_rcvbuf
|---|---|
|Type| Integer
|Units| Bytes
|Default| 128 \* 1024
Allows you to set the underlying socket receive buffer.  Zero means OS default
###Socket SNDBUF Length
|Prop Name | aeron.socket.so_sndbuf
|---|---|
|Type| Integer
|Units| Bytes
|Default| 0
Allows you to set the underlying socket send buffer.  Zero means OS default
###Publication Linger Timeout
|Prop Name | aeron.publication.linger.timeout
|---|---|
|Type| Long
|Units| Nanoseconds
|Default| 5000000000 (5 seconds)
Time for publications to linger before cleanup.
###Publication Term Window Length
|Prop Name | aeron.publication.term.window.length
|---|---|
|Type| Integer
|Units| Bytes
|Default| 0
Window size in bytes that the publication can be ahead of the current flow control strategy's last consumed message.
###Subscription Term Window Length
|Prop Name | aeron.subscription.term.window.length
|---|---|
|Type| Integer
|Units| Bytes
|Default| 0
Window size in bytes that the subscription can be behind the current publications buffer position or the MediaDriver’s receiver buffer position.
###Client Liveness Timeout
|Prop Name | aeron.client.liveness.timeout
|---|---|
|Type| Long
|Units| Nanoseconds
|Default| 5000000000 (5 seconds)
Duration the driver will wait without hearing a keepalive before timing out a locally connected client 
###Image Liveness Timeout
|Prop Name | aeron.image.liveness.timeout
|---|---|
|Type| Long
|Units| Nanoseconds
|Default| 10000000000 (10 seconds)
Duration the driver will wait without hearing a keepalive from a remote MediaDriver before timing out the image
###Data Loss Rate
|Prop Name | aeron.debug.data.loss.rate
|---|---|
|Type| Double
|Default| 0.0
The Media Driver will simulate data message loss by discarding incoming data packets at the rate that is specified.  Specifying 1 means 100%, so for 50% it would be .5.
###Data Loss Rate Seed
|Prop Name | aeron.debug.data.loss.seed
|---|---|
|Type| Long
|Default| -1
Provide the random number generator’s seed for the data loss rate
###Control Loss Rate
|Prop Name | aeron.debug.control.loss.rate
|---|---|
|Type| Double
|Default| 0.0
The Media Driver will simulate control message (What constitutes a control message? Its on the Wiki https://github.com/real-logic/Aeron/wiki/Media-Driver-Operation ) loss by discarding incoming data packets at the rate that is specified.  Specifying 1 means 100%, so for 50% it would be .5.
###Control Loss Rate Seed
|Prop Name | aeron.debug.control.loss.seed
|---|---|
|Type| Long
|Default| -1
Provide the random number generator’s seed for the control message loss rate
###Agent Idle Strategy
|Prop Name | aeron.agent.idle.strategy
|---|---|
|Type| String
|Default| `uk.co.real_logic.agrona.concurrent.BackoffIdleStrategy`
Specifies the IdleStrategy interface implementation to be used when Aeron is idle to control how often (CPU intensive) the activity check will be. If set to NULL, it will default to `uk.co.real_logic.agrona.concurrent.BackoffIdleStrategy`.

Supported Values: 
* `uk.co.real_logic.agrona.concurrent.BackoffIdleStrategy`
* `uk.co.real_logic.agrona.concurrent.BusySpinIdleStrategy`
* `uk.co.real_logic.agrona.concurrent.NoOpIdleStrategy`

###Sender Unicast Flow Control Strategy
|Prop Name | aeron.unicast.flow.control.strategy
|---|---|
|Type| String
|Default| `uk.co.real_logic.aeron.driver.UnicastSenderFlowControl`
Specifies the SenderFlowControl interface implementation to be used when determining when the unicast source shall become flow controlled. The default implementation will allow a publisher to continue sending while at least one subscriber has consumed data up to the window length behind the publisher's current position.

###Sender Multicast Flow Control Strategy
| Prop Name | aeron.multicast.flow.control.strategy
|---|---|
|Type| String
|Default| `uk.co.real_logic.aeron.driver.UnicastSenderFlowControl`
Specifies the SenderFlowControl interface implementation to be used when determining when the multicast source shall become flow controlled. The default implementation will allow a publisher to continue sending while at least one subscriber has consumed data up to the window length behind the publisher's current position.

###MTU Length
| Prop Name | aeron.mtu.length
|---|---|
|Type| Integer
|Default| 4096
|Units| Bytes
Maximum Transmission Unit.  Largest unit of data that will actually be sent before fragmentation logic handles splitting up the data. Can't have `SO_RCVBUF` smaller than the MTU.
###Driver Threading Mode
|Prop Name | aeron.threading.mode
|---|---|
|Type| Enum
|Default| `DEDICATED`
Threading model used for the Media Driver

Allowed Values: 
* `DEDICATED` - 3 Threads, one dedicated to each of the agents.
* `SHARED_NETWORK` - 2 Threads; One thread shared for both the Sender and Receiver agents, and one for the DriverConductor. 
* `SHARED` - 1 thread shared by all 3 agents.