# Lab 01 · Static routing, DHCP and single-area OSPF (Huawei VRP)

Study lab for **HCIA-Datacom (H12-811)**, built in eNSP.

## Topology

```
PC1 ── R1 ── R2 ── R3 ── PC3
     GE0/0/0  /30   /30  GE0/0/1
```

| Device | Interface | Address | Role |
|---|---|---|---|
| R1 | GE0/0/0 | 192.168.1.254/24 | LAN 1 gateway, DHCP server (interface pool) |
| R1 | GE0/0/1 | 10.0.12.1/30 | Link to R2 |
| R1 | LoopBack0 | 1.1.1.1/32 | Router ID |
| R2 | GE0/0/0 | 10.0.12.2/30 | Link to R1 |
| R2 | GE0/0/1 | 10.0.23.1/30 | Link to R3 |
| R2 | LoopBack0 | 2.2.2.2/32 | Router ID |
| R3 | GE0/0/0 | 10.0.23.2/30 | Link to R2 |
| R3 | GE0/0/1 | 192.168.3.254/24 | LAN 3 gateway, DHCP server (global pool `lan3`) |
| R3 | LoopBack1 | 3.3.3.3/32 | Router ID |

## What was configured

1. **Static routing:** specific routes plus a floating default route (`preference 100`) on R1.
2. **DHCP:** interface pool on R1 (with excluded range .250–.253) and global pool on R3.
3. **OSPF area 0** on all routers, LAN ports as `silent-interface`, loopbacks advertised.
   OSPF (preference 10) wins over the static routes (preference 60), so R1's statics stay only as backup.

## Break-and-fix tests

| Fault injected | Result | Why |
|---|---|---|
| Hello timer changed on one side (`ospf timer hello 20`) | Adjacency R1–R2 went down | Hello/Dead intervals must match |
| Different area on each side of R2–R3 | Adjacency went down | Both ends of a link must be in the same area |
| Mask /24 on R3 vs /30 on R2 | Stayed up at first, dropped after the Dead interval (40 s) | On broadcast links the Hello mask must match; it is not checked on P2P links. `display ospf error` shows it right away |
| Duplicate router ID (R2 = R3) | Adjacency R2–R3 went down | A router drops Hellos carrying its own router ID |

## Verification commands

```
display ip interface brief
display ip routing-table
display ip pool name lan3 used
display ospf peer brief
display ospf lsdb
display ip routing-table protocol ospf
display ospf error
```

## Files

- `configs/` — saved configuration of each router
- `topology/` — eNSP project (`LAB1.enx` and device properties)
