# 各種CNIインストール手順

各種CNIを使ってのKubernetesクラスタ構築手順を記載します。

cf. https://kubernetes.io/ja/docs/concepts/cluster-administration/addons/#networking-and-network-policy

## flannel

cf. https://github.com/flannel-io/flannel#deploying-flannel-manually

### 手順

- kubelet, kubeadm, kubectlインストール後、コントロールプレーンノードを初期化します:

```shell
# sudo kubeadm init \
#   --pod-network-cidr={podのcidr} \
#   --apiserver-advertise-address={コントロールプレーンノードのIP}
export APISERVER_ADVERTISE_ADDRESS=`hostname -I | awk '{print $1}'`
sudo kubeadm init \
  --pod-network-cidr=10.20.0.0/16 \
  --apiserver-advertise-address=${APISERVER_ADVERTISE_ADDRESS}
```

- flannelのマニフェストをダウンロードします:

```shell
wget https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml
```

- `net-conf.json`内の`Network`を先に設定したpodのcidrに合わせます:

```yaml
net-conf.json: |
  {
    "Network": "10.244.0.0/16", 
    "EnableNFTables": false,
    "Backend": {
      "Type": "vxlan"
    }
  }
```

- flannelのリソースを作成します:

```shell
kubectl apply -f kube-flannel.yml
```

- flannelのリソースが作成されることを確認します:

```shell
kubectl wait --for condition=Ready pod --all -n kube-flannel
```

## Calico

cf. https://docs.tigera.io/calico/latest/getting-started/kubernetes/self-managed-onprem/onpremises#install-calico

### 手順

- kubelet, kubeadm, kubectlインストール後、コントロールプレーンノードを初期化します:

```shell
# sudo kubeadm init \
#   --pod-network-cidr={podのcidr} \
#   --apiserver-advertise-address={コントロールプレーンノードのIP}
export APISERVER_ADVERTISE_ADDRESS=`hostname -I | awk '{print $1}'`
sudo kubeadm init \
  --pod-network-cidr=10.20.0.0/16 \
  --apiserver-advertise-address=${APISERVER_ADVERTISE_ADDRESS}
```

- Tigera operatorおよびCRDをインストールします:

```shell
export CALICO_VERSION=v3.32.2
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/${CALICO_VERSION}/manifests/operator-crds.yaml
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/${CALICO_VERSION}/manifests/tigera-operator.yaml
```

- カスタムリソースの設定ファイルをダウンロードします:

```shell
curl https://raw.githubusercontent.com/projectcalico/calico/${CALICO_VERSION}/manifests/custom-resources.yaml -O
```

- `custom-resources.yaml`の`spec.calicoNetwork.ipPools.cidr`を先に設定したpodのcidrに合わせます:

```yml
apiVersion: operator.tigera.io/v1
kind: Installation
metadata:
  name: default
spec:
  # Configures Calico networking.
  calicoNetwork:
    ipPools:
      - name: default-ipv4-ippool
        blockSize: 26
        cidr: 192.168.0.0/16 # 👈👈👈👈👈
        encapsulation: VXLANCrossSubnet
        natOutgoing: Enabled
        nodeSelector: all()
```

- Calicoのリソースを作成します:

```shell
kubectl create -f custom-resources.yaml
```

- Calicoのリソースが作成されることを確認します:

```shell
kubectl wait --for condition=Ready pod --all -n calico-system
```
