* [[Aeron Data Retention Regulator Change log]]

# Aeron Cluster Standby

## 1.46.1 (2024-10-10)
### Changelog
* [Java] Add overload and documentation to better explain transition operation behaviour.
* [Java] Ensure that sessions from snapshots are correctly loaded in standby.
* [Java] Use `BitUtil.generateRandomisedId()` to generate unique replay `session-id`.
* [Java] Upgrade to Aeron 1.46.5.
* [Java] Upgrade to Agrona 1.23.1.
* [Java] Upgrade to SBE 1.33.1.

## 1.46.0 (2024-08-25)
## Breaking changes
* **JDK 17 is required for compiling and running!**

## Changelog
* [Java] Ensure cluster mark file is closed during reset.
* [Java] Add PremiumClusterTool operation for resetting a Cluster Standby by moving the recording log out of the way.
* [Java] Debounce cluster standby control toggle signals.
* [Java] Add 'errors' command to Premium Cluster tool to display errors from the Transition Module and Standby markfiles
* [Java] Fix the 'describe-transition' command so it reads from the correct directories.
* [Java] Use alternative implementation for next session id that avoid conflicts between standbys.
* [Java] Rename counters to have consistent case with similar counters
* [Java] Fix closed session leak in ClusterStandby.
* [Java] Close sessions after transition.
* [Java] Upgrade to Aeron 1.46.0.
* [Java] Upgrade to Agrona 1.23.0.
* [Java] Upgrade to SBE 1.33.0.
* [Java] Upgrade to Gradle 8.10.
* [Java] Upgrade to ByteBuddy 1.15.0.
* [Java] Upgrade to Shadow 8.3.0.
* [Java] Upgrade to bnd 7.0.0.
* [Java] Upgrade to Mockito 5.12.0.
* [Java] Upgrade to AsciiDoctor 2.5.13.
* [Java] Upgrade to JGit 6.10.0.202406032230-r.
* [Java] Force ASM 9.7.

## 1.44.2 (2024-05-21)
### Changelog
- Fix a bug where sessions aren't closed (e.g., due to inactivity) after TransitionModule transitions from `STANDBY` to `CONSENSUS` due to some missing state.

# Aeron Insights
## N/A (N/A)

# Aeron Transport Bindings (Kernel Bypass & Security)

## 1.46.1 (2024-10-10)
### Changelog
* [C] Update to match new concurrency primitives in Aeron OSS.
* [Java] Upgrade to Aeron 1.46.5.
* [Java] Upgrade to Agrona 1.23.1.
* [Java] Upgrade to SBE 1.33.1.

## 1.46.0 (2024-08-25)
## Breaking changes
* **JDK 17 is required for compiling and running!**

## Changelog
* [DPDK] Fix off-by one error when computing the subnet mask. For example, for IP address `10.192.160.0/19` the mask was computed as `255.255.192.0` whereas the correct value is `255.255.224.0`.
* [DPDK] Allow gateway and local address to be left as empty strings for AWS.
* [DPDK] Explicitly enable only supported network drivers during a build.
* [DPDK] Upgrade to DPDK 24.07.
* [ATS] Upgrade to OpenSSL 3.3.1.
* [Java] Upgrade to Aeron 1.46.0.
* [Java] Upgrade to Agrona 1.23.0.
* [Java] Upgrade to SBE 1.33.0.
* [Java] Upgrade to Gradle 8.10.
* [Java] Upgrade to ByteBuddy 1.15.0.
* [Java] Upgrade to Shadow 8.3.0.
* [Java] Upgrade to bnd 7.0.0.
* [Java] Upgrade to Mockito 5.12.0.
* [Java] Upgrade to AsciiDoctor 2.5.13.
* [Java] Upgrade to JGit 6.10.0.202406032230-r.
* [Java] Force ASM 9.7.

# Aeron Transport Selector
## 0.2.0 (2024-01-15)
### Breaking changes
A client using this version won't be able to connect to aeronsd using an older version.

### Changelog
- aeronsd will now flush stdout after each message if not running in a terminal.
- aeronsd will now gracefully terminate on SIGTERM in addition to SIGINT, and both will result in 0 exit status.
- Introduced Java client.
- Improved error handling when accepting connections.
- Tightened up validation to prevent multiple Selector clients being created with one Aeron client.

## 0.1.0 (2024-01-03)
### Noteworthy
Initial release.
