## Test Tools

Aeron comes with a number of tools for functional and performance testing, located in the [aeron-tools](https://github.com/real-logic/Aeron/tree/master/aeron-tools) source tree.

> **Nota Bene:** The tools are NOT meant to be example applications or in any way an indication of how a real application should be written.  They are test utilities, intended to exercise a wide range of Aeron's feature set.  Real application code should probably not resemble the tools code.

### MediaDriverTool

[`MediaDriverTool`](https://github.com/real-logic/Aeron/blob/master/aeron-tools/src/main/java/uk/co/real_logic/aeron/tools/MediaDriverTool.java) is a more configurable cousin of the much simpler [LowLatencyMediaDriver](https://github.com/real-logic/Aeron/blob/master/aeron-samples/src/main/java/uk/co/real_logic/aeron/samples/LowLatencyMediaDriver.java) sample media driver application.  It allows customization of the media driver's idle strategies, loss simulation, and threading model.

To run `MediaDriverTool` using all default options:

```
$ java -cp aeron-tools/build/libs/tools.jar uk.co.real_logic.aeron.tools.MediaDriverTool
```

The ``-h`` option will display MediaDriverTool's help text:

```
$ java -cp aeron-tools/build/libs/tools.jar uk.co.real_logic.aeron.tools.MediaDriverTool -h
usage: MediaDriverTool [options]
 -a,--shared <arg>         IdleStrategy class for the shared thread.
 -c,--conductor <arg>      IdleStrategy class for the conductor thread.
    --control-loss <arg>   LossGenerator class for dropping incoming
                           control data.
    --data-loss <arg>      LossGenerator class for dropping incoming data.
 -h,--help                 Display help message.
 -n,--network <arg>        IdleStrategy class for the shared network
                           thread.
 -p,--properties <arg>     A properties file containing Aeron options.
 -r,--receiver <arg>       IdleStrategy class for the receiver thread.
 -s,--sender <arg>         IdleStrategy class for the sender thread.

Use this tool to run an Aeron Media driver with configuration in a properties
file. Additionally, the idle strategies for all possible threads can be set
independently via the command line or properties.

The Agrona project provides 3 implementations of IdleStrategy:
uk.co.real_logic.agrona.concurrent.BackoffIdleStrategy
uk.co.real_logic.agrona.concurrent.NoOpIdleStrategy
uk.co.real_logic.agrona.concurrent.BusySpinIdleStrategy
You may also implement your own IdleStrategy and pass its class name.

It is possible to provide input parameters to the BackoffIdleStrategy
through the command line. After specifying the BackoffIdleStrategy class,
add (<long>,<long>,<long>,<long>). For Example:
uk.co.real_logic.agrona.concurrent.BackoffIdleStrategy(1,1,1,1)

Set the default idle strategies for each thread using these properties:
aeron.tools.mediadriver.sender
aeron.tools.mediadriver.receiver
aeron.tools.mediadriver.conductor
aeron.tools.mediadriver.network
areon.tools.mediadriver.shared

Set the loss generator classes for data and control using these properties:
aeron.tools.mediadriver.data.loss
aeron.tools.mediadriver.control.loss
```

### PublisherTool and SubscriberTool

[`PublisherTool`](https://github.com/real-logic/Aeron/blob/master/aeron-tools/src/main/java/uk/co/real_logic/aeron/tools/PublisherTool.java) and [`SubscriberTool`](https://github.com/real-logic/Aeron/blob/master/aeron-tools/src/main/java/uk/co/real_logic/aeron/tools/SubscriberTool.java) are a pair of utility test applications that, when used together, can exercise most of the ways Aeron might be used in a real production environment.  They can also be used to exercise Aeron in very silly ways that bear no resemblance at all to a typical production environment.  This can be useful for testing the corner cases which inevitably arise when a typical production environment decides (or is induced, by cosmic rays, etc.) to act very silly.

`PublisherTool` and `SubscriberTool`, like all Aeron applications, require at least one running media driver to operate.  You can use either a standalone media driver application, like `MediaDriverTool` above, or, optionally, `PublisherTool` and `SubscriberTool` have the ability to spawn and use their own embedded media driver if the `--driver=embedded` command-line option is specified.

By default, `SubscriberTool` will subscribe to the Aeron channel `udp://localhost:31111#1` (unicast UDP, port 31111, stream ID 1), and `PublisherTool` will publish to it as fast as it can using 32-byte verifiable messages. A verifiable message is a specially formatted message that contains a header to identify it as such, some random bytes, and a checksum to verify message integrity and correct delivery order at the subscriber.  `PublisherTool` can also send plain, non-verifiable messages with either random data or even with data read from `stdin` or a file.

To run SubscriberTool with all default options:

```
$ java -cp aeron-tools/build/libs/tools.jar uk.co.real_logic.aeron.tools.SubscriberTool
```

To run PublisherTool with all default options:

```
$ java -cp aeron-tools/build/libs/tools.jar uk.co.real_logic.aeron.tools.PublisherTool
```

The tools support many powerful options to control the size of messages sent, the rate at which they are sent or received, the specific channel(s) and stream ID(s) to send on, the number of threads to use for sending or receiving, and more.  `PublisherTool` and `SubscriberTool` both support, for the most part, an identical set of command-line options.  To view brief help detailing the available command-line options for each tool, run them with the `-h` option.  For example, for `PublisherTool`:

```
$ java -cp aeron-tools/build/libs/tools.jar uk.co.real_logic.aeron.tools.PublisherTool -h

usage: PublisherTool [options]
 -c,--channels <arg>     Create the given Aeron channels [default:
                         udp://localhost:31111#1].
    --defaults <arg>     File overriding default values for the command
                         line options.
    --driver <arg>       Use 'external' or 'embedded' Aeron driver
                         [default: external].
 -h,--help               Display simple usage message.
 -i,--input <arg>        Publisher will send random bytes ('null'), bytes
                         read from stdin ('stdin'), or a file (path to
                         file) as data [default: null].
    --iterations <arg>   Run the rate sequence n times [default: 1].
 -m,--messages <arg>     Send or receive n messages before exiting
                         [default: unlimited].
 -o,--output <arg>       Subscriber will write the stream to the output
                         file.
 -r,--rate <arg>         Send/receive rate pattern CSV list [default:
                         max].
 -s,--size <arg>         Message payload size sequence, in bytes [default:
                         32].
    --seed <arg>         Random number generator seed.
    --session <arg>      Use session id for all publishers [default:
                         default].
 -t,--threads <arg>      Round-Robin channels acress a number of threads
                         [default: 1].
    --usage              Display advanced usage guide.
    --verify <arg>       Messages and streams are verifiable (yes|no)
                         [default: yes].

Examples:
-c udp://localhost:31111 -r 60m@1mps
    Send 60 messages at a rate of 1 message per second

-c udp://224.10.10.12:30000#1-10 -r 1Mbps -s 100-200 -m 1000000 -t 2
    Create 10 multicast channels on port 30000 using stream ID 1 through 10.
    These channels will be split Round-Robin across 2 threads that will each
    send messages sized between 100 and 200 bytes at a rate of 1Mbps. After a
    total of 1 million messages have been sent, the program will exit.

Use --usage for expanded help message.
```

For more detailed documentation on the available options and some examples, specify the `--usage` command-line flag.  Below is the usage documentation at time of writing:

```
Options Usage Guide

-c,--channels '(csv list)'
    This is a list of one or more Aeron channels. The value may represent a
    single channel or contain ranges for both ports and stream IDs. Many
    channels may be defined by using a comma separated list. There are 3 parts
    to each channel; Address, port, and stream ID. The port and stream ID can
    be either a single value, or a low to high range separated by a '-'. The
    port and stream ID values are combined together to create a cartesian
    product of channels for the given address.
    *NOTE: Enclose entire value in single quotes when on a command prompt.

    Entry Input Format:
    'udp://<IP>:port[-portHigh][#streamId[-streamIdHigh]][,...]'
    [OR]
    'aeron:udp?(group|remote)<IP>:port[-portHigh][|(local|address)<IP>]
            [#streamId[-streamIdHigh]][,...]'
        For multicast use group and address, for unicast use local and remote.

    IP addresses can be v4 or v6. IPv6 addresses must be in brackets [ ].

    Examples:
    udp://localhost:21000
        Use one channel on port 21000 with stream ID 1
    udp://224.10.10.21:9100-9109#5
        Use 10 channels on port 9100 through 9109 all with stream ID 5.
    udp://localhost:21000#5,udp://224.10.10.20:9100-9109#5
        Comma separated list of the previous two examples, 11 total channels.
    udp://192.168.0.101:9100-9109#5-6
        On each port between 9100 and 9109 create a channel with stream ID 5
        and another with stream ID 6 for 20 total channels.
    aeron:udp?group=224.10.10.21:9100|address=192.168.0.101
        Send to multicast group 224.10.10.21 port 9100 using an interface.
    aeron:udp?remote=192.168.0.100:21000|local=192.168.0.121
        Send unicast to 192.168.0.100 on port 21000 with stream ID 1.

--defaults (filename)
    This allows a file to change the default option values for the program.
    The file is loaded before applying any other command line parameters, so
    any duplicate options on the command line will override the value in the
    options file. The syntax for the file is the same as the command line,
    with the exceptions that a '#' used to start a line is considered a
    comment, and a new line can be used in place of a space.

--driver (embedded|external)
    Controls whether the application will start an embedded Aeron messaging
    driver or communicate with an external one.
-h,--help
    Show the shorthand usage guide.

-i,--input (null|stdin|<file>)
    Input data for a Publisher to send. When set to 'null' and by default,
    the publisher will generate random data. If 'stdin' is used, standard
    input will be sent. Any other value is assumed to be a filename. When the
    publisher reaches the end of the stream, it will exit.

--iterations (number)
    Repeat the send rate pattern the given number of times, then exit. See
    the --rate option.

-m,--messages (number)
    Exit after the application sends or receives a given number of messages.

-o,--output (null|stdout|stderr|<file>)
    A subscriber will write data received to the given output stream. By
    default, the subscriber will not write to any stream. This is the 
    behavior of the 'null' value.

-r,--rate (csv list)
    This is a list of one or more send rates for a publisher. Each rate entry
    contains two parts, duration and speed. The duration is the number of
    seconds or number of messages, and the speed is the bits per second or
    messages per second. With these options there are four valid combinations
    of entries; Messages at messages per second, messages at bits per second,
    seconds at messages per second, and seconds at bits per second. The suffix
    that appears after the numbers determines the type. The 'G', 'M', and 'K'
    prefix can be used with bps. A sending application will run through the
    rate pattern once, or --iterations times before exiting. If the duration
    is not supplied, then it is assumed to mean forever.

    Entry Input Format:
    [<duration>(m|s)@]<speed>(mps|bps)[,...]

    Examples:
    10Mbps
        Send forever at 10 Megabits per second.
    1000m@10mps
        Send 1000 messages at 10 messages per second.
    10s@1.5Kbps,1s@1Gbps,0.5mps
        Send for 10 seconds at 1.5 Kilobit per second, spike to 1
        Gigabit per second for 1 second, then send one message every 2 seconds
        forever.

--seed (number)
    Set the seed for the random number generator. If multiple threads are
    being used, each one will use an incrementing seed value.

--session (number|default)
    All publishers will be created using the given number as their session ID.
    The special value "default" can be used to allow Aeron to select an ID
    at random.

-s,--size (csv list)
    This is a list of one or more message payload sizes. Each entry in the
    list contains up to two parts, the number of messages and the size or
    range of possible sizes. The size is specified as a number and optional
    suffix. A range of sizes is specified by two sizes separated by a hyphen.
    Possible suffixes are 'GB' or 'G', 'MB' or 'M', 'KB' or 'K', and 'B'. 
    The values are binary units, so 'KB' is actually 1024 bytes. If the number
    of messages not specified then the given size or range will be used
    indefinitely. The pattern of message sizes will repeat until the sender
    exits.

    Entry Input Format:
    [<messages>@]<size>[B][-<maximum>[B]][,...]

    Examples:
    100
        All messages will be 100 bytes in size.
    32-1KB
        All messages will have a random size between 32 and 1024 bytes.
    99@8K,1@1MB-2MB
        The first 99 messages will be 8 Kilobytes in size, then one message
        will be between 1 Megabyte and 2 Megabytes. This pattern will repeat
        as long as messages are being sent.

-t,--threads (number)
    Use the given number of threads to process channels. Channels are split
    Round-Robin across the threads.

--verify (yes|no)
    Each message will reserve space for checksum data that can be used to
    verify both the individual message and the stream up to that point.
    The default behavior is 'yes', and will use the first 16 bytes of the
    message payload to store verification data. To send messages with less
    than 16 bytes of payload this option must be set to 'no'. Subscribers
    can detect that a message is verifiable. The checksums are not written
    to the output stream.
```

The latest authoritative usage and options documentation will always be kept in the tools themselves; if in doubt, just run one of them with the `--usage` flag for the most up-to-date documentation.