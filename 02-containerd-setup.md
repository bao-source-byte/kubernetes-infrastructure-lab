# containerd 설치 및 환경 설정

## containerd 설치

### 작업 대상
- 모든 노드

### 작업 절차
```bash
apt update
apt install -y containerd
systemctl status containerd
```

## 2.설정파일, cgroup, cri 설정

### 작업 대상
- 모든 노드

### 작업 절차
1. containerd 기본 설정 파일 생성 및 SystemCgroup 설정
```bash
mkdir -p /etc/containerd
containerd config default > /etc/containerd/config.toml
```

2. SystemdCgroup = true 변경
```bash
vi /etc/containerd/config.toml
:109
SystemdCgroup = false # true로 변경
:wq
systemctl restart containerd
systemctl enable containerd
```

3. 전체 설정 확인
```bash
grep -nE 'SystemdCgroup|disabled_plugins' /etc/containerd/config.toml # SystemdCgroup이 true이고 disabled_plugins이 비어있으면 통과 (최소 cri가 들어있으면 안 됨)
containerd --version # 2.x 버전이면 통과
stat -fc %T /sys/fs/cgroup/
tmpfs # v1임. 이거이면 안 됨
cgroup2fs # v2임. 이거이면 정상
ctr plugins ls | grep cri
io.containerd.cri.v1                      images                   -              ok 
io.containerd.cri.v1                      runtime                  linux/amd64    ok 
io.containerd.grpc.v1                     cri                      -              ok 
# 이렇게 나오면 정상
```

### 1번 해설
- containerd config default는 기본 설정 내용을 터미널에 표준 출력해주는 명령어. 이걸 리다이렉션해서 파일 생성
- 별도의 기본 경로 지정 없다면 containerd는 /etc/containerd/config.toml 파일을 읽는다. (기본 경로 지정은 containerd --config)

### 2번 해설
- SystemCgroup = false일 경우 runc이 컨테이너 cgroup 생성을 맡게 되는데 이 경우 systemd와의 관리 충돌 가능성이 생겨 시스템 안정성이 낮아진다. 따라서 true로 변경하여 cgroup 생성까지 runc에 맡겨 자원 관리 체계를 일원화하고 시스템 안정성을 높인다. 
