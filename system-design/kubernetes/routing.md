Yes, you have the forwarding flow. The key detail is **what Node 2 advertises**: “I can deliver packets to Pods in `10.20.22.0/24`. Use me as the next hop for that range.” [docs.tigera.io](https://docs.tigera.io/calico/latest/reference/architecture/data-path?utm_source=chatgpt.com)

One correction to your example: use **`/24`** for those two Pod ranges. With `/24`, `10.20.21.x` and `10.20.22.x` are separate networks. With `/8`, both fall under the **same** network, `10.0.0.0/8`.

Assume the two nodes share a network and Calico uses BGP without a tunnel:

| Node | Node’s own IP | Pod range it advertises |
|---|---|---|
| Node 1 | `192.168.1.11` | `10.20.21.0/24` |
| Node 2 | `192.168.1.12` | `10.20.22.0/24` |

After Node 1 learns Node 2’s advertisement, **Node 1’s routing table** can contain this entry:

```text
10.20.22.0/24 via 192.168.1.12 dev eth0
```

Now suppose Pod A calls a Service and DNAT selects Pod B at `10.20.22.7`:

1. **DNAT sets the packet’s destination IP to `10.20.22.7`** on Node 1.
2. **Node 1 looks up `10.20.22.7` in its routing table.** That lookup is *how it learns* the packet should go to Node 2. It sends the packet out `eth0` toward next hop `192.168.1.12`. The packet’s **destination IP stays `10.20.22.7`**.
3. **Node 2 receives it**, looks up `10.20.22.7` in its own routing table, and forwards it through Pod B’s local interface. [kubernetes.io](https://kubernetes.io/docs/reference/networking/virtual-ips/?utm_source=chatgpt.com)

So Node 2 advertises its **Pod range**, and Node 1 learns a route to that range. BGP does this ahead of time; the kernel uses the installed route when the packet arrives. [docs.tigera.io](https://docs.tigera.io/calico/latest/reference/architecture/data-path?utm_source=chatgpt.com)
