# 쿠버네티스 작동 환경 구축하기

VM 3대를 이용해서 쿠버네티스 작동 환경을 구축할 생각입니다. 구성은 다음과 같습니다.

- OS: 3 host all ubuntu 24.04
- host: k8s-master01 [vCPU 2] [MEM 4GB] [DISK 40GB]
- host: k8s-worker01 [vCPU 2] [MEM 2GB] [DISK 30GB]
- host: k8s-worker02 [vCPU 2] [MEM 2GB] [DISK 30GB]
