## Agenda

* Level-1 : ログイン
* Level-2 : get, list による情報収集
* Level-3 : pack の取得
* Level-4 : pack の設定
* Level-5 : アクションの実行
* Level-6 : Rule の記述
* (Appendix1) : オリジナル WebHook API を定義
* (Appendix2) : RabbitMQ へのキューイングを検知

## Level-1 : ログイン
### 課題

‘st2 login’ コマンドで StackStorm にログインしてください

### 解答
```
$ st2 login st2admin
```

## Level-2 : get, list による情報収集
### 演習
#### インストール済み pack の一覧を取得
```
$ st2 pack list
```

### 課題
アクション `action` の一覧を取得してください

### 解答
```
$ st2 action list
```

## Level-3 : pack の取得

### 課題
pack `slack` をインストールしてください

### 解答
```
$ st2 pack install slack
```

## Level-4 : pack の設定

### 課題
pack `slack` の設定を行ってください

#### パラメータ
| parameter   | value |
|:-----------:|:------|
| channel     | test-public |
| icon_emoji  | |
| username    | bot-<Your Name> |
| webhook_url | https://hooks.slack.com/services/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 |
| organization | internetweek-st2-hands-on |

### 解答
```
$ st2 pack config slack
```

#### 出力結果
/opt/stackstorm/configs/slack.yaml の設定結果
```YAML
action_token: null
admin:
  admin_token: ''
  attempts: 1
  auto_join_channels: null
  organization: hoge
  set_active: true
post_message_action:
  channel: test3
  icon_emoji: ':panda_face:'
  username: test-HO
  webhook_url: https://hooks.slack.com/services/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
sensor:
  strip_formatting: false
  token: ''
```

## Level-5 : アクションの実行
### 演習
アクション `core.local` を実行する

#### 登録されているアクションの一覧を確認
```
$ st2 action list --pack slack
```

#### パラメータを確認
```
$ st2 action get slack.post_message
```

#### アクションの実行
```
$ st2 run slack.post_message message
```

### 課題
slack にメッセージを出力してください

#### パラメータ
| parameter | value |
|:---------:|:------|
| channel   | test-<Your Name> |
| message   | level-5 subject clear! |

### 解答
```
$ st2 run slack.post_message \
> channel=“#test-Hiroyasu-OHYAMA” \
> message=“level-5 subject clear!”
```

## Level-6 : Rule の記述
### 演習
#### 定期処理ルールの設定
st2.core.IntervalTimer を利用し 60s 間隔で 'core.local' を実行

* Rule ファイル (`rule_interval.yaml`) の作成

```YAML
---
name: "rule_interval"
pack: "example"
description: ""
enabled: true

trigger:
    type: "core.st2.IntervalTimer"
    parameters:
        unit: seconds
        delta: 60

action:
    ref: "slack.post_message"
    parameters:
        message: "Hello: {{ trigger }}"
        channel: "@ChangeME@"
```

* Rule ファイル (`rule_interval.yaml`) の登録

```
$ st2 rule create rule_interval.yaml
```

## (Appendix1) オリジナル WebHook API を定義
### 演習
#### Webhook を作成し Slack にメッセージを出力する

1. Webhook を作成する Rule (`rule_webhook.yaml`) を作成する
```YAML
---
name: "rule_webhook"
pack: "example"
description: ""
enabled: true

trigger:
    type: "core.st2.webhook"
    parameters:
        url: "iw2017-st2-tutorial"

criteria:
    trigger.body.name:
        pattern: "admin"
        type: "equals"

action:
    ref: "slack.post_message"
    parameters:
        message: "Message: {{ trigger.body.message }}"
        channel: "@ChangeME@"
```

2. 作成した Rule (`rule_webhook.yaml`) を StackStorm に登録する
```
$ st2 rule create rule_webhook.yaml
```

3. 作成した webhook を叩く
```
$ curl -k https://localhost/api/v1/webhooks/iw2017-st2-tutorial \
-H 'Content-Type: application/json' \
-H 'X-Auth-Token: ## auth token ##' \
-d '{"name": "admin", "message": "Hello, st2!"}'
```

## (Appendix2) RabbitMQ へのキューイングを検知する仕組み
RabbitMQ のキューを監視し、キューにメッセージが到着したら指定したアクションを実行する

### RabbitMQ の設定
1. パッケージからインストール
```
$ sudo apt-get install rabbitmq-server
```

2. ユーザ (st2) を作成 (リモートノードからメッセージを取得できるようにするため)
```
$ sudo rabbitmqctl add_user st2 st2
```

3. 作成したユーザに権限を付与
```
$ sudo rabbitmqctl set_permissions st2 ".*" ".*" ".*"
```

### RabbitMQ へのキューイング
1. RabbitMQ ライブラリ (Python) のインストール
```
$ sudo pip install pika
```

2. `hello` キューへメッセージを送るサンプルスクリプト (send.py) を用意
```python
#!/usr/bin/env python
import pika

connection = pika.BlockingConnection(pika.ConnectionParameters(host='localhost'))
channel = connection.channel()

channel.queue_declare(queue='hello', durable=True)

channel.basic_publish(exchange='',
                      routing_key='hello',
                      body='Hello World!')
print(" [x] Sent 'Hello World!'")
connection.close()
```

3. サンプルスクリプトを実行
```
$ python send.py
 [x] Sent 'Hello World!'
$
```

4. `hello` キューにメッセージが入っていることを確認
```
$ sudo rabbitmqctl list_queues
Listing queues ...
hello   1
$ 
```

### StackStorm の設定
1. RabbitMQ pack のインストール
```
$ st2 pack install rabbitmq
```

2. RabbitMQ pack の設定
```
$ st2 pack config rabbitmq
sensor_config.username: st2
sensor_config.host: <hostname>
sensor_config.password (secret): ***
rabbitmq_queue_sensor.queues (comma-separated list): hello
rabbitmq_queue_sensor.deserialization_method: 
 0 - json
 1 - pickle
Choose from 0, 1: 0
---
Do you want to preview the config in an editor before saving? [y]: y
---
Do you want me to save it? [y]: y
```

### RabbitMQ のキューイングを検知するルールを追加
1. ルールファイル (rule.yaml) を作成
```YAML
---
name: "get_mq_message"
pack: "examples"
description: ""
enabled: true

trigger:
    type: "rabbitmq.new_message"

action:
    ref: "slack.post_message"
    parameters:
        message: "Message: {{ trigger.body }}"
        channel: "test1"
```

2. ルールファイルを登録
```
$ st2 rule create rule.yaml
$ st2 rule list
```

3. 動作確認
```
$ sudo rabbitmqctl list_queues
Listing queues ...
hello   0
```
  - RabbitMQ の `hello` キューからメッセージがなくなっていることを確認
  - Slack の `#test1` チャンネルにメッセージが出力されていることを確認