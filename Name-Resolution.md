
## Name Resolution and Re-Resolution

Channel parameter `endpoint`, for Publications, and `control`, for Subscriptions, point to remote entities. And thus when set with a string value must be resolved into IP addresses. The driver does this resolution when the Publication or Subscription is added via the API, In addition, if the driver determines that no data is flowing on a channel, it will attempt to re-resolve these parameters after a timeout. Currently 5 seconds. The driver checks for re-resolution on the re-resolution check interval.

    aeron.driver.reresolution.check.interval=1s

or via the `MediaDriver.Context.reResolutionCheckIntervalNs`. This interval may be set to 0 to disable re-resolution checks and re-resolution attempts.

Starting with Aeron 1.44.0 release the address resolution is performed asynchronously. Prior to version 1.51.0 the configuration for the async resolution was done via `aeron.driver.async.executor.threads` property (which defaulted to 1). Then in 1.51.0 it changed to use a boolean flag `aeron.driver.async.executor.enabled` (defaulted to `true`). Finally, in 1.52.0 the property was removed and the async execution is now tied to the threading mode of the media driver, i.e. in `DEDICATED/SHARED_NETWORK` modes an additional async thread `aeron-md-nra` will be started whereas in `SHARED/INVOKER` modes name resolution will be done on the `conductor` thread.

When a resolution is attempted, the driver calls into the configured `MediaDriver.Context.nameResolver`. This is totally customizable. However, the default behavior will attempt to use the hosts name resolution features as configured by the operating system. For more information see the `NameResolver` javadoc or C driver doxygen.

### Driver Names and Name Resolver

In addition to the default resolution behavior, it is possible to configure a `MediaDriver` instance with a name. This can be set by the system property.

    aeron.driver.resolver.name=DriverName

or via `MediaDriver.Context.resolverName`. By default, the driver name is the canonical name of the host.

Media drivers can be configured to communicate with one another on a resolver interface and find each other via a specialized gossip protocol. This is disabled by default, but can be enabled by setting the following.

    aeron.driver.resolver.interface=0.0.0.0:8050

or via `MediaDriver.Context.resolverInterface`. The format of the string is the same format used for the `interface` [Channel URI](Channel-Configuration) parameter. This is the interface and UDP port that the resolver will use to listen for other media drivers. A value of 0 for the port means the driver will use an ephemeral port.

In addition, a media driver may be configured to point to a list of potential neighbor media driver(s), a "bootstrap neighbor" via the following.
    
    aeron.driver.resolver.bootstrap.neighbor=192.168.0.45:8045,192.168.0.77:8077

or via `MediaDriver.Context.resolverBootstrapNeighbor`. The format of this string is a comma separated list of endpoints, i.e. each entry using same format as the `endpoint` [Channel URI](Channel-Configuration) parameter. Name resolution for this string always uses the hosts name resolver.

_**Note:** Aeron will try to resolve a single bootstrap neighbor in the order they are defined in the list. The first one whose address is resolved is then used, i.e. the node will sends its address to that neighbor. The resolved bootstrap neighbor will be used for as long as it is alive. If that node goes away (no updates in 10 seconds) then bootstrap neighbor resolution will start again from scratch using the provided list._

_**Important:** A direct consequence of the above is that specifying `self` address in the bootstrap neighbor list will _fail_, i.e. the node will never attempt to connect to other bootstrap neighbors once it connects to itself. Which might in turn lead to the node being isolated from other nodes._

When running the C media driver, you should also set the following property:

    aeron.name.resolver.supplier=driver

Once configured, the media drivers will gossip and find one another. As this happens, the names of media drivers may be used for hostname parameters within the `endpoint` and `control` channel URI parameters. For example,

    Aeron.addPublication("aeron:udp?endpoint=DriverName:4030", 10)

The resolved location of the driver (i.e. the address shard by the gossip protocol) will be used as the endpoint's network address. If the driver moves to a new machine, the re-resolution logic mentioned above combined with the driver gossip protocol should within 10s of seconds be re-resolved with the new location of the driver.

When in use, driver names take precedent over hostnames. Thus when attempting to resolve a name, the driver will first try to find the name as a driver name. Failing that, the driver will then use the hosts name resolver.

### Driver Name Resolver Counters

When in use, the driver maintains two counters relating to the driver name resolver. The first counter is the number of entries in the name cache. The label of this counter contains the name of the driver. The second counter is the number of neighbor media drivers the driver has discovered. The label for this counter includes the bound interface and UDP port and the bootstrap neighbor IP address and UDP port.

For more information please see the relevant Javadoc and C driver doxygen documentation as well as the relevant source code.
