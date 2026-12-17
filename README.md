# Container From Scratch (Go) 🐳🔧

**A minimal container runtime in under 200 lines of Go, built only on Linux kernel primitives: no Docker, no runc, no libraries.**

`docker run` is often treated as magic. This project rebuilds the core of it by hand to show what a container actually is: an ordinary Linux process that has been given its own view of the system (**namespaces**), its own filesystem (**chroot**), and resource limits (**cgroup v2**).

📝 **Write-up:** [Build a Container from Scratch in Go: modern namespaces and cgroup v2](https://dev.to/faizanfirdousi/build-a-container-from-scratch-in-go-modern-namespaces-cgroup-v2-5556)

---

## Demo

```console
$ sudo ROOTFS=/var/lib/cfs/alpine go run main.go run /bin/sh
Running [/bin/sh]
Running [/bin/sh]
/ # hostname
container
/ # ps        # only the container's processes, with the runtime as PID 1
/ # cat /etc/os-release | head -1
NAME="Alpine Linux"
```

Inside the container, the shell sees its own hostname, its own PID tree with the runtime as PID 1, and an Alpine filesystem, even though the host might be Arch or Ubuntu.

---

## How it works

```
 host: sudo go run main.go run /bin/sh
   │
   │ 1. run(): re-exec /proc/self/exe as "child"
   │    with CLONE_NEWUTS | CLONE_NEWPID | CLONE_NEWNS
   ▼
 ┌─────────────────────── new namespaces ───────────────────────┐
 │ child()                                                      │
 │  2. sethostname("container")              ← UTS namespace    │
 │  3. cgroup v2: pids=20, mem=50MiB, cpu=50% ← resource limits │
 │  4. chroot(rootfs) + chdir("/")           ← filesystem       │
 │  5. mount proc → /proc, tmpfs → /tmp      ← mount namespace  │
 │  6. exec /bin/sh                                             │
 └──────────────────────────────────────────────────────────────┘
```

### Why the program re-executes itself

Namespaces are set up when a process is *created* (`clone(2)`), but Go's runtime doesn't allow forking into new namespaces mid-program. So `run` starts a new copy of the same binary (`/proc/self/exe child ...`) with the namespace clone flags, and that copy (`child`) finishes the setup from inside the namespaces before starting the user's command.

### What each piece isolates

| Primitive | Syscall / file | Effect inside the container |
|---|---|---|
| **UTS namespace** | `CLONE_NEWUTS` + `sethostname` | Its own hostname; changing it doesn't touch the host |
| **PID namespace** | `CLONE_NEWPID` | Process IDs start at 1; host processes are invisible |
| **Mount namespace** | `CLONE_NEWNS` (+ unshare) | Mounts of `/proc` and `/tmp` don't leak to the host |
| **chroot** | `chroot(2)` | `/` is the Alpine rootfs, not the host's root |
| **procfs** | `mount("proc", ...)` | `ps` and `top` show only the container's processes |
| **cgroup v2: pids** | `pids.max = 20` | At most 20 processes, so fork bombs are contained |
| **cgroup v2: memory** | `memory.max = 50 MiB` | The OOM killer stops the container, not the host |
| **cgroup v2: cpu** | `cpu.max = 50000 100000` | At most 50% of one CPU core |

### cgroup v2 vs v1

This runtime targets **cgroup v2**, the default on modern distros (Fedora, Arch, Ubuntu 22.04+, Debian 12). v2 uses a single unified hierarchy under `/sys/fs/cgroup/`: a cgroup is just a directory, controllers are enabled through `cgroup.subtree_control`, and a process joins by writing its PID to `cgroup.procs`. Many older tutorials use v1's separate per-controller trees, which no longer exist on these systems.

The limits are applied **before** `chroot`. Afterwards, `/sys/fs/cgroup` would resolve inside the Alpine rootfs, where cgroupfs isn't mounted, and the limits would silently fail to apply.

---

## Run it yourself

**Requirements:** Linux with cgroup v2 (`stat -fc %T /sys/fs/cgroup` prints `cgroup2fs`), Go 1.20+, root, and Docker (only used once, to get a rootfs).

```bash
# 1. Get a minimal root filesystem (Alpine, ~8 MB)
docker export $(docker create alpine) -o alpine.tar
sudo mkdir -p /var/lib/cfs/alpine
sudo tar -xf alpine.tar -C /var/lib/cfs/alpine

# 2. Run a shell inside the container
git clone https://github.com/faizanfirdousi/container-from-scratch
cd container-from-scratch
sudo go run main.go run /bin/sh

# Use a different rootfs:
sudo ROOTFS=/path/to/rootfs go run main.go run /bin/echo hello
```

### Verify the isolation and limits

```bash
# Inside the container:
hostname                          # → container
ps                                # → only container processes, PID 1 is the runtime
cat /proc/self/cgroup             # → 0::/container-cfs

# Fork bomb protection (pids.max=20): stops with "can't fork" instead of freezing the host
for i in $(seq 1 50); do sleep 100 & done

# From the host, in another terminal:
cat /sys/fs/cgroup/container-cfs/pids.current
cat /sys/fs/cgroup/container-cfs/memory.max     # → 52428800
```

Clean up the cgroup after exiting:

```bash
sudo rmdir /sys/fs/cgroup/container-cfs
```

---

## What a real runtime does that this doesn't

This is a learning project, and the gaps are where production runtimes like runc do their work:

- **`pivot_root` instead of `chroot`:** chroot can be escaped by a root process; `pivot_root` swaps the root mount itself
- **Network namespace** (`CLONE_NEWNET`) with a veth pair and bridge for container networking
- **User namespace** (`CLONE_NEWUSER`) so root inside the container isn't root on the host
- **IPC namespace**, **seccomp** syscall filtering, and **capability** dropping
- **Overlay filesystem** layers (the "image" part of container images)
- Automatic cgroup cleanup and configurable limits

## Further reading

- `man 7 namespaces`, `man 7 cgroups`, and the [kernel cgroup v2 docs](https://docs.kernel.org/admin-guide/cgroup-v2.html)
