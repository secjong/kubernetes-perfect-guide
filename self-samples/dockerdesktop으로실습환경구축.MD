# cluster 구축

docker desktop 의 settings 에서 kubernetes 를 kind 로 프로비저닝 하여 사용하도록 설정

# kubectl 설치

curl -LO "https://dl.k8s.io/release/v1.33.1/bin/darwin/arm64/kubectl"
curl -LO "https://dl.k8s.io/release/v1.33.1/bin/darwin/arm64/kubectl.sha256"
echo "$(cat kubectl.sha256) kubectl" | shasum -a 256 --check
chmod +x ./kubectl
sudo mv ./kubectl /usr/local/bin/kubectl
sudo chown root: /usr/local/bin/kubectl
kubectl version --client

# cluster 확인

kubectl cluster-info

# kubectl shell 자동완성 설정

~/.zshrc 파일에 아래 내용 작성
source <(kubectl completion zsh)
