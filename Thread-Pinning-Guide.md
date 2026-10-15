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

On hosts you control directly, core allocation is planned up front, so leave [`aeron.thread.affinity.use.cpuset.offsets`](Configuration-Options#common-options) disabled (the default) and use absolute CPU ids in the affinity properties.

#### Plan the core layout

Split the CPUs into two groups:

- **Housekeeping cores** run the OS, interrupts, JVM GC/JIT threads and everything else.
- **Hot cores** are isolated from the scheduler and run only the pinned Aeron threads.

Give each busy-spinning Aeron thread a physical core of its own. Do not run other work on the hyperthread sibling of a hot core: leave the sibling idle or disable SMT. Keep the hot cores on one NUMA node, ideally the node the NIC is attached to. Check the topology first:

```bash
# CPU, core, socket and NUMA node for each logical CPU
lscpu -e

# Hyperthread siblings of each CPU
cat /sys/devices/system/cpu/cpu*/topology/thread_siblings_list | sort -u

# NUMA node the NIC is attached to
cat /sys/class/net/eth0/device/numa_node
```

The examples below use a single-socket host with 16 cores and 32 hardware threads. CPUs `0-15` are the physical cores and CPUs `16-31` are their hyperthread siblings (CPU `n` is the sibling of CPU `n+16`).

| CPU | Sibling | Use |
|---|---|---|
| 0, 1 | 16, 17 | Housekeeping: OS, IRQs, JVM GC/JIT and other unpinned threads |
| 2 | 18 (idle) | Media Driver conductor (`aeron-md-cnd`) |
| 3 | 19 (idle) | Media Driver sender (`aeron-md-snd`) |
| 4 | 20 (idle) | Media Driver receiver (`aeron-md-rcv`) |
| 5 | 21 (idle) | Media Driver native resource agent (`aeron-md-nra`) |
| 6 | 22 (idle) | Archive conductor (`aeron-ar-cnd`) |
| 7 | 23 (idle) | Archive recorder (`aeron-ar-rec`) |
| 8 | 24 (idle) | Archive replayer (`aeron-ar-rep`) |
| 9 | 25 (idle) | Consensus module (`aeron-cl-cm`) |
| 10 | 26 (idle) | Clustered service container (`aeron-cl-cs-0`) |
| 11-15 | 27-31 (idle) | Spare, e.g. for application threads |

#### Isolate the hot cores

Remove the hot cores and their siblings from the kernel scheduler, stop the scheduler tick and RCU callbacks on them, and steer interrupts to the housekeeping cores. On most distributions, add the following to `GRUB_CMDLINE_LINUX` in `/etc/default/grub`:

```bash
isolcpus=2-15,18-31 nohz_full=2-15,18-31 rcu_nocbs=2-15,18-31 irqaffinity=0,1,16,17
```

Then regenerate the GRUB configuration (`update-grub` on Debian/Ubuntu, `grub2-mkconfig -o /boot/grub2/grub.cfg` on RHEL) and reboot. Check the result with:

```bash
cat /sys/devices/system/cpu/isolated   # 2-15,18-31
```

Also keep system services and device interrupts away from the hot cores:

```ini
# /etc/systemd/system.conf: system services start on the housekeeping cores only
[Manager]
CPUAffinity=0 1 16 17
```

```bash
# /etc/sysconfig/irqbalance (or /etc/default/irqbalance): stop irqbalance moving IRQs onto the hot cores
IRQBALANCE_BANNED_CPULIST=2-15,18-31
```


On a VM, isolation inside the guest only helps if the hypervisor also gives the guest dedicated vCPUs that are pinned to physical cores. Otherwise the hypervisor can still deschedule a "pinned" vCPU.

#### Example: C Media Driver (`DEDICATED`)

```properties
# driver.properties
aeron.threading.mode=DEDICATED
aeron.conductor.idle.strategy=spin
aeron.sender.idle.strategy=noop
aeron.receiver.idle.strategy=noop

aeron.conductor.cpu.affinity=2
aeron.sender.cpu.affinity=3
aeron.receiver.cpu.affinity=4
aeron.driver.native.resource.agent.cpu.affinity=5

# Fail start up instead of logging a warning if validation finds a problem,
# e.g. two threads on the same CPU
aeron.thread.affinity.fail.on.validation.errors=true
aeron.print.configuration=true
```

Start the driver on the housekeeping cores. Each pinned thread then moves itself to its own isolated core, and any unpinned threads stay on the housekeeping cores:

```bash
taskset -c 0,1,16,17 aeronmd driver.properties
```

The same configuration can be given as environment variables:

```bash
AERON_THREADING_MODE=DEDICATED \
AERON_CONDUCTOR_CPU_AFFINITY=2 \
AERON_SENDER_CPU_AFFINITY=3 \
AERON_RECEIVER_CPU_AFFINITY=4 \
AERON_DRIVER_NATIVE_RESOURCE_AGENT_CPU_AFFINITY=5 \
AERON_THREAD_AFFINITY_FAIL_ON_VALIDATION_ERRORS=true \
taskset -c 0,1,16,17 aeronmd
```

#### Example: C Media Driver (`SHARED_NETWORK`)

In `SHARED_NETWORK` mode the sender and receiver share one thread, which is pinned by `aeron.sender.cpu.affinity`. `aeron.receiver.cpu.affinity` is ignored, so CPU 4 stays free:

```properties
aeron.threading.mode=SHARED_NETWORK
aeron.conductor.cpu.affinity=2
# Shared network thread (aeron-md-net)
aeron.sender.cpu.affinity=3
aeron.driver.native.resource.agent.cpu.affinity=5
```

#### Example: Java Archive and Cluster node

The Archive and Cluster on the same host pin their threads to the next hot cores. As with the driver, start the JVM on the housekeeping cores, so GC, JIT and other unpinned JVM threads stay off the hot cores:

```bash
taskset -c 0,1,16,17 java \
  -Daeron.archive.threading.mode=DEDICATED \
  -Daeron.archive.conductor.cpu.affinity=6 \
  -Daeron.archive.recorder.cpu.affinity=7 \
  -Daeron.archive.replayer.cpu.affinity=8 \
  -Daeron.cluster.cpu.affinity=9 \
  -Daeron.cluster.service.cpu.affinity=10 \
  -Daeron.thread.affinity.fail.on.validation.errors=true \
  -cp aeron-all.jar:my-app.jar com.example.ClusterNode
```

These properties do not pin Aeron client threads (such as the client conductor) or your own application threads. Those run on the housekeeping cores unless you pin them yourself, e.g. to one of the spare cores 11-15.

#### Example: systemd unit

In production, use `CPUAffinity=` in the service unit instead of `taskset`:

```ini
# /etc/systemd/system/aeronmd.service
[Unit]
Description=Aeron Media Driver
After=network-online.target

[Service]
ExecStart=/usr/bin/aeronmd /etc/aeron/driver.properties
CPUAffinity=0 1 16 17
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

#### Verifying

With `aeron.print.configuration=true`, the driver prints its resolved configuration at start up, including the CPU affinity of each thread.

Check which CPU each Aeron thread is running on (the `PSR` column):

```bash
ps -eLo pid,tid,psr,pcpu,comm | grep aeron-
#  PID   TID PSR %CPU COMMAND
# 1234  1240   2 99.9 aeron-md-cnd
# 1234  1241   3 99.9 aeron-md-snd
# 1234  1242   4 99.9 aeron-md-rcv
# ...

# Affinity mask of a single thread
taskset -cp 1241
```

Check that interrupt counts do not grow on the hot cores while the system is under load:

```bash
watch -d -n1 cat /proc/interrupts
```

Under load, the driver and archive cycle time threshold exceeded counters should stay at, or close to, zero. If they keep increasing, a pinned thread is being descheduled or is sharing its core.