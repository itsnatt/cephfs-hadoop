# Deploying the CephFS Hadoop plugin

How to build the plugin and wire it into a Hadoop cluster against **Ceph 17+
(Quincy/Reef)** with **Hadoop 3.3.1**.

> Runtime notes:
> - Run on a **Java 11** JVM. Hadoop 3.3.1 officially supports Java 8 and 11, not 17.
> - The `libcephfs.jar` you deploy **must** come from the same Ceph release as your
>   cluster. Do not use the 0.80.5 artifact from Maven Central or the stale
>   `src/main/resources/libcephfs.jar` (2014).

## 1. Build the plugin jar

```bash
mvn clean package          # produces target/cephfs-hadoop-0.80.6.jar
```

This jar contains only the adapter classes (`org.apache.hadoop.fs.ceph.*`, ~31 KB). At
runtime it needs two external pieces: the Ceph Java bindings (`libcephfs.jar`) and the
native Ceph libraries (`.so`).

## 2. Copy components to every Hadoop node

Deploy to all nodes (NameNode, DataNodes, and any client that resolves `ceph://`):

| File | Source | Destination |
|---|---|---|
| `cephfs-hadoop-0.80.6.jar` | the build above | `$HADOOP_HOME/share/hadoop/common/lib/` |
| `libcephfs.jar` | Ceph package `cephfs-java` | `$HADOOP_HOME/share/hadoop/common/lib/` |
| `libcephfs_jni.so`, `libcephfs.so` | Ceph packages `libcephfs-jni`, `libcephfs2` | already in `/usr/lib64/` |

Locate the native libs if unsure:

```bash
rpm -ql libcephfs-jni libcephfs2 2>/dev/null | grep '\.so'
# or: find /usr -name 'libcephfs_jni.so*'
```

## 3. Point Hadoop at the native libraries

In `$HADOOP_HOME/etc/hadoop/hadoop-env.sh` on every node:

```bash
export HADOOP_OPTS="$HADOOP_OPTS -Djava.library.path=/usr/lib64:$HADOOP_HOME/lib/native"
# alternative: export LD_LIBRARY_PATH=/usr/lib64:$LD_LIBRARY_PATH
```

Without this you get `UnsatisfiedLinkError: ... libcephfs_jni`.

## 4. Configure `core-site.xml`

Minimal configuration — register the `ceph://` scheme and point at the monitor + ceph.conf:

```xml
<configuration>
  <!-- FileSystem implementation registration (REQUIRED) -->
  <property>
    <name>fs.ceph.impl</name>
    <value>org.apache.hadoop.fs.ceph.CephFileSystem</value>
  </property>
  <property>
    <name>fs.AbstractFileSystem.ceph.impl</name>
    <value>org.apache.hadoop.fs.ceph.CephFs</value>
  </property>

  <!-- Default FS = Ceph monitor (host:port). Default port 6789 -->
  <property>
    <name>fs.defaultFS</name>
    <value>ceph://your-mon-host:6789/</value>
  </property>

  <!-- Ceph config file on this node -->
  <property>
    <name>ceph.conf.file</name>
    <value>/etc/ceph/ceph.conf</value>
  </property>

  <!-- cephx auth identity, e.g. "admin" (no "client." prefix) -->
  <property>
    <name>ceph.auth.id</name>
    <value>admin</value>
  </property>
  <property>
    <name>ceph.auth.keyring</name>
    <value>/etc/ceph/ceph.client.admin.keyring</value>
  </property>

  <!-- CephFS data pool used for new files -->
  <property>
    <name>ceph.data.pools</name>
    <value>cephfs_data</value>
  </property>
</configuration>
```

### All recognized keys

From `CephConfigKeys` and `CephTalker.initialize()`:

| Key | Purpose | Default |
|---|---|---|
| `ceph.conf.file` | path to `ceph.conf` | (none) |
| `ceph.auth.id` | cephx user | (none) |
| `ceph.auth.keyring` | keyring path | (none) |
| `ceph.auth.keyfile` | keyfile path | (none) |
| `ceph.mon.address` | monitor (when not in the URI) | (none) |
| `ceph.conf.options` | extra options `k=v,k=v` | (none) |
| `ceph.data.pools` | data pool(s) | (none) |
| `ceph.replication` | default replication | 3 |
| `ceph.root.dir` | CephFS subdir to mount as root | `/` |
| `ceph.localize.reads` | read from local replicas | true |
| `ceph.object.size` | object size | 64 MB |

The monitor may be given in the URI (`ceph://host:port/`) **or** via
`ceph.mon.address` — the URI wins when both are present.

## 5. Verify

```bash
hadoop fs -ls ceph://your-mon-host:6789/
hadoop fs -mkdir ceph://your-mon-host:6789/test
hadoop fs -put localfile.txt ceph://your-mon-host:6789/test/
```

If `fs.defaultFS` is already `ceph://...`, plain paths work: `hadoop fs -ls /`.
