Debugging and monitoring distributed systems can be a challenge. Aeron has been designed in an open fashion so that much of its internal state can be observed during operation. By taking an open approach we hope to reduce this challenge. If you have suggestions for improvements then we are always willing to listen and will try to take suggestions on board that do not violate the [Design Principles](https://github.com/real-logic/Aeron/wiki/Design-Principles). Suggestions can be posted to the [Issues](https://github.com/real-logic/Aeron/issues) or discussed in the [![Gitter](https://badges.gitter.im/Join Chat.svg)](https://gitter.im/real-logic/Aeron?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge) room.

## Errors

Rather than take the approach of using log files that can fill disks, Aeron records errors to a section of the its CnC (Command and Control) file as distinct errors with a count of observations plus time of first and latest observations. This means that when the same error is experienced many times only the count and latest observation timestamp is updated. The size of this region in the CnC file is full then further errors are sent to STDERR. The amount of space required for distinct errors is typically not very large and can be configured with the following system property to the Media Driver.

```
    aeron.error.buffer.length=<default is 1MB>
```

If errors are present in the distinct error log when the driver starts they will be copied to a file of the format `<timestamp>-error.log` in text format.

The command line program ErrorStat can be used to read the error log at any time during operation, or even after the media driver has been shutdown but the CnC file is still in existence.

```
    $ java -cp aeron-samples/build/libs/samples.jar io.aeron.samples.ErrorStat [-Daeron.dir=<path to aeron directory>]
```

## System and Position Counters

Aeron tracks a lot of its internal state as [AtomicCounter](https://github.com/real-logic/Agrona/blob/master/src/main/java/org/agrona/concurrent/status/AtomicCounter.java)s in a memory mapped file which can be read by any external process with no significant impact on performance. These counters are divided into two groups.

1. [System Counters](https://github.com/real-logic/Aeron/blob/master/aeron-driver/src/main/java/io/aeron/driver/status/SystemCounterDescriptor.java): Counters of significant events observed in the system such as errors, driver wide rates, and hints that further investigation should be taken.
1. [Stream Positions](https://github.com/real-logic/Aeron/tree/master/aeron-driver/src/main/java/io/aeron/driver/status/StreamPositionCounter.java): Counters for tracking and limiting progress on byte streams of messages.

Counters can be inspected for a Media Driver with the AeronStat command line tool:

```
    $ java -cp aeron-samples/build/libs/samples.jar io.aeron.samples.AeronStat [filer options]
```