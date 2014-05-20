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

- 2014-05-20: Added (R)etransmit Flag to Data Frame.
- 2014-05-13: Rename Sequence Number to Term Offset. Change Header Type to avoid 0x0000.
- 2014-04-03: Expanded version field to 8 bits.
- 2014-04-02: Changed Data Header layout to move sequence number field right after frame length. Changed S bit to B bit and reworded sequence number definition.
- 2014-04-01: Reworked general header layout to expand frame length to 32-bits on a 32-bit word boundary. Added Error Header.
- 2014-03-31: Reworked Channel Setup (replacing Channel Announcement). Renamed FCRs to Status Messages.
- 2014-03-18: Reworked Connection Management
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
* __Term Offset__: Identifier of a single byte within the Term. Always start at 0. This is the number of the byte within a given term starting from the beginning.
* __Frame__: The unit of data for Aeron. Measured in bytes. The transmission media may include multiple Frames into a single packet of data for batching.
* __Message__ (aka __APDU__): The unit of data for the application. APDU means APplication Data Unit. A single Message may be fragmented over multiple Frames. Alternatively, a single Message may fit into a single Frame. A message, all of its fragments, must fit into a single Term.
* __Fragment__: The unit of data for a fragmented Message that fits into a single Frame.

## Design Assumptions

The Aeron protocol is designed to be run directly over many different types of transmission media, including shared memory/IPC, InfiniBand/RDMA, UDP, TCP, Raw IP, HTTP, WebSocket, BLE, etc. This means that the following assumptions are made:

* Transmission Media may be a stream media, such as TCP or RDMA without inherent frame boundaries.
* Transmission Media may have only unicast modes of operation.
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
    |    Version    |     Flags     |             Type              |
    +---------------+---------------+-------------------------------+
    |R|                       Frame Length                          |
    +---------------------------------------------------------------+
    |                       Depends on Type                        ...

```

* __Version__: (8) Current version is 0.
* __Flags__: (8) Depend on Type.
* __Type__: (16) Indicates the type of header and any format after Session ID.
* __Frame Length__: (31 = max 2147483648B) Length of Frame. Including header.

### Header Types

|  Type | Value  | Description |
|:------|:-------|:------------|
| __HDR_TYPE_DATA__ | 0x0001 | __Data__: Data Fragment. |
| __HDR_TYPE_NAK__  | 0x0002 | __NAK__: Request retransmission. |
| __HDR_TYPE_SM__   | 0x0003 | __Status Messages__: Feedback from receiver on window and buffer status. |
| __HDR_TYPE_ERR__  | 0x0004 | __Error__: Error. |
| __HDR_TYPE_EXT__  | 0xFFFF | __Extension Header__: Used to extend more options as well as extensions (TBD) |

### Channel Setup

Data flow in Aeron is uni-directional. Bi-directional communication is accomplished by establishing sessions in both directions separately.

The channel setup sequence varies by unicast vs. multicast transmission media and is intimately tied to [Status Messages](Protocol-Specification#status-messages).

* For unicast
    1. Receiver listens on a given unicast endpoint.
    1. Sender sends a 0 length Data Frame (data length is 0) to the Receiver. And waits for a Status Message to be sent back. If no response, the Sender then can retransmit the Data Frame until it gets a Status Message back.
    1. Receiver sees a 0 length Data Frame and sends unicast directly back to Sender with initial buffer status and receiver window.
    1. Sender sees a Status Message and can commence streaming data to receiver honoring receiver window.
    1. __NOTES__: NAKs and SMs are always sent unicast back to Senders.
* For multicast, there is a channel for data and a channel for control (NAKs and SMs). See [UDP Multicast Mode of Operation](Protocol-Specification#multicast-mode-of-operation) for how these channels map onto UDP multicast addresses.
    1. Receiver listens on a given multicast endpoint for data and MAY listen on another for control.
    1. Receiver periodically sends out Status Messages that include receiver windows per channel, and channel ID interest to control channel as mentioned in [Status Messages](Protocol-Specification#status-messages).
    1. Sender listens on control channel endpoint. If Sender sees a Status Message, then checks there is a channel ID of interest that matches. If so, then Sender may send based on receiver window initial value.
    1. To shorten the time to initial send, a Sender MAY send a single 0 length Data Frame to the data channel to elicit Status Messages from Receivers akin to the unicast case. If so, a Receiver can respond by sending a single Status Message to the control channel immediately (if the Sender is not known already).
    1. Receivers who see Data Frames (0 length or not) will start to include Status Messages that include given session IDs for active sources to the control channel.
    1. __NOTES__: NAKs and SMs are always sent to the control channel. Receivers may listen to the control channel and suppress NAK generation. But this is a receiver-by-receiver choice. Senders never need to listen to the data channel.

### Data Frame

Aeron uses the Data Header to hold all data. The data may represent a single APDU or a fragment.

Fragmentation & reassembly information is carried in each fragment via the B & E flags and the sequence number. The sequence number is the offset of the fragment in the Term (and Channel). The B bit indicates this fragment begins an application APDU (or Message). The E bit indicates this fragment ends an APDU. For a self-contained APDU, the B and E bits will always be set together.

```
     0                   1                   2                   3
     0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
    +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    |    Version    |B|E|R|  Flags  |        Type (=0x01)           |
    +---------------+-+-+-----------+-------------------------------+
    |R|                    Frame Length (=data + 24)                |
    +---------------------------------------------------------------+
    |R|                        Term Offset                          |
    +---------------------------------------------------------------+
    |                          Session ID                           |
    +---------------------------------------------------------------+
    |                          Channel ID                           |
    +---------------------------------------------------------------+
    |R|                          Term ID                            |
    +---------------------------------------------------------------+
    |                             Data                             ...
   ...                                                              |
    +---------------------------------------------------------------+

```

* __Version__: (8) Current version is 0.
* __Flags__: (8) Depend on Type.
     * __(B)egin Message__: Fragment begins an APDU.
     * __(E)nd Message__: Fragment ends an APDU.
     * __(R)etransmit__: Frame is a retransmit.
* __Type__: (16) __HDR_TYPE_DATA__
* __Frame Length__: (32) Value is length of data + 24.
* __Term Offset__: (31) Offset of the first byte of the frame header within the Term.
* __Session ID__: (32) Session ID.
* __Channel ID__: (32) Channel that message is for.
* __Term ID__: (31) Term that message is for within the Channel.
* __Data__: (varies) Data Fragment or entire APDU.
* __(R)eserved__: (1) Sequence Number and Term ID both have 1 reserved bit. These are currently unused.

__NOTE__: Multiple sources sending redundant data is supported. Can be as simple as having each use the same Session ID, Channel ID, Term ID, and term offset. Then normal duplicate elimination works. [TCP multipath](http://tools.ietf.org/html/rfc6824.html) capability is very much akin. Thus same mechanism can be used for providing multipath support. This means that applications need to be able to set Session ID, Channel ID, Term ID, and term offset on each send call.

__NOTE__: The R-bits for Term ID and Sequence Number fields are for expansion (currently) and also to adjust the field sizes to 31-bits for efficiency with Java. These bits are to be sent as 0 and will be ignored by current receivers.

__NOTE__: 0 Length Data Frame headers are Data Frames with 0 data bytes. These are to be used for heartbeat messages as well as for initial channel setup.

### Data Recovery via Retransmit Request

Data recovery in Aeron is negative acknowledgement (NAK) based. It is the receivers responsibility to request retransmission of missed data.

__NOTE__: For background on NAK processing dynamics, please see [IETF RFC 5401 - Multicast Negative-Acknowledgment (NACK) Building Blocks](http://tools.ietf.org/html/rfc5401). Aeron will adopt and adapt many of these aspects going forward.

When an Aeron receiver sees missing data, it can send a retransmit request (NAK) to the source. The source will send the Frame again. Retransmissions will be rate controlled, however.

Aeron sources may ignore NAKs for a particular sequence number for a time after sending retransmissions.

The NAK Frame can carry multiple ranges of lost term offsets. These are expressed as a start and end term and term offset. An Aeron source will know how many Frames to retransmit based on these ranges and MUST preserve the Frame boundaries when sending retransmits. But batching may occur by the transmission media.

Aeron receivers may not request more than 16 sequence number ranges at any one time. This effectively does limit the amount of requested data frames by an individual receiver. Aeron sources may, and most likely will rate control retransmissions. Either on a per Term or Session basis.

```
     0                   1                   2                   3
     0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
    +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    |   Version     |  Num  | Flags |          Type (=0x02)         |
    +---------------+-------+-------+-------------------------------+
    |R|                    Frame Length (varies)                    |
    +---------------------------------------------------------------+
    |                          Session ID                           |
    +---------------------------------------------------------------+
    |                          Channel ID                           |
    +---------------------------------------------------------------+
    |R|                      Start Term ID [0]                      |
    +---------------------------------------------------------------+
    |R|                    Start Term Offset [0]                    |
    +---------------------------------------------------------------+
    |R|                       End Term ID [0]                       |
    +---------------------------------------------------------------+
    |R|                     End Term Offset [0]                     |
    +---------------------------------------------------------------+
                                   ...
    +---------------------------------------------------------------+
    |R|                    Start Term ID [Num-1]                    |
    +---------------------------------------------------------------+
    |R|                  Start Term Offset [Num-1]                  |
    +---------------------------------------------------------------+
    |R|                     End Term ID [Num-1]                     |
    +---------------------------------------------------------------+
    |R|                   End Term Offset [Num-1]                   |
    +---------------------------------------------------------------+

```

* __Version__: (8) Current version is 0.
* __Num NAKs__: (4) Number of NAK ranges in Frame. Max 16.
* __Flags__: (4) Reserved.
* __Type__: (16) __HDR_TYPE_NAK__
* __Frame Length__: (32) Varies by Num NAKs.
* __Session ID__: (32) Session for retransmissions.
* __Channel ID__: (32) Channel for retransmissions.
* __Start/End Term ID__: (31) Term ID for the Term to request retransmission for.
* __Start/End Term Offset__: (31) Ranges of lost data.

### Status Messages

Aeron's Status Messages are used for both flow and congestion control. These are used to control feedback from receivers to sources as well as monitoring and status indicators. Applications can utilize different strategies to how receivers send SMs and how the Receiver Window is managed.

Flow control in Aeron is Term specific. When used over UDP or non-rate controlled media, each Term or Session has, in effect, a different QoS.

Aeron sources are dumb in that they only send as much as the receiver will allow on each Term at any one time.

#### Receiver Window

Central to the design of Aeron's flow and congestion control is the receiver message window. This is the number of bytes that a receiver is willing to immediately receive. A value of 0 means no data. A value of 1000 means 1000 bytes. This number does _NOT_ count any retransmissions. This window is essentially the same flow control window used in TCP and can be managed in the same manner.

On Aeron source connect, Aeron receivers send initial SMs to set initial window size. A suggested initial window size is 2^16-16 bytes. Enough that fits into a single Data Frame. An application _MAY_ set the initial window to 0 to control when a source may send.

#### Status Message Header

```
     0                   1                   2                   3
     0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
    +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    |   Version     |     Flags     |          Type (=0x03)         |
    +---------------+---------------+-------------------------------+
    |R|                 Frame Length (=28 + data)                   |
    +---------------------------------------------------------------+
    |                          Session ID                           |
    +---------------------------------------------------------------+
    |                          Channel ID                           |
    +---------------------------------------------------------------+
    |R|                          Term ID                            |
    +---------------------------------------------------------------+
    |R|                High Contiguous Term Offset                  |
    +---------------------------------------------------------------+
    |                        Receiver Window                        |
    +---------------------------------------------------------------+
    |                  Application Specific Feedback               ...
   ...                                                              |
    +---------------------------------------------------------------+

```

* __Version__: (8) Current version is 0.
* __Flags__: (8) Reserved.
* __Type__: (16) __HDR_TYPE_SM__
* __Frame Length__: (32) Value is 28 + length of application specific data
* __Session ID__: (32) Session for response.
* __Channel ID__: (32) Channel for response.
* __Term ID__: (31) Term that SM pertains to.
* __Term Offset__: (31) Term Offset of last byte of contiguous data received.
* __Receiver Window__: (32) Reciever advertised window.
* __Application Specific Feedback__: (Varies) Application feedback piggybacked with response. Not interpreted by Aeron.

__NOTE__: For multicast operation, receivers periodically send Status Messages with Session ID and Term ID set to 0 and High Contiguous Sequence Number to 0 to indicate a channel ID that it is interested in, but has no known senders. These SMs stop once periodic SMs are being sent for known Session IDs as the channel ID is active by at least one source on the given data channel and control channel.

__NOTE__: Congestion control needs to be prototyped and tried. The receiver may elect to implement congestion control and act like a TCP source would. This entails adjusting the window like a TCP source would to be TCP-friendly. Specifically, linear increase and multiplicative decrease. However, when an SM is sent is going to be adjustable and will require some tuning. It could be time based and periodic, and/or it could be event based (like sending one right after a loss), and/or could be flow rate based. Or it could be totally different. But the mechanism is to send out SMs as a means to tell a source what it can send. An advantage of this scheme is that the SMs could be sent out as monitoring info to other parties as well.

__TCP-friend Rate Control__: http://tools.ietf.org/html/rfc5348  
__Multipath TCP Congestion Control__: http://tools.ietf.org/html/rfc6356  

__WARNING__: Applications may piggyback feedback to sources on SMs for application rate controls or other means. This data is unreliable. It will not be retransmitted if lost.

### Error Header

Aeron uses a generic error handling method similar to ICMP errors like Destination Unreachable, etc. The first set of bytes from the offending frame is included in the error message.

```
     0                   1                   2                   3
     0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
    +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    |   Version     |   Error Code  |         Type (=0x04)          |
    +---------------+---------------+-------------------------------+
    |R|                 Frame Length (varies)                       |
    +---------------------------------------------------------------+
    |R|             Frame Length of Offending Header (varies)       | 
    +---------------------------------------------------------------+
    |                      Offending Header                        ...
    +---------------------------------------------------------------+
   ...                                                              |
    +---------------------------------------------------------------+
    |                         Error String                         ...
    +---------------------------------------------------------------+
   ...                                                              |
    +---------------------------------------------------------------+

```

* __Version__: (8) Current version is 0.
* __Error Code__: (8) Type of Error. May be specific to the Offending Header contents.
* __Type__: (16) __HDR_TYPE_ERR__
* __Frame Length__: (32) Value varies based on length of Offending Header, length of Error String, and length of Error Header itself.
* __Frame Length of Offending Header__: (32) Length of the Offending Header
* __Offending Header__: (Varies) Frame Header that generated error. Does not include any Data.
* __Error String__: (Optional, Varies) Human reabable string for error. Length determined by Frame
Length - Frame Length of Offending Header - Error Header length.

### Lifetime & Heartbeats

Sessions must be reclaimed after a period of inactivity. Heartbeats are Frames sent with no data, but a previous sequence number. They keep the session alive, but do not contain new data and can leverage the existing duplicate detection logic as they use old sequence numbers.

## Analysis

### Network Utilization

Assume ignoring Ethernet. IP = 20 bytes, UDP = 8 bytes, Aeron = 24 bytes (Data Frame)

* Payload of 256 bytes + 52 bytes overhead = 83.1% efficiency
* Payload of 1024 bytes + 52 bytes overhead = 95.2% efficiency

### Epochs

31-bit unsigned (32-bit signed) data space exhausts every 2 seconds at 1 GBps (8 Gbps) when at a constant rate. Thus Term IDs tick every 2 seconds. With that rate, 31-bit unsigned (32-bit signed) Term ID space is exhausted at the rate of 2386092.9 hours or 272 years.

## Aeron Over UDP

Aeron functions over UDP in one of two modes. The first is Unicast (or point-to-point) mode. The second is Multicast mode. These modes pertain to the uni-directional flow of data. It is quite possible that a combined bi-directional connection could be setup that is mixed mode. Unicast in one direction and Multicast in another.

Aeron over UDP may pack more than 1 Frame into a single datagram as it sees fit and the Frame will fit.

### Unicast Mode of Operation

Aeron receivers listen on specific interface (IP address) and UDP port. Using INADDR_ANY for the interface is acceptable.

Aeron sources send Aeron connect Frames to specific receiver IP address and UDP port.

Aeron receivers must use `recvfrom()` information to know where to send connect responses.

It is recommended that Aeron receivers use a specific UDP port for each source. And to also use SOCK_DGRAM `connect()` to associate that port with a source. In addition, Aeron sources should also use SOCK_DGRAM `connect()` to associate with a specific receiver IP address and port.

### Multicast Mode of Operation

Aeron senders and receivers listen on specific interface (IP address), specific IP multicast address/group, and destination UDP port for the data channel. In addition, Aeron senders and receivers must utilize a control channel for sending and receiving Status Messages and NAKs. By convention, data channels use odd IP multicast addresses and control channels use the next even multicast address. For example, data on 224.10.9.7 and control on 224.10.9.8.

## Aeron Over InfiniBand

TBD

## Aeron Over SHM (Shared Memory)

TBD