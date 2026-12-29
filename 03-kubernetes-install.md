# containerd 설치 및 환경 설정

## kubernetes 서명키 등록, APT 저장소 등록, 정보 갱신

### 작업 대상
- 모든 노드

### 작업 절차
1. 필수 패키지 설치
```bash
apt update
apt install -y ca-certificates curl gpg
```

2. kubernetes 공식 서명키 등록
```bash
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.37/deb/Release.key | gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
```

3. Kubernetes APT 저장소 등록
```bash
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.37/deb/ /' > /etc/apt/sources.list.d/kubernetes.list
```

4. 저장소 정보 갱신
```bash
apt update
```

## Kubernetes 패키지 설치 및 확인

### 작업 대상
- 모든 노드

### 작업 절차
1. Kubernetes 패키지 설치
```bash
apt -y install kubelet kubeadm kubectl
```

2. 버전 고정 및 확인
```bash
apt-mark hold kubelet kubeadm kubectl
apt-mark showhold
kubeadm
kubectl
kubelet
# 이렇게 나오면 통과
```

3. kubelet 자동 시작 설정
```bash
systemctl enable --now kubelet
```

4. 설치 결과 확인
```bash
kubeadm version
kubelet --version
kubectl version --client
systemctl status kubelet
```

