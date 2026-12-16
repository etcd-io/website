---
title: "etcd Patch Releases: v3.7.5, v3.6.18, v3.5.37"
author: "SIG-Etcd Leads"
date: 2026-12-15
draft: false
---

SIG-etcd has published patch releases for all three supported versions of etcd v3.7.5, v3.6.18 and v3.5.37. These updates include improvements to role-based access control, leases, connection deadlines, fixes for multiple public security vulnerabilities, and bbolt data corruption issues. Users should update etcd as soon as practical.

Updates may be found here:

- [v3.7.5](https://github.com/etcd-io/etcd/releases/tag/v3.7.5)
- [v3.6.18](https://github.com/etcd-io/etcd/releases/tag/v3.6.18)
- [v3.5.37](https://github.com/etcd-io/etcd/releases/tag/v3.5.37)

Official container images are available from [gcr.io](https://gcr.io/etcd-development/etcd).

## Security Updates

This patch release builds etcd with [Go 1.26.12](https://go.dev/doc/devel/release) which includes [multiple security fixes in Go](https://github.com/golang/go/issues?q=%28milestone%3AGo1.27.5+OR+milestone%3AGo1.26.12%29+label%3ACherryPickApproved): CVE-2026-97048, CVE-2026-97050, CVE-2026-97049, CVE-2026-97044, CVE-2026-97047, CVE-2026-97053.

Additional security fixes this release:

- Update `github.com/gorilla/websocket` from `v1.5.3` to `v1.5.4-0.20240701034025-d67f41855da4` to address ~~[GO-2026-6278](https://pkg.go.dev/vuln/GO-2026-6278)~~.
- Update the OpenTelemetry Go API and SDK from `v1.45.0` to `v1.47.0` to address [CVE-2026-128085](https://pkg.go.dev/vuln/GO-2026-6974) and [CVE-2026-128086](https://pkg.go.dev/vuln/GO-2026-6975).
- Update `golang.org/x/net` to `v0.64.0` to address [CVE-2026-78661](https://pkg.go.dev/vuln/GO-2026-6860), [CVE-2026-97045](https://pkg.go.dev/vuln/GO-2026-6866), [CVE-2026-97044](https://pkg.go.dev/vuln/GO-2026-7051), [CVE-2026-97047](https://pkg.go.dev/vuln/GO-2026-7052).

## Bug Fixes

This release fixes the following in all supported versions:

- [RBAC authorization range bypass](https://github.com/etcd-io/etcd/pull/23013)
- [Short-TTL leases revoked early](https://github.com/etcd-io/etcd/issues/22847)
- [Missing rafthttp stream read/write deadlines](https://github.com/etcd-io/etcd/issues/22638)

## bbolt patch releases

This etcd release also updates bbolt to [v1.5.1](https://github.com/etcd-io/bbolt/releases/tag/v1.5.1) in v3.7.5, [v1.4.4](https://github.com/etcd-io/bbolt/releases/tag/v1.4.4) in v3.6.18, and [v1.3.13](https://github.com/etcd-io/bbolt/releases/tag/v1.3.13) in v3.5.37. All three bbolt releases include these two fixes:

- Fix [persisting incorrect free page IDs when deleting a bucket with multiple nested buckets](https://github.com/etcd-io/bbolt/pull/1305)
- Fix [Check overflow pages for reachable-freed corruption in `Tx.Check`](https://github.com/etcd-io/bbolt/pull/1372)

Each release also has its own list of fixes. See the bbolt changelogs:

- [v1.5.1](https://github.com/etcd-io/bbolt/blob/main/CHANGELOG/CHANGELOG-1.5.md#v1512026-12-07)
- [v1.4.4](https://github.com/etcd-io/bbolt/blob/main/CHANGELOG/CHANGELOG-1.4.md#v1442026-12-07)
- [v1.3.13](https://github.com/etcd-io/bbolt/blob/main/CHANGELOG/CHANGELOG-1.3.md#v13132026-12-07)

We are grateful to bbolt's contributors for ensuring that etcd storage is fast and trustworthy.

## Other changes

For the full list of changes, see the changelogs:

- [v3.7.5](https://github.com/etcd-io/etcd/blob/main/CHANGELOG/CHANGELOG-3.7.md)
- [v3.6.18](https://github.com/etcd-io/etcd/blob/main/CHANGELOG/CHANGELOG-3.6.md)
- [v3.5.37](https://github.com/etcd-io/etcd/blob/main/CHANGELOG/CHANGELOG-3.5.md)

## Reporting Credits

Thank you to [Elias Hasas](https://github.com/zer0d4y5), and [Shubham Agarwal](https://github.com/shubham3-ucb) and the UC Berkeley Sky Lab for reporting some of the security issues patched in this release.  If you find a security issue in etcd, please report it [through the github form](https://github.com/etcd-io/etcd/security/advisories/new).
