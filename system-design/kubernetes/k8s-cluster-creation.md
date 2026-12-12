### Managed Kubernetes cluster creation in 12 steps

1. **Accept the request.** The tenant chooses a region, Kubernetes version, and GPU worker pool size. Save the request, assign cluster ID `C1`, and start the Conductor creation workflow.

2. **Create a place for C1’s control plane.** In Lambda’s **management cluster**, create namespace `hcp-c1`. Apply access and network rules so only authorized provider components can manage it.

3. **Reserve a stable API endpoint.** Give C1 an address such as `https://api.c1.example.com`. Both the tenant’s `kubectl` and C1’s worker nodes will use this address.

4. **Create C1’s certificates and keys.** Create the cluster’s certificate authority (CA), issue a TLS certificate for the API endpoint, and prepare credentials for etcd and the control-plane components.

5. **Start etcd.** Deploy C1’s etcd members with persistent storage. Verify they have quorum. This is where C1’s Kubernetes objects will be stored.

6. **Start the control plane.** Deploy C1’s API servers behind the stable endpoint, then start its controller manager and scheduler. Verify that an authenticated client can create and read an object through C1’s API.

7. **Give the tenant access.** Configure the tenant’s identity and RBAC permissions **inside C1**. Generate a kubeconfig with C1’s API address, public CA certificate, and login method. At this point, `kubectl get nodes` can work and return zero nodes.

8. **Create the desired worker pool.** Save a pool record such as `P1 belongs to C1 and needs four H100 servers`. The node-pool controller asks the infrastructure provisioner to allocate those servers.

9. **Bootstrap each server.** Boot the worker image with kubelet and a container runtime. Give it **C1’s API endpoint, CA trust information, and a short-lived join credential**.

10. **Let each kubelet join C1.** The worker contacts C1’s API server, verifies its identity, and requests its own node certificate. After approval, it registers as a Kubernetes Node in C1. [kubernetes.io](https://kubernetes.io/docs/reference/setup-tools/kubeadm/kubeadm-join/?utm_source=chatgpt.com)

11. **Bring up networking and GPU support.** Ensure the CNI, CoreDNS, GPU drivers, and device plugin are working. Verify that Pods can communicate and each node advertises the expected GPUs. If workers are on a private network, verify the API server can reach their kubelets for `logs` and `exec`, through a tunnel if needed. [kubernetes.io](https://kubernetes.io/docs/concepts/architecture/control-plane-node-communication/?utm_source=chatgpt.com)

12. **Verify and mark the pool ready.** Confirm that all four nodes are `Ready`, belong to `P1`, and can run a test GPU Pod. The tenant can now use the same kubeconfig to submit workloads to C1.
