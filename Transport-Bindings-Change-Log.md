# 1.47.3 (2025-02-14)
* [C] Upgrade to Aeron 1.47.3.

# 1.47.2 (2025-01-30)
* [C] Upgrade to Aeron 1.47.2.

# 1.47.1 (2025-01-29)
* [C] Fix ats_counter_transports_allocate to use the type_id parameter.

# 1.47.0 (2025-01-17)
* [ATS] Upgrade to OpenSSL 3.4.0 and latest patch release versions.
* [ATS] Update documentation to remove the term 'certs' to avoid confusion.
* [ATS] Build ATS on Rocky 9.
* [DPDK] Upgrade to DPDK 24.11.
* [DPDK] Enable only supported DPDK drivers.
* [DPDK] Expose extra DPDK stats as Aeron counters. Reduce update interval to once per second.
* [DPDK] Check result of the rte_eth_link_get call.
* [DPDK] Update to match new concurrency primitives in Aeron.
* [EF_VI] Upgrade to OpenOnload 9.0.1.86.

# 1.46.1 (2024-10-10)
* [C] Update to match new concurrency primitives in Aeron OSS.
* [Java] Upgrade to Aeron 1.46.5.
* [Java] Upgrade to Agrona 1.23.1.
* [Java] Upgrade to SBE 1.33.1.

# 1.46.0 (2024-08-25)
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