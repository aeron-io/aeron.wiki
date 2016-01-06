### 0.2.3 (06 Jan 2016)
* Improved unblocking code to deal with more cases of clients dying.
* Reworked publication algorithm to be more robust on machines with limited CPU resource.
* Reduced the potential for cache missing when publication logs rotate.
* Updated IdleStrategies.
* Added ControlledFragmentHandler to control the polling progress and position reporting from within the handler.
* Simplified API for Image availability notification.
* Added position tracking accessors to the Publication.
* Improved error messages related to insufficient buffer sizes related to sockets.
* Minor performance improvements for consistency.
* Update to Gradle 2.10.
* Update to Checkstyle 2.14.1.
* Update to HdrHistogam 2.1.8.
* Update to Agrona 0.4.9.

### 0.2.2 (26 Nov 2015)
* Add ADMIN_ACTION as return from publication.
* Migrate client liveness timeout to CNC file.
* Bugfix for fragmentLimit on Subscription.poll().
* Ignore CloseChannelException on Publication.
* Small performance improvement to publication.
* Update to Agrona 0.4.8.
* Update to Gradle 2.9.

### 0.2.1 (13 Nov 2015)
* Bugfix to RingBuffer for sending client commands.
* Update to Agrona 0.4.7.

### 0.2 (03 Nov 2015)
* Ability to detect and fix a blocked Publication or command ring buffer.
* Configuration via a properties file that is in classpath, local directory, or on a webserver.
* Meta data available on Publications and Images for term length, source identity, stream details.
* Detection of closed Images on poll.
* Ability to abort a BufferClaim.
* Update to Gradle 2.8, Agrona 0.4.6 and Checkstyle 6.11.2.

### 0.1.5 (14 Oct 2015)
* Latency and throughput improvements in the Publication path for both networked and IPC comms.
* Reduced workload on the conductor thread to better support larger number of streams or when running with shared mode for agents when threads need to be conserved.
* Apply Eclipse plugin to build files.
* Update to Agrona 0.4.5

### 0.1.4 (25 Sep 2015)
* IPC transport for high throughput and low-latency messaging inter thread and process.
* Added configuration support via a properties file.
* Added IPC samples.
* Improved latency and throughput for `Publication`s.
* Improved performance for receiving status and NAK messages.
* Update Gradle to 2.7, Agrona to 0.4.4, HdrHistogram to 2.1.7

### 0.1.3 (26 Aug 2015)
* Experimentation IPC transport via shared memory.
* Major bugfix for handling late joining publications in other Aeron clients on the same driver.
* Added the ability to configure client keep-alives.
* Rename client callbacks and provide access to underlying images.
* Update to Agrona 0.4.3.

### 0.1.2 (27 Jul 2015)
* Rename connections to images.
* Add NOT_CONNECTED semantics.
* Close all publications and subscriptions with an Aeron client when it is closed.
* Update to Agrona 0.4.2.

### 0.1.1 (20 Jul 2015)
* Fix bug with FileChannel being closed on Image which preventing pollFile()
* Migrated assignment of publication session ids from client to the driver to easy the sharing of publications across processes.
* Update Gradle to 2.5, Checkstyle to 6.8.1, and Agrona to 0.4.1.

### 0.1 (09 Jul 2015)
* Initial Beta Release