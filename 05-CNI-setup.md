# CNI 설치

## 작업 대상
- 마스터  노드

### 작업 절차
1. 환경변수 등록
```bash
export KUBECONFIG=/etc/kubernetes/admin.conf
kubectl get nodes
```

2. Pod, Service IP 확인
```bash
kubectl get configmap kubeadm-config -n kube-system -o yaml | grep -E 'podSubnet|serviceSubnet'

podSubnet: 10.244.0.0/16
serviceSubnet: 10.96.0.0/12
```

3. yaml 파일로 리소스 만들기
```bash
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.33.1/manifests/v3_projectcalico_org.yaml
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.33.1/manifests/tigera-operator.yaml
kubectl get pods -n tigera-operator
```

4. custom-resources.yaml 파일 수정 후 리소스 만들기
```bash
curl -fLO https://raw.githubusercontent.com/projectcalico/calico/v3.33.1/manifests/custom-resources.yaml
cat custom-resources.yaml
vi custom-resources.yaml

spec:
  calicoNetwork:
    ipPools:
      - name: default-ipv4-ippool
        blockSize: 26
        cidr: 192.168.0.0/16    # 위에서 나온 pod ip로 변경
        encapsulation: VXLANCrossSubnet
        natOutgoing: Enabled
        nodeSelector: all()

:wq

kubectl create -f custom-resources.yaml
watch kubectl get tigerastatus

NAME          AVAILABLE   PROGRESSING   DEGRADED
calico        True        False         False
ippools       True        False         False

kubectl get nodes
kubectl get pods -A -o wide
```

### 1번 해설
- kubectl get nodes 명령어는 실행 시 ~/.kube/config라는 파일을 참조하게 된다. 그런데 해당 파일이 없다면 kubectl은 기본 대체주소를 사용하게 된다. 그게 http://localhost:8080인데 당연히 이 주소를 참조하게 되면 오류가 발생한다. kubectl get nodes는 KUBECONFIG라는 환경변수가 있다면 이것부터 참조한다. 따라서 KUBECONFIG=/etc/kubernetes/admin.conf으로 파일을 매칭시켜서 kubectl get nodes 명령어가 /etc/kubernetes/admin.conf 파일을 참조하도록 만든다.

### 2번 해설
- kube-system이라는 네임스페이스에 존재하는 configmap이라는 리소스 안에 kubeadm-config라는 객체를 확인하여 출력한 뒤 pod, service ip를 확인한다. 해당 객체를 조회하는 이유는 kubernetes 버전, Pod 네트워크 대역, Service 네트워크 대역과 같은 클러스터 구성 정보가 저장되어 있기 때문이다.

### 3번 해설
- kubectl로 리소스를 만들 수 있으며 여러 방식 중에 yaml 파일을 통한 것도 있다.

### 4번 해설
- custom-resources.yaml 파일은 수정해야 하는 부분이 있어서 curl 명령어로 다운 후 수정 뒤에 리소스로 만든다.
- watch는 주기적으로 뒤의 명령어를 실행하는 리눅스 명령어로 kubectl get tigerastatus의 결과값 중 AVAILABLE이 True로 바뀌면 완료된 것이다.
