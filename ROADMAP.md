# VRRPv3 roadmap

## 0.1.0 target

- [ ] Define inputs, outputs and rejection rules in the [design](DESIGN.md).
- [ ] Implement the first bounded operation and the [acceptance case](HANDOFF.md) in an isolated test harness.
- [ ] Compare accepted results and rejection classes with an independent reference on identical inputs.
- [ ] Check the [first obligation](PROOFS.md) in AnTT. Record assumptions, a failing control and exact revisions.

## Later milestones

Model Initialize, Backup and Active states with an injected clock. Check address-owner priority, preemption, equal priority tie breaks and stale timers for IPv4 and IPv6.

- [ ] Validate traces before proposing a NOS integration.
- [ ] Publish a compatibility matrix and any gaps. Require separate review for release.
