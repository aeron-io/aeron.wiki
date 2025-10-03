## 1.49.0 - 2025-10-03
### Changelog
* Change logging agent package to `io.aeron.standby.agent`.
* Use Central snapshot repository.
* Update tests to use the `AuthorisationService` from Aeron that allows Standby and update the docs to tell people about authorising calls required for standby.
* Update to cater for changes for sessionInfo added to Cluster Session.
* Upgrade to [Aeron 1.49.0](https://github.com/aeron-io/aeron/releases/tag/1.49.0).
* Upgrade to [Agrona 2.3.0](https://github.com/aeron-io/agrona/releases/tag/2.3.0).
* Upgrade to [SBE 2.3.0](https://github.com/aeron-io/simple-binary-encoding/releases/tag/1.36.0).
* Upgrade to `Gradle` 9.1.0.
* Upgrade to `ByteBuddy` 1.17.7.
* Upgrade to `Checkstyle` 11.1.0.
* Upgrade to `JUnit` 6.0.0.
* Upgrade to `Mockito` 5.20.0.
* Upgrade to `Shadow` 9.2.2.
* Upgrade to `Versions` 0.53.0.

## 1.48.6 - 2025-08-08
### Changelog
- Bump `Aeron` to [1.48.6](https://github.com/aeron-io/aeron/releases/tag/1.48.6).

## 1.48.5 - 2025-07-21
### Changelog
- Bump `Aeron` to [1.48.5](https://github.com/aeron-io/aeron/releases/tag/1.48.5).

## 1.48.4 - 2025-06-27
### Changelog
- [Java] Bump `Aeron` to [1.48.4](https://github.com/aeron-io/aeron/releases/tag/1.48.4).
- [Java] Bump `Agrona` to [2.2.4](https://github.com/aeron-io/agrona/releases/tag/2.2.4).
- [Java] Bump `SBE` to [1.35.6](https://github.com/aeron-io/simple-binary-encoding/releases/tag/1.35.6).
- [Java] Bump `ByteBuddy` to 1.17.6
- [Java] Bump `Shadow` to 8.3.7.
- [Java] Bump `JUnit` to 5.13.2.
- [Java] Bump `Checkstyle` to 10.26.0.
- [Java] Bump `jgit` to 7.3.0.202506031305-r.

## 1.48.3 - 2025-06-20
### Changelog
* [Java] Add a cool down period that will occur whenever an exception is detected within the main event loop of the `ClusterStandbyAgent`.  This will prevent rapid resource construction when faced with an unexpected issue.
* [Java] Bump `Aeron` to [1.48.3](https://github.com/aeron-io/aeron/releases/tag/1.48.3).
* [Java] Bump `Agrona` to [2.2.3](https://github.com/aeron-io/agrona/releases/tag/2.2.3).
* [Java] Bump `SBE` to [1.35.5](https://github.com/aeron-io/simple-binary-encoding/releases/tag/1.35.5).

## 1.48.2 - 2025-06-12
### Changelog
* [Java] `PremiumClusterTool` exit on error.
* [Java] Bump `Aeron` to 1.48.2.
* [Java] Bump `SBE` to 1.35.4.
* [Java] Bump `JUnit` to 5.13.1.

## 1.48.1 - 2025-06-06
### Changelog
* [Java] Bump `Aeron` to 1.48.1.
* [Java] Bump `SBE` to 1.35.3.
* [Java] Bump `Agrona` to 2.2.2.
* [Java] Bump `Gradle` to 8.14.2.
* [Java] Bump `Checkstyle` to 1.25.0.
* [Java] Bump `JGit` to 7.2.1.202505142326-r.

## 1.48.0 - 2025-06-03
### Breaking changes
* Maven coordinates changed, i.e. `groupId` was changed to **`io.aeron.premium.standby`**.
  * **`aeron-cluster-standby`** - main module.
  ```xml
    <groupId>io.aeron.premium.standby</groupId>
    <artifactId>aeron-cluster-standby</artifactId>
    <version>1.48.0</version>
  ```
  * **`aeron-cluster-standby-agent`** - logging agent, previously was called `aeron-extensions-agent`.
  ```xml
    <groupId>io.aeron.premium.standby</groupId>
    <artifactId>aeron-cluster-standby-agent</artifactId>
    <version>1.48.0</version>
  ```
  * **`aeron-cluster-standby-samples`** - code samples.
  ```xml
    <groupId>io.aeron.premium.standby</groupId>
    <artifactId>aeron-cluster-standby-samples</artifactId>
    <version>1.48.0</version>
  ```

### Changelog
* [Java] Set name for implicitly created Aeron clients.
* [Java] Implement versioning for `TransitionMarkFile`.
* [Java] Align TransitionMarkFile to file page size of the media driver.
* [Java] Assert that snapshot counter is only incremented when standby snapshot is replicated.
* [Java] Bump `Aeron` to [1.48.0](https://github.com/aeron-io/aeron/releases/tag/1.48.0).
* [Java] Bump `Agrona` to [2.2.1](https://github.com/aeron-io/agrona/releases/tag/2.2.1).
* [Java] Bump `SBE` to [1.35.1](https://github.com/aeron-io/simple-binary-encoding/releases/tag/1.35.1).
* [Java] Bump `Checkstyle` to 10.24.0.
* [Java] Bump `Gradle` to 8.14.1.
* [Java] Bump `ByteBuddy` to 1.17.5.
* [Java] Bump `JUnit` to 5.13.0.
* [Java] Bump `Mockito` to 5.18.0.
* [Java] Bump `ASM` to 9.8.

## 1.47.7 - 2025-08-08
- Bump `Aeron` to [1.47.7](https://github.com/aeron-io/aeron/releases/tag/1.47.7).

## 1.47.5 - 2025-05-09
* [Java] Upgrade to Aeron [1.47.5](https://github.com/aeron-io/aeron/releases/tag/1.47.5).

## 1.47.4 - 2025-03-14
* [Java] Fix duplicate classes in `aeron-extensions-agent.jar`.
* [Java] Upgrade to Aeron [1.47.4](https://github.com/aeron-io/aeron/releases/tag/1.47.4).

## 1.47.3 - 2025-02-14
* [Java] Upgrade to Aeron [1.47.3](https://github.com/aeron-io/aeron/releases/tag/1.47.3).

## 1.47.2 - 2025-01-30
* [Java] Upgrade to Aeron [1.47.2](https://github.com/aeron-io/aeron/releases/tag/1.47.2).

## 1.47.1 - 2025-01-29
* [Java] Upgrade to Aeron [1.47.1](https://github.com/aeron-io/aeron/releases/tag/1.47.1).
* [Java] Upgrade to ByteBuddy 1.16.1.
* [Java] Upgrade to Versions 0.52.0.

## 1.47.0 - 2025-01-17
### Breaking changes
* [Java] Agrona upgrade brings breaking changes. See [2.0.0](https://github.com/aeron-io/agrona/releases/tag/2.0.0) release notes.

   _**Note:** `--add-opens java.base/jdk.internal.misc=ALL-UNNAMED` JVM option must be specified in order to run Aeron. In addition to `--add-opens java.base/java.util.zip=ALL-UNNAMED` that is required to running the Aeron Archive._

### Changelog
* [Java] Await for log replay to start while in `SETUP_LOG` state, i.e. ensure that replay starts and the Archive start recording data. Ensure that remote Archive's errors are raised on the Standby node. Use proper alias for the recording and replay streams.
* [Java] Remove remaining dynamic join APIs.
* [Java] Print configuration on start if aeron.print.configuration=true is set.
* [Java] Fix challenge response authentication for snapshot notification.
* [Java] Do not try to send notifications of standby snapshots to nodes that do not currently have a resolvable address.
* [Java] Ensure that sessions from snapshots are correctly loaded in standby.
* [Java] Upgrade to Aeron 1.47.0.
* [Java] Upgrade to Agrona 2.0.1.
* [Java] Upgrade to SBE 1.34.1.
* [Java] Upgrade to ByteBuddy 1.15.11.
* [Java] Upgrade to JUnit 5.11.4.
* [Java] Upgrade to Mockito 5.15.2.
* [Java] Upgrade to Checkstyle 10.21.1.
* [Java] Upgrade to Gradle 8.11.1.
* [Java] Upgrade to Shadow 8.3.5.

## 1.46.1 - 2024-10-10
* [Java] Add overload and documentation to better explain transition operation behaviour.
* [Java] Ensure that sessions from snapshots are correctly loaded in standby.
* [Java] Use `BitUtil.generateRandomisedId()` to generate unique replay `session-id`.
* [Java] Upgrade to Aeron 1.46.5.
* [Java] Upgrade to Agrona 1.23.1.
* [Java] Upgrade to SBE 1.33.1.

## 1.46.0 - 2024-08-25
### Breaking changes
* **JDK 17 is required for compiling and running!**

### Changelog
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

## 1.44.7 - 2025-07-10
* Bump `Aeron` to [1.44.7](https://github.com/aeron-io/aeron/releases/tag/1.44.7).

## 1.44.2 - 2024-05-21
- Fix a bug where sessions aren't closed (e.g., due to inactivity) after TransitionModule transitions from `STANDBY` to `CONSENSUS` due to some missing state.