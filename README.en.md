# OpenClaw K8s Deployment Guide

The official Docker image lacks documentation on customizable and default attributes, making setup cumbersome.  
This guide provides a Docker image with OpenClaw pre-installed, ready for **onboarding**.

---

## 1. Docker Image

### Dockerfile

```dockerfile
FROM node:22-bookworm-slim

RUN apt-get update && apt-get install -y \
    curl git vim procps \
    && rm -rf /var/lib/apt/lists/*

RUN npm install -g openclaw@latest

ENV PATH="/root/.local/bin:/root/.npm-global/bin:${PATH}"

EXPOSE 18789

CMD ["sh", "-c", "sleep infinity"]
```

### Using the Pre-built Image

The above Dockerfile has been packaged and pushed to Docker Hub. You can pull and use it directly.

```bash
docker pull searchkim/openclaw-manual-base:v1
```

---

## 2. K8s Resource Deployment

OpenClaw stores its configuration and data under `/root`.  
To persist settings across Pod restarts, you must mount a PV to the `/root` path.

### 2-1. Create Namespace

```bash
kubectl create namespace openclaw
```

### 2-2. PV / PVC

```yaml
# pv_pvc.yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-openclaw-01
spec:
  capacity:
    storage: 5Gi
  accessModes: [ReadWriteOnce]
  persistentVolumeReclaimPolicy: Retain
  storageClassName: manual
  hostPath:
    path: /mnt/data/openclaw
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc-openclaw-home
  namespace: openclaw
spec:
  accessModes: [ReadWriteOnce]
  storageClassName: manual
  resources:
    requests:
      storage: 5Gi
  volumeName: pv-openclaw-01
```

```bash
kubectl apply -f pv_pvc.yaml
```

### 2-3. StatefulSet

```yaml
# statefulset.yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: openclaw-gateway
  namespace: openclaw
spec:
  replicas: 1
  serviceName: openclaw-gateway
  selector:
    matchLabels:
      app: openclaw
  template:
    metadata:
      labels:
        app: openclaw
    spec:
      containers:
        - name: openclaw
          image: searchkim/openclaw-manual-base:v1
          imagePullPolicy: IfNotPresent
          tty: true
          ports:
            - containerPort: 18789
          volumeMounts:
            - name: home
              mountPath: /root
          resources:
            requests: {cpu: "500m", memory: "512Mi"}
            limits: {cpu: "2", memory: "4Gi"}
      volumes:
        - name: home
          persistentVolumeClaim:
            claimName: pvc-openclaw-home
```

```bash
kubectl apply -f statefulset.yaml
```

### 2-4. Service

```yaml
# service.yaml
apiVersion: v1
kind: Service
metadata:
  name: openclaw-gateway
  namespace: openclaw
spec:
  selector:
    app: openclaw
  ports:
    - port: 18789
      targetPort: 18789
```

```bash
kubectl apply -f service.yaml
```

### 2-5. Ingress (If using Nginx Ingress Controller)

```yaml
# ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ingress-openclaw
  namespace: openclaw
  annotations:
    nginx.ingress.kubernetes.io/proxy-read-timeout: "3600"
    nginx.ingress.kubernetes.io/proxy-send-timeout: "3600"
    nginx.ingress.kubernetes.io/enable-websocket: "true"
spec:
  rules:
    - host: "your-domain.com"
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: openclaw-gateway
                port:
                  number: 18789
```

```bash
kubectl apply -f ingress.yaml
```

---

## 3. Onboarding & Configuration

### 3-1. Access the Pod

```bash
kubectl exec -it openclaw-gateway-0 -n openclaw -- bash
```

### 3-2. Run Onboarding

```bash
openclaw onboard
```

- Enter API key (Anthropic recommended)
- Select model
- Generate gateway token

### 3-3. Modify Gateway Configuration

```bash
vim ~/.openclaw/openclaw.json
```

```json
{
  "gateway": {
    "bind": "lan",
    "trustedProxies": ["192.168.0.0/16"],
    "port": 18789
  }
}
```

| Option | Description |
|--------|-------------|
| `bind: "lan"` | Bind to 0.0.0.0 (allow external access) |
| `trustedProxies` | Ingress IP range (trust proxy headers) |

---

## 4. Auto-start Gateway

Add `command` to the StatefulSet:

```yaml
containers:
  - name: openclaw
    image: searchkim/openclaw-manual-base:v1
    command: ["openclaw", "gateway", "--port", "18789", "--verbose"]
```

```bash
kubectl delete statefulset openclaw-gateway -n openclaw
kubectl apply -f statefulset.yaml
```

Now the gateway starts automatically on Pod restart, and logs are accessible via `kubectl logs`:

```bash
kubectl logs openclaw-gateway-0 -n openclaw -f
```

---

## 5. Access

### Option 1: Token URL

```
https://your-domain.com/?token=<gateway-token>
```

Token is the `gateway.auth.token` value in `~/.openclaw/openclaw.json`.

### Option 2: Device Approval

```bash
kubectl exec -it openclaw-gateway-0 -n openclaw -- openclaw devices list
kubectl exec -it openclaw-gateway-0 -n openclaw -- openclaw devices approve <request-id>
```

---

## Reference

- Config file: `~/.openclaw/openclaw.json`
- Log file: `/tmp/openclaw/openclaw-YYYY-MM-DD.log`
- PV mount: `/root` (persists CLI settings)