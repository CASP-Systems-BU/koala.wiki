
## Summary

We need TiKV cluster for 2 purposes:

1. Use its built-in system monitoring tools for system level metric monitoring e.g. cpu util, disk I/O
2. External state access baseline

[Start a TiKV cluster](#start-a-tikv-cluster) <br>
[Delete a TiKV cluster](#delete-a-tikv-cluster) <br>
[Monitor system metrics](#monitor-system-metrics) <br>
[Check region (key group) info](#check-region-(key-group)-info)

## Start a TiKV cluster

### 1. Configure topology.yaml

Update the `/scripts/tikv/topology.yaml` config file. We need to update the following sections in this file:

- Update user name under `global` section. This should align with your ssh user name for the cluster.
```yaml
global:
  user: "lei"
```

- Update the `monitoring_servers:` section. This should include all nodes we want to monitor - all machines in the cluster
```yaml
monitoring_servers:
  - host: 10.10.1.1
  - host: 10.10.1.2
  - host: 10.10.1.3
```
- Update the `tikv_servers:` section. This should include all nodes for distributed TiKV cluster. We use this only for running External state access baseline.
```yaml
tikv_servers:
  - host: 10.10.1.1
```
- For other section, we put 10.10.1.1 as default root machine address. We need to change it only if we use different private IP subnet range e.g. 192.160.X.X/X.

### 2. Download and install TiKV

- Download and install
```bash
curl --proto '=https' --tlsv1.2 -sSf https://tiup-mirrors.pingcap.com/install.sh | sh
```

- Export the executable path. Based on default shell setup on your OS, we may need to source `~/.bashrc`, `~/.bash_profile`, or others.
```bash
source ~/.bashrc
```

- Verify the install:
```bash
tiup --version
```

### 3. Update TiUP client (recommended)

```bash
tiup update --self && tiup update cluster
```

### 4. Deploy the cluster

```bash
cd /scripts/tikv
tiup cluster deploy my-tikv-cluster v8.0.0 topology.yaml -y
tiup cluster start my-tikv-cluster --init -y
```
Note: if id_ed25519 is used, explicitly specify the key location
```bash
tiup cluster deploy my-tikv-cluster v8.0.0 topology.yaml --identity_file /root/.ssh/id_ed25519 -y
```


### 5. (Optional) Cmd to monitor the cluster

- List all clusters
```bash
tiup cluster list
```

- Check cluster status
```bash
tiup cluster display my-tikv-cluster
```

## Delete a TiKV cluster

### 1. Stop the cluster

```bash
tiup cluster stop my-tikv-cluster -y
```

### 2. Destroy and delete the cluster (clean up data and everything)

```bash
tiup cluster destroy my-tikv-cluster
```

## Monitor system metrics

All nodes under `monitored_servers:` section of the `topology.yaml` file starts a monitoring deamon for system metrics. Access the dashboard:

```
http://<root_ip_or_hostname>:3000
```

Default user name and password: admin

### 1. CPU utils in % - 100% indicates fully utilized 1 core
```
sum by (instance) (irate(node_cpu_seconds_total{k8s_cluster="$k8s_cluster", tidb_cluster="$tidb_cluster", mode="user"}[1m]) ) * 100 + sum by (instance) (irate(node_cpu_seconds_total{k8s_cluster="$k8s_cluster", tidb_cluster="$tidb_cluster", mode="system"}[1m]) ) * 100
```

### 2. Disk utilized capacity
```
(node_filesystem_size_bytes - node_filesystem_avail_bytes)
    / node_filesystem_size_bytes
```

## Check region (key group) info

### 1. List all regions

```bash
tiup ctl:v8.0.0 pd --pd <pd_ip>:2379 region
```

### 2. Inspect a specific region

```bash
tiup ctl:v8.0.0 pd --pd <pd_ip>:2379 region <region_id>
```
