# kubectl Commands Cheatsheet

![Kubernetes](https://img.shields.io/badge/kubernetes-%23326ce5.svg?style=for-the-badge&logo=kubernetes&logoColor=white)

This repository contains a collection of kubectl commands that I’ve found particularly useful as part of my learning process. Commands are grouped into categories for easy reference.

---

## Contents

- [Cluster & Version Info](#cluster--version-info)
- [Resource Discovery](#resource-discovery)
- [Pod & Workload Management](#pod--workload-management)
- [Service & Networking](#service--networking)
- [Namespace Management](#namespace-management)
- [Describing & Editing Resources](#describing--editing-resources)
- [Scaling & Rolling Updates](#scaling--rolling-updates)
- [Resource Creation & Deletion](#resource-creation--deletion)
- [Exec & Debugging](#exec--debugging)
- [Advanced Queries](#advanced-queries)

---

## Cluster & Version Info

```bash
# Show kubectl and cluster version info
kubectl version

# Display cluster information
kubectl cluster-info
```

[⬆ ʀᴇᴛᴜʀɴ ᴛᴏ ᴄᴏɴᴛᴇɴᴛꜱ](#contents)

---

## Resource Discovery

```bash
# List all available API resources
kubectl api-resources

# List all resources in the current namespace
kubectl get all

# List all resources in a specific namespace, wide output
kubectl get all -n <namespace> -o wide

# List all nodes in the cluster
kubectl get nodes

# List all namespaces
kubectl get namespaces
```

[⬆ ʀᴇᴛᴜʀɴ ᴛᴏ ᴄᴏɴᴛᴇɴᴛꜱ](#contents)

---

## Pod & Workload Management

```bash
# Run a new pod with a specific image
kubectl run <pod_name> --image=<image>

# List all pods in the current namespace
kubectl get pods

# List all pods with wide output (includes node, IP, etc.)
kubectl get pods -o wide

# List all pods in all namespaces
kubectl get pods -A

# List all pods in a specific namespace
kubectl get pods -n <namespace>

# List all pods in the kube-system namespace
kubectl get pods -n kube-system

# List pods and services in a namespace, wide output
kubectl get pods,services -n <namespace> -o wide

# List all pods in all namespaces, wide output
kubectl get pod --all-namespaces -o wide

# List deployments in a namespace
kubectl get deployments -n <namespace>

# List replica sets in a namespace
kubectl get replicasets -n <namespace>
```

[⬆ ʀᴇᴛᴜʀɴ ᴛᴏ ᴄᴏɴᴛᴇɴᴛꜱ](#contents)

---

## Service & Networking

```bash
# List all services in all namespaces
kubectl get services -A

# Describe a service
kubectl describe service <service_name>

# Delete a service
kubectl delete service <service_name>
```

[⬆ ʀᴇᴛᴜʀɴ ᴛᴏ ᴄᴏɴᴛᴇɴᴛꜱ](#contents)

---

## Namespace Management

```bash
# Create a new namespace
kubectl create namespace <namespace>
```

[⬆ ʀᴇᴛᴜʀɴ ᴛᴏ ᴄᴏɴᴛᴇɴᴛꜱ](#contents)

---

## Describing & Editing Resources

```bash
# Describe a node
kubectl describe node <node_name>

# Describe a pod
kubectl describe pod <pod_name>

# Describe a pod in a specific namespace
kubectl describe pod <pod_name> -n <namespace>

# Describe a replica set
kubectl describe replicaset <replica_set_name>

# Describe a deployment
kubectl describe deployment <deployment_name>

# Edit a replica set
kubectl edit replicaset <replica_set_name>

# Edit a resource from a YAML file
kubectl edit -f <yaml_file>
```

[⬆ ʀᴇᴛᴜʀɴ ᴛᴏ ᴄᴏɴᴛᴇɴᴛꜱ](#contents)

---

## Scaling & Rolling Updates

```bash
# Scale a replica set to a specific number of replicas
kubectl scale --replicas=<no_of_replicas> rs/<replica_set_name>

# Set a new image for a deployment
kubectl set image deployment/<deployment_name> <container_name>=<image_version>
```

[⬆ ʀᴇᴛᴜʀɴ ᴛᴏ ᴄᴏɴᴛᴇɴᴛꜱ](#contents)

---

## Resource Creation & Deletion

```bash
# Create resources from a YAML file
kubectl create -f <yaml_file>

# Apply changes from a YAML file
kubectl apply -f <yaml_file>

# Delete resources defined in a YAML file
kubectl delete -f <yaml_file>

# Delete a pod
kubectl delete pod <pod_name>

# Delete a pod in a specific namespace
kubectl delete pod <pod_name> -n <namespace>

# Delete all pods in the current namespace
kubectl delete pods --all

# Delete a replica set
kubectl delete replicaset <replica_set_name>
```

[⬆ ʀᴇᴛᴜʀɴ ᴛᴏ ᴄᴏɴᴛᴇɴᴛꜱ](#contents)

---

## Exec & Debugging

```bash
# Execute an interactive shell in a pod
kubectl exec -it <pod> -- /bin/sh

# Execute an interactive shell in a specific container within a pod and namespace
kubectl exec -it <pod> -n <namespace> -c <container_name> -- /bin/sh
```

[⬆ ʀᴇᴛᴜʀɴ ᴛᴏ ᴄᴏɴᴛᴇɴᴛꜱ](#contents)

---

## Advanced Queries

```bash
# Get pod names and their memory requests in a namespace
kubectl get pods -n <namespace> -o jsonpath='{range.items[*]}{.metadata.name}{"\t"}{.spec.containers[].resources.requests.memory}{"\n"}{end}'
```

[⬆ ʀᴇᴛᴜʀɴ ᴛᴏ ᴄᴏɴᴛᴇɴᴛꜱ](#contents)
