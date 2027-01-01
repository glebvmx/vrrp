# VRRPv3 design

## First boundary

Parse an advertisement with its IP context. Key the instance by interface, address family and VRID. Validate version, type, address count, packet size, checksum and the required TTL or Hop Limit before emitting an event.

## Host interface

The host provides protocol 112 packets, timers and explicit address operations. A state transition alone cannot assign an address on an interface.

Represent each input explicitly and return a result or a classified error. Keep clocks, sockets and writes to the operating system outside the Qedran core. A malformed input must leave the caller's last accepted state intact.

## Integration

Model Initialize, Backup and Active states with an injected clock. Check address-owner priority, preemption, equal priority tie breaks and stale timers for IPv4 and IPv6.

The current Qedran NOS static router has no dependency on this proposal. Record replay results and live interoperability separately before considering integration. See the [standards matrix](docs/RFC.md).
