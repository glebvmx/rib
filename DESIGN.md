# RIB design

## First boundary

Model one routing table per address family. Key candidates by canonical prefix, producer and path ID. Replace only the matching key. Choose eligible candidates for one exact prefix using lower configured preference, then a stable producer ID and path ID. The producer resolves protocol-specific metrics before submission.

## Host interface

Routing protocols submit candidates. The FIB uses longest-prefix match on the selected routes. A protocol metric is never compared across unrelated protocols.

Represent each input explicitly and return a result or a classified error. Keep clocks, sockets and writes to the operating system outside the Qedran core. A malformed input must leave the caller's last accepted state intact.

## Integration

Produce immutable versioned FIB snapshots. Reject stale updates and test failure while publishing a snapshot. Treat recursive next hops, multiple tables and ECMP as later decisions.

The current Qedran NOS static router has no dependency on this proposal. Record replay results and live interoperability separately before considering integration. See the [standards matrix](docs/RFC.md).
