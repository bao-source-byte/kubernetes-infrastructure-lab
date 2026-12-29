# Control Plane 초기화

## 작업 대상
- 마스터  노드

## 버전 및 컨테이너 이미지 확인

### 작업 절차
1. 버전 확인
```bash
kubeadm version -o short # -o short를 안 하면 빌드 내역까지 나와 지저분해진다.
```

2. 클러스터 구축 이미지 목록 확인
```bash
kubeadm config images list --kubernetes-version "$(kubeadm version -o short)"
registry.k8s.io/kube-apiserver
registry.k8s.io/kube-controller-manager
registry.k8s.io/kube-scheduler
registry.k8s.io/kube-proxy
registry.k8s.io/coredns/coredns
registry.k8s.io/pause
registry.k8s.io/etcd
```

3. 이미지 사전 다운로드
```bash
kubeadm config images pull --kubernetes-version "$(kubeadm version -o short)"
```

4. 다운로드된 이미지 확인
```bash
ctr -n k8s.io images ls
```

### 2번, 3번 해설
- 어떤 이미지가 있는지 확인할 때는 내부 로직을 통해 리스트를 보여준다. 
- 이미지를 다운로드할 때는 다음과 같은 과정을 거친다. kubeadm이 내부로직으로 생성한 리스트를 containerd에게 전달. containerd는 registry.k8s.io에게 전달. registry.k8s.io는 리스트대로 이미지 전송.
## Control Plane 초기화

### 작업 대상
- 마스터  노드

### 작업 절차
1. 초기화
```bash
kubeadm init \
  --kubernetes-version=v1.37.4 \
  --apiserver-advertise-address=[노드 IP] \
  --pod-network-cidr=[사설 IP/CIDR 포함!] \
  --service-cidr=[사설 IP/CIDR 포함!] \
  --cri-socket=unix:///run/containerd/containerd.sock   # 생략 가능

Your Kubernetes control-plane has initialized successfully! # 다음 문구가 떴으면 성공
```

2. 클러스터 상태 확인
```bash
kubectl get nodes
kubectl get pods -A
NAMESPACE     NAME                                   READY   STATUS    RESTARTS   AGE
kube-system   coredns-559f6c778d-7m9x6               0/1     Pending   0          79m
kube-system   coredns-559f6c778d-r2nfh               0/1     Pending   0          79m
kube-system   etcd-k8s-master01                      1/1     Running   0          79m
kube-system   kube-apiserver-k8s-master01            1/1     Running   0          79m
kube-system   kube-controller-manager-k8s-master01   1/1     Running   0          79m
kube-system   kube-proxy-fgxrp                       1/1     Running   0          79m
kube-system   kube-scheduler-k8s-master01            1/1     Running   0          79m
```

### 2번 해설
- Pending으로 되어있는 것은 클러스터 내부 DNS 서버를 일컫으며 CNI가 설치 안 되어있으므로 해당 단계에서는 정상적인 상태이다.
