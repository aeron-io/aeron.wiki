## Introduction

Aeron tries to address the following:
* high performance, low latency communication for unicast and multicast
* reliable multicast operation for modest receiver set size (< 100 receivers)
* multiple transmission media support (UDP, InfiniBand, Shared Memory, TCP, etc.)
* multiple channels that can provide different QoS
* effective flow control for reliable multicast
* receiver application paced flow control on a per channel basis
* easy monitoring of buffering on a per channel basis
* flow control tied to message processing (as opposed to just delivery for processing later)

Aeron is influenced by several other modern protocols. Such as:
- __WebSocket__: https://tools.ietf.org/html/rfc6455
- __HTTP/2.0__: https://github.com/http2/http2-spec

Aeron allows per channel flow control and QoS via receiver control. Receivers provide feedback to the source about sending rate via flow control. Receivers can treat specific channels differently.

## ChangeLog

- 2014-03-17: Rename mediadriver to Media Driver, so formatting is consistent.
- 2014-03-11: Added link to RFC 5401 for NAK processing.
- 2014-03-07: Renamed iodriver to mediadriver.
- 2014-02-24: Made Term ID and Sequence Number 31-bit unsigned (32-bit signed) fields by reserving the most significant bit. Added language for default endian being little. Added app feedback to FCR.
- 2014-02-18: Added Analysis section.
- 2014-02-17: Reworked layout and structure. Reworked Frames and Headers. Broke out Channel from Term.

## Terminology

* __Producer__: This is the client application which emits messages.
* __Sender__: The media driver which transmits the messages produced by the Producer.
* __Receiver__: The media driver in charge of message receipt. These messages are passed onto Consumers.
* __Consumer__: The client application which is passed messages by a receiver.
* __Transmission Media__: Generic term used to indicate the media over which the protocol runs. Can be UDP, InfiniBand, shared memory, etc.
* __Media Driver__: Driver for read/writing to/from transmission media for Aeron.
* __Session__: A unique invocation of Aeron that identifies a source and all receivers.
* __Session ID__: A unique identifier for a Session.
* __Tuple__: A transmission media needs to have a means of identifying a flow of data. For TCP and UDP, this is the tuple of "source IP, source port, destination IP, and destination port". A tuple is expected to be unique in time, but not across invocations and startup/shutdown. Note, a tuple has a relationship to the Aeron Addressing model.
* __Physical Source__: Source of a Session.
* __Physical Receiver__: Receiver of a Session.
* __Channel__: A Session carries sub-sessions within it. Channels are these sub-sessions.
* __Channel ID__: A unique identifier for a Channel. A value of 0 is reserved for session oriented operations.
* __Term__: A period of time within a Channel. Each Term is associated with a Media Driver send and receive buffer.
* __Term ID__: A unique identifier for a Term within a Channel. Starts randomly. Must increase monotonically. Can wrap around. Can not go back to a wrapped value.
* __Sequence Number__: Identifier of a single byte within the Term. Always start at 0. This is the number of the byte within a given term.
* __Logical Source__: The source state of a Term.
* __Logical Receiver__: The receiver state of a Term.
* __Frame__: The unit of data for Aeron. Measured in bytes. The transmission media may include multiple Frames into a single packet of data for batching.
* __Message__ (aka __APDU__): The unit of data for the application. APDU means APplication Data Unit. A single Message may be fragmented over multiple Frames. Alternatively, a single Message may fit into a single Frame. A message, all of its fragments, must fit into a single Term.
* __Fragment__: The unit of data for a fragmented Message that fits into a single Frame.

## Design Assumptions

The Aeron protocol is designed to be run directly over many different types of transmission media, including shared memory/IPC, InfiniBand/RDMA, UDP, TCP, Raw IP, HTTP, WebSocket, BLE, etc. This means that the following assumptions are made:

* Transmission Media may be a stream media, such as TCP or RDMA without inherent frame boundaries.
* Byte ordering of fields of size 16-bits and larger use Little [Endian](http://en.wikipedia.org/wiki/Endianness). This is for pure efficiency on performance sensitive platforms. Sub-byte ordering is not a concern as the byte is treated as the atomic unit.

Aeron is a transport protocol and may operate over unreliable media. For this reason, some additional assumptions must be embraced, such as:

* Duplication of packets may occur
* Packets may be lost
* Packets may arrive out of order

Aeron assumes some operational conditions, such as:

* Low number of Channels/Terms. As each Term is a buffer for the Media Driver, this is assumed to be < 1000.

### Session ID and Term ID Generation

Session IDs and initial Term IDs need to be generated in a pseudo-random manner. Term IDs will progress monotonically after generation, but need to start out randomly.

## Operation

### General Header Format

Aeron Frames begin with a header. The specifics of the header change based on operational type, but the general layout is given below.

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
* For multicast, the source sends a connect on an exponential back-off for a specific interval. The receiver sends back a connect response or a reject. A source who sees at least one non-reject connect response may send data. However, a receiver may try to join an existing session. In that case, it can send back to the source a connect response at any time. And sources must anticipate that a new receiver will join at any time. A reject will be ignored by the source as long as at least one receiver remains active.

#### Connection Management Header

This header holds information pertaining to establishing and rejecting sessions.

```
     0                   1                   2                   3
     0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
    +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    |  Vers |Op Code|  Type (=0x01) |       Frame Length (=8)       |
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
| __OP_CONN__ | 0x1 | __Connect__: Sent by source to indicate desire to connect. |
| __OP_RESP__ | 0x2 | __Connect Response__: Sent by receiver to indicate desire to accept connect and have source start sending data. |
| __OP_REJECT__ | 0xF | __Reject__: Sent by receivers to indicate no interest in connecting. |

### Data Frame

Aeron uses the Data Header to hold all data. The data may represent a single APDU or a fragment.

Fragmentation & reassembly information is carried in each fragment via the S & E flags and the sequence number. The sequence number is the offset of the fragment in the Term (and Channel). The S bit indicates this fragment starts an application APDU (or Message). The E bit indicates this fragment ends an APDU. For a self-contained APDU, the S and E bits will always be set together.

```
     0                   1                   2                   3
     0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
    +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    |  Vers |S|E|H|R| Type (=0x00)  |   Frame Length (=data + 20)   |
    +-------+-+-+-+-+---------------+-------------------------------+
    |                          Session ID                           |
    +---------------------------------------------------------------+
    |                          Channel ID                           |
    +---------------------------------------------------------------+
    |R|                          Term ID                            |
    +---------------------------------------------------------------+
    |R|                      Sequence Number                        |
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
     * __(R)esponse Request__: Flow Control Response requested.
* __Type__: (8) __HDR_TYPE_DATA__
* __Frame Length__: (16) Value is length of data + 20.
* __Session ID__: (32) Session ID.
* __Channel ID__: (32) Channel that message is for.
* __Term ID__: (31) Term that message is for within the Channel.
* __Sequence Number__: (31) Sequence number of first byte of Data within the Term.
* __Data__: (varies) Data Fragment or entire APDU.
* __(R)eserved__: (1) Sequence Number and Term ID both have 1 reserved bit. These are currently unused.

__NOTE__: Multiple sources sending redundant data is supported. Can be as simple as having each use the same Session ID, Channel ID, Term ID, and sequence number. Then normal duplicate elimination works. [TCP multipath](http://tools.ietf.org/html/rfc6824.html) capability is very much akin. Thus same mechanism can be used for providing multipath support. This means that applications need to be able to set Session ID, Channel ID, Term ID, and sequence number on each send call.

__NOTE__: The R-bits for Term ID and Sequence Number fields are for expansion (currently) and also to adjust the field sizes to 31-bits for efficiency with Java. These bits are to be sent as 0 and will be ignored by current receivers.

### Data Recovery via Retransmit Request

Data recovery in Aeron is negative acknowledgement (NAK) based. It is the receivers responsibility to request retransmission of missed data.

__NOTE__: For background on NAK processing dynamics, please see [IETF RFC 5401 - Multicast Negative-Acknowledgment (NACK) Building Blocks](http://tools.ietf.org/html/rfc5401). Aeron will adopt and adapt many of these aspects going forward.

When an Aeron receiver sees missing sequence numbers, it can send a retransmit request (NAK) to the source. The source will send the Frame again. Retransmissions will be rate controlled, however.

Aeron sources may ignore NAKs for a particular sequence number for a time after sending retransmissions.

The NAK Frame can carry multiple ranges of lost sequence numbers. These are expressed as a start and end term and sequence number. An Aeron source will know how many Frames to retransmit based on these ranges and MUST preserve the Frame boundaries when sending retransmits. But batching may occur by the transmission media.

Aeron receivers may not request more than 16 sequence number ranges at any one time. This effectively does limit the amount of requested data frames by an individual receiver. Aeron sources may, and most likely will rate control retransmissions. Either on a per Term or Session basis.

```
     0                   1                   2                   3
     0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
    +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    |  Vers | Num   | Type (=0x02)  |       Frame Length (varies)   |
    +-------+-+-+-+-+---------------+-------------------------------+
    |                          Session ID                           |
    +---------------------------------------------------------------+
    |                          Channel ID                           |
    +---------------------------------------------------------------+
    |R|                      Start Term ID [0]                      |
    +---------------------------------------------------------------+
    |R|                  Start Sequence Number [0]                  |
    +---------------------------------------------------------------+
    |R|                       End Term ID [0]                       |
    +---------------------------------------------------------------+
    |R|                   End Sequence Number [0]                   |
    +---------------------------------------------------------------+
                                   ...
    +---------------------------------------------------------------+
    |R|                    Start Term ID [Num-1]                    |
    +---------------------------------------------------------------+
    |R|                Start Sequence Number [Num-1]                |
    +---------------------------------------------------------------+
    |R|                     End Term ID [Num-1]                     |
    +---------------------------------------------------------------+
    |R|                 End Sequence Number [Num-1]                 |
    +---------------------------------------------------------------+

```

* __Version__: (4) Current version is 0.
* __Num NAKs__: (4) Number of NAK ranges in Frame. Max 16.
* __Type__: (8) __HDR_TYPE_NAK__
* __Frame Length__: (16) Varies by Num NAKs.
* __Session ID__: (32) Session for retransmissions.
* __Channel ID__: (32) Channel for retransmissions.
* __Start/End Term ID__: (31) Term ID for the Term to request retransmission for.
* __Start/End Sequence Number__: (31) Ranges of lost sequence numbers.

### Flow Control

Aeron's Flow Control is used for both flow and congestion control. Flow Control Responses (FCRs) are used to control feedback from receivers to sources. Applications can utilize different strategies to how receivers send FCRs and how the Receiver Window is managed.

Flow control in Aeron is Term specific. When used over UDP or non-rate controlled media, each Term or Session has, in effect, a different QoS.

Aeron sources are dumb in that they only send as much as the receiver will allow on each Term at any one time.

#### Receiver Window

Central to the design of Aeron's flow and congestion control is the receiver message window. This is the number of bytes that a receiver is willing to immediately receive. A value of 0 means no data. A value of 1000 means 1000 bytes. This number does _NOT_ count any retransmissions. This window is essentially the same flow control window used in TCP and can be managed in the same manner.

On Aeron source connect, Aeron receivers send initial FCR to set initial window size. A suggested initial window size is 2^16-16 bytes. Enough that fits into a single Data Frame. An application _MAY_ set the initial window to 0 to control when a source may send.

A sender may mark a Data Frame as requesting an FCR by setting the R flag in the header. A receiver should send back an FCR when it sees this.

#### Flow Control Response Header

```
     0                   1                   2                   3
     0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
    +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    |  Vers |  Res  | Type (=0x03)  |   Frame Length (=24 + data)   |
    +-------+-+-+-+-+---------------+-------------------------------+
    |                          Session ID                           |
    +---------------------------------------------------------------+
    |                          Channel ID                           |
    +---------------------------------------------------------------+
    |R|                          Term ID                            |
    +---------------------------------------------------------------+
    |R|              High Contiguous Sequence Number                |
    +---------------------------------------------------------------+
    |                        Receiver Window                        |
    +---------------------------------------------------------------+
    |                  Application Specific Feedback               ...
   ...                                                              |
    +---------------------------------------------------------------+

```

* __Version__: (4) Current version is 0.
* __Flags__: (4) Reserved.
* __Type__: (8) __HDR_TYPE_FCR__
* __Frame Length__: (16) Value is 24 + length of application specific data
* __Session ID__: (32) Session for response.
* __Channel ID__: (32) Channel for response.
* __Term ID__: (31) Term that FCR pertains to.
* __Sequence Number__: (31) Sequence number of last byte of contiguous data received.
* __Receiver Window__: (32) Reciever advertised window.
* __Application Specific Feedback__: (Varies) Application feedback piggybacked with response. Not interpreted by Aeron.

__NOTE__: Congestion control needs to be prototyped and tried. The receiver may elect to implement congestion control and act like a TCP source would. This entails adjusting the window like a TCP source would to be TCP-friendly. Specifically, linear increase and multiplicative decrease. However, when an FCR is sent is going to be adjustable and will require some tuning. It could be time based and periodic, and/or it could be event based (like sending one right after a loss), and/or could be flow rate based. Or it could be totally different. But the mechanism is to send out FCRs as a means to tell a source what it can send. An advantage of this scheme is that the FCRs could be sent out as monitoring info to other parties as well.

__TCP-friend Rate Control__: http://tools.ietf.org/html/rfc5348  
__Multipath TCP Congestion Control__: http://tools.ietf.org/html/rfc6356  

__WARNING__: Applications may piggyback feedback to sources on FCRs for application rate controls or other means. This data is unreliable. It will not be retransmitted if lost.

### Lifetime & Heartbeats

Sessions must be reclaimed after a period of inactivity. Heartbeats are Frames sent with no data, but a previous sequence number. They keep the session alive, but do not contain new data and can leverage the existing duplicate detection logic as they use old sequence numbers.

## Analysis

### Network Utilization

Assume ignoring Ethernet. IP = 20 bytes, UDP = 8 bytes, Aeron = 20 bytes (Data Frame)

* Payload of 256 bytes + 48 bytes overhead = 84.2% efficiency
* Payload of 1024 bytes + 48 bytes overhead = 95.5% efficiency

### Epochs

31-bit unsigned (32-bit signed) Sequence Number space exhausts every 2 seconds at 1 GBps (8 Gbps) when at a constant rate. Thus Term IDs tick every 2 seconds. With that rate, 31-bit unsigned (32-bit signed) Term ID space is exhausted at the rate of 2386092.9 hours or 272 years.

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