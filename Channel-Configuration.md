# Aeron URI

The Aeron URI has has the following format:

    aeron-uri = "aeron:" media [ "?" param *( "|" param ) ]
    media     = *( "[^?:]" )
    param     = key "=" value
    key       = *( "[^=]" )
    value     = *( "[^|]" )

## UDP

The Aeron URI uses a media value of 'udp' to determine that messages will be sent via the UDP protocol.  To distinguish between Unicast and Multicast, the UdpChannel will look at the specific parameters supplied and infer the appropriate choice.

### UDP Unicast Configuration

TBD, still debating parameter names.

### UDP Multicast Configuration

UDP Multicast has to configuration options:

* 'group' (required) The socket address of the [multicast group](http://en.wikipedia.org/wiki/Multicast_address) used by peers to communicate.  This needs to be a host name, ipV4, or ipV6 address followed by a port number.
* 'interface' (optional) The local network interface used to send and receive multicast messages.  If this is not specified, then the a search will be performed for an appropriate network interface.  This is will be the first non-loopback interface that supports multicast or the loopback interface if none can be found.  The interface address can be followed by a subnet mask that will allow Aeron to search for an interface, based on the specified criteria.

Examples:

Specify multicast group and use default interface search.  This is the simplest possible multicast configuration.

    aeron:udp:group=224.0.1.1:40456

