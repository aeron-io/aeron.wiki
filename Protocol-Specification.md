## Introduction

The Aeron protocol is aimed at efficient transport operation. This includes, but not limited to, the following:

* Header layout favors sequential processing with minimal backtracking
* Protocol expansion is handled by header chains and less versioning
* Options are added by header chain presence or absence

[TODO]: ramble on about uniqueness of per buffer flow control and visibility on per channel basis.

## Terminology

[TODO]: add iodriver to terminology

* __Transmission Media__: Generic term used to indicate the media over which the protocol runs. Can be UDP, InfiniBand, SHM, etc.
* __Session__: A unique invocation of Aeron that identifies a source and all receivers.
* __Tuple__: A transmission media needs to have a means of identifying a flow of data. For TCP and UDP, this is the tuple of "source IP, source port, destination IP, and destination port". A tuple is expected to be unique in time, but not across invocations and startup/shutdown. Note, a tuple has a relationship to the Aeron Addressing model.
* __Term__ (aka __Session ID__): An identifier that combined with a tuple provides a unique invocation of a transport session and uniquely identifies a Session across space and within a certain time epoch. This epoch is at least a day and no more than a few months.
* __Physical Source__: Source within a session.
* __Physical Receiver__: Receiver within a session.
* __Sequence Number__: Identifier of a single byte within the session data relative to Term.
* __Channel__ (aka __Stream__): A Session can carry many sub-sessions within it. These are called Channels or Streams and have an ID associated with them.
* __Channel ID__ (aka __Stream ID__): A unique identifier for a channel within a session.
* __Logical Source__: The source state of a channel.
* __Logical Receiver__: The receiver state of a channel.
* __Frame__ (aka __Packet__): The unit of data for the transmission media. Measured in bytes. Also defines MTU (Maximum Transmission Unit) or the largest that a single Frame may be in bytes.
* __Message__ (aka __APDU__): The unit of data for the application. APDU means APplication Data Unit. Multiple messages may fit into a single Frame. Or a single message may be fragmented over multiple Frames.
* __Fragment__: The unit of data for a Channel. A single Message may coincide with a single Fragment. A single large Message may be fragmented into multiple Fragments.
* __Fragment Number__ (aka __Fragment ID__): Each Fragment is given a unique contiguous number or ID in a stream for the same Channel.

## Design Concepts

The Aeron protocol is designed to be run directly over many different types of transmission media, including shared memory/IPC, InfiniBand/RDMA, UDP, TCP, Raw IP, HTTP, WebSocket, BLE, etc. This means that the following assumptions are made:

* Transmission Media may be a stream media, such as TCP or RDMA without frame boundaries.

### Layering vs. Composition

Aeron is composed of sub-protocols that perform specific processing. These sub-protocols are, hopefully,
designed to be useful as standalone components in other systems.

The composition of Aeron header chains allows these sub-protocol components to be composed in, somewhat, arbitrary order within a single network frame. These sub-protocols do not constitute a layered architecture, however. Layering is not assumed in this model. However, composition is assumed. The difference is subtle, yet powerful. Layering implies a dependent relationship. Composition does not. The sub-protocols are designed, where possible, with minimal dependencies in order to function independently and correctly in isolation.

### Sub-Protocols

* Session Protocol
    - session management
    - connection managment
    - sequence number
    - request for retransmission (NAK)
    - duplicate detection/elimination

* Channel Protocol
    - framing
    - fragmentation/reassembly

* Flow/Congestion Protocol
    - incorporates flow/congestion control
        - buffering (flow control)
            - source sends total space (connect only)
            - receiver sends used space + high water mark (periodic)
    - congestion control
        - RTT
        - perceived rate
        - perceived loss rate
    - ticketing
        - receiver can control rate of reception based on application control
    - monitoring of reception buffer as consequence of feedback

## Headers

### Session Header

The session header starts out the frame. It includes the version information, Term ID, Sequence Number for data frames, etc.

NOTE: Want total header length to fall on nice 64-bit boundaries. 8 or 16 bytes

32-bit Sequence Number space is 4 GB in size. At 1 GBps, this is means Term IDs tick every 4 seconds. With a 32-bit Term ID, this means the Term ID space would be exhausted in roughly 544 years.

[TODO]: add more discussion. and make signed 32-bit assumptions. make it easier to have discussion on if 32-bit sequence number is enough. Term ID should be OK.

```
     0                   1                   2                   3
     0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
    +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    |  Vers |I| Res |  Next Header  |        Frame Length           |
    +-------+-+-+-+-+---------------+-------------------------------+
    |                           Term ID                             |
    +-+-------------------------------------------------------------+
    |                        Sequence Number                        |
    +---------------------------------------------------------------+
```

* __Version__: (4) - needed for versioning. Current version is 0.
* __Flags__: (4)
    * __(I)nvalidate Sequence Number__: Indicates control frame vs. data frame. Control frames invalidate _Sequence Number_ field. A control frame is a frame that does _NOT_ contain any data.
    * __Reserved__:
* __Next Header__: (8) - if run out, then use ext header on next header or bump version
* __Frame Length__: (16 = max 64KB) - needed due to TCP (and IPC) not preserving frame boundaries.
* __Term ID__: (32) - needed to know what session packet/frame is for
* __Sequence Number__: (32) - only valid when C bit _NOT_ set
* __TBD__: (32) - we have space to bring up to 16 bytes

### Header Chains

Chains of headers are used to add more information as well as add data to a message. The way that headers are composed is via the Next Header field, starting with the Session Header. The valid Next Header values are given in the table below.

|  Next Header Value  | Description of Next Header |  
|:------------------------|:---------------------------|
| __NEXT_HDR_DATA__ (0x00) | __Data__: Data Fragment. |
| __NEXT_HDR_CHANNEL__ (0x01) | __Channel Info__: Used to indicate channel info for message |
| __NEXT_HDR_FRAG__ (0x02) | __Fragmentation__: Used to indicate fragmentation information for message |
| __NEXT_HDR_NPROTO__ (0x03) | __Next Protocol__: Used to pass information to the app about which protocol to use to decode the next data |
| __NEXT_HDR_EXT__ (0xFE) | __Extension Header__: Used to extend more next header options |
| __NEXT_HDR_NONE__ (0xFF) | __None__: No next header. End of header chain after this header. |

The general header layout is as follows. Specific headers will specify their own formats.

```
     0                   1                   2                   3
     0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
    +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    |I|   Reserved  |  Next Header  |      Header Length            |
    +-+-------------+---------------+-------------------------------+
    |                    Depends on Previous Next Header           ...
    +---------------------------------------------------------------+
```

* __Flags__: Flags start out the header. Most flags are reserved for use by the option.
     * __(I)gnore__: If header not known, can ignore and skip over.
* __Next Header__: (8) Type of header after this one.
* __Header Length__: (16) Length of this header.

### Data Header

This header holds information for the fragment of data. A single Frame may have multiple Data Headers
and thus multiple fragments (or messages) of data.

```
     0                   1                   2                   3
     0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
    +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    |I|   Reserved  |  Next Header  |      Header Length            |
    +-+-------------+---------------+-------------------------------+
    |                             Data                             ...
   ...                                                              |
    +---------------------------------------------------------------+
```

* __Flags__: Flags start out the header.
     * __(I)gnore__: If header not known, can ignore and skip over.
* __Next Header__: (8) Type of header after this one.
* __Header Length__: (16) Length of this header + data.
* __Data__: (varies) Data Fragment.

### Channel Header

This header holds channel information for the message. Must appear before data.
```
     0                   1                   2                   3
     0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
    +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    |I|   Reserved  |  Next Header  |      Header Length            |
    +-+-------------+---------------+-------------------------------+
    |                           Channel ID                          |
    +---------------------------------------------------------------+
    |                        Fragment Number                        |
    +---------------------------------------------------------------+
```

* __Flags__: Flags start out the header.
     * __(I)gnore__: If header not known, can ignore and skip over.
* __Next Header__: (8) Type of header after this one.
* __Header Length__: (16) Length of this header.
* __Channel ID__: (32) ID of channel for message
* __Fragment Number/ID__: (32) Fragment number of message.

### Fragmentation/Reassembly Header

This header provides fragmentation information for reassembly. A message that is not fragmented does not include this header. This header must follow the Channel Header, but before Data. This header assumes a max message size of 2^32 bytes (4GB).

     0                   1                   2                   3
     0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
    +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    |I|   Reserved  |  Next Header  |      Header Length            |
    +-+-------------+---------------+-------------------------------+
    |                      Start Fragment Number                    |
    +---------------------------------------------------------------+
    |                        Fragment Offset                        |
    +---------------------------------------------------------------+
    |                    Message Total Length                       |
    +---------------------------------------------------------------+

* __Flags__: Flags start out the header.
     * __(I)gnore__: If header not known, can ignore and skip over.
* __Next Header__: (8) Type of header after this one.
* __Header Length__: (16) Length of this header.
* __Start Fragment Number/ID__: (32) Serves as an ID used for all fragments of message
* __Fragment Offset__: (32) Offset rom start of message of this fragment
* __Message Total Length__: (32) Total length of message

[TODO]: consider using sequence number and term ID for start fragment number.

### Next Protocol Header

This header holds information for the next protocol above Aeron and should be passed to the application. Must appear before Data.

     0                   1                   2                   3
     0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
    +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    |I|   Reserved  |  Next Header  |      Header Length            |
    +-+-------------+---------------+-------------------------------+
    |                     Next Protocol Information                 |
    +---------------------------------------------------------------+

* __Flags__: Flags start out the header.
     * __(I)gnore__: If header not known, can ignore and skip over.
* __Next Header__: (8) Type of header after this one.
* __Header Length__: (16) Length of this header.
* __Next Protocol Information__: (32) Information for the next protocol to be passed to the app. This is opaque to Aeron.

### Connection Management Header

This header holds information pertaining to establishing and aborting sessions.

     0                   1                   2                   3
     0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
    +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    |I|  Op Code    |  Next Header  |      Header Length            |
    +-+-------------+---------------+-------------------------------+

* __Flags__: Flags start out the header.
     * __(I)gnore__: If header not known, can ignore and skip over.
* __Next Header__: (8) Type of header after this one.
* __Header Length__: (16) Length of this header.
* __Op Code__: (7) Operational Code for the connection.

The following Op Codes are defined.

|  Op Code | Description |
|:---------|:------------|
| 0x01 | __Connect__: Sent by source to indicate desire to connect. |
| 0x02 | __Connect Response__: Sent by receiver to indicate desire to accept connect and have source start sending data. |
| 0xFF | __Abort__: Sent by receivers to indicate no interest in connecting. |

### NAK/Retransmission Header

This header holds information pertaining to NAK and retransmissions

     0                   1                   2                   3
     0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
    +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    |I|  Op Code    |  Next Header  |      Header Length            |
    +-+-------------+---------------+-------------------------------+

* __Flags__: Flags start out the header.
     * __(I)gnore__: If header not known, can ignore and skip over.
* __Next Header__: (8) Type of header after this one.
* __Header Length__: (16) Length of this header.
* __Op Code__: (7) Operational Code for the operation.

The following Op Codes are defined.

|  Op Code | Description |
|:---------|:------------|
| 0x01 | __Nak__: Marks Frame as being a retransmit request (NAK) for a specific sequence number. |
| 0x02 | __Retransmit__: Marks Frame as being a retransmission of a Frame. |

### Composition

Implications of composition that may not be obvious:

* If a session header uses NEXT_HDR_DATA directly after, then this message is _NOT_ destined for any Channel (there is no NEXT_HDR_CHANNEL in the Frame), but can be delivered without a channel. But can be ordered based on sequence number.
* Sequence Number being in the Session Header means that a total order across Channels can be obtained/enforced if needed.
* Headers that contain control information can be piggybacked onto Data frames.
* Multiple Data Headers can be in the same Frame. Thus batching is natural.

## Session Operation

### Connect

Connections in Aeron are uni-directional. Bi-directional communication is accomplished by establishing connections in both directions separately.

[NOTE]: It would be possible to use connectionless request/response with Aeron by using composition of headers.

The connection sequence varies by unicast vs. multicast transmission media. 

* For unicast, the source sends a connect. The receiver sends back a connect response or an abort. The source must retransmit his connect on an exponential back-off until he gets a response.
* For multicast, the source sends a connect on an exponential back-off for a specific interval. The receiver sends back a connect response or an abort. A source who sees at least one connect response may send data. However, a receiver may try to join an existing session. In that case, it can send back to the source a connect response at any time. And sources must anticipate that a new receiver will join at any time. An abort will be ignored by the source as long as at least one receiver remains.

### Recovery - NAK

Data recovery in Aeron is negative acknowledgement (NAK) based. It is the receivers responsibility to request retransmission of missing data.

When an Aeron receiver sees missing sequence numbers, it can send a retransmit request (NAK) to the source. The source will send the Frame again. This will be rate controlled, however.

### Lifetime & Heartbeats

Sessions must be reclaimed after a period of inactivity. Heartbeats are Frames sent with no data, but a previous sequence number. They keep the session alive, but do not contain new data and can leverage the existing duplicate detection logic as they use old sequence numbers.

## Flow/Congestion Control Operation

TBD

## Aeron Over UDP

Aeron functions over UDP in one of two modes. The first is Unicast (or point-to-point) mode. The second is Multicast mode. These modes pertain to the uni-directional flow of data. It is quite possible that a combined bi-directional connection could be setup that is mixed mode. Unicast in one direction and Multicast in another.

### Unicast Mode of Operation

Aeron receivers listen on specific interface (IP address) and UDP port. Using INADDR_ANY for the interface is acceptable.

Aeron sources send Aeron connect Frames to specific receiver IP address and UDP port.

Aeron receivers must use `recvfrom()` information to know where to send connect responses.

It is recommended that Aeron receivers use a specific UDP port for each source. And to also use SOCK_DGRAM `connect()` to associate that port with a source. In addition, Aeron sources should also use SOCK_DGRAM `connect()` to associate with a specific receiver IP address and port.

### Multicast Mode of Operation

Aeron receivers listen on 

## Aeron Over InfiniBand

TBD

## Aeron Over SHM (Shared Memory)

TBD
