# Introduction

The Aeron protocol is aimed at efficient transport operation. This includes, but not limited to, the following:

* Header layout favors sequential processing with minimal backtracking
* Protocol expansion is handled by header chains and less versioning
* Options are added by header chain presence or absence

## Design Concepts

The Aeron protocol is designed to be run directly over many different types of transmission media, including shared memory/IPC, InfiniBand/RDMA, UDP, TCP, Raw IP, HTTP, WebSocket, etc. This means that the following assumptions are made:

* Transmission Media may be a stream media, such as TCP or RDMA without frame boundaries

### Layering vs. Composition

Aeron is composed of sub-protocols that perform specific processing. These sub-protocols are, hopefully,
designed to be useful as standalone components in other systems.

The composition of Aeron header chains allows these sub-protocol components to be composed in, somewhat, arbitrary order within a single network frame. These sub-protocols do not constitute a layered architecture, however. Layering is not assumed in this model. However, composition is assumed. The difference is subtle, yet powerful. Layering implies a dependent relationship. Composition does not. The sub-protocols are designed, where possible, with minimal dependencies in order to function correctly.

# Terminology

* __Transmission Media__: Generic term used to indicate the media over which the protocol runs. Can be UDP, InfiniBand, IPC, etc.
* __Tuple__: A transmission media needs to have a means of identifying a flow of data. For TCP and UDP, this is the tuple of "source IP, source port, destination IP, and destination port". This is a _tuple_. Note, a tuple has a relationship to the Aeron Addressing model.
* __Term__: (aka Session ID)
* __Physical Source__: (aka Session)
* __Logical Source__: (aka Stream or Channel)
* __Sequence Number__: 
* __Frame__: (aka Packet)
* __Message__: (aka APDU)
* __Fragment__:
* __Fragment Number/ID__:

* Session Level (Physical Source Level)
- incorporates session management
- incorporates connection/disconnection
- sequence number
- request for retransmission

* Framing Level (Logical Source Level)
- incorporates framing (borrow some of that from WS)
- incorporates frag/reassembly

* Flow/Congestion Level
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

# Headers

## Static Header

Want total header length no greater than 8 bytes.

* __Version__: (min 4) - needed for versioning
* __Next Header__: (min 8 - probably 12 or 16) - 2^12 = 4096
* __Flags__: ?
* __Frame Length__: (16? - max 64K?) - needed due to TCP (and IPC) not preserving frame boundaries.
* __Term ID__: (32) - needed to know what session packet/frame is for

```
     0                   1                   2                   3
     0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
    +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    |         Length (16)           |   Type (8)    |   Flags (8)   |
    +-+-------------+---------------+-------------------------------+
    |R|                 Stream Identifier (31)                      |
    +-+-------------------------------------------------------------+
    |                   Frame Payload (0...)                      ...
    +---------------------------------------------------------------+

                               Frame Header
```
## Header Chains

General header layout

* __Flag__: (1? Reserve other 3?) (I)gnore bit
* __Next Header__: (min 8 - prefer 12 or 16)
* __Header Length__: (16?)

## Framing & Channeling

### Header layout

* __Flag__: (can be ignored)
* __Next Header__: set to __NEXT_HDR_FRAME__
* __Header Length__:
* __Channel ID__: (32)
* __Channel Fragment/Message Number/ID__: (64? or 32?) - fragment number

### Fragmentation/Reassembly Header (following Framing Header, but before Data)

Assuming max message size of 2^32 bytes (4GB).

* __Flag__:
* __Next Header__:
* __Header Length__:
* __Start Channel Fragment Number/ID__: (64? or 32?) - serves as an ID used for all fragments
* __Fragment Offset__: (32) - from start of message
* __Message Total Length__: (32)

# Stylistic way of representation for doc

     0                   1                   2                   3
     0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
    +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    |         Length (16)           |   Type (8)    |   Flags (8)   |
    +-+-------------+---------------+-------------------------------+
    |R|                 Stream Identifier (31)                      |
    +-+-------------------------------------------------------------+
    |                   Frame Payload (0...)                      ...
    +---------------------------------------------------------------+

                               Frame Header

The fields of the frame header are defined as:

__Length:__  The length of the frame payload expressed as an unsigned 16-
bit integer.  The 8 octets of the frame header are not included in
this value.

__Type:__ The 8-bit type of the frame.  The frame type determines how
the remainder of the frame header and payload are interpreted.
Implementations MUST ignore unsupported and unrecognized frame
types.
