# K8S-001 — Local cluster setup

Status: Not started

## Objective
Create a local Kubernetes cluster and identify its nodes and system components.

## Prerequisites
Install Docker (running), kind and kubectl for your operating system. Use a personal machine and a local cluster only.

## Setup (from repository root)
```sh
docker info
kind version
kubectl version --client
kind create cluster --name infra-lab --config environments/kind/cluster.yaml
```

## Validation
```sh
kubectl --context kind-infra-lab get nodes -o wide
kubectl --context kind-infra-lab get pods -A
kubectl --context kind-infra-lab cluster-info
```
Expected: two Ready nodes and healthy system workloads. Save sanitized actual output under evidence/.

## Observed results
Not yet collected.

## Questions
What is the control plane? What is a worker node? How does kubectl reach the API server? Why does kind run nodes as containers?

## Cleanup
Keep the cluster for the next lab if desired. To remove it: `kind delete cluster --name infra-lab`.
