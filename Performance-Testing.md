Aeron is designed to provide high-throughput and low-latency message transport from publishers to subscribers. 

A number of tests are provided in the examples module to test both latency and throughput.

## Throughput Testing

Adjust Linux socket limits:

    sudo sysctl net.core.rmem_max=2097152

Run the media driver:

    java -cp aeron-examples/build/libs/examples.jar -Daeron.mtu.length=16384 -Daeron.socket.so_sndbuf=16384 -Daeron.rcv.initial.window.size=2097152 -Daeron.socket.so_rcvbuf=2097152 -Daeron.rcv.buffer.size=16384 -Daeron.disable.bounds.checks=true uk.co.real_logic.aeron.examples.LowLatencyMediaDriver

Run the Subscriber:

    java -cp aeron-examples/build/libs/examples.jar -Daeron.disable.bounds.checks=true -Daeron.example.frameCountLimit=256 uk.co.real_logic.aeron.examples.RateSubscriber

Run the Publisher:

    java -cp aeron-examples/build/libs/examples.jar -Daeron.example.messageLength=40 -Daeron.example.messages=500000000 -Daeron.disable.bounds.checks=true uk.co.real_logic.aeron.examples.StreamingPublisher


## Latency Testing

Run the media driver:

    java -cp aeron-examples/build/libs/examples.jar -Daeron.disable.bounds.checks=true uk.co.real_logic.aeron.examples.LowLatencyMediaDriver

Run the Subscriber:

    java -cp aeron-examples/build/libs/examples.jar -Daeron.disable.bounds.checks=true uk.co.real_logic.aeron.examples.Pong

Run the Publisher:

    java -cp aeron-examples/build/libs/examples.jar -Daeron.example.messages=50000 -Daeron.example.messageLength=40 -Daeron.disable.bounds.checks=true uk.co.real_logic.aeron.examples.Ping

## Profiling

 * Java Flight Recorder: `-XX:+UnlockCommercialFeatures -XX:+FlightRecorder`
 * Get the hotspot log: `-XX:+UnlockDiagnosticVMOptions -XX:+TraceClassLoading -XX:+LogCompilation -XX:+PrintAssembly` (see also http://mechanical-sympathy.blogspot.co.uk/2013/06/printing-generated-assembly-code-from.html)

