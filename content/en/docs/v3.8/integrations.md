---
title: Libraries and tools
weight: 1300
description: A listing of etcd tools and client libraries
---

Note that third-party libraries and tools (not hosted on <https://github.com/etcd-io>) mentioned below are not tested or maintained by the etcd team. Before using them, users are recommended to read and investigate them.

## Official tools

The following tools are maintained by the etcd and Kubernetes projects.

### Maintained by etcd

- [etcdctl](https://github.com/etcd-io/etcd/tree/main/etcdctl) - A command line client for etcd
- [etcdutl](https://github.com/etcd-io/etcd/tree/main/etcdutl) - A command line administration utility for operating directly on etcd data files, such as restoring snapshots and defragmenting offline members
- [benchmark](https://github.com/etcd-io/etcd/tree/main/tools/benchmark) - A low-level benchmark tool for measuring etcd performance
- [rw-heatmaps](https://github.com/etcd-io/etcd/tree/main/tools/rw-heatmaps) - A mixed read/write performance evaluation tool for etcd clusters
- [etcd-dump-db](https://github.com/etcd-io/etcd/tree/main/tools/etcd-dump-db) - A command line utility for inspecting the contents of an etcd backend database file
- [etcd-dump-logs](https://github.com/etcd-io/etcd/tree/main/tools/etcd-dump-logs) - A command line utility for inspecting etcd write-ahead log (WAL) files
- [etcd-dump-metrics](https://github.com/etcd-io/etcd/tree/main/tools/etcd-dump-metrics) - A command line utility for listing the metrics exposed by an etcd server, for the main branch, a given endpoint, or a given version
- [etcd-operator](https://github.com/etcd-io/etcd-operator) - The official Kubernetes operator for etcd
- [auger](https://github.com/etcd-io/auger) - Directly access data objects stored in etcd by Kubernetes

### Maintained by Kubernetes

- [etcd-manager](https://github.com/kubernetes-sigs/etcd-manager) - Manages etcd clusters on cloud or bare-metal hosts, including peer discovery, membership changes, and periodic backups. Used by kOps.

## Third-party tools

- [etcd-tui](https://github.com/olamilekan000/etcd-tui) - A modern terminal user interface (TUI) for interacting with your etcd database. Navigate keys, view values, filter data, and manage your etcd cluster directly from your terminal.
- [etcdfinder](https://etcdfinder.github.io) - A lightning-fast, modern web UI for etcd with instant search. Supports both etcd v2 and v3.
- [LibreDB Studio](https://github.com/libredb/libredb-studio) - A self-hosted, web-based database IDE with etcd v3 support. Browse keys by prefix, run a subset of etcdctl commands, and edit values. Kubernetes-aware: writes under Kubernetes key prefixes are refused.
- [etcd-backup-restore](https://github.com/gardener/etcd-backup-restore) - Utility to periodically and incrementally backup and restore the etcd.
- [etcd-druid](https://github.com/gardener/etcd-druid) - A Kubernetes operator to deploy etcd clusters and manage day-2 operations.
- [etcd-defrag](https://github.com/ahrtr/etcd-defrag) - An easier to use and smarter etcd defragmentation tool.
- [etcdhelper](https://github.com/tsonglew/intellij-etcdhelper) - An intellij platform plugin for etcd.
- [etcd-workbench](https://github.com/tzfun/etcd-workbench) - A UI client for etcd v3, available as a desktop application and a web package.
- [etcdv3-browser](https://github.com/rustyx/etcdv3-browser) - A web UI for browsing, and optionally editing, etcd v3 keys.
- [etcdedit](https://github.com/ahmetb/etcdedit) - Directly edit Kubernetes resources stored in etcd.
- [koff](https://github.com/gmeghnag/koff) - Inspect Kubernetes manifests and etcd snapshots offline.
- [talos-backup](https://github.com/siderolabs/talos-backup) - An etcd snapshotter for Talos Linux clusters.

## Libraries

The sections below list etcd client libraries by language.

### Go

- [etcd/client/v3](https://github.com/etcd-io/etcd/tree/main/client/v3) - The officially maintained Go client for v3

### Java

- [etcd-io/jetcd](https://github.com/etcd-io/jetcd) - The officially maintained Java client for v3

### Perl

- [hexfusion/perl-net-etcd](https://github.com/hexfusion/perl-net-etcd) - Supports v3 grpc gateway HTTP API

### Python

- [openstack/etcd3gw](https://github.com/openstack/etcd3gw) - Client for v3 using the grpc gateway HTTP API
- [martyanov/aetcd](https://github.com/martyanov/aetcd) - asyncio client for v3
- [lablup/etcd-client-py](https://github.com/lablup/etcd-client-py) - Client for v3, a Python binding to the Rust [etcd-client](https://github.com/etcdv3/etcd-client) crate
- [XuanYang-cn/pyetcd](https://github.com/XuanYang-cn/pyetcd) - Client for v3, published on PyPI as `etcd-sdk-python`

### Node

- [microsoft/etcd3](https://github.com/microsoft/etcd3) - Supports v3

### C++

- [etcd-cpp-apiv3/etcd-cpp-apiv3](https://github.com/etcd-cpp-apiv3/etcd-cpp-apiv3) - Supports v3

### Erlang

- [zhongwencool/eetcd](https://github.com/zhongwencool/eetcd) - Supports v3+ (GRPC only)

### Elixir

- [team-telnyx/etcdex](https://github.com/team-telnyx/etcdex) - Supports v3+ (GRPC only)

### .NET

- [shubhamranjan/dotnet-etcd](https://github.com/shubhamranjan/dotnet-etcd) - Supports v3+ (GRPC only)
- [SimplifyNet/Etcd.Microsoft.Extensions.Configuration](https://github.com/SimplifyNet/Etcd.Microsoft.Extensions.Configuration) - An etcd-backed configuration provider for `Microsoft.Extensions.Configuration`

### PHP

- [aternosorg/php-etcd](https://github.com/aternosorg/php-etcd) - Supports v3 (GRPC)

### Rust

- [etcdv3/etcd-client](https://github.com/etcdv3/etcd-client) - Supports v3

### Lua

- [api7/lua-resty-etcd](https://github.com/api7/lua-resty-etcd) - Supports v3 (grpc gateway HTTP API)

## Deployment tools

### Kubernetes operators and installers

- [cozystack/etcd-operator](https://github.com/cozystack/etcd-operator) - A community-driven Kubernetes operator for etcd.
- [Charmed etcd](https://github.com/canonical/charmed-etcd-operator) - A Juju charm that deploys and operates etcd on virtual machines.
- [kubespray](https://github.com/kubernetes-sigs/kubespray) - Ansible playbooks for deploying Kubernetes, including its etcd cluster.

### Chef cookbooks

- [sous-chefs/etcd](https://github.com/sous-chefs/etcd)

## Projects using etcd

- [etcd Raft users](https://github.com/etcd-io/raft/blob/main/README.md#notable-users) - projects using etcd's raft library implementation.
- [Apache APISIX](https://github.com/apache/apisix) - An API gateway that uses etcd as its configuration store.
- [kubernetes/kubernetes](https://github.com/kubernetes/kubernetes) - Container cluster manager introduced by Google.
- [spf13/viper](https://github.com/spf13/viper) - Go configuration library, reads values from ENV, pflags, files, and etcd with optional encryption
- [lytics/metafora](https://github.com/lytics/metafora) - Go distributed task library
- [Vitess](https://vitess.io/) - Vitess is a database clustering system for horizontal scaling of MySQL.
- [OpenStack](https://github.com/openstack/governance/blob/master/reference/base-services.rst) - OpenStack services can rely on etcd as a base service.
- [CoreDNS](https://github.com/coredns/coredns/tree/master/plugin/etcd) - CoreDNS is a DNS server that chains plugins, part of CNCF and Kubernetes
- [Uber M3](https://github.com/m3db/m3) - M3: Uber’s Open Source, Large-scale Metrics Platform for Prometheus
- [Patroni](https://github.com/patroni/patroni) - A template for PostgreSQL High Availability with ZooKeeper, etcd, or Consul
- [Trillian](https://github.com/google/trillian) - Trillian implements a Merkle tree whose contents are served from a data storage layer, to allow scalability to extremely large trees.
- [purpleidea/mgmt](https://github.com/purpleidea/mgmt) - Next generation distributed, event-driven, parallel config management!
- [Portworx/kvdb](https://docs.portworx.com/portworx-enterprise/concepts/kvdb-for-portworx/internal-kvdb) - The internal kvdb for storing Portworx cluster configuration.
- [Apache Pulsar](https://pulsar.apache.org/) - Apache Pulsar is an open-source, distributed messaging and streaming platform built for the cloud.
- [Cilium](https://github.com/cilium/cilium) - eBPF-based networking, security, and observability for Kubernetes; can use etcd as its key-value store.
- [Calico](https://github.com/projectcalico/calico) - Networking and network security for Kubernetes; supports etcd as a datastore.
- [Milvus](https://github.com/milvus-io/milvus) - A vector database that stores metadata and performs service discovery with etcd.
- [TiDB PD](https://github.com/tikv/pd) - The placement driver for TiDB and TiKV, which embeds etcd.
- [Traefik](https://github.com/traefik/traefik) - A cloud native application proxy that can read its configuration from etcd.
- [JuiceFS](https://github.com/juicedata/juicefs) - A distributed POSIX file system that supports etcd as a metadata engine.
- [SeaweedFS](https://github.com/seaweedfs/seaweedfs) - A distributed storage system that supports etcd as a filer metadata store.
- [Grafana Mimir](https://github.com/grafana/mimir) - A scalable long-term metrics store for Prometheus that supports etcd as a hash ring key-value store.
- [Cortex](https://github.com/cortexproject/cortex) - A horizontally scalable Prometheus-compatible metrics store that supports etcd as a hash ring key-value store.
- [Karmada](https://github.com/karmada-io/karmada) - A multi-cluster Kubernetes management system whose control plane stores state in etcd.
- [Kamaji](https://github.com/clastix/kamaji) - Hosted Kubernetes control planes that can use etcd as the tenant datastore.
- [go-zero](https://github.com/zeromicro/go-zero) - A Go microservices framework that uses etcd for service discovery.
- [Apache Dubbo-go](https://github.com/apache/dubbo-go) - The Go implementation of Apache Dubbo, with etcd as a service registry option.
- [Flannel](https://github.com/flannel-io/flannel) - A network fabric for containers that can store its configuration in etcd.
- [Apache ShardingSphere](https://github.com/apache/shardingsphere) - A distributed database ecosystem that supports etcd as a cluster-mode repository.
