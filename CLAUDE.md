# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A Hadoop Compatible FileSystem (HCFS) plugin that lets Hadoop applications read/write
files in a Ceph cluster via the `ceph://` URI scheme. It is a thin Java adapter: the
real I/O happens in Ceph's native (C++) `libcephfs`, reached through the `com.ceph.*`
JNI bindings. This repo contains only the Hadoop-facing glue plus tests.

Maven coordinates: `com.ceph.fs:cephfs-hadoop`. Published manually to Maven Central
(Sonatype OSSRH) — see `pom.xml` for the `nexus-staging` / `maven-gpg` release config.

## Build & test

```bash
mvn clean package        # compile + build the jar (tests skipped by default)
mvn clean install        # install to local ~/.m2
mvn test -DskipTests=false                       # run the integration tests (needs Ceph)
mvn -Dtest=TestLocalFSContractCreate test -DskipTests=false   # a single test class
```

Targets **Hadoop 3.3.1** (`pom.xml` `hadoop.version`). Compiled with source/target
**Java 8**. Note: Hadoop 3.3.1 officially supports the Java 8 and 11 *runtimes*, not 17.

Surefire is configured with `skipTests=true`, so `mvn package` does NOT run tests (they
need a live Ceph cluster — see below). Pass `-DskipTests=false` to run them. The
`maven-gpg-plugin` only signs on the `verify` phase, so plain `package` won't need a key.

### Tests need a live Ceph filesystem

The tests are **integration tests**, not pure unit tests. They construct a real
`FileSystem` from `conf/core-site.xml`, which points at `ceph://localhost:6789/` and
`/etc/ceph/ceph.conf`. Without a running Ceph cluster + monitor + native `libcephfs`
on the `java.library.path`, the FS tests will fail to connect. They are designed to run
inside the Vagrant box (below), not on a bare dev machine.

- `conf/core-site.xml` — wires the `ceph` scheme to the impl classes and sets the
  default FS. Loaded by `HcfsTestConnector` and copied into test resources by the build.
- `conf/localfs.xml` — the Hadoop FS *contract* spec (which behaviors the FS must honor:
  append, atomic rename, seek, etc.). Drives the `TestLocalFSContract*` tests.
- Test FS selection is pluggable: `HcfsTestConnectorFactory` reads the
  `HCFS_FILE_SYSTEM_CONNECTOR` system property (defaults to `HcfsTestConnector`).

### Frozen Hadoop test jars

`pom.xml` declares two `system`-scope dependencies pointing at
`src/test/resources/hadoop-common-3.0.0-SNAPSHOT*.jar`. These are vendored copies of the
then-unreleased HADOOP-9361 contract-test framework. The main `hadoop-common` dependency
is now `3.3.1`. This split is intentional per the pom comments — be careful not to "clean
up" the system-scope jars.

### libcephfs for Ceph 17+

The `com.ceph:libcephfs` dependency is pinned to `0.80.5` for *compile* only — Maven
Central has nothing newer, but the `com.ceph.fs.CephMount` API used here is stable. To
run against a modern Ceph (17/Quincy, 18/Reef), supply that release's `libcephfs.jar`
(pkg `cephfs-java`) and `libcephfs_jni.so` (pkg `libcephfs-jni`) on the classpath /
`java.library.path`. The stale 2014 `src/main/resources/libcephfs.jar` is legacy and
should eventually be removed.

## Vagrant dev environment

The supported way to build and run the FS tests end-to-end:

```bash
cd resources/vagrant && vagrant up
```

The `Vagrantfile` provisions a single-node Ceph cluster and runs four scripts in order:
`ceph-repo-install.sh` → `ceph-install.sh` → `ceph-fs-create.sh` → `dev-setup.sh`. The
last installs Maven, mounts the repo at `/ceph-hadoop`, and runs `mvn clean package`.
To understand the full setup, read the `Vagrantfile` and those scripts.

## Architecture

All production code lives in `src/main/java/org/apache/hadoop/fs/ceph/`. The layering,
from Hadoop down to native Ceph:

- **`CephFs`** — implements Hadoop's new `AbstractFileSystem` API (for `FileContext`).
  It is a `DelegateToFileSystem` that just forwards to `CephFileSystem`. Registered via
  `fs.AbstractFileSystem.ceph.impl`.
- **`CephFileSystem`** — the heart of the plugin; implements the classic
  `org.apache.hadoop.fs.FileSystem` API (open/create/rename/listStatus/mkdirs/delete,
  block locations, replication, data pools). Registered via `fs.ceph.impl`. This is
  where Hadoop `Path` semantics, permissions/umask, and stripe/pool config get mapped to
  Ceph calls. Known limitation (noted in-file): per-file replication and block size are
  ignored.
- **`CephFsProto`** — an abstract, package-private façade over the native FS operations
  (`open`, `lstat`, `listdir`, `rename`, `read`/`write`, `lseek`, `statfs`, …).
  `CephFileSystem` talks only to this interface. This indirection exists so the native
  layer can be swapped — e.g. mocked — for testing.
- **`CephTalker`** — the production `CephFsProto` implementation. Wraps a
  `com.ceph.fs.CephMount` and translates each façade method into the corresponding
  native libcephfs call, including mount initialization, auth, and config-file loading.
- **`CephInputStream` / `CephOutputStream`** — `FSInputStream` / `OutputStream` adapters
  backed by an open Ceph file descriptor (`fd`), giving Hadoop seekable read and
  streaming write semantics over native read/write.
- **`CephConfigKeys`** — the `ceph.*` configuration key names and defaults (mon address,
  auth id/keyfile/keyring, object size, replication, data pools, root dir, localize
  reads). Extends Hadoop's `CommonConfigurationKeys`.

Data flow: Hadoop API call → `CephFileSystem` (path/permission logic) → `CephFsProto`
(`CephTalker`) → `com.ceph.fs` JNI → native `libcephfs` → Ceph cluster.

## libcephfs dependency

`pom.xml` depends on `com.ceph:libcephfs` (the Java bindings); a copy also sits at
`src/main/resources/libcephfs.jar`. The native `.so` it binds to is provided by the OS
package `libcephfs1` (installed in the Vagrant box via `ceph-install.sh`), not by Maven.
