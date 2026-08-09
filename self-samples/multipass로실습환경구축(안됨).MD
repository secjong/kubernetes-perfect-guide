# multipass 설치

brew install --cask multipass

# multipass 로 가상화 가능한 OS 확인하기

multipass find

# master 노드 생성

multipass launch --name master --cpus 2 --memory 4G jammy

# master 노드 진입

multipass shell master

# master 노드 삭제

multipass stop master
multipass delete master
multipass purge

# kubectl 설치

## curl 로 설치

OS_TYPE=linux
VERSION=1.18.16
curl -O https://storage.googleapis.com/kubernetes-release/release/v1.18.16/bin/linux/amd64/kubectl

curl -LO "https://dl.k8s.io/release/v1.18.16/bin/linux/amd64/kubectl"

## 패키지 매니저로 설치

sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates curl

sudo curl -fsSLo /etc/apt/keyrings/kubernetes-archive-keyring.gpg https://packages.cloud.google.com/apt/doc/apt-key.gpg
echo "deb [signed-by=/etc/apt/keyrings/kubernetes-archive-keyring.gpg] https://apt.kubernetes.io/ kubernetes-xenial main" | sudo tee /etc/apt/sources.list.d/kubernetes.list
sudo apt-get update
sudo apt-get install -y kubectl=1.18.16

# kubectl 권한 변경 및 실행파일 이동

chmod +x kubectl
sudo mv kubectl /usr/local/bin/kubectl

# bash kubectl 커맨드 자동완성 적용

source <(kubectl completion bash)
