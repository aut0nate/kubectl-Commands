<a name="top"></a>

# kubectl Commands Cheatsheet

![Kubernetes](https://img.shields.io/badge/kubernetes-%23326ce5.svg?style=flat&logo=kubernetes&logoColor=white)
![Cluster administration](https://img.shields.io/badge/Cluster%20administration-374B71?style=flat)

I keep these kubectl examples together for hands-on Kubernetes practice. Start with the cluster context, then find a workload or investigate a failing pod.

**Quick Lookups** · [Cluster & Version Info](#cluster--version-info) · [Pod & Workload Management](#pod--workload-management) · [Exec & Debugging](#exec--debugging)

> [!WARNING]
> Check the current context with `kubectl config current-context` and confirm the namespace before changing resources. Treat Secret output as sensitive, even when encoded.

## Contents

**Explore the Cluster**

- [Cluster & Version Info](#cluster--version-info)
- [Resource Discovery](#resource-discovery)
- [Pod & Workload Management](#pod--workload-management)
- [Service & Networking](#service--networking)

**Configure and Change**

- [Namespace Management](#namespace-management)
- [Secrets & ConfigMaps](#secrets--configmaps)
- [Describing & Editing Resources](#describing--editing-resources)
- [Scaling & Rolling Updates](#scaling--rolling-updates)
- [Resource Creation & Deletion](#resource-creation--deletion)

**Troubleshoot**

- [Exec & Debugging](#exec--debugging)
- [File Copying](#file-copying)
- [Resource Usage](#resource-usage)
- [Ingress](#ingress)
- [Advanced Queries](#advanced-queries)


## Cluster & Version Info

```bash
# Show kubectl and cluster version info
kubectl version

# Display cluster information
kubectl cluster-info
```

[↑ Back to Top](#top) · [Contents](#contents)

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

[↑ Back to Top](#top) · [Contents](#contents)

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

# List all pods in a system namespace
kubectl get pods -n <system_namespace>

# List pods and services in a namespace, wide output
kubectl get pods,services -n <namespace> -o wide

# List all pods in all namespaces, wide output
kubectl get pod --all-namespaces -o wide

# List deployments in a namespace
kubectl get deployments -n <namespace>

# List deployments in a namespace using the short resource name
kubectl get deploy -n <namespace>

# List replica sets in a namespace
kubectl get replicasets -n <namespace>

# List replica sets in a namespace using the short resource name
kubectl get rs -n <namespace>
```

[↑ Back to Top](#top) · [Contents](#contents)

## Service & Networking

```bash
# List all services in all namespaces
kubectl get services -A

# List services in a namespace using the short resource name
kubectl get svc -n <namespace>

# Describe a service
kubectl describe service <service_name>

# Forward a local port to a service in a namespace
kubectl port-forward -n <namespace> service/<service_name> <local_port>:<service_port>

# Forward a local port to a service and listen on a specific local address
kubectl port-forward -n <namespace> service/<service_name> <local_port>:<service_port> --address <local_address>

# Delete a service
kubectl delete service <service_name>
```

[↑ Back to Top](#top) · [Contents](#contents)

## Namespace Management

```bash
# Create a new namespace
kubectl create namespace <namespace>
```

[↑ Back to Top](#top) · [Contents](#contents)

## Secrets & ConfigMaps

```bash
# List ConfigMaps in a namespace
kubectl get cm -n <namespace>

# List secrets in a namespace
kubectl get secrets -n <namespace>

# Get all data keys and encoded values from a secret
kubectl get secret <secret_name> -n <namespace> -o jsonpath='{.data}'

# Decode a specific key from a secret
kubectl get secret <secret_name> -n <namespace> -o jsonpath='{.data.<secret_key>}' | base64 --decode
```

[↑ Back to Top](#top) · [Contents](#contents)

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

# Export a deployment definition as YAML
kubectl get deployment <deployment_name> -n <namespace> -o yaml

# Edit a replica set
kubectl edit replicaset <replica_set_name>

# Edit a resource from a YAML file
kubectl edit -f <yaml_file>
```

[↑ Back to Top](#top) · [Contents](#contents)

## Scaling & Rolling Updates

```bash
# Scale a replica set to a specific number of replicas
kubectl scale --replicas=<no_of_replicas> rs/<replica_set_name>

# Scale a deployment in a namespace to a specific number of replicas
kubectl scale deployment <deployment_name> --replicas=<no_of_replicas> -n <namespace>

# Set a new image for a deployment
kubectl set image deployment/<deployment_name> <container_name>=<image_version>

# Check the rollout status for a deployment in a namespace
kubectl rollout status deployment/<deployment_name> -n <namespace>

# View the rollout history for a deployment in a namespace
kubectl rollout history deployment/<deployment_name> -n <namespace>

# Roll back a deployment to the previous version
kubectl rollout undo deployment/<deployment_name> -n <namespace>
```

[↑ Back to Top](#top) · [Contents](#contents)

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

[↑ Back to Top](#top) · [Contents](#contents)

## Exec & Debugging

```bash
# Execute an interactive shell in a pod
kubectl exec -it <pod> -- /bin/sh

# Execute an interactive shell in a specific container within a pod and namespace
kubectl exec -it <pod> -n <namespace> -c <container_name> -- /bin/sh
```

[↑ Back to Top](#top) · [Contents](#contents)

## File Copying

```bash
# Copy a local file into a pod in a namespace
kubectl cp <local_file_path> <pod_name>:<pod_file_path> -n <namespace>
```

[↑ Back to Top](#top) · [Contents](#contents)

## Resource Usage

```bash
# Show CPU and memory usage for all nodes
kubectl top nodes

# Show CPU and memory usage for pods in a namespace
kubectl top pods -n <namespace>

# Show CPU and memory usage for pods in all namespaces
kubectl top pods -A
```

[↑ Back to Top](#top) · [Contents](#contents)

## Ingress

```bash
# List available ingress classes
kubectl get ingressclass

# List ingress resources in all namespaces
kubectl get ingress -A

# Find pods in all namespaces with a matching name
kubectl get pods -A | grep -i <search_term>

# Find services in all namespaces with a matching name
kubectl get svc -A | grep -i <search_term>
```

[↑ Back to Top](#top) · [Contents](#contents)

## Advanced Queries

```bash
# Get pod names and their memory requests in a namespace
kubectl get pods -n <namespace> -o jsonpath='{range.items[*]}{.metadata.name}{"\t"}{.spec.containers[].resources.requests.memory}{"\n"}{end}'
```

[↑ Back to Top](#top) · [Contents](#contents)
