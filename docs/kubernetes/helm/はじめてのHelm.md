# はじめてのHelm

[Helm](https://helm.sh/ja/)を使ってマニフェストのパッケージ化を行います。

## インストール

cf. https://helm.sh/ja/docs/intro/install/

```shell
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-4
chmod 700 get_helm.sh
./get_helm.sh
rm get_helm.sh
```

## Chart作成

cf. https://helm.sh/ja/docs/chart_template_guide/

- Chartを初期化します:

```shell
helm create first-chart
```

- Chartをインストールします:

```shell
helm install nginx ./first-chart
```

- Chartのマニフェストを参照します:

```shell
helm get manifest nginx
```

- Chartをアンインストールします:

```shell
helm uninstall nginx
```
