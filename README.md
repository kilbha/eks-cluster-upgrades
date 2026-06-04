# Step 1: Create Cluster

```bash
eksctl create cluster \
  --name upgrade-lab \
  --region ap-south-1 \
  --version 1.32 \
  --nodegroup-name workers \
  --node-type t3.medium \
  --nodes 3
```

## Verify:

```bash
kubectl get nodes
```

# Step 2: Deploy Application

```bash
kubectl apply -f deploy.yaml
```

## Verify
```bash
kubectl get pods -o wide
```

# Step 3: Create Service

```bash
kubectl expose deployment upgrade-demo \
  --type LoadBalancer \
  --port 80
```

## Verify
```bash
kubectl get svc
```

# Step 4: Open Monitoring Terminals


## Terminal 1:
```bash
watch kubectl get nodes
```

## Terminal 2:
```bash
watch kubectl get pods -o wide
```

## Terminal 3:
```bash
watch kubectl get events --sort-by=.lastTimestamp
```

# Step 5: Upgrade Control Plane

## Current
```bash
aws eks describe-cluster \
  --name upgrade-lab \
  --query cluster.version
```

## Upgrade:
```bash
aws eks update-cluster-version \
  --name upgrade-lab \
  --kubernetes-version 1.33
```

## Monitor:
```bash
aws eks list-updates \
  --name upgrade-lab
```

# Step 6: Verify Versions

```bash
kubectl version
```

# Step 7: Upgrade Node Group

## Get node groups:
```bash
eksctl get nodegroup \
  --cluster upgrade-lab
```

## Upgrade:
```bash
eksctl upgrade nodegroup \
  --cluster upgrade-lab \
  --name workers
```
### or

```bash
aws eks update-nodegroup-version \
  --cluster-name upgrade-lab \
  --nodegroup-name workers
```


# What You'll Observe

## Watch status of node and pod movements.

## Verify upgrade
```bash
kubectl get nodes
```

```bash
aws eks describe-cluster \
  --name upgrade-lab \
  --query cluster.version
```
