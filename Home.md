Welcome to the Kubernetes wiki!

1. Kubernetes is a container orchestration system.
2. Kubernetes is also known as K8's

Kubernetes Architecture.
1. Kubernetes has a master and a child component.
2. Master is used for managing the nodes, it's responsible for the wellness of the cluster.
3. Nodes hold containers, where the applications are wrapped inside the containers.

Following are the key components of Kubernetes.
1. API - All the external communication
2. ETCD- distributed key, value store.
   When we have multiple nodes and master it stores the information in a distributed manner.
   It manages
      
3. Scheduler - Distributes work across the nodes.

4. Controller - Bran behind the orchestration.
5. Container Runtime
6. Kubelet.



