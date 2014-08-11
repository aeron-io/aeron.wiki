# Flow Control



# Congestion Control

__NOTE__: Congestion control needs to be prototyped and tried. The receiver may elect to implement congestion control and act like a TCP source would. This entails adjusting the window like a TCP source would to be TCP-friendly. Specifically, linear increase and multiplicative decrease. However, when an SM is sent is going to be adjustable and will require some tuning. It could be time based and periodic, and/or it could be event based (like sending one right after a loss), and/or could be flow rate based. Or it could be totally different. But the mechanism is to send out SMs as a means to tell a source what it can send. An advantage of this scheme is that the SMs could be sent out as monitoring info to other parties as well.

__TCP-friend Rate Control__: http://tools.ietf.org/html/rfc5348  
__Multipath TCP Congestion Control__: http://tools.ietf.org/html/rfc6356  

