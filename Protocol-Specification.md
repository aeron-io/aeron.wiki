## Introduction

The Aeron protocol is aimed at efficient transport operation. This includes, but not limited to, the following:

* Header layout favors sequential processing with minimal backtracking
* Protocol expansion is handled by header chains and less versioning

[TODO]: ramble on about uniqueness of per buffer flow control and visibility on per channel basis.

[TODO]: ramble on about awesomeness of iodriver architecture.

Aeron tries to address the following:
* high performance, low latency communication for unicast and multicast
* reliable multicast operation for modest receiver set size (< 100 receivers)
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

HTTP/2 - Flow Control handling
- http://www.ietf.org/id/draft-ietf-httpbis-http2-09.txt
- https://github.com/http2/http2-spec

    - congestion control
        - RTT
        - perceived rate
        - perceived loss rate
    - ticketing
        - receiver can control rate of reception based on application control
    - monitoring of reception buffer as consequence of feedback

[TODO]:
- use Term ID 0 for main control.
- layout more like HTTP/2 framing where main header has type field? Then have a single lower level batch up multiple frames per transport. Use a single frame per message.

[TODO]:
- reformat layout to have operation in front of layout.

## Terminology

* __Transmission Media__: Generic term used to indicate the media over which the protocol runs. Can be UDP, InfiniBand, shared memory, etc.
* __iodriver__: Driver for read/writing to/from transmission media for Aeron.
* __Session__: A unique invocation of Aeron that identifies a source and all receivers.
* __Session ID__: A unique identifier for a Session.
* __Tuple__: A transmission media needs to have a means of identifying a flow of data. For TCP and UDP, this is the tuple of "source IP, source port, destination IP, and destination port". A tuple is expected to be unique in time, but not across invocations and startup/shutdown. Note, a tuple has a relationship to the Aeron Addressing model.
* __Physical Source__: Source of a Session.
* __Physical Receiver__: Receiver of a Session.
* __Term__ (aka __Channel__): A Session carries sub-sessions within it. These are called Terms or Channels and have an ID associated with them. Each Term is associated with an iodriver send and receive buffer.
* __Term ID__ (aka __Channel ID__): A unique identifier for a Term within a session. Term ID of 0 is reserved for session oriented operations.
* __Sequence Number__: Identifier of a single byte within the Term.
* __Logical Source__: The source state of a Term.
* __Logical Receiver__: The receiver state of a Term.
* __Frame__: The unit of data for Aeron. Measured in bytes. The transmission media may include multiple Frames into a single packet of data for batching.
* __Message__ (aka __APDU__): The unit of data for the application. APDU means APplication Data Unit. A single Message may be fragmented over multiple Frames. Alternatively, a single Message may fit into a single Frame.
* __Fragment__: The unit of data for a fragmented Message that fits into a single Frame.

## Design Concepts

The Aeron protocol is designed to be run directly over many different types of transmission media, including shared memory/IPC, InfiniBand/RDMA, UDP, TCP, Raw IP, HTTP, WebSocket, BLE, etc. This means that the following assumptions are made:

* Transmission Media may be a stream media, such as TCP or RDMA without inherent frame boundaries.

Aeron is a transport protocol and may operate over unreliable media. For this reason, some additional assumptions must be embraced, such as:

* Duplication of packets may occur
* Packets may be lost
* Packets may arrive out of order

## Operation

### General Header Format

Aeron Frames begin with a header. The specifics of the header change, but the general layout is given below.

```
     0                   1                   2                   3
     0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
    +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    |  Vers | Flags |    Type       |        Frame Length           |
    +-------+-+-+-+-+---------------+-------------------------------+
    |                          Session ID                           |
    +---------------------------------------------------------------+
    |                       Depends on Type                        ...
```

* __Version__: (4) Current version is 0.
* __Flags__: (4) Depend on Type.
* __Type__: (8) Indicates the type of header and any format after Session ID.
* __Frame Length__: (16 = max 64KB) Length of Frame. Including header.
* __Session ID__: (32) Session ID.

### Header Types

|  Type | Value  | Description |
|:------|:-------|:------------|
| __HDR_TYPE_DATA__ | 0x00 | __Data__: Data Fragment. |
| __HDR_TYPE_CONN__ | 0x01 | __Connection Management__: Connection management op codes. |
| __HDR_TYPE_NAK__  | 0x02 | __NAK__: Request retransmission. |
| __HDR_TYPE_FCR__  | 0x03 | __Flow Control Response__: Feedback from receiver on window. |
| __HDR_TYPE_EXT__  | 0xFF | __Extension Header__: Used to extend more options as well as extensions (TBD) |

### Connection Management

Connections in Aeron are uni-directional. Bi-directional communication is accomplished by establishing connections in both directions separately.

The connection sequence varies by unicast vs. multicast transmission media. 

* For unicast, the source sends a Connect. The receiver sends back a connect response or an abort. The source must retransmit his connect on an exponential back-off until he gets a response or an abort.
* For multicast, the source sends a connect on an exponential back-off for a specific interval. The receiver sends back a connect response or an abort. A source who sees at least one connect response may send data. However, a receiver may try to join an existing session. In that case, it can send back to the source a connect response at any time. And sources must anticipate that a new receiver will join at any time. An abort will be ignored by the source as long as at least one receiver remains.

#### Connection Management Header

This header holds information pertaining to establishing and aborting sessions.

```
     0                   1                   2                   3
     0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
    +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    |  Vers |OpCode |  Type (=0x01) |       Frame Length (=8)       |
    +-------+-+-+-+-+---------------+-------------------------------+
    |                          Session ID                           |
    +---------------------------------------------------------------+
```

* __Version__: (4) Current version is 0.
* __Op Code__: (4) Connection operation.
* __Type__: (8) __HDR_TYPE_CONN__
* __Frame Length__: (16) Length of Frame is 8 bytes.
* __Session ID__: (32) Session ID.

The following Op Codes are defined.

|  Op Code | Value | Description |
|:---------|:------|:------------|
| 0x1 | OP_CONN | __Connect__: Sent by source to indicate desire to connect. |
| 0x2 | OP_RESP | __Connect Response__: Sent by receiver to indicate desire to accept connect and have source start sending data. |
| 0xF | OP_ABORT | __Abort__: Sent by receivers to indicate no interest in connecting. |

### Data Frame

Aeron uses the Data Header to hold all data. The data may represent a single APDU or a fragment.

Fragmentation & reassembly information is carried in each fragment via the S & E flags and the sequence number. The sequence number is the offset of the fragment in the Term (or Channel). The S bit indicates this fragment starts an application APDU (or Message). The E bit indicates this fragment ends an APDU. For a self-contained APDU, the S and E bits will always be set together.

```
     0                   1                   2                   3
     0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
    +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    |  Vers |S|E|H|R| Type (=0x00)  |   Frame Length (=data + 16)   |
    +-------+-+-+-+-+---------------+-------------------------------+
    |                          Session ID                           |
    +---------------------------------------------------------------+
    |                            Term ID                            |
    +---------------------------------------------------------------+
    |                        Sequence Number                        |
    +---------------------------------------------------------------+
    |                             Data                             ...
   ...                                                              |
    +---------------------------------------------------------------+
```

* __Version__: (4) Current version is 0.
* __Flags__: (4) Depend on Type.
     * __(S)tart Message__: Fragment starts an APDU.
     * __(E)nd Message__: Fragment ends an APDU.
     * __(H)eartbeat Frame__: Frame is a heartbeat and has no Data.
     * __(R)eserved__: Reserved.
* __Type__: (8) __HDR_TYPE_DATA__
* __Frame Length__: (16) Value is length of data + 16.
* __Session ID__: (32) Session ID.
* __Term ID__: (32) Term that message is for.
* __Sequence Number__: (32) Sequence number of first byte of Data within the Term.
* __Data__: (varies) Data Fragment or entire APDU.

### Data Recovery via Retransmit Request

Data recovery in Aeron is negative acknowledgement (NAK) based. It is the receivers responsibility to request retransmission of missed data.

When an Aeron receiver sees missing sequence numbers, it can send a retransmit request (NAK) to the source. The source will send the Frame again. Retransmissions will be rate controlled, however.

Aeron sources may ignore NAKs for a particular sequence number for a time after sending retransmissions.

The NAK Frame can carry multiple ranges of lost sequence numbers. These are expressed as a start and end sequence number. An Aeron source will know how many Frames to retransmit based on these ranges and MUST preserve the Frame boundaries when sending retransmits.

Aeron receivers may not request more than 16 sequence number ranges at any one time. This effectively does limit the amount of requested data frames by an individual receiver. Aeron sources may, and most likely will rate control retransmissions. Either on a per Term or Session basis.

```
     0                   1                   2                   3
     0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
    +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    |  Vers | Num   | Type (=0x02)  |       Frame Length (varies)   |
    +-------+-+-+-+-+---------------+-------------------------------+
    |                          Session ID                           |
    +---------------------------------------------------------------+
    |                            Term ID                            |
    +---------------------------------------------------------------+
    |                    Start Sequence Number [0]                  |
    +---------------------------------------------------------------+
    |                     End Sequence Number [0]                   |
    +---------------------------------------------------------------+
                                   ...
    +---------------------------------------------------------------+
    |                  Start Sequence Number [Num-1]                |
    +---------------------------------------------------------------+
    |                   End Sequence Number [Num-1]                 |
    +---------------------------------------------------------------+
```

* __Version__: (4) Current version is 0.
* __Num NAKs__: (4) Number of NAK ranges in Frame. Max 16.
* __Type__: (8) __HDR_TYPE_NAK__
* __Frame Length__: (16) Varies by Num NAKs.
* __Session ID__: (32) Session ID.
* __Term ID__: (32) Term ID for the Term to request retransmission for.
* __Sequence Number__: (32) Ranges of lost sequence numbers.

### Flow Control

Aeron's Flow Control is used for both flow and congestion control. Flow Control Responses (FCRs) are used to control feedback from receivers to sources. Applications can utilize different strategies to how receivers send FCRs and how the Receiver Window is managed.

Flow control in Aeron is Term specific. When used over UDP or non-rate controlled media, each Term or Session has, in effect, a different QoS.

Aeron sources are dumb in that they only send as much as the receiver will allow on each Term at any one time.

#### Receiver Window

Central to the design of Aeron's flow and congestion control is the receiver message window. This is the number of bytes that a receiver is willing to immediately receive. A value of 0 means no data. A value of 1000 means 1000 bytes. This number does _NOT_ count any retransmissions.

On Aeron source connect, Aeron receivers send initial FCR to set initial window size. A suggested initial window size is 2^16-16 bytes. Enough that fits into a single Data Frame. An application _MAY_ set the initial window to 0 to control when a source may send.

#### Response Header

```
     0                   1                   2                   3
     0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
    +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    |  Vers |  Res  | Type (=0x03)  |     Frame Length (=16)        |
    +-------+-+-+-+-+---------------+-------------------------------+
    |                          Session ID                           |
    +---------------------------------------------------------------+
    |                            Term ID                            |
    +---------------------------------------------------------------+
    |                     High Sequence Number                      |
    +---------------------------------------------------------------+
```

* __Version__: (4) Current version is 0.
* __Flags__: (4) Reserved.
* __Type__: (8) __HDR_TYPE_FCR__
* __Frame Length__: (16) Value is length of data + 16.
* __Session ID__: (32) Session ID.
* __Term ID__: (32) Term that FCR pertains to.
* __Sequence Number__: (32) Sequence number of last byte of data received.

__NOTE__: Congestion control needs to be prototyped and tried. The receiver may elect to implement congestion control and act like a TCP source would. This entails adjusting the window like a TCP source would to be TCP-friendly. Specifically, linear increase and multiplicative decrease.

__TCP-friend Rate Control__: http://tools.ietf.org/html/rfc5348

### Lifetime & Heartbeats

Sessions must be reclaimed after a period of inactivity. Heartbeats are Frames sent with no data, but a previous sequence number. They keep the session alive, but do not contain new data and can leverage the existing duplicate detection logic as they use old sequence numbers.

## Aeron Over UDP

Aeron functions over UDP in one of two modes. The first is Unicast (or point-to-point) mode. The second is Multicast mode. These modes pertain to the uni-directional flow of data. It is quite possible that a combined bi-directional connection could be setup that is mixed mode. Unicast in one direction and Multicast in another.

Aeron over UDP may pack more than 1 Frame into a single datagram as it sees fit and the Frame will fit.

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
