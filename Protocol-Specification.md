## Introduction

The Aeron protocol is aimed at efficient transport operation. This includes, but not limited to, the following:

* Header layout favors sequential processing with minimal backtracking
* Protocol expansion is handled by header chains and less versioning
* Options are added by header chain presence or absence

[TODO]: ramble on about uniqueness of per buffer flow control and visibility on per channel basis.

[TODO]: ramble on about awesomeness of iodriver architecture.

[TODO]: page for problems Aeron tries to address
* high performance, low latency communication
* multiple transmission media
* effective channels that can separate QoS
* effective flow control for reliable multicast
* receiver application paced flow control
* easy monitoring of buffering

[TODO]: design with TCP multipath in mind?
- http://tools.ietf.org/html/rfc6824.html
- http://tools.ietf.org/html/rfc6356  (congestion control for coupled multipath) 

[TODO]: check WebSocket framing closer
- https://tools.ietf.org/html/rfc6455

[TODO]:
- use Term ID 0 for main control.
- layout more like HTTP/2 framing where main header has type field? Then have a single lower level batch up multiple frames per transport. Use a single frame per message.

[TODO]:
- reformat layout to have operation in front of layout.

## Terminology

* __Transmission Media__: Generic term used to indicate the media over which the protocol runs. Can be UDP, InfiniBand, SHM, etc.
* __iodriver__: Driver for read/writing to/from transmission media for Aeron.
* __Session__: A unique invocation of Aeron that identifies a source and all receivers.
* __Session ID__: A unique identifier for a Session.
* __Tuple__: A transmission media needs to have a means of identifying a flow of data. For TCP and UDP, this is the tuple of "source IP, source port, destination IP, and destination port". A tuple is expected to be unique in time, but not across invocations and startup/shutdown. Note, a tuple has a relationship to the Aeron Addressing model.
* __Physical Source__: Source of a Session.
* __Physical Receiver__: Receiver of a Session.
* __Term__ (aka __Channel__): A Session carries sub-sessions within it. These are called Terms or Channels and have an ID associated with them. Each Term is associated with an iodriver send and receive buffer.
* __Term ID__ (aka __Channel ID__): A unique identifier for a Term within a session.
* __Sequence Number__: Identifier of a single byte within the Term.
* __Logical Source__: The source state of a Term.
* __Logical Receiver__: The receiver state of a Term.
* __Frame__ (aka __Packet__): The unit of data for the transmission media. Measured in bytes. Also defines MTU (Maximum Transmission Unit) or the largest that a single Frame may be in bytes.
* __Message__ (aka __APDU__): The unit of data for the application. APDU means APplication Data Unit. Multiple messages may fit into a single Frame. Or a single message may be fragmented over multiple Frames.
* __Fragment__: The unit of data for a Term. A single Message may coincide with a single Fragment. A single large Message may be fragmented into multiple Fragments.

## Design Concepts

The Aeron protocol is designed to be run directly over many different types of transmission media, including shared memory/IPC, InfiniBand/RDMA, UDP, TCP, Raw IP, HTTP, WebSocket, BLE, etc. This means that the following assumptions are made:

* Transmission Media may be a stream media, such as TCP or RDMA without frame boundaries.

### Layering vs. Composition

Aeron uses chains of headers to sub-divide functionality and provide options, etc.

The composition of Aeron header chains allows components to be composed in, somewhat, arbitrary order within a single network frame. These components do not constitute a layered architecture, however. Layering is not assumed in this model. However, composition is assumed. The difference is subtle, yet powerful. Layering implies a dependent relationship. Composition does not. The components are designed, where possible, with minimal dependencies in order to function independently and correctly in isolation.

### Sub-Protocols

* Session Protocol
    - session management
    - connection management

* Channel Protocol
    - framing
    - fragmentation/reassembly
    - sequence number
    - request for retransmission (NAK)
    - duplicate detection/elimination

* Flow/Congestion Protocol (out of date)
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

The session header starts out the frame. It includes the version information, Session ID, etc.

NOTE: Want total header length to fall on nice 64-bit boundaries. 8 or 16 bytes

```
     0                   1                   2                   3
     0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
    +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    |  Vers |  Res  |  Next Header  |        Frame Length           |
    +-------+-+-+-+-+---------------+-------------------------------+
    |                          Session ID                           |
    +-+-------------------------------------------------------------+
```

* __Version__: (4) - needed for versioning. Current version is 0.
* __Flags__: (4)
    * __Reserved__: TBD
* __Next Header__: (8) - if run out, then use ext header on next header or bump version
* __Frame Length__: (16 = max 64KB) - needed due to TCP (and IPC) not preserving frame boundaries.
* __Session ID__: (32) - needed to know what session packet/frame is for

### Header Chains

Chains of headers are used to add more information as well as add data to a message. The way that headers are composed is via the Next Header field, starting with the Session Header. The valid Next Header values are given in the table below.

|  Next Header | Value  | Description |  
|:-------------|:-------|:------------|
| __NEXT_HDR_DATA__ | 0x00 | __Data__: Data Fragment. |
| __NEXT_HDR_CONN__ | 0x01 | __Connection Management__: Connection management op codes. |
| __NEXT_HDR_NAK__  | 0x02 | __NAK__: Request retransmission. |
| __NEXT_HDR_EXT__  | 0xFE | __Extension Header__: Used to extend more next header options |
| __NEXT_HDR_NONE__ | 0xFF | __None__: No next header. End of header chain after this header. |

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

* __Flags__: Flags start out the header. Most flags are reserved for use by the header.
     * __(I)gnore__: If header not known, can ignore and skip over.
* __Next Header__: (8) Type of header after this one.
* __Header Length__: (16) Length of this header.

### Data Header

This header holds information for a fragment of data as well as the data itself. A single Frame may have multiple Data Headers and thus multiple fragments (or messages) of data in the frame.

```
     0                   1                   2                   3
     0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
    +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    |I|S|E| Res     |  Next Header  |      Fragment Length          |
    +-+-------------+---------------+-------------------------------+
    |                            Term ID                            |
    +---------------------------------------------------------------+
    |                        Sequence Number                        |
    +---------------------------------------------------------------+
    |                             Data                             ...
   ...                                                              |
    +---------------------------------------------------------------+
```

* __Flags__: Flags start out the header.
     * __(I)gnore__: If header not known, can ignore and skip over.
     * __(S)tart Message__: Fragment starts an APDU.
     * __(E)nd Message__: Fragment ends an APDU.
* __Next Header__: (8) Type of header after this one.
* __Fragment Length__: (16) Length of this header + length of data.
* __Term ID__: (32) Term that message is for.
* __Sequence Number__: (32) Sequence number of first byte of Data within the Term.
* __Data__: (varies) Data Fragment.

Fragmentation & reassembly information is carried in each fragment via the S & E flags and the sequence number. The sequence number is the offset of the fragment in the Term (or Channel). The S bit indicates this fragment starts an application APDU (or Message). The E bit indicates this fragment ends an APDU. For a self-contained message, the S and E bits will always be set together.

### NAK Header

This header holds information pertaining to NAKs (request for retransmission).

```
     0                   1                   2                   3
     0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
    +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    |I|  Reserved   |  Next Header  |      Header Length            |
    +-+-------------+---------------+-------------------------------+
    |                            Term ID                            |
    +---------------------------------------------------------------+
    |                        Sequence Number                        |
    +---------------------------------------------------------------+
```
* __Flags__: Flags start out the header.
     * __(I)gnore__: If header not known, can ignore and skip over.
* __Next Header__: (8) Type of header after this one.
* __Header Length__: (16) Length of this header.
* __Term ID__: (32) Term ID for the Term to request retransmission for.
* __Sequence Number__: (32) First sequence number to be requested for retransmission.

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

|  Op Code | Value | Description |
|:---------|:------|:------------|
| 0x01 | OP_CONN | __Connect__: Sent by source to indicate desire to connect. |
| 0x02 | OP_RESP | __Connect Response__: Sent by receiver to indicate desire to accept connect and have source start sending data. |
| 0xFF | OP_ABORT | __Abort__: Sent by receivers to indicate no interest in connecting. |

### Flow Control Response Header

This header holds flow control response information sent from receivers back to sources.

     0                   1                   2                   3
     0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
    +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    |I|  Op Code    |  Next Header  |      Header Length            |
    +-+-------------+---------------+-------------------------------+
    |                            Term ID                            |
    +---------------------------------------------------------------+
    |                         Message Window                        |
    +---------------------------------------------------------------+

* __Flags__: Flags start out the header.
     * __(I)gnore__: If header not known, can ignore and skip over.
* __Next Header__: (8) Type of header after this one.
* __Header Length__: (16) Length of this header.
* __Term ID__: (32) Term that pertains to the flow control feedback.
* __Message Window__: (32) Size of the message window that the receiver will allow. See [Receiver Message Window](Protocol-Specification#receiver-message-window).

### Composition

Implications of composition that may not be obvious:

* Headers that contain control information can be piggybacked onto Data frames.
* Multiple Data Headers can be in the same Frame. Thus batching is natural.

## Session Operation

### Connect

Connections in Aeron are uni-directional. Bi-directional communication is accomplished by establishing connections in both directions separately.

[NOTE]: It would be possible to use connectionless request/response with Aeron by using composition of headers.

The connection sequence varies by unicast vs. multicast transmission media. 

* For unicast, the source sends a connect. The receiver sends back a connect response or an abort. The source must retransmit his connect on an exponential back-off until he gets a response or an abort.
* For multicast, the source sends a connect on an exponential back-off for a specific interval. The receiver sends back a connect response or an abort. A source who sees at least one connect response may send data. However, a receiver may try to join an existing session. In that case, it can send back to the source a connect response at any time. And sources must anticipate that a new receiver will join at any time. An abort will be ignored by the source as long as at least one receiver remains.

### Recovery - NAK

Data recovery in Aeron is negative acknowledgement (NAK) based. It is the receivers responsibility to request retransmission of missing data.

When an Aeron receiver sees missing sequence numbers, it can send a retransmit request (NAK) to the source. The source will send the Frame again. Retransmissions will be rate controlled, however.

Aeron sources may ignore NAKs for a particular sequence number for a time after sending retransmissions.

### Lifetime & Heartbeats

Sessions must be reclaimed after a period of inactivity. Heartbeats are Frames sent with no data, but a previous sequence number. They keep the session alive, but do not contain new data and can leverage the existing duplicate detection logic as they use old sequence numbers.

## Flow and Congestion Control Operation

Term ID specific. Allows for mixed QoS in same session.
Backflow needs to include: perceived reception rate, loss rate, and RTT info.
If receiver sees too aggressive source, it can slow it down

HTTP/2 - Flow Control handling  
http://www.ietf.org/id/draft-ietf-httpbis-http2-09.txt  
https://github.com/http2/http2-spec  

### Receiver Message Window

Central to the design of Aeron's flow and congestion control is the receiver message window. This is the number of messages that a receiver is willing to immediately receive. A value of 0 means no messages. A value of 10 means 10 messages. Messages are APDUs, not fragments or frames. And pertain to a specific Term only. This number does _NOT_ count pending retransmissions.

[TODO]:
* need seqnum of highest data to be sent to avoid duplicates when sending.
* Should the size be in bytes?

### Operation

On Aeron source connect, Aeron receivers can send initial FC response to set initial number of messages.

http://tools.ietf.org/html/rfc5348

## Aeron Over UDP

Aeron functions over UDP in one of two modes. The first is Unicast (or point-to-point) mode. The second is Multicast mode. These modes pertain to the uni-directional flow of data. It is quite possible that a combined bi-directional connection could be setup that is mixed mode. Unicast in one direction and Multicast in another.

### Unicast Mode of Operation

Aeron receivers listen on specific interface (IP address) and UDP port. Using INADDR_ANY for the interface is acceptable.

Aeron sources send Aeron connect Frames to specific receiver IP address and UDP port.

Aeron receivers must use `recvfrom()` information to know where to send connect responses.

It is recommended that Aeron receivers use a specific UDP port for each source. And to also use SOCK_DGRAM `connect()` to associate that port with a source. In addition, Aeron sources should also use SOCK_DGRAM `connect()` to associate with a specific receiver IP address and port.

### Multicast Mode of Operation

Aeron receivers listen on specific interface (IP address), specific IP multicast address/group, and destination UDP port.

Aeron sources send Aeron connect Frames to specific IP multicast address and UDP destination port.

Aeron receivers must use `recvfrom()` information to know where to send connect responses.

## Aeron Over InfiniBand

TBD

## Aeron Over SHM (Shared Memory)

TBD
