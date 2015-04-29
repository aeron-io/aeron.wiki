
#Configuration Options

##Common Context Options

###Aeron Base Directory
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
Used to set the maximum length buffer that is created when a subscriber connects to a publication.  The term buffer size is dictated by the publication, but if it exceeds that of the locally set TERM_BUFFER_MAX_LENGTH on subscribers MediaDriver, the subscriber will fail to connect to the publication. (Driver log and error to receiver app)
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
Window size in bytes that the publication can be ahead of the current flow control strategies last consumed message.
###Subscription Term Window Length
|Prop Name | aeron.subscription.term.window.length
|---|---|
|Type| Integer
|Units| Bytes
|Default| 0 (Need clarification)
Window size in bytes that the subscription can be behind the current publications buffer position or the MediaDriver’s receiver buffer position.
###Client Liveness Timeout
|Prop Name | aeron.client.liveness.timeout
|---|---|
|Type| Long
|Units| Nanoseconds
|Default| 5000000000 (5 seconds)
Duration the driver will wait without hearing a keepalive before timing out a locally connected client 
###Connection Liveness Timeout
|Prop Name | aeron.connection.liveness.timeout
|---|---|
|Type| Long
|Units| Nanoseconds
|Default| 10000000000 (10 seconds)
Duration the driver will wait without hearing a keepalive from a remote MediaDriver before timing out the connection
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
|Prop Name | aeron.sender.unicast.flow.control.strategy
|---|---|
|Type| String
|Default| `uk.co.real_logic.aeron.driver.UnicastSenderFlowControl`
Specifies the SenderFlowControl interface implementation to be used when determining when the unicast source shall become flow controlled. The default implementation will allow a publisher to continue sending while atleast one subscriber has consumed data up to the window length behind the publishers current position.

###Sender Multicast Flow Control Strategy
| Prop Name | aeron.sender.multicast.flow.control.strategy
|---|---|
|Type| String
|Default| `uk.co.real_logic.aeron.driver.UnicastSenderFlowControl`
Specifies the SenderFlowControl interface implementation to be used when determining when the multicast source shall become flow controlled. The default implementation will allow a publisher to continue sending while atleast one subscriber has consumed data up to the window length behind the publishers current position.

###MTU Length
| Prop Name | aeron.mtu.length
|---|---|
|Type| Integer
|Default| 4096
|Units| Bytes
Maximum Transmission Unit.  Largest unit of data that will actually be sent before fragmentation logic handles splitting up the data. Cant have `SO_RCVBUF` smaller than the MTU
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
