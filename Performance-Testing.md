Aeron is designed to provide high-throughput and low-latency message transport from publishers to subscribers. 

A number of tests are provided in the examples module to test both latency and throughput.

## Throughput Testing

Run the media driver:

    java -cp aeron-examples/build/libs/examples.jar -Daeron.mtu.length=16384 -Daeron.socket.so_sndbuf=16384 -Daeron.rcv.initial.window.size=2097152 -Daeron.socket.so_rcvbuf=2097152 -Daeron.rcv.buffer.size=16384 -Daeron.disable.bounds.checks=true uk.co.real_logic.aeron.examples.LowLatencyMediaDriver

Run the Subscriber:

    java -cp aeron-examples/build/libs/examples.jar -Daeron.disable.bounds.checks=true -Daeron.example.frameCountLimit=256 uk.co.real_logic.aeron.examples.RateSubscriber

Run the Publisher:

    java -cp aeron-examples/build/libs/examples.jar -Daeron.example.messageLength=40 -Daeron.example.messages=100000000 -Daeron.disable.bounds.checks=true uk.co.real_logic.aeron.examples.StreamingPublisher


## Latency Testing
