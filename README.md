# OpenClaw K8s 배포 가이드

공식 Docker 이미지의 커스텀 속성 스펙이 공개되지 않아 제작이 번거로운 점을 해결하기 위해,  
빈 Docker 이미지에 OpenClaw를 설치하고 **onboard 전 단계까지** 구성한 이미지를 제공합니다.

k8s 에서의 부트 기준으로 설명한 글입니다. 


---

## 1. Docker 이미지

### Dockerfile

```dockerfile
FROM node:22-bookworm-slim

RUN apt-get update && apt-get install -y \
    curl git vim procps \
    && rm -rf /var/lib/apt/lists/*

RUN npm install -g openclaw@latest

ENV PATH="/root/.local/bin:/root/.npm-global/bin:${PATH}"

EXPOSE 18789

CMD ["sh", "-c", "sleep infinity"] # 이 커맨드는 이후 onboard 이후 오버라이드 합니다. 
```

### 배포된 이미지 사용

위 Dockerfile을 래핑하여 Docker Hub에 올려두었습니다. 바로 pull 받아 사용 가능합니다.


```bash
docker pull searchkim/openclaw-manual-base:v1
```

---

## 2. K8s 리소스 배포

OpenClaw는 `/root` 하위에 설정 및 데이터를 보관합니다.  
Pod 재시작 시 설정이 유지되려면 `/root` 경로에 PV를 마운트해야 합니다.

### 2-1. 네임스페이스 생성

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

### 2-5. Ingress (Nginx 컨트롤러를 사용하는 경우)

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

## 3. 온보딩 및 설정

### 3-1. Pod 접속

```bash
kubectl exec -it openclaw-gateway-0 -n openclaw -- bash
```

### 3-2. 온보딩 실행

```bash
openclaw onboard
```

- API 키 입력 (Anthropic 권장)
- 모델 선택
- 게이트웨이 토큰 생성

### 3-3. 게이트웨이 설정 수정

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

| 옵션 | 설명 |
|------|------|
| `bind: "lan"` | 0.0.0.0 바인딩 (외부 접근 허용) |
| `trustedProxies` | Ingress IP 대역 (프록시 헤더 신뢰) |

---

## 4. 게이트웨이 자동 실행 설정

StatefulSet에 `command` 추가:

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

이제 Pod 재시작 시 게이트웨이 자동 실행되며, `kubectl logs`로 로그 확인 가능:

```bash
kubectl logs openclaw-gateway-0 -n openclaw -f
```

---

## 5. 접속

### 방법 1: 토큰 URL

```
https://your-domain.com/?token=<gateway-token>
```

토큰은 `~/.openclaw/openclaw.json`의 `gateway.auth.token` 값.

### 방법 2: 디바이스 승인

```bash
kubectl exec -it openclaw-gateway-0 -n openclaw -- openclaw devices list
kubectl exec -it openclaw-gateway-0 -n openclaw -- openclaw devices approve <request-id>
```

---

## 참고

- 설정 파일: `~/.openclaw/openclaw.json`
- 로그 파일: `/tmp/openclaw/openclaw-YYYY-MM-DD.log`
- PV 마운트: `/root` (CLI 설정 영속 저장)