Debugging and monitoring distributed systems can be a challenge. Aeron has been designed in an open fashion so that much of its internal state can be observed during operation. By taking an open approach we hope to simplify this challenge. If you have suggestions for improvements then we would love to hear them. We try to accommodate suggestions that will benefit the Aeron user community provided they do not violate the [Design Principles](https://github.com/aeron-io/aeron/wiki/Design-Principles). Suggestions can be posted to the [Issues](https://github.com/aeron-io/aeron/issues). Some of the tools described below can be found in the samples module. These tools tend to be quite simple and can be easily customised.

[Scripts](https://github.com/aeron-io/aeron/tree/master/aeron-samples/scripts) are also available in the samples module to make using these tools a little easier.

1. [Errors](Monitoring-and-Debugging#errors)
1. [System and Position Counters](Monitoring-and-Debugging#counters)
1. [Log Inspection](Monitoring-and-Debugging#log-inspection)
1. [Debug Logging](Monitoring-and-Debugging#debug-logging)
1. [Loss Reporting](Monitoring-and-Debugging#loss-reporting)
1. [Backlog Reporting](Monitoring-and-Debugging#backlog-reporting)

## Errors

Rather than take the approach of using log files, which can fill disks due to chronic issues, Aeron records errors to a section of its CnC (Command and Control) file as distinct errors with a count of observations plus time of first and last observation. This means that when the same error is experienced many times only the count and latest observation timestamp is updated. In the unlikely event of this distinct error log in the CnC file filling then further errors are sent to `STDERR`. The amount of space required for distinct errors is typically not very large and can be configured with the following system property to the Media Driver. Remember only distinct errors are recorded in full.

```
aeron.error.buffer.length=<default is 1MB>
```

If errors are present in the distinct error log when the driver starts then they will be copied to a file of the name `<timestamp>-error.log` in text format. The log is cleared down on each invocation of the Media Driver.

The command line tool `ErrorStat` can be used to read the error log at any time during Media Driver operation, or even after the Media Driver has been shutdown and the CnC file is still in existence.

```sh
$ java -cp aeron-all/build/libs/aeron-all-<version>.jar \
  [-Daeron.dir=<path to aeron directory>] \
  io.aeron.samples.ErrorStat
```

## Counters

Aeron tracks a lot of its internal state as [AtomicCounter](https://github.com/aeron-io/agrona/blob/master/agrona/src/main/java/org/agrona/concurrent/status/AtomicCounter.java)s in a memory mapped file. This file can be read by any external process with no significant impact on performance. These counters are divided into two groups.

1. [System Counters](https://github.com/aeron-io/aeron/blob/master/aeron-driver/src/main/java/io/aeron/driver/status/SystemCounterDescriptor.java): Counters of significant events observed in the system such as errors, counts, rates, and hints that further investigation should be taken.
1. [Stream Counters](https://github.com/aeron-io/aeron/tree/master/aeron-driver/src/main/java/io/aeron/driver/status/StreamCounter.java): Counters for tracking and limiting progress on byte streams of messages.

Counters can be inspected for any Media Driver with the `AeronStat` command line tool:

```sh
$ java -cp aeron-all/build/libs/aeron-all-<version>.jar \
  [-Daeron.dir=<path to aeron directory>] \
  io.aeron.samples.AeronStat [filter options]
```

`AeronStat` will run continuously and output the counters once per second. The default is to output all counters if no filter criteria is provided.

```sh
# All system counters
$ java -cp aeron-all/build/libs/aeron-all-<version>.jar \
  io.aeron.samples.AeronStat type=0

# For just the count of errors
$ java -cp aeron-all/build/libs/aeron-all-<version>.jar \
  io.aeron.samples.AeronStat type=0 identity=15
```

The filter criteria options on stream position counters are:

1. **type**: This is the type id of the counter; 0 is system counters; 1-4 are some of the stream counters.
1. **identity**: The key which identifies the counter within its type scope. 
1. **session**: Session id to be used with position counters.
1. **stream**: Stream id to be used with position counters.
1. **channel**: Channel to be used with position counters.

The filter criteria are regular expressions which can be useful for filtering out a range of streams.

```sh
# All position counters
$ java -cp aeron-all/build/libs/aeron-all-<version>.jar \
  io.aeron.samples.AeronStat type=[1-4]

# The counters for a specific stream
$ java -cp aeron-all/build/libs/aeron-all-<version>.jar \
  io.aeron.samples.AeronStat type=[1-4] \
  session=123456 stream=10 'channel=aeron:udp\?endpoint=localhost:40123'
```

**Note:** Remember to escape special characters in the filter criteria, e.g. the "?" character in the channel filter.

To get a rolled up view of streams with associated counters all on one line then you can use the `StreamStat` tool:

```sh
$ java -cp aeron-all/build/libs/aeron-all-<version>.jar \
  [-Daeron.dir=<path to aeron directory>] \
  io.aeron.samples.StreamStat
```

## Log Inspection

It is possible to inspect the contents of either a publication log buffer on the producer side of a connection, or the rebuilt image on the consumer side, with the `LogInspector` command line tool. This tool takes two arguments. First is the filename of the log to be inspected. The second optional argument is a limit in number of bytes to be dumped for the body of each message in the log. Additionally, the following system properties can be provided to customise the output:

 * **aeron.log.inspector.data.format**: configures the output format for the body of each message which defaults to `hex`. The other supported value is `ascii` which can be useful when you know the message contents are strings.
 * **aeron.log.inspector.skipDefaultHeader**: is a boolean flag indicating if the default header output should be skipped, defaults to false. Valid values are `true` and `false`.
 * **aeron.log.inspector.scanOverZeroes**: should the inspector skip of zeros in the file, defaults to false. Useful for scanning a log that joined late or experienced loss.

```sh
# Dump the contents of a log with up to 200 bytes of each message hex.
$ java -cp aeron-all/build/libs/aeron-all-<version>.jar \
  io.aeron.samples.LogInspector \
  /dev/shm/aeron-mjpt777/publications/<filename>.logbuffer 200 > dump.txt

# Dump the contents of a log with up to 50 bytes of each message in ASCII.
$ java -cp aeron-all/build/libs/aeron-all-<version>.jar \
  io.aeron.samples.LogInspector \
  -Daeron.log.inspector.data.format=ascii \
  /dev/shm/aeron-mjpt777/images/<filename>.logbuffer 50 > dump.txt
```

This also works for archive segment files:

```sh
# Dump the contents of a segment file with up to 50 bytes of each message in ASCII.
$ java -cp aeron-all/build/libs/aeron-all-<version>.jar \
  -Daeron.log.inspector.data.format=ascii \
  io.aeron.samples.archive.SegmentInspector \
  <segment-filename>.rec 50 > dump.txt
```

## Debug Logging

### Java components

Aeron does not use the typical "debug", "info", "warn" styles of level logging, instead it defines a number of specific tracepoints withing the system than can be enabled and disabled at start depending on what information the user wants to see. These are defined for the [Driver](https://github.com/aeron-io/aeron/blob/master/aeron-driver/src/main/java/io/aeron/driver/logging/DriverEventCode.java), [Archive](https://github.com/aeron-io/aeron/blob/master/aeron-archive/src/main/java/io/aeron/archive/logging/ArchiveEventCode.java) and [Cluster](https://github.com/aeron-io/aeron/blob/master/aeron-cluster/src/main/java/io/aeron/cluster/logging/ClusterEventCode.java) and can be used in the configuration properties detailed below.  There are some additional aliases, e.g. "admin" for the driver logs all of the event codes except for FRAME_IN and FRAME_OUT and "all" to enable everything. Specific event codes can also be disabled.

#### Aeron 1.53.0 and later
A recommended production configuration:

```sh
$ java -cp aeron-all/build/libs/aeron-all-<version>.jar \
  -Daeron.event.log=admin \
  -Daeron.event.archive.log=all \
  -Daeron.event.cluster.log=all \
  -Daeron.event.cluster.log.disable=CANVASS_POSITION,APPEND_POSITION,COMMIT_POSITION \
  <Main Class>
```

#### Aeron 1.52.x and earlier
In prior releases, the logging was taken care of by a java agent that needed to be included at start, so some additional configuration is required to add the aeron-agent.jar.

```sh
$ java -cp aeron-all/build/libs/aeron-all-<version>.jar \
  -javaagent:aeron-agent/build/libs/aeron-agent-<version>.jar \
  -Daeron.event.log=admin \
  -Daeron.event.archive.log=all \
  -Daeron.event.cluster.log=all \
  -Daeron.event.cluster.log.disable=CANVASS_POSITION,APPEND_POSITION,COMMIT_POSITION \
  <Main Class>
```

#### Other Configuration Options

* **aeron.event.log.filename**: System property for the file to which the log is appended. If not set then STDOUT will be used. Logging to file is significantly more efficient than logging to STDOUT.
* **aeron.event.log.file.max.length**: The maximum length of the file if the `aeron.event.log.filename` value is set. When the log writes past this length, the a new file will be created and the existing one renamed (Since Aeron 1.52.0).
* **aeron.event.buffer.length**: System property for length of the in-memory buffer used between the capture pointcut and the log reader. Defaults to 8MB.
* **aeron.event.log.reader.classname**: System property for the log reader class which consumes the event buffer. Defaults to `io.aeron.agent.EventLogReaderAgent`.
* **aeron.event.log**: System property containing a comma separated list of [Driver event codes](https://github.com/aeron-io/aeron/blob/master/aeron-driver/src/main/java/io/aeron/driver/logging/DriverEventCode.java). These are also special events: `all` for all possible events and `admin` for administration events.
* **aeron.event.log.disable**: System property containing a comma separated list of Driver events to exclude.
* **aeron.event.archive.log**: System property containing a comma separated list of [Archive event codes](https://github.com/aeron-io/aeron/blob/master/aeron-archive/src/main/java/io/aeron/archive/logging/ArchiveEventCode.java). `all` can be used to enable all Archive events.
* **aeron.event.archive.log.disable**: System property containing a comma separated list of Archive events to exclude.
* **aeron.event.cluster.log**: System property containing a comma separated list of [Cluster event codes](https://github.com/aeron-io/aeron/blob/master/aeron-cluster/src/main/java/io/aeron/cluster/logging/ClusterEventCode.java).  `all` can be used to enable all Cluster events.
* **aeron.event.cluster.log.disable**: System property containing a comma separated list of Cluster events to exclude.

  _**Note:** When using `all` be careful as these logs can be very verbose e.g. all frames on the Media Driver or all position events in Cluster. New events may also appear with newer releases, which could increase the amount of data in the debug log._

### C Media Driver

The C Media Driver supports a subset of configuration options which are relevant for the Driver, i.e.: 
* **aeron.event.log.filename** (or as `AERON_EVENT_LOG_FILENAME` env variable): System property for the file to which the log is appended. If not set then STDOUT will be used. Logging to file is significantly more efficient than logging to STDOUT.
* **aeron.event.log.file.max.length**: The maximum length of the file if the `aeron.event.log.filename` value is set. When the log writes past this length, the a new file will be created and the existing one renamed (Since Aeron 1.52.0).
* **aeron.event.log**  (or as `AERON_EVENT_LOG` env variable): System property containing a comma separated list of [Driver event codes](https://github.com/aeron-io/aeron/blob/master/aeron-driver/src/main/java/io/aeron/driver/logging/DriverEventCode.java). These are also special events: `all` for all possible events and `admin` for administration events.
* **aeron.event.log.disable**  (or as `AERON_EVENT_LOG_DISABLE` env variable): System property containing a comma separated list of Driver events to exclude.

### Log file rotation (Since 1.52.0)

When outputting events to a log file rather than straight to stdout, then setting the `aeron.event.log.file.max.length` variable will allow the file to be rotated rather than growing indefinitely. The approach will produce files in a similar fashion to `logrotate` that the existing file will be renamed to `<log file name>.n` where n is the next available number, starting at 1 and increasing if the file name already exists.

## Loss Reporting

When loss is detected at the receiver side it is logged to the Loss Report (loss-report.dat) in the Aeron driver directory. The log contains an aggregate entry reporting the loss by stream for the number of times loss was observed, total bytes lost, time of first observation, time of last observation, and the details for the stream. This report can be read with the `LossStat` tool or by parsing the file as the format is published. The `LossStat` tool will output to `STDOUT` in a CSV format for storage and later analysis.

```sh
$ java -cp aeron-all/build/libs/aeron-all-<version>.jar \
  io.aeron.samples.LossStat
```

### Backlog Reporting

As data streams flow from publisher to sender, then across the network to receiver, before being consumed by the subscribers it can be buffered between each stage. The Backlog Stat tool inspects the counters and builds a report by stream showing the backlog in bytes buffered between each stage.
```sh
$ java -cp aeron-all/build/libs/aeron-all-<version>.jar \
  io.aeron.samples.BacklogStat
```
