# Webアプリパッケージ構成例

GoでWebアプリケーションを開発する際のプロジェクトのパッケージ構成について一つの指針となるサンプルを記載します。

## レイヤベースの構成

レイヤ毎の責務に重きを置くパターンの構成例です:

```shell
.
├── api                    # APIドキュメント
├── cmd                    # エントリポイント
└── internal
    ├── apperrors          # 独自エラー定義
    ├── application        # アプリケーション層
    │   └── usecase        # 業務処理
    │       └── param      # 業務処理の入力・出力モデル
    ├── bootstrap          # 依存性の注入およびルーティング
    ├── domain             # ドメイン構造体、ビジネスロジックおよびrepositoryインターフェース
    ├── infrastructure     # インフラストラクチャ層
    │   ├── persistence    # データベース向け定義
    │   │   └── table      # テーブル定義に対応した構造体
    │   └── repository     # ドメイン操作の実装
    ├── presentation       # プレゼンテーション層
    │   ├── handler        # APIとしての外部契約
    │   │   ├── httperror  # エラーレスポンス構造体およびハンドリング
    │   │   └── model      # APIのリクエスト・レスポンス構造体
    │   └── router         # httpリクエストのルーティング
    └── validation         # リクエストのバリデーション初期化
```

## ドメインベースの構成例

ドメイン毎の実装の分離に重きを置くパターンの構成例です:

```shell
.
├── api
├── cmd
└── internal
    ├── apperrors
    ├── bootstrap
    ├── domain
    │   └── {business domain}
    │       ├── handler
    │       │   └── model
    │       ├── repository
    │       └── usecase
    │           └── param
    ├── infrastructure
    │   └── persistence
    │       └── table
    └── presentation
        ├── httperror
        └── router
```
