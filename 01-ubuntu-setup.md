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

## 2.커널 모듈 설정

### 작업 대상
- 모든 노드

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

### overlay란?
파일시스템 관점에서 서로 다른 컨테이너가 같은 디렉터리를 공유하면서도 독립적으로 작동하는 것처럼 보이게 만드는 기술 (ex): 컨테이너A에서 /etc/passwd 파일을 지운다해도 컨테이너B에서는 멀쩡하게 보인다.

## 커널 파라미터 설정

### 작업 대상
- 모든 노드

### 작업 절차

1. 커널 파라미터 설정
```bash
vi /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables = 1  #브리지 IPv4 패킷을 iptables에서 처리
net.bridge.bridge-nf-call-ip6tables = 1 #브리지 IPv6 패킷을 ip6tables에서 처리
net.ipv4.ip_forward = 1 #서로 다른 네트워크 인터페이스끼리 IPv4 패킷 전달 허용
```

2. 즉시 적용
```bash
sysctl --system
```

3. 적용 결과 확인
```bash
sysctl net.bridge.bridge-nf-call-iptables
sysctl net.bridge.bridge-nf-call-ip6tables
sysctl net.ipv4.ip_forward
```
전부 1이 뜨면 정상

### 적용 이유
리눅스 커널의 Linux Bridge는 컨테이너끼리 L2 통신이 가능케 하는 L2 스위치 역할을 한다. 하지만 L2 스위치 역할이다보니 L3단에서 동작하는 iptables, ip6tables이 작동하는데 한계가 존재한다. 해당 작업은 Linux Bridge가 해당 역할도 수행 가능하도록 만들어 좀 더 섬세한 네트워크 설정을 가능하게 만든다.

