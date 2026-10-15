# Thread Pinning Guide
To achieve low latencies, it is often necessary to perform CPU pinning to prevent overhead associated with moving threads between cores. As of 1.54.0, Aeron now supports thread affinity for both the C Media Driver and all Java components. 

## Thread Affinity Properties

Each Aeron thread that can be pinned has its own affinity property. The table shows which thread each property pins, and in which threading mode. See [Configuration Options](Configuration-Options) for the full details of each property.

| Component | Property | Thread pinned | Thread name (classic name) | Threading mode |
|---|---|---|---|---|
| [Media Driver](Configuration-Options#media-driver-options) | `aeron.conductor.cpu.affinity` (`AERON_CONDUCTOR_CPU_AFFINITY`) | Driver conductor | `aeron-md-cnd` (`driver-conductor` in Java, `conductor` in C) | `DEDICATED`, `SHARED_NETWORK` |
| | | Shared thread (conductor, sender, receiver and native resource agent) | `aeron-md-shd` (`[conductor, sender, receiver]` in C) | `SHARED` |
| [Media Driver](Configuration-Options#media-driver-options) | `aeron.sender.cpu.affinity` (`AERON_SENDER_CPU_AFFINITY`) | Sender | `aeron-md-snd` (`sender`) | `DEDICATED` |
| | | Shared network thread (sender and receiver) | `aeron-md-net` (`[sender, receiver]` in C) | `SHARED_NETWORK` |
| [Media Driver](Configuration-Options#media-driver-options) | `aeron.receiver.cpu.affinity` (`AERON_RECEIVER_CPU_AFFINITY`) | Receiver | `aeron-md-rcv` (`receiver`) | `DEDICATED` |
| [Media Driver](Configuration-Options#media-driver-options) | `aeron.driver.native.resource.agent.cpu.affinity` (`AERON_DRIVER_NATIVE_RESOURCE_AGENT_CPU_AFFINITY`) | Native resource agent | `aeron-md-nra` | `DEDICATED`, `SHARED_NETWORK` |
| [Archive](Configuration-Options#archive-options) | `aeron.archive.conductor.cpu.affinity` | Archive conductor | `aeron-ar-cnd` (`archive-conductor`) | `DEDICATED` |
| | | Shared archive thread (conductor, recorder and replayer) | `aeron-ar-shd` (`archive-conductor`) | `SHARED` |
| [Archive](Configuration-Options#archive-options) | `aeron.archive.recorder.cpu.affinity` | Archive recorder | `aeron-ar-rec` (`archive-recorder`) | `DEDICATED` |
| [Archive](Configuration-Options#archive-options) | `aeron.archive.replayer.cpu.affinity` | Archive replayer | `aeron-ar-rep` (`archive-replayer`) | `DEDICATED` |
| [Cluster](Configuration-Options#cluster-options) | `aeron.cluster.cpu.affinity` | Consensus module | `aeron-cl-cm` (`consensus-module-<clusterId>-<memberId>`) | n/a |
| [Cluster](Configuration-Options#cluster-options) | `aeron.cluster.service.cpu.affinity` | Clustered service container | `aeron-cl-cs-<serviceId>` (`clustered-service-<clusterId>-<serviceId>`) | n/a |

Notes:

- Each value is a CPU id. If [`aeron.thread.affinity.use.cpuset.offsets`](Configuration-Options#common-options) is enabled, the value is an index into the process's effective cgroup cpuset instead. The default of `-1` means no affinity.
- A property only takes effect in the threading modes listed. For example, `aeron.receiver.cpu.affinity` is ignored in `SHARED_NETWORK` mode, because the receiver runs on the shared network thread, which is pinned by `aeron.sender.cpu.affinity`.
- No threads are pinned in `INVOKER` mode, for both the Media Driver and the Archive.
- The C Media Driver only applies affinity when it is launched with the `aeronmd` binary. If you embed the C driver, you need to set thread affinity yourself.
- [`aeron.thread.affinity.fail.on.validation.errors`](Configuration-Options#common-options) does not pin any thread. When it is enabled, problems found by affinity validation (such as two threads on the same CPU, or a misconfigured cpuset) fail startup instead of logging a warning.

## Environment Configuration
Ideally, for maximum performance, each Aeron thread should own a physical core, with extra cores left for background and other OS processes. You are responsible for understanding the specifics of your architecture, but in general, you want to isolate Aeron threads from the rest of the system:
### Bare Metal or VM
- You should use `isolcpus` (or `cpuset`/`taskset`) to separate Aeron threads from the rest of the system. Ideally, you would want to set it up such that OS processes take up a separate set of cores.

