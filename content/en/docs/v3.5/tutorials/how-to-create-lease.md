---
title: Granting and revoking leases
description: Guide to granting and revoking leases in etcd
weight: 700
---

A lease is a time-to-live (TTL) that keys can be attached to. When the lease
expires or is revoked, etcd automatically deletes every key attached to it.

## Prerequisites

* Install [`etcd` and `etcdctl`](https://etcd.io/docs/v3.5/install/).
* A running `etcd` cluster.

## Terminology

Here are definitions of the commands and flags used in the examples below.

| Term | Definition |
| --- | --- |
| `--endpoints` | A comma-delimited list of machine addresses in the cluster, for example `localhost:2379`. |
| `lease grant` | Creates a new lease with a TTL, given in seconds. Returns a lease ID. |
| `put` | Writes a value to a key. |
| `value` | The value written to the key in the examples below. |
| `--lease` | Attaches a key to a lease, so the key is deleted when the lease expires. |
| `get` | Reads the value of a key. |
| `lease keep-alive` | Refreshes a lease so that it does not expire. |
| `lease revoke` | Expires a lease immediately, deleting all keys attached to it. |

For more information on leases, see
[Interacting with etcd: Grant leases](https://etcd.io/docs/v3.5/dev-guide/interacting_v3/#grant-leases).

## Grant a lease

Grant a lease with a TTL of 300 seconds:

```shell
etcdctl --endpoints=$ENDPOINTS lease grant 300
```

```text
lease 694da254a0390f03 granted with TTL(300s)
```

Attach a key to the lease, so that the key is deleted when the lease expires. Use the lease ID from the previous output:

```shell
etcdctl --endpoints=$ENDPOINTS put sample value --lease=694da254a0390f03
```

```text
OK
```

```shell
etcdctl --endpoints=$ENDPOINTS get sample
```

```text
sample
value
```

Keep the lease alive by refreshing it before it expires. The command keeps running and refreshes the lease until you stop it with Ctrl-C:

```shell
etcdctl --endpoints=$ENDPOINTS lease keep-alive 694da254a0390f03
```

```text
lease 694da254a0390f03 keepalived with TTL(300)
```

## Revoke a lease

Revoke the lease immediately. This also deletes every key attached to it:

```shell
etcdctl --endpoints=$ENDPOINTS lease revoke 694da254a0390f03
```

```text
lease 694da254a0390f03 revoked
```

After the lease is revoked, or after its TTL expires, the attached key is gone. The command returns nothing:

```shell
etcdctl --endpoints=$ENDPOINTS get sample
```
