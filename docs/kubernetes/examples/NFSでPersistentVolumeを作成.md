# NFSでPersistentVolumeを作成

NFSでPersistentVolumeを作成し、外部からnginx向けのコンテンツをマウントします。

## NFSサーバ

事前に`nfs-kernel-server`をインストールし、共有用ディレクトリを作成しておいてください。

## ワーカーノード

事前に`nfs-common`をインストールしてください。

## Kubernetesマニフェスト

- PersistentVolumeでNFSサーバの`/data/share`配下をマウント
- PersistentVolumeClaimで上記ボリュームを使用宣言
- Deploymentで`/usr/share/nginx/html`配下にボリュームマウントされたファイルを配置
- Serviceでnginxを公開

```yaml
---
apiVersion: v1
kind: PersistentVolume
metadata:
  name: sample-nginx-volume
  labels:
    app: sample-nginx
spec:
  capacity:
    storage: 5Gi
  volumeMode: Filesystem
  accessModes:
    - ReadOnlyMany
  persistentVolumeReclaimPolicy: Delete
  nfs:
    path: /data/share
    server: { NFSサーバ IP }
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: sample-nginx-persistentvolumeclaim
spec:
  selector:
    matchLabels:
      app: sample-nginx
  resources:
    requests:
      storage: 3Gi
  accessModes:
    - ReadOnlyMany
---
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: sample-nginx
  name: sample-nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: sample-nginx
  template:
    metadata:
      labels:
        app: sample-nginx
    spec:
      containers:
        - image: nginx:latest
          name: nginx
          ports:
            - containerPort: 80
          volumeMounts:
            - mountPath: /usr/share/nginx/html
              name: sample-nginx-volume
      volumes:
        - name: sample-nginx-volume
          persistentVolumeClaim:
            claimName: sample-nginx-persistentvolumeclaim
---
apiVersion: v1
kind: Service
metadata:
  labels:
    app: sample-nginx
  name: sample-nginx
spec:
  ports:
    - name: http-port
      port: 8080
      protocol: TCP
      targetPort: 80
  selector:
    app: sample-nginx
  type: ClusterIP
```
