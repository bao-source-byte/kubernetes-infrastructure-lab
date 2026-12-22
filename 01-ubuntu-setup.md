# ubuntu 사전 환경 설정

## 1.Swap 비활성화

### 이유
기본 설정 kubelet은 Swap이 활성화된 상태에서 실패, 그러므로 비활성화

### 작업 대상
- Control Plane 1대
- Worker Node 2대

### 작업 절차
1. Swap 임시 비활성화
```bash
swapoff -a
```

2. Swap 영구 비활성화
```bash
vi /etc/fstab
```

3. Swap 관련 항목 주석 처리

4. 적용 결과 확인
```bash
free -h && swapon --show
```

## 2.커널 모듈 활성화

### 작업 절차
1. 모듈 활성화 여부 확인
```bash
lsmod | grep -E 'overlay|br_netfilter'
```

2. 커널 모듈 활성화
```bash
modprobe overlay
modprobe br_netfilter
```

3. 재부팅 후에도 유지
```bash
vi /etc/modules-load.d/k8s.conf
overlay
br_netfilter
```

