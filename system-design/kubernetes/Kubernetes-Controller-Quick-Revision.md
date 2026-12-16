# How a Kubernetes controller works

**Example:** Helm scales the Deployment `prod/inference` from 3 to 5 replicas. It has one active ReplicaSet and 3 running Pods.

1. **List.** At startup, the Deployment controller’s informers list Deployments and ReplicaSets separately through the API server. Each list fills a local cache and returns a `resourceVersion`.
2. **Watch.** Each informer opens a watch from its list’s version. The API server can now stream matching changes over that connection.
3. **Update.** Helm changes the Deployment to 5 replicas. The API server persists the update in etcd and sends the updated Deployment to matching watchers.
4. **Cache and enqueue.** The informer updates its cache. Its event handler enqueues the key `prod/inference`. Repeated changes to a waiting key can share one queue entry.
5. **Dequeue and compare.** A worker takes the key and reads both cached objects. The Deployment requests **5**; its ReplicaSet still requests **3**. The worker updates the ReplicaSet to 5 through the API server.
6. **Create Pods.** The ReplicaSet controller receives that update through its own watch. Its worker compares **5 requested** with **3 existing Pods** and creates 2 Pods through the API server.
7. **Assign nodes.** The scheduler sees the new unassigned Pods through its Pod watch, selects an eligible node for each, and records each binding through the API server.
8. **Run and report.** Each selected node’s kubelet observes its assigned Pod, starts its containers, and reports status through the API server. Once readiness checks pass, the Pod becomes Ready.

```mermaid
sequenceDiagram
    participant D as Deployment controller
    participant A as API server
    participant R as ReplicaSet controller
    participant S as Scheduler
    participant K as Kubelet
    D->>A: 1. List Deployments and ReplicaSets
    A-->>D: Objects and list versions
    D->>A: 2. Open watches from those versions
    Note over A: 3. Helm requests 5. Persist in etcd.
    A-->>D: Modified Deployment
    D->>D: 4. Update cache and enqueue key
    D->>A: 5. Dequeue, compare 5 vs 3, update ReplicaSet
    A-->>R: Modified ReplicaSet
    R->>A: 6. Observe 3 Pods and create 2 more
    A-->>S: New unassigned Pods
    S->>A: 7. Bind each Pod to a node
    A-->>K: Pod assigned to this node
    K->>A: 8. Start containers and report status
```

**On restart:** The local cache and queue can be rebuilt by listing and watching again. The next comparison reveals any work still needed.
