# 2. Jumpboxの設定

各種ノードへのモジュール配布およびリモートでのコマンド実行を担うjumpboxをセットアップします。

## コマンドのインストール

必要なコマンドをインストールします。

```shell
sudo apt update
sudo apt install -y wget curl openssl
```

## バイナリのダウンロード

必要なバイナリ一覧について記載した`downloads.txt`を作成します。ダウンロード元の情報については下記を参照してください。

- [dl.k8s.io](https://dl.k8s.io/)
  - [kubectl](https://kubernetes.io/docs/reference/kubectl/kubectl/)
  - [kube-apiserver](https://kubernetes.io/docs/reference/command-line-tools-reference/kube-apiserver/)
  - [kube-scheduler](https://kubernetes.io/docs/reference/command-line-tools-reference/kube-scheduler/)
  - [kube-proxy](https://kubernetes.io/docs/reference/command-line-tools-reference/kube-proxy/)
  - [kubelet](https://kubernetes.io/docs/reference/command-line-tools-reference/kubelet/)
- [cri-tools](https://github.com/kubernetes-sigs/cri-tools/)
- [runc](https://github.com/opencontainers/runc/)
- [CNI plugins](https://github.com/containernetworking/plugins/)
- [containerd](https://github.com/containerd/containerd/)
- [etcd](https://github.com/etcd-io/etcd/)

```shell
ARCH=$(dpkg --print-architecture)
KUBECTL_VERSION=1.38.0
KUBE_APISERVER_VERSION=1.38.0
KUBE_CONTROLLER_MANAGER_VERSION=1.38.0
KUBE_SCHEDULER_VERSION=1.38.0
KUBE_PROXY_VERSION=1.38.0
KUBELET_VERSION=1.38.0
CRI_TOOLS_VERSION=1.38.0
RUNC_VERSION=1.6.1
CNI_PRUGINS_VERSION=1.10.0
CONTAINERD_VERSION=2.4.4
ETCD_VERSION=3.7.5

cat << EOF > downloads.txt
https://dl.k8s.io/v${KUBECTL_VERSION}/bin/linux/${ARCH}/kubectl
https://dl.k8s.io/v${KUBE_APISERVER_VERSION}/bin/linux/${ARCH}/kube-apiserver
https://dl.k8s.io/v${KUBE_CONTROLLER_MANAGER_VERSION}/bin/linux/${ARCH}/kube-controller-manager
https://dl.k8s.io/v${KUBE_SCHEDULER_VERSION}/bin/linux/${ARCH}/kube-scheduler
https://dl.k8s.io/v${KUBE_PROXY_VERSION}/bin/linux/${ARCH}/kube-proxy
https://dl.k8s.io/v${KUBELET_VERSION}/bin/linux/${ARCH}/kubelet
https://github.com/kubernetes-sigs/cri-tools/releases/download/v${CRI_TOOLS_VERSION}/crictl-v${CRI_TOOLS_VERSION}-linux-${ARCH}.tar.gz
https://github.com/opencontainers/runc/releases/download/v${RUNC_VERSION}/runc.${ARCH}
https://github.com/containernetworking/plugins/releases/download/v${CNI_PRUGINS_VERSION}/cni-plugins-linux-${ARCH}-v${CNI_PRUGINS_VERSION}.tgz
https://github.com/containerd/containerd/releases/download/v${CONTAINERD_VERSION}/containerd-${CONTAINERD_VERSION}-linux-${ARCH}.tar.gz
https://github.com/etcd-io/etcd/releases/download/v${ETCD_VERSION}/etcd-v${ETCD_VERSION}-linux-${ARCH}.tar.gz
EOF
```

```shell
wget -q --show-progress \
  --https-only \
  --timestamping \
  -P downloads \
  -i downloads.txt
```

ダウンロードできていることを確認します。

```shell
ls -oh downloads
```

```
nob@jumpbox:~/work$ ls -oh downloads
total 533M
-rw-rw-r-- 1 nob  76M Nov  9 16:11 cni-plugins-linux-amd64-v1.10.0.tgz
-rw-rw-r-- 1 nob  35M Dec 22 21:31 containerd-2.4.4-linux-amd64.tar.gz
-rw-rw-r-- 1 nob  20M Dec 16 07:42 crictl-v1.38.0-linux-amd64.tar.gz
-rw-rw-r-- 1 nob  23M Dec 16 00:37 etcd-v3.7.5-linux-amd64.tar.gz
-rw-rw-r-- 1 nob  95M Dec 16 16:25 kube-apiserver
-rw-rw-r-- 1 nob  78M Dec 16 16:25 kube-controller-manager
-rw-rw-r-- 1 nob  38M Dec 16 16:25 kube-proxy
-rw-rw-r-- 1 nob  49M Dec 16 16:25 kube-scheduler
-rw-rw-r-- 1 nob  59M Dec 16 16:25 kubectl
-rw-rw-r-- 1 nob  56M Dec 16 16:25 kubelet
-rw-rw-r-- 1 nob 8.1M Dec 18 05:06 runc.amd64
```

ダウンロードしたファイルを展開します。

```shell
mkdir -p downloads/{client,cni-plugins,controller,worker}
tar -xvf downloads/crictl-v${CRI_TOOLS_VERSION}-linux-${ARCH}.tar.gz -C downloads/worker/
tar -xvf downloads/containerd-${CONTAINERD_VERSION}-linux-${ARCH}.tar.gz --strip-components 1 -C downloads/worker/
tar -xvf downloads/cni-plugins-linux-${ARCH}-v${CNI_PRUGINS_VERSION}.tgz -C downloads/cni-plugins/
tar -xvf downloads/etcd-v${ETCD_VERSION}-linux-${ARCH}.tar.gz -C downloads/ --strip-components 1 etcd-v${ETCD_VERSION}-linux-${ARCH}/etcdctl etcd-v${ETCD_VERSION}-linux-${ARCH}/etcd
mv downloads/{etcdctl,kubectl} downloads/client/
mv downloads/{etcd,kube-apiserver,kube-controller-manager,kube-scheduler} downloads/controller/
mv downloads/{kubelet,kube-proxy} downloads/worker/
mv downloads/runc.${ARCH} downloads/worker/runc
rm -rf downloads/*gz
```

展開したファイルに実行権を付与します。

```shell
chmod +x downloads/{client,cni-plugins,controller,worker}/*
```

## `kubectl`のインストール

`kubectl`コマンドをインストールします。

```shell
sudo cp downloads/client/kubectl /usr/local/bin/
```

`kubectl`コマンドを実行できることを確認します。

```shell
kubectl version --client
```

```
$ kubectl version --client
Client Version: v1.38.0
Kustomize Version: v5.8.3
```

次: [認証局の割り当ておよびTLS証明書の作成](./03_認証局の割り当てとTLS証明書の作成.md)
