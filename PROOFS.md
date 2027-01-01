# Proposed VRRPv3 properties

**Open.** No AnTT proof or runtime result is available.

## First obligation

An accepted event can update only the matching instance. A discarded packet cannot postpone the active-down timer.

Specify the valid inputs and error cases from the [design](DESIGN.md). Model the transition with explicit inputs and no hidden effects. Show a failing negative control by changing one premise or expected result. Keep the original statement and checker output alongside the exact source revision.

## Limits

Exclusive ownership during partitions, actual failover time and host address configuration remain outside this obligation. A successful replay would be test evidence only. An AnTT result for a model would still require a correspondence argument for the implementation.
