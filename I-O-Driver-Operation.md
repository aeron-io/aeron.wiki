The __iodriver__ is a separate process that provides a means to demux and provide buffers of data for Aeron to process from various transmission media. It decouples the means of data transmission from protocol processing. There can be many different iodrivers for various media, to take advantage of different optimizations (such as Linux `epoll` and `sendmmsg`/`recvmmsg`). As a separate process, it does very little protocol processing.

The __API/stack__ (or just API) is the Aeron library that interacts with the application and provides the API as well as the bulk of the protocol processing. The iodriver and the API/stack communicate via a set of shared memory buffers. A typical iodriver has 2 threads. 1 for sending data and 1 for receiving data.

Each Term (which is unique to a Session and unique to a Channel) is associated with a buffer. This is purely for data.

For receiving data, the iodriver recvs off a socket and must look up Session ID, Channel ID, and Term ID and send that data to a specific buffer.

For sending data, the buffer contains data to be sent to a given socket or communication endpoint. Thus the iodriver picks up the data and just sends it as there is an easy/direct association between buffer and socket or communication endpoint.

There are two control buffers between the API/stack and the iodriver. One is for the API/stack to send control Frames and instructions to the iodriver. The other is for received control Frames and notifications to the iodriver.

This means that at any one time, the number of shared memory buffers is:
- 1 per Term ID for recv (incoming data)
- 1 per Term ID for send (outgoing data)
- 1 per iodriver for control (incoming to API/stack)
- 1 per iodriver for control (outgoing from API/stack)

__How do send buffers get created?__  
The API creates a new buffer for a new Term ID. This is irregardless of old Session and Channel or new Session and Channel. Then the API

- How do recv buffers get created?  
The application explicitly desires data on a given Channel ID. At this point, it does not know about what sources (Session IDs) and Terms will appear. But it does know 

The iodriver needs to know of a new Term ID. This is part of the lookup on frame reception. A new Term (whether on an old Session and Channel or new Session and Channel) creates a new recv buffer for that Term.

When a new send or recv buffer is created, a control message for iodriver <—> API/stack must be sent to let the other side know of the new channel and act appropriately. This implies Aeron needs a send control buffer and a recv control buffer (2 buffers).
