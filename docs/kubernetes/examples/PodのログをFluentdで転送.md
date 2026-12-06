# PodのログをFluentdで転送

Podのアプリケーションログを収集し、クラスタ外のFluentdサーバに転送するマニフェストのサンプルです。

cf.

- https://github.com/fluent/fluentd-kubernetes-daemonset
- https://github.com/fluent-plugins-nursery/fluent-plugin-kubernetes_metadata_filter

## Fluentdサーバ

FluentdのDaemonSetからのログ転送を待ち受ける設定です:

```ini
<source>
  @type forward
  port 24224
  bind 0.0.0.0
</source>

<match **>
  @type stdout

  <format>
    @type json
  </format>
</match>
```

## Fluentd Daemonset for Kubernetes

下記を作成します:

- Namespace `fluentd`
- ServiceAccount `fluentd`
- ClusterRole `fluentd-clusterrole`
  - PodおよびNamespaceへのクラスタレベルでの参照権を付与
- ClusterRoleBinding `fluentd-clusterrolebinding`
- ConfigMap `fluentd-config`
  - サンプルのeasyappのログにKubernetesのメタデータを付与して転送する設定
    - `{Fluentdサーバ}`を転送先のIPに差し替える
    - `easyapp`を転送対象のコンテナ名に差し替える
- DaemonSet `fluentd`

```yaml
---
apiVersion: v1
kind: Namespace
metadata:
  name: fluentd
  namespace: fluentd
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: fluentd
  namespace: fluentd
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: fluentd-clusterrole
rules:
  - apiGroups:
      - ""
    resources:
      - pods
      - namespaces
    verbs:
      - get
      - list
      - watch
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: fluentd-clusterrolebinding
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: fluentd-clusterrole
subjects:
  - kind: ServiceAccount
    name: fluentd
    namespace: fluentd
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: fluentd-config
  namespace: fluentd
data:
  fluent.conf: |
    <source>
      @type tail
      @id input_container_logs
      path /var/log/containers/*.log
      pos_file /fluentd/pos/fluentd.pos
      tag kubernetes.*

      <parse>
        @type cri
      </parse>
    </source>

    <filter kubernetes.**>
      @type kubernetes_metadata
    </filter>

    <filter kubernetes.**>
      @type grep

      <regexp>
        key $.kubernetes.container_name
        pattern /^easyapp$/
      </regexp>
    </filter>

    <match kubernetes.**>
      @type forward

      <server>
        host {Fluentdサーバ}
        port 24224
      </server>

      <buffer>
        @type file
        path /var/log/fluentd-buffers/easyapp
        flush_interval 5s
        retry_forever true
      </buffer>
    </match>
---
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: fluentd
  namespace: fluentd
spec:
  selector:
    matchLabels:
      app: fluentd
  template:
    metadata:
      labels:
        app: fluentd
    spec:
      serviceAccountName: fluentd
      tolerations:
        - operator: Exists
      containers:
        - name: fluentd
          image: fluent/fluentd-kubernetes-daemonset:v1-debian-forward
          imagePullPolicy: IfNotPresent
          env:
            - name: FLUENT_UID
              value: "0"
          volumeMounts:
            - name: varlog
              mountPath: /var/log
              readOnly: true
            - name: config
              mountPath: /fluentd/etc/fluent.conf
              subPath: fluent.conf
              readOnly: true
            - name: buffer
              mountPath: /var/log/fluentd-buffers
            - name: positions
              mountPath: /fluentd/pos
      volumes:
        - name: varlog
          hostPath:
            path: /var/log
            type: Directory
        - name: config
          configMap:
            name: fluentd-config
        - name: buffer
          hostPath:
            path: /var/log/fluentd-buffers
            type: DirectoryOrCreate
        - name: positions
          emptyDir: {}
```

### Kind上での設定

Kind上で上記転送を実装する場合、`host {Fluentdサーバ}`にはkindネットワークのGatewayを指定してください:

```
$ docker network inspect kind | jq .[].IPAM.Config[].Gateway
"fc00:f853:ccd:e793::1"
"172.19.0.1"
```
