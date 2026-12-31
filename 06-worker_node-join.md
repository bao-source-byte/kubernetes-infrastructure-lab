# Worker Node Join

## 워커 노드 조인을 위한 마스터 노드 설정

## 작업 대상
- 마스터 노드

### 작업 절차
1. 토큰 생성
```bash
kubeadm token create --print-join-command   # 나온 값에서 --token과 --discovery를 메모
```

## 작업 대상
- 워커 노드

### 작업 절차
1. 작업 전 상태 확인
```bash
hostname
swapon --show
systemctl status containerd
kubeadm version -o short
kubelet --version
```

2. 토큰을 통해 클러스터에 합류
```bash
kubeadm join (IP:포트) --token (토큰값) --discovery-token-ca-cert-hash (해시값)
# 입력 후 결과 마지막에 this node join the cluster.라고 나오면 합류 성공
# 마스터 노드로 건너가 kubectl get nodes -o wide로 합류  확인
```

### 2번 해설
- IP 예시: 192.168.42.131:6443
- token 값은 노출 안 되도록 주의
