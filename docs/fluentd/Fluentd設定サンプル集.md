# Fluentd設定サンプル集

Fluentdで用いる`fluent.conf`ファイルの設定例集です。

cf.

- https://docs.fluentd.org/configuration/config-file.html
- https://docs.fluentd.org/output/

## エラーログは別ファイルにも出力

```ini
<source>
  @type forward
  port 24224
  bind 0.0.0.0
</source>

<match easyapp>
  @type copy

  <store>
    @type file
    path /fluentd/log/easyapp
  </store>

  <store>
    @type relabel
    @label @ERROR_LOG
  </store>
</match>

<label @ERROR_LOG>
  <filter easyapp>
    @type grep
    <regexp>
      key log
      pattern /ERROR/
    </regexp>
  </filter>

  <match easyapp>
    @type file
    path /fluentd/log/easyapp-error
  </match>
</label>
```

## ログレベル別にファイル出力

```ini
<source>
  @type forward
  port 24224
  bind 0.0.0.0
</source>

<match easyapp>
  @type copy

  <filter easyapp>
    @type grep
    <regexp>
      key log
      pattern /ERROR/
    </regexp>
  </filter>

  <store>
    @type relabel
    @label @ERROR_LOG
  </store>

  <filter easyapp>
    @type grep
    <regexp>
      key log
      pattern /INFO/
    </regexp>
  </filter>

  <store>
    @type relabel
    @label @INFO_LOG
  </store>
</match>

<label @ERROR_LOG>
  <filter easyapp>
    @type grep
    <regexp>
      key log
      pattern /ERROR/
    </regexp>
  </filter>

  <match easyapp>
    @type file
    path /fluentd/log/easyapp-error
  </match>
</label>

<label @INFO_LOG>
  <filter easyapp>
    @type grep
    <regexp>
      key log
      pattern /INFO/
    </regexp>
  </filter>

  <match easyapp>
    @type file
    path /fluentd/log/easyapp-info
  </match>
</label>
```

## ログをjson形式にする

デフォルトだとjsonの前に日付などのヘッダがつきますが、それを無くして純粋なjson形式でログを出力します:

```ini
  <match easyapp>
    @type file
    path /fluentd/log/easyapp

    <format>
      @type json
    </format>
  </match>
```
