# kubectl

curl -LO "https://storage.googleapis.com/kubernetes-release/release/v1.18.16/bin/darwin/amd64/kubectl"

# kind

# For M1 / ARM Macs

[ $(uname -m) = arm64 ] && curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.10.0/kind-darwin-amd64
chmod +x ./kind
sudo mv ./kind /usr/local/bin/kind
