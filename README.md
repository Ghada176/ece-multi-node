# Elastic Cloud Enterprise — Automated Multi-Node Deployment

![Ansible](https://img.shields.io/badge/Ansible-2.x-red?logo=ansible)
![ECE](https://img.shields.io/badge/ECE-4.0.1-005571?logo=elastic)
![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04_LTS-orange?logo=ubuntu)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

Ansible playbooks to fully automate the deployment of a **multi-node Elastic Cloud Enterprise (ECE)**
installation on Ubuntu 24.04, including OS hardening, Docker configuration, and ECE cluster
bootstrapping and node joining — end to end, from a bare VM to a running Cloud UI.

This was built from a real production deployment. Every prerequisite, kernel parameter,
and gotcha was tested against ECE 4.0.1 on Ubuntu 24.04 Noble.

---

## Architecture

```
Control machine (Ansible)
        |
        |-- bootstrap/ece_bootstrap.yml ---------> Node 1: 10.7.75.11 (Coordinator)
        |                                               Availability Zone: A
        |                                               Roles: all (initial node)
        |
        |-- token/token_generate.yml -----------> Node 1: ECE API (generate token)
        |
        |-- join_control_plane/ece_join... ------> Node 2: 10.7.75.12 (Control plane)
                                                        Availability Zone: C
                                                        Roles: director, coordinator, proxy
```

---

## Repository Structure

```
ece-multi-node/
├── inventory.ini                        # Target hosts
├── common_vars.yml                      # Shared variables (paths, memory, users)
├── .gitignore
│
├── bootstrap/
│   ├── ece_bootstrap.yml                # Installs ECE on the first coordinator node
│   └── templates/
│       └── docker-daemon.json.j2        # Docker daemon hardening config
│
├── token/
│   └── token_generate.yml              # Generates roles token via ECE API
│
├── join_control_plane/
│   └── ece_join_control_plane.yml      # Joins additional nodes to the cluster
│
└── artifacts/
    └── README.md                        # Token storage location (git-ignored)
```

---

## Prerequisites

### On all target hosts (Ubuntu 24.04)
- User `ece-admin` exists with SSH key-based access from the control machine
- A raw XFS-formatted disk mounted at `/data` with `ftype=1`
  ```bash
  # Verify XFS ftype=1
  xfs_info /data | grep ftype
  # Expected: ftype=1
  ```
- Internet access (to pull Docker images and the ECE installer from Elastic)
- Minimum hardware: 32 GB RAM, 8 CPU cores, 100 GB disk at `/data`

### On the control machine (where you run ansible-playbook)
- Ansible 2.9+
- SSH key already copied to `ece-admin@<target>`:
  ```bash
  ssh-copy-id ece-admin@10.7.75.11
  ssh-copy-id ece-admin@10.7.75.12
  ```
- Python 3.8+

---

## Configuration

Edit `common_vars.yml` before running any playbook:

```yaml
# The most important values to change:
ece_data_device: /dev/sdb          # Block device for /data (confirm with lsblk)
coordinator_host: 10.7.75.11       # IP of your bootstrap node
ece_az: "A"                        # Availability zone for bootstrap node
availability_zone_join: "C"        # Availability zone for additional nodes
```

Edit `inventory.ini` to set your actual IPs:

```ini
[ece_bootstrap]
10.7.75.11 ansible_user=ece-admin

[ece_new_cp]
10.7.75.12 ansible_user=ece-admin ece_az=C
```

---

## Deployment Guide

### Step 1 — Bootstrap the first coordinator node

```bash
# Dry run first (recommended on first deployment)
ansible-playbook -i inventory.ini bootstrap/ece_bootstrap.yml --check --diff -K

# Skip disk tasks if /data is already mounted
ansible-playbook -i inventory.ini bootstrap/ece_bootstrap.yml --skip-tags disk -K

# Full run (including disk setup)
ansible-playbook -i inventory.ini bootstrap/ece_bootstrap.yml -K
```

**What this does (in order):**

| Phase | Tag | What happens |
|---|---|---|
| Preflight | — | Asserts Ubuntu 24.04, stops unattended upgrades |
| User setup | — | Creates `ece-admin` user with passwordless sudo |
| Time | `time,base` | Sets timezone, installs chrony |
| Base packages | `base` | curl, jq, xfsprogs, lvm2, etc. |
| Docker | `docker` | Adds repo, installs pinned 26.0.2, enables service |
| Hardening | `docker,hardening` | Writes daemon.json (icc=false, live-restore, log limits) |
| Firewall | `firewall` | Disables UFW (required by ECE container networking) |
| Kernel | `sysctl` | Sets vm.max_map_count, ip_forward, file-max, etc. |
| Limits | `limits` | Raises DefaultLimitNOFILE to 1,048,576 |
| GRUB | `grub` | Adds cgroup.memory=nokmem, reboots if needed |
| Swap | `swap` | Disables swap permanently |
| Disk | `disk` | Creates /data dir, updates fstab |
| ECE | `ece` | Downloads installer, runs it, waits for containers |

**Expected successful output:**

```
TASK [Assert expected ECE containers are running]
ok: [10.7.75.11] => {
    "changed": false,
    "msg": "ECE installed successfully. Core containers are running."
}

PLAY RECAP
10.7.75.11 : ok=45  changed=22  unreachable=0  failed=0
```

**Verify the installation on the bootstrap node:**

```bash
ssh ece-admin@10.7.75.11 docker ps
```

Expected output — you should see containers like:

```
CONTAINER ID   IMAGE                                               ...  NAMES
a1b2c3d4e5f6   docker.elastic.co/cloud-enterprise/...            ...  frc-zookeepers-zookeeper
b2c3d4e5f6a7   docker.elastic.co/cloud-enterprise/...            ...  frc-directors-director
c3d4e5f6a7b8   docker.elastic.co/cloud-enterprise/...            ...  frc-allocators-allocator
d4e5f6a7b8c9   docker.elastic.co/cloud-enterprise/...            ...  frc-constructors-constructor
e5f6a7b8c9d0   docker.elastic.co/cloud-enterprise/...            ...  admin-console
f6a7b8c9d0e1   docker.elastic.co/cloud-enterprise/...            ...  frc-runners-runner
```

**Access the Cloud UI:**

```
https://10.7.75.11:12443
```

The Admin username and password are printed in the install log:

```bash
grep -A5 "Admin username" /home/ece-admin/ece-install.log
```

---

### Step 2 — Generate a roles token for joining nodes

```bash
ansible-playbook -i inventory.ini token/token_generate.yml -K

# If admin password auto-detection fails, pass it explicitly:
ansible-playbook -i inventory.ini token/token_generate.yml \
  -e ece_admin_password='YOUR_ADMIN_PASSWORD' -K
```

The token is saved to `artifacts/control-plane.token`.

**Expected output:**

```
TASK [Show confirmation (token is masked)]
ok: [10.7.75.11] => {
    "msg": "Roles token generated successfully. Saved to artifacts/control-plane.token (masked: eyJ0eXAiOiJ...)"
}
```

---

### Step 3 — Join additional control-plane nodes

```bash
# Skip disk tasks if /data is already mounted on the new node
ansible-playbook -i inventory.ini \
  join_control_plane/ece_join_control_plane.yml \
  --limit ece_new_cp \
  --skip-tags disk -K

# Or pass the token directly (without reading from file):
ansible-playbook -i inventory.ini \
  join_control_plane/ece_join_control_plane.yml \
  --limit ece_new_cp \
  -e ece_roles_token='eyJ...' \
  --skip-tags disk -K
```

**Expected output on the joining node:**

```
TASK [Assert expected ECE containers are running]
ok: [10.7.75.12] => {
    "changed": false,
    "msg": "Node successfully joined ECE cluster."
}

PLAY RECAP
10.7.75.12 : ok=42  changed=18  unreachable=0  failed=0
```

---

## Running in Phases

For production environments, run one tag at a time to reduce blast radius:

```bash
# Bootstrap node — phase by phase
ansible-playbook -i inventory.ini bootstrap/ece_bootstrap.yml --tags time,base -K
ansible-playbook -i inventory.ini bootstrap/ece_bootstrap.yml --tags docker -K
ansible-playbook -i inventory.ini bootstrap/ece_bootstrap.yml --tags sysctl,limits -K
ansible-playbook -i inventory.ini bootstrap/ece_bootstrap.yml --tags swap -K
ansible-playbook -i inventory.ini bootstrap/ece_bootstrap.yml --tags grub -K   # may reboot
ansible-playbook -i inventory.ini bootstrap/ece_bootstrap.yml --tags ece -K
```

---

## Enabling Custom Memory Settings

By default, ECE uses its own memory calculation. To pin JVM heap sizes per component,
set `ece_enable_custom_memory: true` in `common_vars.yml` or pass it at runtime:

```bash
ansible-playbook -i inventory.ini bootstrap/ece_bootstrap.yml \
  -e ece_enable_custom_memory=true --skip-tags disk -K
```

Memory values are defined in `common_vars.yml` under `ece_memjson`.
Adjust based on your available RAM — Elastic recommends >=32 GB total for a production coordinator.

---

## Troubleshooting

### Bootstrap fails with "Errors have caused ECE installation to fail"

The installer always writes detailed logs. Check the bootstrap log on the target:

```bash
cat /data/elastic/logs/bootstrap-logs/bootstrap.log
```

The Ansible playbook will automatically tail this log and print it to the play output if the installer fails.

### "utf-8 surrogates not allowed" error

Your playbook file has non-ASCII characters (smart quotes, CRLF line endings).
Fix with:

```bash
dos2unix bootstrap/ece_bootstrap.yml
grep -nP '[^\x00-\x7F]' bootstrap/ece_bootstrap.yml
```

### Token generation returns 401

The admin password is incorrect. Find the correct password:

```bash
grep -A5 "Admin username" /home/ece-admin/ece-install.log
```

Then pass it explicitly:

```bash
ansible-playbook -i inventory.ini token/token_generate.yml \
  -e ece_admin_password='YOUR_PASSWORD' -K
```

### ECE containers fail with "UID/GID must be >= 1000"

This happens when ECE is launched via `sg docker -c ...` which temporarily changes the GID
to the docker group GID (which may be < 1000). The playbooks in this repo avoid `sg docker`
for exactly this reason. If you see this error, ensure you are using the playbooks as-is
without the `sg docker` wrapper.

### XFS ftype check fails

ECE requires XFS with `ftype=1`. If your `/data` was formatted without it:

```bash
# Check
xfs_info /data | grep ftype

# If ftype=0, you must reformat (destructive):
umount /data
mkfs.xfs -n ftype=1 /dev/sdb
mount /data
```

---

## Key Design Decisions

**Why pin Docker to version 26.0.2?**
ECE 4.0.x is validated against specific Docker versions. Auto-updating Docker can break ECE.
We use `apt-mark hold` to prevent unintended upgrades.

**Why `icc: false` in daemon.json?**
Inter-container communication disabled by default is a security best practice (principle of least privilege
applied to container networking). ECE can proceed with ICC enabled but recommends against it.

**Why `cgroup.memory=nokmem` in GRUB?**
ECE's ZooKeeper and other JVM-based components require this kernel parameter to prevent
kernel memory from being counted against the JVM heap limit. Without it, ECE may fail
to start or run with degraded performance.

**Why avoid `sg docker -c ...` for the installer?**
When you use `sg docker -c "command"`, the process temporarily adopts the docker group's GID
as its primary GID. If the docker group GID is < 1000 (common on Ubuntu), ECE's precheck fails
with "UID or GID must not be smaller than 1000." The playbooks ensure `ece-admin` has docker
group membership via `usermod` + `meta: reset_connection` instead.

**Why disable swap?**
ECE's JVM components rely on memory being available without swapping. Swap causes unpredictable
latency spikes in Elasticsearch and ZooKeeper, which can cause split-brain in the cluster.

---

## Skills Demonstrated

`Ansible` `Elastic Cloud Enterprise` `Docker` `Linux Administration`
`Security Hardening` `GRUB` `Kernel Parameters` `XFS` `Ubuntu 24.04`
`Infrastructure as Code` `Idempotency` `Multi-node Orchestration`
