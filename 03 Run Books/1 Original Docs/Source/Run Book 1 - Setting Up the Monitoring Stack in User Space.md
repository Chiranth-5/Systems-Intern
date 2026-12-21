# Run Book 1: Setting Up the Monitoring Stack in User Space

**Status:** Draft for review | **Owner:** Chiranth Ajjamane Manohar | **User:** `ajjamanc` | **Master node:** `heracles.ucdenver.pvt`

## Purpose

This run book sets up the whole monitoring stack from scratch on the Heracles cluster, in user space, with no root access. It covers connecting to the cluster, creating the workspace, installing the four tools, configuring Prometheus, starting the services on the master node and opening the web interfaces from a local machine.

Launching the exporters on the compute nodes is covered in Run Book 2 (CPU nodes) and Run Book 3 (GPU nodes). Running experiments is covered in Run Book 4. Do this run book first.

## What gets set up

| Component | Port | Runs on | How it is started |
|---|---|---|---|
| node_exporter | 9101 | Master node and every CPU node | Master node: `systemd --user`. Compute nodes: a backgrounded `srun` job (Run Book 2) |
| nvidia_gpu_exporter | 9835 | GPU nodes (node1, node18) | A SLURM job on the GPU node (Run Book 3) |
| Prometheus | 9090 | Master node | `systemd --user` |
| Grafana | 3080 | Master node | Started by hand, as a background process |

Port 9100, the default for node_exporter, is already occupied on the cluster, so node_exporter uses 9101.

## Constraints that shape every step

- **No root.** Everything is installed under `/home/ajjamanc/` and runs as `ajjamanc`.
- **`systemd --user` works only on the master node.** SLURM-managed compute nodes cannot run persistent user services. Anything on a compute node is launched as a backgrounded `srun` job, which is suitable for an experiment window, not for permanent monitoring.
- **The GPU exporter needs a GPU.** It fails on the master node, which has none, so it runs as a SLURM job on a GPU node.
- **YAML takes spaces, never tabs.** A tab in `prometheus.yml` causes a parsing error.

## 1. Connect to the cluster

**Step 1: VPN.** Connect to the university network through the GlobalProtect VPN, host name `dc-vpn.ucdenver.edu`, using your university credentials.

**Step 2: SSH into the master node.**

```
ssh ajjamanc@heracles.ucdenver.pvt
```

The password is the same as your university login password.

## 2. Create the workspace

Everything lives under `/home/ajjamanc/chiranth-selfstudy/`. Create the directories the stack needs. The flag `-p` (`--parents`) creates any missing parent directories and does not fail if a directory already exists.

```
mkdir -p /home/ajjamanc/chiranth-selfstudy/userspace-execution/new_monitor/bin /home/ajjamanc/chiranth-selfstudy/userspace-execution/new_monitor/etc/prometheus /home/ajjamanc/chiranth-selfstudy/userspace-execution/new_monitor/var/prometheus /home/ajjamanc/chiranth-selfstudy/tools_self-study-cluster/packages /home/ajjamanc/chiranth-selfstudy/tools_self-study-cluster/scripts
```

The resulting layout:

```
chiranth-selfstudy/
├── tools_self-study-cluster/
│   ├── packages/                  downloaded archives
│   └── scripts/                   launch scripts (for example launch_exporters_cpu.sh)
└── userspace-execution/
    ├── grafana-v11.0.0/           Grafana
    └── new_monitor/
        ├── bin/                   node_exporter, nvidia_gpu_exporter, prometheus, promtool
        ├── etc/                   node_exporter.service, prometheus.service
        │   └── prometheus/        prometheus.yml
        └── var/
            └── prometheus/        Prometheus time series database (data)
```

## 3. Install the binaries

All binaries go in `new_monitor/bin/`. Each one is a single downloaded file, so installing means downloading, unpacking and making it executable (`chmod +x` adds the execute permission).

**3.1 GPU exporter (nvidia_gpu_exporter v1.3.1).** This is the version installed on 2026-11-04. Confirm the release before downloading another.

```
cd /home/ajjamanc/chiranth-selfstudy/userspace-execution/new_monitor/bin
```

```
wget https://github.com/utkuozdemir/nvidia_gpu_exporter/releases/download/v1.3.1/nvidia_gpu_exporter_1.3.1_linux_x86_64.tar.gz
```

```
tar -xzf nvidia_gpu_exporter_1.3.1_linux_x86_64.tar.gz
```

```
rm -f nvidia_gpu_exporter_1.3.1_linux_x86_64.tar.gz
```

Check it. Expected: `nvidia_gpu_exporter, version 1.3.1`.

```
/home/ajjamanc/chiranth-selfstudy/userspace-execution/new_monitor/bin/nvidia_gpu_exporter --version
```

![./nvidia_gpu_exporter --version in the bin directory, showing version 1.3.1](images/gpu_exporter_version.png)

**3.2 node_exporter, Prometheus and Grafana.** Download each release archive. Replace `<VERSION>` with the release you want to install. Grafana here is 11.0.0.

```
wget https://github.com/prometheus/node_exporter/releases/download/v<VERSION>/node_exporter-<VERSION>.linux-amd64.tar.gz
```

```
wget https://github.com/prometheus/prometheus/releases/download/v<VERSION>/prometheus-<VERSION>.linux-amd64.tar.gz
```

```
wget https://dl.grafana.com/oss/release/grafana-11.0.0.linux-amd64.tar.gz
```

Unpack each with `tar -xzf <file>`. Copy `node_exporter` and `prometheus` (and `promtool`, which ships in the Prometheus archive) into `new_monitor/bin/`, and unpack Grafana into `userspace-execution/grafana-v11.0.0/`.

**3.3 Make the binaries executable.**

```
chmod +x /home/ajjamanc/chiranth-selfstudy/userspace-execution/new_monitor/bin/node_exporter /home/ajjamanc/chiranth-selfstudy/userspace-execution/new_monitor/bin/prometheus /home/ajjamanc/chiranth-selfstudy/userspace-execution/new_monitor/bin/promtool /home/ajjamanc/chiranth-selfstudy/userspace-execution/new_monitor/bin/nvidia_gpu_exporter
```

## 4. Configure Prometheus

**Step 1: write `prometheus.yml`.** Create `/home/ajjamanc/chiranth-selfstudy/userspace-execution/new_monitor/etc/prometheus/prometheus.yml`. It lists every machine Prometheus scrapes. Use spaces, not tabs.

```yaml
scrape_configs:
  - job_name: "prometheus"
    static_configs:
      - targets:
          - "localhost:9101"
          - "10.0.0.1:9101"
          - "10.0.0.2:9101"
          - "10.0.0.3:9101"
          - "10.0.0.4:9101"
          - "10.0.0.5:9101"
          - "10.0.0.6:9101"
          - "10.0.0.7:9101"
          - "10.0.0.8:9101"
          - "10.0.0.9:9101"
          - "10.0.0.10:9101"
          - "10.0.0.11:9101"
          - "10.0.0.12:9101"
          - "10.0.0.13:9101"
          - "10.0.0.14:9101"
          - "10.0.0.15:9101"
          - "10.0.0.16:9101"
          - "10.0.0.17:9101"
          - "10.0.0.18:9101"
        labels:
          cluster: "heracles"
  - job_name: "gpu_metrics"
    static_configs:
      - targets:
          - "10.0.0.1:9835"
          - "10.0.0.18:9835"
        labels:
          cluster: "heracles"
```

Both GPU nodes sit in one `gpu_metrics` job, so they share the label `job="gpu_metrics"`. Do not create a second job for the second GPU node.

This file lists 19 CPU-exporter targets (the master node as `localhost` plus `10.0.0.1` to `10.0.0.18`), and the Prometheus Target health page shows the same 19 (screenshot in section 7). node17 is not managed by SLURM and shows `no route to host` in the screenshot.

**Step 2: validate the file.** Do not start Prometheus until this passes.

```
/home/ajjamanc/chiranth-selfstudy/userspace-execution/new_monitor/bin/promtool check config /home/ajjamanc/chiranth-selfstudy/userspace-execution/new_monitor/etc/prometheus/prometheus.yml
```

Expected: `SUCCESS: ... is valid prometheus config file syntax`. A `FAILED: parsing YAML` message names the line at fault. A tab, or a non-standard dash or quote, is the usual cause.

![promtool check config returning SUCCESS: prometheus.yml is valid prometheus config file syntax](images/promtool_check_config.png)

## 5. Create the user services on the master node

A user service is a small text file that tells `systemd --user` which program to run. Two are needed on the master node: node_exporter and Prometheus.

**Step 1: write `node_exporter.service`** at `/home/ajjamanc/chiranth-selfstudy/userspace-execution/new_monitor/etc/node_exporter.service`:

```ini
[Unit]
Description=Node Exporter
After=network.target

[Service]
ExecStart=/home/ajjamanc/chiranth-selfstudy/userspace-execution/new_monitor/bin/node_exporter --web.listen-address=:9101
Restart=always

[Install]
WantedBy=default.target
```

`--web.listen-address=:9101` makes node_exporter listen on port 9101 instead of the default 9100, which is occupied.

**Step 2: write `prometheus.service`** at `/home/ajjamanc/chiranth-selfstudy/userspace-execution/new_monitor/etc/prometheus.service`. `ExecStart` is one single line:

```ini
[Unit]
Description=Prometheus
After=network.target

[Service]
ExecStart=/home/ajjamanc/chiranth-selfstudy/userspace-execution/new_monitor/bin/prometheus --config.file=/home/ajjamanc/chiranth-selfstudy/userspace-execution/new_monitor/etc/prometheus/prometheus.yml --storage.tsdb.path=/home/ajjamanc/chiranth-selfstudy/userspace-execution/new_monitor/var/prometheus
Restart=always

[Install]
WantedBy=default.target
```

- `--config.file` is the scrape configuration from section 4.
- `--storage.tsdb.path` is the directory where Prometheus keeps its time series database.
- `Restart=always` restarts the service if it stops.

**Step 3: link both files into the user systemd directory.** `ln -s` creates a symbolic link, so the file stays in `new_monitor/etc/` and systemd finds it through the link.

```
mkdir -p /home/ajjamanc/.config/systemd/user
```

```
ln -s /home/ajjamanc/chiranth-selfstudy/userspace-execution/new_monitor/etc/node_exporter.service /home/ajjamanc/.config/systemd/user/
```

```
ln -s /home/ajjamanc/chiranth-selfstudy/userspace-execution/new_monitor/etc/prometheus.service /home/ajjamanc/.config/systemd/user/
```

**Step 4: reload systemd and start both services.** `enable --now` starts the service immediately and starts it again at the next login.

```
systemctl --user daemon-reload
```

```
systemctl --user enable --now node_exporter.service
```

```
systemctl --user enable --now prometheus.service
```

**Step 5: check them.** Expected for each: `active (running)`.

```
systemctl --user status node_exporter.service
```

```
systemctl --user status prometheus.service
```

Press `q` to leave the status view.

node_exporter:

![systemctl --user status node_exporter.service showing active (running)](images/node_exporter_active.png)

Prometheus:

![systemctl --user status prometheus.service showing active (running)](images/prometheus_active.png)

## 6. Start Grafana

Grafana is not a user service. It is started by hand from its own directory and left running in the background (`&`).

```
cd /home/ajjamanc/chiranth-selfstudy/userspace-execution/grafana-v11.0.0
```

```
./bin/grafana server --homepath /home/ajjamanc/chiranth-selfstudy/userspace-execution/grafana-v11.0.0 cfg:default.server.http_port=3080 &
```

- `server` starts the Grafana web server.
- `--homepath` tells Grafana where its own files are.
- `cfg:default.server.http_port=3080` sets the port to 3080.

## 7. Open Prometheus and Grafana from your own computer

Both run on the master node and are not reachable directly from outside the cluster, so you open an SSH tunnel. The flag `-L` forwards a port on your own computer to a port on the cluster. Run each tunnel in its own terminal tab on your **local** machine and leave it open.

**Prometheus (port 9090):**

```
ssh -L 9090:localhost:9090 ajjamanc@heracles.ucdenver.pvt
```

Then open `http://localhost:9090` in your browser and go to Status → Target health.

![Prometheus Target health at localhost:9090/targets: the prometheus job shows 1 / 19 up, because only the master node exporter runs; the compute-node targets are DOWN with connection refused](images/prometheus_target_health.png)

The screenshot was taken before the compute-node exporters were launched. Only the master node (`localhost:9101`) is up, and the other targets are `DOWN` with `connection refused`.

**Grafana (port 3080):**

```
ssh -L 3080:localhost:3080 ajjamanc@heracles.ucdenver.pvt
```

Then open `http://localhost:3080` in your browser.

![Grafana at localhost:3080 showing the Node Exporter Full dashboard with data source prometheus, job prometheus, instance localhost:9101](images/grafana_node_exporter_full.png)

## 8. Connect Grafana to Prometheus and add the dashboards

- Grafana needs one data source, the Prometheus server at `http://localhost:9090`.
- The CPU dashboard is **Node Exporter Full**.
- The GPU dashboard is imported from Grafana dashboard ID `14574` (Dashboards → New → Import, enter the ID, select the Prometheus data source, then Import). Create a separate copy for each GPU node if you want one dashboard per node.

## 9. Check the setup

Work through this list. Each line is a pass or fail check.

| # | Check | Command or place | Expected |
|---|---|---|---|
| 1 | node_exporter is running | `systemctl --user status node_exporter.service` | `active (running)` |
| 2 | node_exporter answers on the master node | `curl localhost:9101/metrics` | A long list of lines starting with `node_` |
| 3 | Prometheus is running | `systemctl --user status prometheus.service` | `active (running)` |
| 4 | Prometheus is healthy | `curl localhost:9090/-/healthy` | `Prometheus Server is Healthy.` |
| 5 | Prometheus sees its targets | `http://localhost:9090` → Status → Target health | `localhost:9101` is `UP`. The compute-node targets are `DOWN` until Run Books 2 and 3 are done |
| 6 | Grafana opens | `http://localhost:3080` | The login page |
| 7 | Grafana reads Prometheus | Node Exporter Full dashboard | Panels show data for the master node |

When all seven pass, the base stack is ready. Continue with Run Book 2 (CPU nodes) and Run Book 3 (GPU nodes).

## Quick reference

| Service | Port | Check command | Access |
|---|---|---|---|
| node_exporter | 9101 | `systemctl --user status node_exporter.service` | Scraped by Prometheus |
| nvidia_gpu_exporter | 9835 | `squeue -u ajjamanc` | Scraped by Prometheus |
| Prometheus | 9090 | `systemctl --user status prometheus.service` | `http://localhost:9090` through a tunnel |
| Grafana | 3080 | Open the page | `http://localhost:3080` through a tunnel |

## Order of work

1. Connect to the VPN and SSH to the master node.
2. Create the workspace.
3. Install the binaries.
4. Configure and validate `prometheus.yml`.
5. Create and start the node_exporter and Prometheus services.
6. Start Grafana.
7. Open the SSH tunnels and browse Prometheus and Grafana.
8. Add the Prometheus data source and the dashboards.
9. Run the checks.
