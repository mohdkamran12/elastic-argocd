<div align="center">

# 🔎 Elasticsearch + Kibana on Amazon EKS

**A single-node search and visualisation stack, built for a DevOps course activity**

![Elasticsearch](https://img.shields.io/badge/Elasticsearch-8.19.0-005571?logo=elasticsearch&logoColor=white)
![Kibana](https://img.shields.io/badge/Kibana-8.19.0-E8478B?logo=kibana&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-EKS-326CE5?logo=kubernetes&logoColor=white)
![Storage](https://img.shields.io/badge/Storage-EBS%20gp3-FF9900)

</div>

---

## 🗺️ Architecture

![Workflow](workflow.png)
```mermaid
flowchart LR
    U([👤 Allowed IP]) -->|HTTP :80| LB[Kibana Service<br/>LoadBalancer]
    LB -->|:5601| K[Kibana<br/>Deployment]
    K -->|:9200| S[elasticsearch<br/>Headless Service]
    S --> E[Elasticsearch<br/>StatefulSet, 1 replica]
    E --> P[(PVC 5Gi<br/>EBS gp3)]
```

## 📁 Files

| File | What it creates |
|---|---|
| `elasticsearch.yaml` | `es-gp3` StorageClass, headless Service and StatefulSet with a 5Gi volume |
| `kibana.yaml` | Kibana Deployment and an IP-restricted LoadBalancer Service |

## ✅ Prerequisites

- An EKS cluster with `kubectl` configured
- The **Amazon EBS CSI driver** installed, with IAM permissions
- Enough free node capacity: at least 1Gi memory for Elasticsearch and 768Mi for Kibana

## 🚀 Deploy

**1. Set your public IP** in `kibana.yaml`:

```yaml
loadBalancerSourceRanges: ["<YOUR_PUBLIC_IP>/32"]
```

**2. Apply Elasticsearch, then Kibana:**

```bash
kubectl apply -f elasticsearch.yaml
kubectl rollout status statefulset/elasticsearch

kubectl apply -f kibana.yaml
kubectl rollout status deployment/kibana
```

**3. Open Kibana** using the address under `EXTERNAL-IP`:

```bash
kubectl get svc kibana
```

## 🧪 Verify

```bash
kubectl get pods,pvc,svc
kubectl exec elasticsearch-0 -- curl -s "http://localhost:9200/_cluster/health?pretty"
```

A `green` or `yellow` status means the cluster is serving data. On a single node, indices with replicas show `yellow`.

## ⚙️ Key settings

| Setting | Purpose |
|---|---|
| `discovery.type=single-node` | Runs Elasticsearch as a one-node cluster |
| `node.store.allow_mmap=false` | Avoids having to raise `vm.max_map_count` on the node |
| `ES_JAVA_OPTS` | Fixes the Java heap at 512 MB |
| `fsGroup: 1000` | Lets Elasticsearch write to the volume |
| `WaitForFirstConsumer` | Creates the EBS volume in the pod's availability zone |

## 🛠️ Troubleshooting

| Symptom | Check |
|---|---|
| Pod or PVC stuck `Pending` | `kubectl describe pod elasticsearch-0` and `kubectl describe pvc data-elasticsearch-0` |
| Kibana not ready | `kubectl logs deploy/kibana` |
| Page does not load | Your public IP may have changed |

## 🔒 Security note

This is a **lab setup only**. Elasticsearch security is disabled and Kibana is served over plain HTTP with no login. Do not use it for real or sensitive data.

## 🧹 Clean up

```bash
kubectl delete -f kibana.yaml
kubectl delete -f elasticsearch.yaml
kubectl delete pvc data-elasticsearch-0   # permanently deletes the data
```

> The PVC is not removed with the StatefulSet, so delete it to stop EBS charges.
