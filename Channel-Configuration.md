# Aeron URI

The Aeron URI has has the following format:

    aeron-uri = "aeron:" media [ "?" param *( "|" param ) ]
    media     = *( "[^?:]" )
    param     = key "=" value
    key       = *( "[^=]" )
    value     = *( "[^|]" )

## UDP

The Aeron URI uses a media value of 'udp' to determine that messages will be sent via the UDP protocol.  To distinguish between Unicast and Multicast, the UdpChannel will look at the specific parameters supplied and infer the appropriate choice.

Many of the values options are network addresses, in this case they can take for the form of a host name, IPv4 or IPv6 address enclosed in square brackets.

### Unicast Configuration

The current configuration for unicast is not completely set in stone.  The names of the current configuration keys is not ideal and we still debating the appropriate names to use.  However the options below will work and will continue to be supported even if new key names are added - or will go through a period of deprecation.  There are two configuration options for unicast.

* **remote** (required) The socket address where messages will be received.  For a publication this will be the address where messages will be sent, for a subscription it will be the host/port that it will listen to for messages. 
* **local** (optional) The socket address that publication will bind to when sending messages to the 'remote' address.  If not specified, it will use `0.0.0.0` for IPv4 and `::` for IPv6 and will use an ephemeral port.

Examples.

Specify both local and remote hosts:

    aeron:udp?local=127.0.0.1|remote=192.168.0.1:40456

Default to any local address:

    aeron:udp?remote=192.168.0.1:40456

Use host names instead of addresses:

    aeron:udp?local=localhost|remote=localhost:40456

Or use IPv6:

    aeron:udp?local=[::1]|remote=[::1]:12345********

### Multicast Configuration

UDP Multicast has two configuration options:

* **group** (required) The socket address of the [multicast group](http://en.wikipedia.org/wiki/Multicast_address) used by peers to communicate.  This needs to be a host name, IPv4, or IPv6 address followed by a port number.
* **interface** (optional) The local network interface used to send and receive multicast messages.  If this is not specified, then the a search will be performed for an appropriate network interface.  This is will be the first non-loopback interface that supports multicast or the loopback interface if none can be found.  The interface address can be followed by a subnet mask that will allow Aeron to search for an interface, based on the specified criteria.

Examples:

Specify multicast group and use default interface search.  This is the simplest possible multicast configuration.

    aeron:udp?group=224.0.1.1:40456

It is also possible to specify an IPv6 address, but the IPv6 address portion needs to placed inside square brackets `[]`.

    aeron:udp?group=[ff02::1]:40456

To specify which interface to use, add the interface parameter.  It will find the interface with that matches whose bound address matches the one specified.  For an interface config, such as the following:

    en0: flags=8863<UP,BROADCAST,SMART,RUNNING,SIMPLEX,MULTICAST> mtu 1500
        ether 04:0c:ce:e3:c8:c0 
        inet6 fe80::60c:ceff:fee3:c8c0%en0 prefixlen 64 scopeid 0x4 
        inet 192.168.1.4 netmask 0xffffff00 broadcast 192.168.1.255
        nd6 options=1<PERFORMNUD>
        media: autoselect
        status: active

Then the following configuration will ensure that the 'en0' interface is used.

    aeron:udp?group=224.0.1.1:40456|interface=192.168.1.4

Or similarly for IPv6.

    aeron:udp?group=[ff02::1]:40456|interface=[fe80::60c:ceff:fee3:c8c0]

However, having to specify a full ip for the interface can be difficult.  Especially if you want to share the configuration throughout a number of machines in the same network.  Therefore with the interface specification you specify a subnet mask to allow Aeron to search for an appropriate interface.  The following will find an interface on the 192.168.1.x network.  If there are multiple interfaces that match the criteria, the result will be undefined.  The first interface returned from `NetworkInterface.getNetworkInterfaces()` that matches the ip address pattern and supports multicast will be used.  

    aeron:udp?group=224.0.1.1:40456|interface=192.168.1.0/24

Specifically the `/24` means that the first 24 bits of the IP address will be used when comparing against the IP addresses on the interface.  Similarly for IPv6.

    aeron:udp?group=[ff02::1]:40456|interface=[fe80::60c:ceff:fee3]/88

Hostnames can be used instead of ip addresses for both the group and interface parameters.

    aeron:udp?group=all-systems.mcast.net:40456|interface=localhost