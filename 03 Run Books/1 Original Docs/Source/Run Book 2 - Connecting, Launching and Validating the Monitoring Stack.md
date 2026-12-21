# Run Book 2: Connecting, Launching and Validating the Monitoring Stack

**Status:** Draft for review | **Owner:** Chiranth Ajjamane Manohar | **User:** `ajjamanc` | **Master node:** `heracles.ucdenver.pvt`

## Purpose

Run Book 1 builds the stack. This run book uses it. It connects to the existing setup, checks that the configuration is correct, launches the exporters on the whole cluster (node_exporter on 16 nodes, the GPU exporter on the GPU nodes), and then puts a load on the CPUs and on each GPU to confirm that the metrics are exposed and move with the load.

Do Run Book 1 first.

## What gets launched

| Exporter | Nodes | Port | Launched through |
|---|---|---|---|
| node_exporter, master node | master node | 9101 | `systemd --user` (Run Book 1) |
| node_exporter, compute nodes | node1 to node16 (16 nodes) | 9101 | A backgrounded `srun` job on each node |
| nvidia_gpu_exporter | node1 (2 × L40S) and node18 (4 × P100) | 9835 | A backgrounded `srun` job on the GPU node, holding its GPUs |

node17 is not managed by SLURM and node18 was `inval` (unusable) the last time it was checked, so their node_exporter targets stay `DOWN`. With the master node and node1 to node16 running, Prometheus shows 17 of 19 targets up in the `prometheus` job.

**Note:** the 16 nodes are node1 to node16. This matches the 17 up targets in Prometheus (the master node plus these 16).

## 1. Connect and check the existing setup

**Step 1: connect.** VPN, then SSH, exactly as in Run Book 1, section 1.

```
ssh ajjamanc@heracles.ucdenver.pvt
```

**Step 2: check that the two services on the master node are running.** Expected for each: `active (running)`. Press `q` to leave the status view.

```
systemctl --user status node_exporter.service
```

```
systemctl --user status prometheus.service
```

![node_exporter.service active (running) on the master node](images/node_exporter_service_active.jpg)

![prometheus.service active (running) on the master node](images/prometheus_service_active.jpg)

**Step 3: check that the Prometheus configuration is valid.** Expected: `SUCCESS: ... is valid prometheus config file syntax`. Do not restart Prometheus until this passes.

```
/home/ajjamanc/chiranth-selfstudy/userspace-execution/new_monitor/bin/promtool check config /home/ajjamanc/chiranth-selfstudy/userspace-execution/new_monitor/etc/prometheus/prometheus.yml
```

![promtool check config returning SUCCESS](images/promtool_check_config.jpg)

**Step 4: check the targets in the configuration.**

```
cat /home/ajjamanc/chiranth-selfstudy/userspace-execution/new_monitor/etc/prometheus/prometheus.yml
```

Expected: the job `prometheus` lists `localhost:9101` and `10.0.0.1:9101` to `10.0.0.18:9101` (19 targets), and the job `gpu_metrics` lists `10.0.0.1:9835` and `10.0.0.18:9835`. Both GPU nodes share the one `gpu_metrics` job, so do not create a second job. Use spaces, never tabs.

**Step 5: check that the two exporter binaries are there.** Each should print a version line. The GPU exporter should show `version 1.3.1`.

```
/home/ajjamanc/chiranth-selfstudy/userspace-execution/new_monitor/bin/node_exporter --version
```

```
/home/ajjamanc/chiranth-selfstudy/userspace-execution/new_monitor/bin/nvidia_gpu_exporter --version
```

If the GPU exporter says `Permission denied`, make it executable:

```
chmod +x /home/ajjamanc/chiranth-selfstudy/userspace-execution/new_monitor/bin/nvidia_gpu_exporter
```

![nvidia_gpu_exporter --version showing version 1.3.1](images/gpu_exporter_version.jpg)

**Step 6: check that the nodes are available.**

```
sinfo
```

You want `idle` (or `mix`, meaning another user's jobs are also on the node) for node1 to node16. A node shown as `down`, `drain` or `inval` cannot run jobs, so its target will stay `DOWN`.

The partition names matter. The CPU nodes (node2 to node16) are in the `-cpu` partitions and the GPU nodes (node1 and node18) are in the `-gpu` partitions, for example `day-long-cpu` and `day-long-gpu`. There is no partition called plain `day-long`. node_exporter runs on `day-long-cpu` for node2 to node16 and on `day-long-gpu` for node1, and the GPU exporter runs on `month-long-gpu`.

![sinfo: CPU nodes node2 to node16 in the -cpu partitions, node1 in the -gpu partitions, node18 inval](images/sinfo_partitions_nodes.jpg)

**Step 7: check that no exporter job of yours is already running.** Port 9101 and port 9835 can each be used by only one process per node, so a second launch would fail or queue.

```
squeue -u ajjamanc
```

Expected: no `node_exporter` or `nvidia_g...` jobs. If some are listed, either use them or cancel them first (section 7).

## 2. Launch node_exporter on the 16 nodes

Compute nodes cannot run `systemd --user` services, so node_exporter runs as a backgrounded `srun` job on each node.

**Step 1: test on one node first.** The flags: `-p` is the partition, `-w` is the node to run on, `-N1` asks for one node, `--ntasks=1` asks for one task, and the trailing `&` puts the job in the background so the terminal stays free.

```
srun -p day-long-cpu -w node2 -N1 --ntasks=1 /home/ajjamanc/chiranth-selfstudy/userspace-execution/new_monitor/bin/node_exporter --web.listen-address=":9101" &
```

**Step 2: check that it answers.** Expected: a long list of lines starting with `# HELP` and `node_`.

```
curl node2:9101/metrics
```

**Step 3: cancel the test job.** The launch script in step 6 starts node2 as well, and a second copy cannot take port 9101. Take the job number from `squeue` and cancel it.

```
squeue -u ajjamanc
```

```
scancel <jobid>
```

**Step 4: put the binary on your PATH.** The launch script starts `node_exporter` by name, so the shell must know where it is. Run this once per login:

```
export PATH=$PATH:/home/ajjamanc/chiranth-selfstudy/userspace-execution/new_monitor/bin
```

**Step 5: check the node list in the launch script.** The launch script is `launch_exporters_cpu.sh` in `tools_self-study-cluster/scripts/`. Open it and look at the `NODES` line:

```
cat /home/ajjamanc/chiranth-selfstudy/tools_self-study-cluster/scripts/launch_exporters_cpu.sh
```

The line must list only the nodes that are up, which are the 16 nodes:

```
NODES="node1,node2,node3,node4,node5,node6,node7,node8,node9,node10,node11,node12,node13,node14,node15,node16"
```

The `PARTITION` line must name both kinds of partition, because node1 is a GPU node and node2 to node16 are CPU nodes. A comma-separated list lets one script use both:

```
PARTITION="day-long-cpu,day-long-gpu"
```

If the lines differ from these (for example node17 or node18 in `NODES`, or `PARTITION="day-long"`), edit them with `nano` (save with Ctrl+O, Enter, then exit with Ctrl+X).

```
nano /home/ajjamanc/chiranth-selfstudy/tools_self-study-cluster/scripts/launch_exporters_cpu.sh
```

**Step 6: launch on all 16 nodes.** The script starts one backgrounded `srun` job per node on the `day-long-cpu` and `day-long-gpu` partitions. Each job runs node_exporter on port 9101 with its output in `/tmp/node_exporter_<node>.log`, and `disown` detaches it from the terminal. Make it executable (`chmod +x` adds the execute permission), move into that directory, and run it.

```
chmod +x /home/ajjamanc/chiranth-selfstudy/tools_self-study-cluster/scripts/launch_exporters_cpu.sh
```

```
cd /home/ajjamanc/chiranth-selfstudy/tools_self-study-cluster/scripts
```

```
./launch_exporters_cpu.sh
```

**Note:** the jobs run on the `day-long` partitions. They are released at the end of the session (section 7), so the time limit does not matter.

⚠ These jobs are tied to your terminal session. They stop if the session ends, so keep the SSH session open and launch them again after any disconnect.

**Step 7: check that the jobs landed.** Expected: 16 `node_exporter` jobs in state `R`, one per node.

```
squeue -u ajjamanc
```

## 3. Launch the GPU exporter on the GPU nodes

The exporter needs a GPU, and the master node has none (it fails there with `couldn't communicate with the NVIDIA driver`). It therefore runs as a SLURM job on the GPU node. The job requests every GPU on the node, because SLURM hides any GPU a job does not request, and the exporter can only see the GPUs its job holds.

**Before launching, check that port 9835 is free on the node.** The check must run on the GPU node, not on the master node. Expected: a list of listening ports in which `9835` does not appear. If a line shows `9835`, another process holds the port.

```
srun -p month-long-gpu -w node1 -N1 --ntasks=1 ss -tupln
```

### Part A: node1 (2 × L40S)

**Step 1: launch.** Flags: `--gres=gpu:2` requests both GPUs (with `--gres=gpu:1` the exporter would show one series per metric instead of two), and `&` keeps the allocation held without blocking the terminal.

```
srun -p month-long-gpu -w node1 -N1 --gres=gpu:2 /home/ajjamanc/chiranth-selfstudy/userspace-execution/new_monitor/bin/nvidia_gpu_exporter &
```

The log should end with `msg="Listening on" address=[::]:9835` and `TLS is disabled`. node1's driver is newer than node18's and reports extra fields (`power_smoothing.*`, `bbx.time_run`) whose names contain units such as `[ms]` and `[W/s]`. The exporter logs these as `level=ERROR` lines, parses them best effort and keeps running, so those lines are expected.

**Step 2: check that the job is running.** Expected: one `nvidia_g...` job in state `R` on `node1`.

```
squeue -u ajjamanc
```

![squeue: the GPU exporter job in state R on node1](images/gpu_squeue_node1_job_running.jpg)

**Step 3: check the data.** Expected: each `nvidia_smi_*` metric appears twice, once per GPU, each with a different `uuid`. Near the top, the `nvidia_gpu_exporter_build_info` line ends with `version="1.3.1"`.

```
curl node1:9835/metrics
```

![curl node1:9835/metrics: each metric is listed once per GPU with two different uuids](images/gpu_curl_node1_metrics.jpg)

### Part B: node18 (4 × P100)

Only if `sinfo` shows node18 as `idle` or `mix`. Last time it showed `inval` in every GPU partition, and SLURM would not start jobs on it.

**Step 1: launch.** `--gres=gpu:4` requests all four GPUs. Request GPUs untyped: SLURM lists node18 as `gpu:L40S:4`, which is wrong (the hardware is 4 × Tesla P100), so a typed request could land on the wrong hardware.

```
srun -p month-long-gpu -w node18 -N1 --gres=gpu:4 /home/ajjamanc/chiranth-selfstudy/userspace-execution/new_monitor/bin/nvidia_gpu_exporter &
```

**Step 2: check that the job is running.**

```
squeue -u ajjamanc
```

![squeue: the GPU exporter job in state R on node18](images/gpu_squeue_node18_job_running.jpg)

**Step 3: check the data.** Expected: four lines per metric, one per P100.

```
curl node18:9835/metrics
```

![curl node18:9835/metrics: each metric listed once per GPU, with four different uuids](images/gpu_curl_node18_metrics.jpg)

⚠ A GPU job holds every GPU it requests, so no other user can use that node's GPUs until you release it (section 7).

## 4. Check that Prometheus and Grafana are collecting

**Step 1: check the targets.** Open the Prometheus tunnel from Run Book 1, section 7, and go to Status → Target health at `http://localhost:9090/targets`. Expected: in the `prometheus` job the master node and node1 to node16 are `UP` and node17 and node18 are `DOWN`. In `gpu_metrics`, the node running the GPU exporter is `UP`. The other one is `DOWN` with `connection refused` while no exporter runs on it.

![Prometheus Target health, gpu_metrics: 10.0.0.1:9835 is UP and 10.0.0.18:9835 is DOWN, connection refused](images/prometheus_target_health_gpu_metrics.jpg)

![Prometheus Target health, prometheus job: 17 / 19 up, with node18 DOWN (no route to host)](images/prometheus_target_health_17_of_19_up.jpg)

**Step 2: count the live targets with a query.** In the Query tab enter the expression below. Expected: `17` for node_exporter, and one for each GPU exporter that is running (change the job name to `gpu_metrics`).

```
count(up{job="prometheus"} == 1)
```

**Step 3: open Grafana.** Open the Grafana tunnel from Run Book 1, section 7, then `http://localhost:3080`.

- **CPU and memory:** Dashboards → Node Exporter Full. Select a node in **Nodename** and check that the panels show data.
- **GPU:** the dashboard imported from ID 14574 (the per-GPU `nvidia_gpu_exporter` dashboard). If it is not imported yet: Dashboards → New → Import, enter `14574`, select the existing Prometheus data source, then Import. Select the **Host** (`10.0.0.1:9835` or `10.0.0.18:9835`) and then a **GPU**. Pick one GPU or All; the panels stay empty if the selector holds anything else.

![Grafana GPU dashboard for node1: Host 10.0.0.1:9835 and the GPU selector listing the two L40S entries](images/grafana_gpu_dashboard_node1.jpg)

![Grafana GPU dashboard for node18: Host 10.0.0.18:9835 and the GPU selector listing the four P100 entries](images/grafana_gpu_dashboard_node18.jpg)

Expected on an idle GPU: P-State P8 (idle) or P0, temperature in the 30s °C, GPU utilization 0%. Panels for XID errors, PCIe throughput and MIG stay empty on the default backend. node18 publishes no fan metric, so Fan shows N/A. The Recovery Action panel shows `Not reported by driver`.

**Login:** username `admin`, password `password`.

## 5. CPU load test

The test puts a known load on every node at once and checks that the metrics show it on every node. A pass means that Runnable and CPU Saturation per Core rise on each node during the load.

**Request the whole node.** A job gets only a small share by default (2 CPUs on a CPU node, and memory limits follow the CPUs requested). To load all 48 CPUs the job must ask for them with `--cpus-per-task=48`, and a GPU job must ask for its GPUs with `--gres`. The CPU load script below already asks for all 48 CPUs.

**Step 1: set the node list.** The script `run_cluster_spike.sh` has a `NODES` line and a `PARTITION` line. `NODES` must list only the nodes that are up, the same 16 as in section 2, and `PARTITION` must name both the CPU and the GPU partition, as in section 2. Open it with `nano` and set:

```
PARTITION="day-long-cpu,day-long-gpu"
NODES="node1,node2,node3,node4,node5,node6,node7,node8,node9,node10,node11,node12,node13,node14,node15,node16"
```

```
nano ~/chiranth-selfstudy/expiriments/quadrant_design/q3_1job_17nodes/run_cluster_spike.sh
```

**Step 2: run the load on every node.** The script starts `spike.py` on each node, one worker per CPU, for 15 seconds (Prometheus scrapes about every 15 seconds, so a shorter spike can be missed). It prints the start and end time.

```
cd ~/chiranth-selfstudy/expiriments/quadrant_design/q3_1job_17nodes
```

```
chmod +x run_cluster_spike.sh
```

```
./run_cluster_spike.sh
```

**Step 3: read the metrics in Grafana.** Open `http://localhost:3080` → **Node Exporter Full**. Set **Nodename** to a node that ran the job (for example `node10`), not `heracles`. Set an absolute time range around the start and end times the script printed. Avoid relative ranges such as "Last 15 minutes", which dilute a short spike. Check **Processes Status** (the **Runnable (Ready for CPU)** line) and **CPU Saturation per Core**.

Expected on the node: Runnable peaks at 49 (48 workers plus the `srun` wrapper on a 48-thread node), and CPU Saturation per Core rises to about 100%.

![The load on node10: Runnable (Ready for CPU) peaks at 49](images/q3_one_job_all_nodes_node10.jpg)

**Step 4: check every node, not only one.** In the Prometheus Query tab run the expression below (the `10m` range must cover the run) and read each instance in the Table view:

```
max_over_time(node_procs_running{job="prometheus"}[10m])
```

Expected: about 49 on every node that ran the job.

**Note:** this check is new. Run it once on the cluster after the CPU load and compare the values with the expected one.

## 6. GPU load test

The CPU load test proves the node metrics. This one proves the GPU metrics, in two steps: compare the exporter with `nvidia-smi` on an idle GPU, then put a load on one GPU at a time and check that only that GPU moves.

### 6.1 Cross-check against nvidia-smi (idle)

The data chain is: the GPU, then `nvidia-smi`, then the exporter, then Prometheus, then Grafana. If the exporter misreads or mislabels a value, every panel is wrong and nothing warns you. `nvidia-smi` is NVIDIA's own tool reading the same GPU directly, so it is the reference.

**Step 1: attach to the running exporter job.** The job already holds the GPUs, so a new `srun` that asks for a GPU would queue. Attach to the running job instead. Take the job number from `squeue -u ajjamanc`.

```
srun --jobid=<jobid> --overlap --pty bash
```

**Step 2: read the GPUs directly.** Inside that shell:

```
nvidia-smi
```

![nvidia-smi on node1: two L40S GPUs at 0% utilization, 0 MiB used of 46068 MiB](images/nvidia_smi_node1.jpg)

**Step 3: read the same values from the exporter, at about the same moment.** Open the Prometheus Query tab and run each metric below, then compare per GPU. The exporter labels each GPU by `uuid`; `nvidia_smi_index` and `nvidia_smi_pci_bus` map a `uuid` to the GPU number in `nvidia-smi`.

```
nvidia_smi_memory_used_bytes
```

```
nvidia_smi_temperature_gpu
```

```
nvidia_smi_power_draw_watts
```

```
nvidia_smi_pstate
```

```
nvidia_smi_utilization_gpu_ratio
```

Expected: the same ballpark, not identical, because the two reads happen at different instants. Memory used and GPU utilization match exactly when the GPUs are idle. Temperature is within about 1 °C. Idle GPUs move between P0 and P8 and change power within seconds, so power and P-State can differ.

One unit to know: `nvidia_smi_memory_used_bytes` is in bytes (34 MiB shows as 3.5651584e+07), even though the help text says MiB.

![nvidia-smi on node18: four Tesla P100 GPUs at P0 and 0% utilization, 34 MiB used on GPU 0 and 1 MiB on the others](images/nvidia_smi_node18.jpg)

### 6.2 Load each GPU in turn

The load program is `util_load` (source `util_load.cu`, in `~/expiriments`). It runs a known schedule of phases on one GPU, so the metrics can be compared with what the GPU is really doing. It always uses CUDA device 0, the first GPU it can see.

**Step 1: attach to the running exporter job.** Use the shell from 6.1. If you have left it, attach again (job number from `squeue -u ajjamanc`). The prompt changes to the GPU node.

```
srun --jobid=<jobid> --overlap --pty bash
```

**Step 2: compile.** `-O2` is optimization level 2 and `-o util_load` names the program. No output means success. Compile on each GPU node (node1 and node18) rather than reusing one binary, because the GPUs differ.

```
cd ~/expiriments
```

```
nvcc -O2 -o util_load util_load.cu
```

**Step 3: run the load on GPU 0.** Each phase is `name:seconds`. This schedule is 15 seconds idle, 60 seconds of full load on every SM, 60 seconds of memory-heavy load, then 15 seconds idle. The program prints the start and end time of each phase.

```
./util_load idle:15 full:60 mem:60 idle:15
```

**Step 4: read the metrics.** In Grafana (GPU dashboard, Host and GPU selected) and in the Prometheus Query tab, set an absolute time range from the printed times. The node's clock and the printed times are Mountain time and Grafana shows your browser's time zone, so either subtract the difference or set the dashboard time zone to America/Denver (Dashboard settings, Time zone).

Expected on the loaded GPU, and only on it:

| Phase | `nvidia_smi_utilization_gpu_ratio` | `nvidia_smi_utilization_memory_ratio` | Other signs |
|---|---|---|---|
| idle | 0 | 0 | P-State P8 or P0, idle power |
| full | 1 | 0 | Power and temperature rise, P-State P0 |
| mem | 1 | 1 | `nvidia_smi_memory_used_bytes` up by about 1 GB (two 512 MB buffers) |

The ratio metrics run from 0 to 1 (a dashboard shows 1 as 100%), although their help text says `[%]`. The other GPU on the node stays at the idle values.

**Step 5: repeat for each GPU.** `util_load` always uses the first GPU it can see, so pick the GPU with `CUDA_VISIBLE_DEVICES`. GPU 1 on node1:

```
CUDA_VISIBLE_DEVICES=1 ./util_load idle:15 full:60 mem:60 idle:15
```

Use 0 and 1 on node1, and 0 to 3 on node18 (if node18 is usable). Each run proves that one GPU's `uuid` series responds and that the `uuid` to GPU-number mapping is right.

**Step 6: leave the node.** This closes only the attached shell. The exporter job keeps running.

```
exit
```

## 7. Release the nodes

The exporter jobs keep running, and the GPU jobs hold the GPUs, until you cancel them. List them and cancel each by job number. Do not use `scancel -u ajjamanc`: it would also stop jobs you want to keep.

```
squeue -u ajjamanc
```

```
scancel <jobid>
```

Run `squeue -u ajjamanc` again to check that the job is gone. Launch again with sections 2 and 3 at the start of each data-collection session.

## Known issues and constraints

- **`systemd --user` works only on the master node.** The exporters on the compute nodes are `srun` jobs tied to your terminal session, which suits an experiment window and not permanent monitoring.
- **A job gets only what it requests.** By default a CPU job gets 2 CPUs, and its memory limit follows the CPUs requested. Ask for `--cpus-per-task=48` to load a whole node.
- **`--gres` sets what is monitored and what is blocked.** The GPU exporter sees only the GPUs its job requests, so check the count after every launch (two series per metric on node1, four on node18).
- **SLURM misreports node18.** It lists `gpu:L40S:4`, but the hardware is 4 × Tesla P100. Request GPUs untyped.
- **Default-backend gaps.** XID, PCIe throughput and MIG panels stay empty, node18 publishes no fan-speed metric, and DCGM profiling counters are unavailable on Pascal GPUs.
- **"Processes Detailed States" shows "No data"** in the Node Exporter Full dashboard. It is a gap in the dashboard, not in the load test.
- **node17 and node18.** node17 is not managed by SLURM and node18 was unusable at the last check, so their node_exporter targets stay `DOWN`.

## Quick reference

| Check | Command | Expected |
|---|---|---|
| Services up | `systemctl --user status prometheus.service` | `active (running)` |
| Config valid | `promtool check config <prometheus.yml>` | `SUCCESS` |
| Jobs running | `squeue -u ajjamanc` | 16 `node_exporter` jobs and the GPU exporter job(s) in state `R` |
| CPU node answers | `curl node2:9101/metrics` | Lines starting with `node_` |
| GPU node answers | `curl node1:9835/metrics` | Lines starting with `nvidia_smi_`, one per GPU |
| Targets up | `count(up{job="prometheus"} == 1)` | `17` |
| CPU load on every node | `./run_cluster_spike.sh` | Runnable peak 49 on each node |
| One GPU loaded | `./util_load idle:15 full:60 mem:60 idle:15` | That GPU's utilization ratio goes to 1, the others stay at 0 |

## Order of work

1. Connect and check the existing setup (section 1).
2. Test one node, cancel it, then launch node_exporter on all 16 nodes (section 2).
3. Launch the GPU exporter on node1, and on node18 if usable (section 3).
4. Check Prometheus and Grafana (section 4).
5. Run the CPU load on every node and check the metrics (section 5).
6. Cross-check the GPUs against `nvidia-smi`, then load each GPU in turn (section 6).
7. Release the nodes (section 7).
