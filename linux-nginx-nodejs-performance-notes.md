# Handling High Traffic on Nginx + Node.js — Step-by-Step Performance Guide

A beginner-friendly guide that explains **how connections actually flow** through Linux → Nginx → Node.js, and **which limits to tune** when your server needs to handle more traffic.

If you have never tuned a server before, read this from the top. Each step builds on the previous one.

## Table of Contents

- [1. What is this guide about?](#1-what-is-this-guide-about)
- [2. How a connection reaches your app (the big picture)](#2-how-a-connection-reaches-your-app-the-big-picture)
- [3. Understand the two TCP queues](#3-understand-the-two-tcp-queues)
- [4. Understand Nginx workers](#4-understand-nginx-workers)
- [5. Understand file descriptors (the hidden limit)](#5-understand-file-descriptors-the-hidden-limit)
- [6. Target configuration](#6-target-configuration)
- [7. Step 1 — Inspect the current values](#7-step-1--inspect-the-current-values)
- [8. Step 2 — Enlarge the Linux TCP queues](#8-step-2--enlarge-the-linux-tcp-queues)
- [9. Step 3 — Configure Nginx workers and connections](#9-step-3--configure-nginx-workers-and-connections)
- [10. Step 4 — Raise the file-descriptor limits](#10-step-4--raise-the-file-descriptor-limits)
- [11. Step 5 — Set the Nginx listen backlog](#11-step-5--set-the-nginx-listen-backlog)
- [12. Step 6 — Set the Node.js listen backlog](#12-step-6--set-the-nodejs-listen-backlog)
- [13. Step 7 — Verify everything](#13-step-7--verify-everything)
- [14. Why bigger numbers ≠ faster server](#14-why-bigger-numbers--faster-server)
- [15. Quick command reference](#15-quick-command-reference)

---

## 1. What is this guide about?

When traffic to your website grows, requests can start failing **even when your CPU and RAM look fine**. Common symptoms:

- Clients get connection errors or timeouts during traffic spikes.
- Nginx logs show `connection refused` or `upstream timed out`.
- Load tests fail long before the server is actually busy.

This usually happens because of **default connection limits** at three layers:

| Layer | Default behavior | What goes wrong under load |
| --- | --- | --- |
| **Linux kernel** | Keeps waiting connections in small queues | Queues overflow → new connections are dropped |
| **Nginx** | Small per-worker connection limit (`768` on most distros) | Workers run out of connection slots |
| **Node.js** | Small listen backlog (default `511`) | Pending connections to your app get dropped |

This guide walks you through each layer, in order, and shows you exactly which setting controls what — and how to verify it.

> **The example server in this guide:** a small VPS with **2 CPU cores** running Nginx as a reverse proxy in front of a Node.js app on port `4001`. Adjust the numbers to your own machine.

---

## 2. How a connection reaches your app (the big picture)

Before tuning anything, you need to see the full path of one client request:

```mermaid
flowchart LR
    Client([Client / Browser])
    subgraph Linux["Linux Kernel"]
        SYNQ["Queue 1: SYN queue<br/>(half-open connections)<br/>tcp_max_syn_backlog"]
        ACCQ["Queue 2: Accept queue<br/>(fully connected, waiting<br/>for the app to accept)<br/>somaxconn"]
    end
    subgraph NginxLayer["Nginx"]
        W1["Worker 1"]
        W2["Worker 2"]
    end
    subgraph NodeLayer["Node.js App"]
        NQ["Accept queue<br/>(listen backlog)"]
        APP["Express / HTTP server"]
    end

    Client -->|"1. TCP handshake (SYN)"| SYNQ
    SYNQ -->|"2. Handshake done"| ACCQ
    ACCQ -->|"3. Worker accepts connection"| W1
    ACCQ --> W2
    W1 -->|"4. Proxied to upstream"| NQ
    W2 --> NQ
    NQ --> APP
```

**Read it like this:**

1. The client starts a TCP handshake (`SYN`). The kernel puts it in **Queue 1** while the handshake completes.
2. Once the handshake finishes, the connection moves to **Queue 2** — the *accept queue*. It sits here, fully connected, waiting for an Nginx worker to pick it up.
3. An Nginx worker calls `accept()` and takes the connection off the queue. **Only now does Nginx see the request.**
4. Nginx proxies the request to Node.js, which has **its own accept queue** before your Express code runs.

> **Key insight:** if any queue is full, or no worker is free, new connections are **dropped or stalled** — even if your app code is fast. That is why we tune all three layers together.

---

## 3. Understand the two TCP queues

Linux keeps **two separate queues** per listening port. They are controlled by two different settings.

```mermaid
sequenceDiagram
    participant C as Client
    participant K as Linux Kernel
    participant N as Nginx worker

    C->>K: SYN (let's connect)
    Note right of K: Goes into Queue 1 (SYN queue)<br/>limit = tcp_max_syn_backlog
    K->>C: SYN-ACK
    C->>K: ACK (handshake complete)
    Note right of K: Moves to Queue 2 (accept queue)<br/>limit = somaxconn (and the app's backlog)
    K->>N: accept() — worker picks it up
    Note right of K: Leaves the queue.<br/>Now Nginx handles it.
```

### Queue 1 — the SYN queue (`net.ipv4.tcp_max_syn_backlog`)

- Holds connections whose handshake **has not finished yet**.
- If it overflows (e.g. a SYN flood or a huge burst of new connections), new connection attempts are dropped.

### Queue 2 — the accept queue (`net.core.somaxconn`)

- Holds connections whose handshake **is complete**, waiting for the application to call `accept()`.
- The application (Nginx, Node.js) also asks for its own backlog size, but the kernel **caps it at `somaxconn`**. So even if Nginx asks for 8192, a `somaxconn` of 4096 silently limits it to 4096.
- If this queue is full when a handshake completes, the connection can be dropped.

> **Remember:** `somaxconn` is the kernel ceiling. Every listening socket's effective backlog is `min(requested backlog, somaxconn)`. If you raise the app's backlog but not `somaxconn`, nothing changes.

### Bonus setting — `net.core.netdev_max_backlog`

This is a **packet** queue, not a connection queue. It buffers incoming network packets when they arrive faster than the kernel can process them. It helps during packet bursts but does not queue HTTP requests.

### Bonus setting — `net.ipv4.ip_local_port_range`

Defines the pool of ephemeral ports used for **outbound** connections. It matters when your server makes many outbound calls (to APIs, databases, etc.). It does **not** affect how many clients can connect to your port 80/443.

---

## 4. Understand Nginx workers

Nginx does not use one process per connection. It uses a small number of **worker processes**, and each worker handles **thousands of connections at once** using an event loop.

```mermaid
flowchart TB
    Master["Nginx master process<br/>(reads config, starts/stops workers)"]
    Master --> WA["Worker 1<br/>up to worker_connections<br/>connections at once"]
    Master --> WB["Worker 2<br/>up to worker_connections<br/>connections at once"]
    Master --> WC["Worker N...<br/>(one per CPU core with 'auto')"]
```

### How many workers does Nginx run?

`worker_processes auto;` tells Nginx to start **one worker per CPU core**. So:

- 2-core server → 2 workers
- 4-core server → 4 workers

To find the number of CPUs in your server, run:

```bash
nproc
```

If this prints `4` and you use `worker_processes auto;`, Nginx will run 4 workers, and each core processes requests as per your configuration.

To see the actual worker processes running right now:

```bash
pgrep -f 'nginx: worker process'
```

Example output — each line is one worker's PID:

```text
906649
906650
```

Or with more detail (PID, parent PID, command):

```bash
ps -o pid,ppid,cmd -C nginx
```

### How many connections can each worker handle? (`worker_connections`)

`worker_connections` is the maximum number of simultaneous connections **per worker**. On most Linux distributions the default is **`768`** (some builds ship `512` or `1024` — check your own `nginx.conf`).

So the theoretical total capacity is:

```text
total connections = worker_processes × worker_connections

default example:  2 workers × 768  = 1536 connections
tuned example:    2 workers × 8192 = 16384 connection slots
```

> **Important — connections are used on both sides of the proxy.** When Nginx proxies to Node.js, one client request uses **two** connections:
>
> 1. client → Nginx
> 2. Nginx → Node.js upstream
>
> Both count against `worker_connections`. So with keep-alive and proxying, your real client capacity is roughly **half** the number you calculate.

### The rule that ties it all together

**If you enlarge the queues (accept more waiting connections), you must also raise `worker_connections` — and the file-descriptor limit that backs it.** Otherwise:

- the kernel happily queues 8192 connections, but
- each worker can still only hold 768 at a time, so
- connections pile up in the queue, latency grows, and clients time out.

The three settings move together:

| You raise... | You must also raise... | Because... |
| --- | --- | --- |
| `somaxconn` / listen backlog | `worker_connections` | Queued connections are useless if workers can't hold them |
| `worker_connections` | `worker_rlimit_nofile` + `LimitNOFILE` | Every connection is a file descriptor; workers hit the FD ceiling first |
| `LimitNOFILE` (systemd) | `worker_rlimit_nofile` (nginx.conf) | The Nginx worker limit cannot exceed what systemd/OS allows |

### What does `multi_accept on` do?

Normally a worker accepts **one** connection per event notification. With `multi_accept on;`, a worker accepts **as many waiting connections as possible** when it is woken up. This helps drain the accept queue faster during connection bursts. Benchmark it with your workload — it is not automatically faster in every situation.

---

## 5. Understand file descriptors (the hidden limit)

On Linux, **every open connection is a file descriptor (FD)** — a small integer handle the process uses for an open resource:

- a client TCP socket;
- an upstream TCP socket to Node.js;
- a log file;
- an ordinary open file.

Each process has a **maximum number of open FDs**. If a worker wants to hold 8192 connections but its FD limit is 1024, it will fail at ~1024 connections regardless of your `worker_connections` value.

There are **two** limits to configure, and they must agree:

| Setting | Where | What it does |
| --- | --- | --- |
| `LimitNOFILE` | systemd service override | The FD limit systemd gives the Nginx service |
| `worker_rlimit_nofile` | `nginx.conf` main context | The FD limit Nginx sets for its worker processes |

The worker's requested limit cannot exceed the hard limit allowed by the OS/service — so set both to compatible values.

> **Common confusion:** `ulimit -n` shows the limit of **your current shell** (often `1024`). It does **not** show the limit of Nginx or PM2. Always check the running process instead (see Step 7).

Setting `65536` does not open 65,536 files — it only raises the ceiling. FDs are allocated as connections actually arrive.

---

## 6. Target configuration

Everything we will set in the next steps, for the example 2-core server:

| Setting | Value | Where |
| --- | --- | --- |
| `net.core.somaxconn` | `8192` | Linux sysctl |
| `net.ipv4.tcp_max_syn_backlog` | `8192` | Linux sysctl |
| `net.core.netdev_max_backlog` | `5000` | Linux sysctl |
| `net.ipv4.ip_local_port_range` | `1024 65535` | Linux sysctl |
| `worker_processes` | `auto` | Nginx main context |
| `worker_connections` | `8192` | Nginx `events` context |
| `worker_rlimit_nofile` | `65536` | Nginx main context |
| `LimitNOFILE` | `65536` | systemd Nginx override |
| Nginx `listen ... backlog=` | `8192` | Nginx `server` block |
| Node.js listen backlog | `8192` | `server.listen()` |

> These are **starting points**, not magic numbers. Section 14 explains how to find your real values.

---

## 7. Step 1 — Inspect the current values

Before changing anything, record the current state so you can compare afterwards.

### Check CPU count

```bash
nproc
```

### Check current kernel limits

```bash
sysctl net.core.somaxconn \
       net.ipv4.tcp_max_syn_backlog \
       net.core.netdev_max_backlog \
       net.ipv4.ip_local_port_range
```

### Check running Nginx workers

```bash
pgrep -f 'nginx: worker process'
```

### Check the loaded Nginx config

```bash
sudo nginx -T
```

This prints the full effective configuration (including included files), so you can see the current `worker_connections` and `worker_processes` values.

> **Warning:** the output may contain sensitive values (paths, tokens). Review before sharing.

### Check the Nginx service's FD limit

```bash
sudo systemctl show nginx --property=LimitNOFILE
```

### Check a running worker's actual FD limit

```bash
WORKER_PID=$(pgrep -f 'nginx: worker process' | head -n 1)
cat /proc/$WORKER_PID/limits | grep -i 'open files'
```

### Check listening sockets and their queue sizes

```bash
sudo ss -lntp
```

For each listening socket:

- `Recv-Q` = connections currently waiting in the accept queue
- `Send-Q` = the maximum backlog configured for that socket

Look at ports `80`, `443` (Nginx) and your Node.js port (e.g. `4001`).

### Check overflow counters

```bash
nstat -az | grep -E 'ListenOverflows|ListenDrops'
```

These are cumulative since boot. Record them now; if they **increase during a load test**, a queue is overflowing.

---

## 8. Step 2 — Enlarge the Linux TCP queues

Now we raise the kernel ceilings so the queues can actually hold more connections.

Create a dedicated sysctl file:

```bash
sudo tee /etc/sysctl.d/99-perf-tuning.conf <<'EOF'
net.core.somaxconn = 8192
net.ipv4.tcp_max_syn_backlog = 8192
net.core.netdev_max_backlog = 5000
net.ipv4.ip_local_port_range = 1024 65535
EOF
```

Apply it:

```bash
sudo sysctl --system
```

Verify:

```bash
sysctl net.core.somaxconn
sysctl net.ipv4.tcp_max_syn_backlog
sysctl net.core.netdev_max_backlog
sysctl net.ipv4.ip_local_port_range
```

**What just happened:** the kernel will now allow up to 8,192 connections to wait in each socket's accept queue. But remember — this is only the ceiling. Nginx and Node.js must also *ask* for a bigger backlog (Steps 5 and 6), and workers must be able to hold the connections (Steps 3 and 4).

---

## 9. Step 3 — Configure Nginx workers and connections

Open the main config:

```bash
sudo nano /etc/nginx/nginx.conf
```

Set the directives in their correct contexts. The result should look like this:

```nginx
# Main context (outside events{} and http{})
worker_processes auto;
worker_rlimit_nofile 65536;

events {
    worker_connections 8192;
    multi_accept on;
}

http {
    # Your existing http configuration stays here.
}
```

> **Note:** Do not add a second `events` block — edit the existing one.

Line by line:

- `worker_processes auto;` — one worker per CPU core (4 cores → 4 workers).
- `worker_connections 8192;` — each worker can now hold 8,192 simultaneous connections instead of the default 768.
- `multi_accept on;` — workers drain the accept queue in batches instead of one connection at a time.
- `worker_rlimit_nofile 65536;` — workers are allowed enough file descriptors for all those connections (next step makes sure systemd agrees).

---

## 10. Step 4 — Raise the file-descriptor limits

Nginx is started by systemd, so configure the service limit with an override:

```bash
sudo systemctl edit nginx
```

Add:

```ini
[Service]
LimitNOFILE=65536
```

Save and exit, then apply and restart:

```bash
sudo systemctl daemon-reload
sudo systemctl restart nginx
```

Verify both layers:

```bash
# What systemd gives the service
sudo systemctl show nginx --property=LimitNOFILE

# What a running worker actually has
WORKER_PID=$(pgrep -f 'nginx: worker process' | head -n 1)
cat /proc/$WORKER_PID/limits | grep -i 'open files'
```

**Why both settings?** `LimitNOFILE` is what systemd permits the service; `worker_rlimit_nofile` is what Nginx requests for its workers. The effective limit is the lower of what the OS/service allows and what Nginx requests — so they must be configured together.

---

## 11. Step 5 — Set the Nginx listen backlog

The kernel ceiling (`somaxconn`) is raised, but each Nginx listening socket still requests its own backlog. Set it on the `listen` directive in your `server` block:

```nginx
server {
    listen 443 ssl backlog=8192;
    server_name example.com;

    # Keep your existing SSL and proxy configuration.
}
```

For HTTP, if applicable:

```nginx
server {
    listen 80 backlog=8192;
    server_name example.com;
}
```

> **Note:** Add `backlog=8192` to your existing `listen` lines — do not replace a working server block with these abbreviated examples.

Test and reload:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

The effective backlog is still capped by `somaxconn`, which is why Step 2 came first.

---

## 12. Step 6 — Set the Node.js listen backlog

Your Node.js app has its own accept queue in front of your Express code. Node's default backlog is **511**. Raise it in `server.listen()`:

```javascript
const http = require('node:http');
const express = require('express');

const app = express();

app.get('/', (req, res) => {
  res.send('hello world');
});

const server = http.createServer(app);

server.listen({
  port: 4001,
  host: '127.0.0.1',
  backlog: 8192
}, () => {
  console.log('Server listening on port 4001');
});
```

Express shorthand equivalent:

```javascript
app.listen(4001, '127.0.0.1', 8192, () => {
  console.log('Server listening');
});
```

> **Bind to `127.0.0.1`** when Nginx and Node.js are on the same machine — it blocks direct outside access to port 4001. Use `0.0.0.0` only if the backend must accept connections from other machines, and protect it with firewall rules.

The effective backlog is again `min(8192, somaxconn)`. And note what the backlog is **not**:

- not a limit of 8,192 requests per second;
- not a limit on total lifetime connections;
- not a guarantee queued clients won't time out.

> **PM2 cluster mode:** each worker participates in the shared port through Node.js cluster coordination — configure the listener in the application code used by each worker.

---

## 13. Step 7 — Verify everything

Run through this checklist after the changes:

### Linux values

```bash
sysctl net.core.somaxconn \
       net.ipv4.tcp_max_syn_backlog \
       net.core.netdev_max_backlog \
       net.ipv4.ip_local_port_range
```

### Nginx config and workers

```bash
sudo nginx -t                          # config syntax OK?
pgrep -f 'nginx: worker process'       # expected worker count?
ps -o pid,ppid,cmd -C nginx            # master + workers detail
```

### File-descriptor limits

```bash
sudo systemctl show nginx --property=LimitNOFILE

WORKER_PID=$(pgrep -f 'nginx: worker process' | head -n 1)
cat /proc/$WORKER_PID/limits | grep -i 'open files'
```

### Listening queues (`Send-Q` should now show 8192)

```bash
sudo ss -lntp
```

### Overflow counters — before and after a load test

```bash
nstat -az | grep -E 'ListenOverflows|ListenDrops'
```

If the numbers **increase during the test**, some queue is still overflowing. These counters are system-wide, so combine with `ss -lntp` to find which port.

### Node.js / PM2 processes

```bash
pm2 list
pm2 show numerology-backend

NODE_PID=$(pm2 pid numerology-backend | head -n 1)
cat /proc/$NODE_PID/limits | grep -i 'open files'
```

If PM2 runs multiple workers, inspect each worker PID.

---

## 14. Why bigger numbers ≠ faster server

There are three separate stages:

1. **Connection acceptance** — how many connections can wait in the kernel queues?
2. **Connection handling** — how many sockets can Nginx and Node.js keep open?
3. **Request processing** — how fast can your app actually answer?

This guide tuned stages 1 and 2. **Neither makes stage 3 faster.**

Example: if your app processes 2,000 req/s but receives 10,000 req/s, a bigger queue just lets more requests *wait*. The consequences of an oversized queue:

- requests wait longer → latency (P95/P99) goes up;
- clients time out before being served;
- more open sockets consume memory and kernel bookkeeping.

A queue absorbs **short bursts**. It is not a substitute for processing capacity.

Also note: none of these limits pre-allocate resources. `65536` FDs or `8192` backlog are ceilings — memory is only used when connections actually arrive.

### The practical tuning loop

1. Measure the current system.
2. Run a load test.
3. Check whether queues overflow (`nstat`, `ss`).
4. Check FD exhaustion and connection errors.
5. Check CPU, RAM, event-loop delay, and upstream/database latency.
6. Raise **only the limit that is proven to be the bottleneck**.
7. Repeat the same test and compare throughput, errors, P95 and P99 latency.

**The goal is not to accept the most connections. The goal is to serve your target request rate with low errors and acceptable latency.**

---

## 15. Quick command reference

```bash
# How many CPUs does this server have?
nproc

# Linux networking limits
sysctl net.core.somaxconn
sysctl net.ipv4.tcp_max_syn_backlog
sysctl net.core.netdev_max_backlog
sysctl net.ipv4.ip_local_port_range

# Nginx worker PIDs (one per CPU core with 'auto')
pgrep -f 'nginx: worker process'

# Nginx process tree (master + workers)
ps -o pid,ppid,cmd -C nginx

# Nginx effective configuration (may contain sensitive values)
sudo nginx -T

# Nginx systemd file-descriptor limit
sudo systemctl show nginx --property=LimitNOFILE

# Inspect a running process's open-file limit
cat /proc/PROCESS_PID/limits
sudo prlimit --pid PROCESS_PID --nofile

# Listening sockets and backlog queues (Recv-Q = waiting, Send-Q = max)
sudo ss -lntp

# TCP listen overflows and drops (compare before/after load test)
nstat -az | grep -E 'ListenOverflows|ListenDrops'

# Your shell's FD limit (NOT necessarily Nginx's)
ulimit -n

# Validate and reload Nginx
sudo nginx -t
sudo systemctl reload nginx

# PM2 application processes
pm2 list
pm2 show numerology-backend
```
