---
name: kunpeng-bluezone-deploy
description: "Use when installing or configuring docker / kubernetes on the Kunpeng ARM64 blue-zone openEuler servers, or when composing docker run commands for them (URMA/UB devices, shared memory, hugepages, GPU). Trigger on 鲲鹏 / 蓝区装机 / 装 docker / 装 k8s / kubeadm / docker run / urma 设备 / 大页 / --shm-size / --gpus."
version: 1.0.0
user-invocable: true
---

# 鲲鹏蓝区服务器 Docker/K8s 安装部署手册

> **运行时取真值**：本文以鲲鹏蓝区 openEuler 24.03 LTS-SP4 aarch64 机器（hw49 / hw50）实测为准的
> 快照；新机器动手前先用第 1 节自检命令确认版本/设备/大页/GPU。蓝区访问链路见 `huawei-bluezone` skill。

## 1. 自检（装机前 / 排障时）

```bash
cat /etc/os-release | grep PRETTY; uname -m
docker --version 2>/dev/null; docker info 2>/dev/null | grep -E "Server Version|Cgroup|Runtime"
rpm -qa | grep -iE "docker|kube|containerd"
systemctl is-active docker kubelet containerd
ls /dev/uburma /dev/ummu 2>&1          # URMA 设备存在性
grep -i huge /proc/meminfo             # 大页总量
nvidia-smi 2>&1 | head -3              # GPU / NVIDIA 驱动存在性
df -h / /home | tail -2; free -h | head -2
```

蓝区真值快照（2026-12-30，hw49）：

| 项 | 实测值 |
|---|---|
| OS | openEuler 24.03 (LTS-SP4), aarch64 |
| docker | `docker-engine-18.09.0-358.oe2403sp4.aarch64`（openEuler 源 rpm），cgroupfs，runc |
| k8s | `kubeadm/kubelet/kubectl-1.34.13-150500.1.1.aarch64` + `kubernetes-cni-1.7.1` |
| URMA 设备 | `/dev/uburma`（`bonding_dev_0`、`udmac*`）、`/dev/ummu`（驱动创建） |
| 大页 | `HugePages_Total: 16536`（2MB 页 ≈ 32G），**未**挂 `/mnt/hugepages` |
| GPU | 无（`nvidia-smi: command not found`），第 5.4 节为模板 |

## 2. Docker 安装（openEuler 24.03 SP4 aarch64）

```bash
# openEuler 源自带 docker-engine，通常无需 docker-ce 官方源
dnf install -y docker-engine
systemctl enable --now docker
docker info        # 验证 Server Version / storage driver (overlay2)
```

- 蓝区当前为 docker 18.09：**没有 `--gpus`**（19.03 才引入），GPU 见第 5.4 节替代写法。
- cgroup driver 为 `cgroupfs`；k8s 1.3x 默认 `systemd`，两者要统一（改 kubelet 配置的
  `cgroupDriver` 或 containerd 侧对齐）。现有集群以 `/var/lib/kubelet/config.yaml` 为准。
- 需要非 root 使用把用户加 `docker` 组；共享宿主机建议仍以 root 操作为主。

## 3. Kubernetes 安装（kubeadm 路线）

```bash
# 1) 基础组件（openEuler 源）
dnf install -y kubeadm kubelet kubectl kubernetes-cni
systemctl enable kubelet   # 此时启动失败属正常，kubeadm init/join 后拉起

# 2) 前置
swapoff -a && sed -i '/swap/d' /etc/fstab
cat >>/etc/sysctl.d/k8s.conf <<'EOF'
net.ipv4.ip_forward = 1
net.bridge.bridge-nf-call-iptables = 1
EOF
sysctl --system
# 另需主机名/hosts 正确；按需放行 6443/10250/2379/2380/10248 等端口

# 3) control-plane
kubeadm init --pod-network-cidr=<cidr> \
  --apiserver-advertise-address=<主节点IP> \
  --kubernetes-version=v1.34.13
export KUBECONFIG=/etc/kubernetes/admin.conf
# 单控制面集群如需调度业务 pod：去掉 control-plane taint 或配置容忍

# 4) worker 加入
kubeadm join <主节点IP>:6443 --token <token> --discovery-token-ca-cert-hash sha256:<hash>
```

蓝区参考形态：hw49 = control-plane（`21-49`）、hw50 = worker（`21-50`），双节点 Ready：
`kubectl --kubeconfig=/etc/kubernetes/admin.conf get nodes`。
URMA 相关由 `urma-kubeadm-device-plugin.service`（暴露 `unifiedbus.com/ub-net-device: 1`）与
`urma-kubeadm-route.service`（`urma-k8s0` 路由）提供；`urma-k8s0` 的 FORWARD iptables 规则是
运行时添加，**重启可能丢失**：
`iptables -I FORWARD 1 -i urma-k8s0 -j ACCEPT`（以及 `-o urma-k8s0` 对向）。
重置节点：`kubeadm reset` + 清理 `/var/lib/etcd`、`/etc/kubernetes`（共享机器先确认）。

## 4. docker 与 k8s 并存的镜像导入

kubeadm 部署的 kubelet 用 containerd（`/run/containerd/containerd.sock`，namespace `k8s.io`），
docker 构建的镜像需导入 containerd 才能被 pod 使用：

```bash
docker save -o img.tar <image>
ctr --address /run/containerd/containerd.sock -n k8s.io images import img.tar
ctr --address /run/containerd/containerd.sock -n k8s.io images ls | grep <image>  # 必须复核
kubectl --kubeconfig=/etc/kubernetes/admin.conf get nodes -o wide                 # DiskPressure=False
```

- kubelet imageGC 会删除未使用镜像，导入后尽快部署并复核存在。
- 蓝区 ctr 路径：hw49 `/usr/local/k8s-containerd/bin/ctr`，hw50 `/usr/bin/ctr`。
- 蓝区已封装脚本：`/home/w00921547/mooncake-hw/scripts/import-runtime-image.sh`（自动探测 ctr）。

## 5. 示例 docker 启动命令（按需组合）

### 5.1 URMA/UB 设备（UnifiedBus 传输，如 Mooncake、RDMA 类应用）

```bash
docker run -d --name ub-app \
  --net=host --privileged \
  -v /dev/uburma:/dev/uburma \
  -v /dev/ummu:/dev/ummu \
  -e MOONCAKE_PROTOCOL=ub \
  -e MOONCAKE_DEVICE=bonding_dev_0 \
  <image>
```

- `--net=host`：UB 设备寻址/路由依赖宿主网络栈（`urma-k8s0`），bridge/NAT 下不可用。
- `--privileged`：UB 设备 mmap 与队列注册所需；最小权限替代为
  `--device /dev/uburma/bonding_dev_0 --cap-add=IPC_LOCK`，但共享宿主机/复杂场景建议直接用 privileged。
- 设备节点由驱动创建（`/dev/uburma/bonding_dev_0`、`udmac*`、`/dev/ummu`），`urma_admin` 可查设备。
- k8s pod 等价：`privileged: true` + `hostNetwork: true` + hostPath 挂 `/dev/uburma`、`/dev/ummu`。

### 5.2 共享内存（大 /dev/shm 与跨进程共享）

```bash
docker run -d --name shm-app \
  --pid=host --shm-size=16g \
  <image>
```

- `--shm-size=16g`：容器 `/dev/shm` 默认仅 64M，IPC 大对象必调。
- `--pid=host`：与宿主共享 PID namespace（进程可见/协作、按 pid 共享 shm 等）。
  若只需要跨容器共享内存，用 `--ipc=host` 或 `--ipc=container:<name>` 即可，不必 `--pid=host`。
- k8s pod 等价：`emptyDir: {medium: Memory, sizeLimit: 16Gi}`（共享内存），
  `shareProcessNamespace: true` 对应 pid 共享。
- `--shm-size` 是 tmpfs 共享内存，与大页（5.3 hugetlbfs）是两回事，性能敏感负载按需选大页。

### 5.3 大页（HugePages / hugetlbfs）

```bash
docker run -d --name hp-app \
  -v /mnt/hugepages:/mnt/hugepages \
  --cap-add=IPC_LOCK \
  <image>
```

宿主机前置（hw49 已预留 32G 大页，但未挂载 `/mnt/hugepages`）：

```bash
grep -i huge /proc/meminfo                       # 确认 HugePages_Total
mkdir -p /mnt/hugepages
mount -t hugetlbfs nodev /mnt/hugepages
echo 'nodev /mnt/hugepages hugetlbfs defaults 0 0' >> /etc/fstab   # 持久化
# 调整大页数量（尽量开机早期设置，减少碎片）：
sysctl vm.nr_hugepages=<n>
```

- 应用按文件路径 mmap `/mnt/hugepages/<file>`；容器内 `grep Huge /proc/meminfo` 验证可见。
- k8s pod 等价：`resources.limits: {hugepages-2Mi: <size>}` + `emptyDir: {medium: HugePages}`。

### 5.4 GPU（NVIDIA，模板——蓝区无 GPU 未实测）

```bash
docker run --gpus all --runtime=nvidia <image>
```

- 前提：宿主机 NVIDIA 驱动 + `nvidia-container-toolkit`，且 **docker ≥ 19.03**（`--gpus` 引入）。
  蓝区 hw49/hw50 无 GPU 且 docker 18.09，使用前先 `nvidia-smi`、`docker info | grep -i nvidia`，
  并注册 runtime：`nvidia-ctk runtime configure --runtime=docker`。
- 旧 docker（如蓝区 18.09）替代写法：注册 nvidia runtime 后用
  `--runtime=nvidia -e NVIDIA_VISIBLE_DEVICES=all`。
- k8s pod 等价：装 nvidia-device-plugin 后 `resources.limits: {nvidia.com/gpu: 1}`。

### 5.5 组合示例（Mooncake UB + 大 shm）

```bash
docker run -d --name mooncake-app \
  --net=host --privileged --pid=host \
  --shm-size=16g \
  -v /dev/uburma:/dev/uburma -v /dev/ummu:/dev/ummu \
  -v /mnt/hugepages:/mnt/hugepages \
  -v /home/w00921547/mooncake-hw/k8s-bench-logs:/logs \
  mooncake-runtime-w00921547:hw-arm64
```

## 6. 注意事项（共享宿主机约束）

- 蓝区机器多人共享：只动自己的 namespace（`/home/w00921547/mooncake-hw/`），
  不改他人容器/系统配置，不引入 rootless docker。
- hw49 根盘小：镜像/日志落 `/home`；k8s 侧注意 imageGC / DiskPressure（导入前后查节点状态）。
- 重启后需复核：`urma-k8s0` FORWARD iptables 规则、`/mnt/hugepages` fstab 挂载、containerd 中镜像仍在。
- 编译/压测验证类操作见 `huawei-bluezone` skill；本 skill 只管装机与容器运行参数。
