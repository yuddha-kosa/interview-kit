You’re right about **why a Kubernetes Service exists**: the client keeps using the same name and ClusterIP even as backend Pods are replaced. The correction is **where the Pod IP gets selected**. For a regular ClusterIP Service, **DNS returns the Service IP**. When the client connects to that IP, the Service rules select a backend and translate the destination to its Pod IP. A **headless Service** is the case where DNS can return the backend Pod IPs directly. [Kubernetes](https://kubernetes.io/docs/reference/networking/virtual-ips/?utm_source=chatgpt.com)

Let’s trace this using **Calico’s Linux routing datapath and kube-proxy in iptables mode**. Assume network policy allows the traffic. [Calico Documentation](https://docs.tigera.io/calico/latest/reference/architecture/data-path?utm_source=chatgpt.com)

| Resource | Example address | Location |
|---|---|---|
| Client Pod A | `10.244.1.10` | Node 1 |
| Backend Pod B | `10.244.1.20` | Node 1 |
| Backend Pod C | `10.244.2.30` | Node 2 |
| `orchestra` Service | `10.96.20.50:80` | Selects B or C on port `8080` |

### 1. Same node: Pod A calls Pod B directly

Pod A opens a connection to `10.244.1.20:8080`. The packet leaves A through its `eth0`. That interface is one end of a **virtual Ethernet pair**; the other end is on Node 1, typically named `cali...`. Node 1’s Linux kernel looks up `10.244.1.20` in its routing table. Calico has installed a route pointing to **B’s host-side interface**, so the kernel forwards the packet through that interface into B. The packet stays inside Node 1. [Calico Documentation](https://docs.tigera.io/calico/latest/reference/architecture/data-path?utm_source=chatgpt.com)

**What B sees:** source `10.244.1.10`, destination `10.244.1.20`. Ordinary direct Pod-to-Pod routing needs **no DNAT or SNAT** here. [Calico Documentation](https://docs.tigera.io/calico/latest/reference/architecture/data-path?utm_source=chatgpt.com)

### 2. Different nodes: Pod A calls Pod C directly

The first step is identical. The packet leaves A and reaches Node 1’s kernel. This time the route for `10.244.2.30` leads **toward Node 2**. How it crosses the network depends on Calico’s configuration. [Calico Documentation](https://docs.tigera.io/calico/latest/reference/architecture/data-path?utm_source=chatgpt.com)

| Calico configuration | What crosses between the nodes |
|---|---|
| **Routed, without encapsulation** | The network forwards the original Pod-addressed packet toward Node 2. BGP can distribute the routes that make the Pod addresses reachable. |
| **VXLAN or IP-in-IP overlay** | Node 1 wraps the Pod packet in an outer packet addressed to Node 2. Node 2 removes the outer header and routes the original packet to C’s interface. |

**What C sees:** source `10.244.1.10`, destination `10.244.2.30`. With an overlay, the node IPs are on the **outer header**. The inner Pod IPs stay intact. That’s **encapsulation**; it does not require translating A’s source IP into Node 1’s IP. [Calico Documentation](https://docs.tigera.io/calico/latest/reference/architecture/data-path?utm_source=chatgpt.com)

### 3. Pod A calls the `orchestra` Service

Here’s where **DNAT** enters your example. Suppose the selected backend is C on Node 2.

| Step | What happens |
|---|---|
| **1. DNS lookup** | A looks up `orchestra` in the same namespace. CoreDNS returns `10.96.20.50`, the ClusterIP. |
| **2. Client connects** | A sends a packet to `10.96.20.50:80`. The ClusterIP is a virtual address. In iptables mode, no proxy process has to listen on that IP. |
| **3. Backend selection and DNAT** | On Node 1, the rules installed by kube-proxy select C for this connection and rewrite the **destination** from `10.96.20.50:80` to `10.244.2.30:8080`. |
| **4. Route to the Pod** | Now the destination is an ordinary Pod IP. Calico routes the packet to C using the cross-node path above. Had the rules selected B, the packet would have taken the same-node path. |
| **5. Reply** | Connection tracking remembers the translation. On the return path, the reverse translation makes the reply appear to A as coming from `10.96.20.50:80`, the address it connected to. |

kube-proxy watches Services and EndpointSlices to keep those rules current. If C is replaced, **new connections** can select the replacement’s IP while clients keep using the same Service address. An existing TCP connection to a failed Pod does not migrate to its replacement. [Kubernetes](https://kubernetes.io/docs/reference/networking/virtual-ips/?utm_source=chatgpt.com)

### 4. So when do we use SNAT?

**DNAT changes where the packet is going. SNAT changes who the packet appears to come from.** A common Calico SNAT example is **Pod-to-external-network traffic**. If `natOutgoing` is enabled and A connects to a destination outside the Calico IP pools, Calico can masquerade A’s source address as Node 1’s IP. The external system can then reply to the routable node IP. For the ordinary in-cluster A-to-Service-to-C example above, C normally sees **A’s Pod IP**, even though C is on another node. [Calico Documentation](https://docs.tigera.io/calico/latest/networking/configuring/workloads-outside-cluster?utm_source=chatgpt.com)

For your **Kong → Orchestra ClusterIP → Orchestra Pod** example, remember the order: **DNS gives Kong the Service IP → Service rules DNAT to one Orchestra Pod → Calico routes to that Pod, locally or across nodes.** That also gives you a debugging clue: if DNS returns the correct ClusterIP and the backend Pod IP works directly, check the **Service port, EndpointSlices, and kube-proxy rules** next. [Calico Documentation](https://docs.tigera.io/calico/latest/reference/architecture/data-path?utm_source=chatgpt.com)
