# パート4: Workflowを作る

このパートでは、以下のような操作を実行するWorkflowを作成します。

0. (sensuからイベントを受け取る)
1. 特定のポートを`admin up`する
2. ポートの状態を取得する
3. slackへ操作の完了と2の出力を通知する

上記を実現するためには、以下のファイルを作成し、st2に登録する必要があります。

+ Workflowのmetadataファイル
+ Workflowの本体
+ Workflowを実行するためのRuleファイル

上から順番に作成し、動作を確認しましょう。

## handsonディレクトリを作成する

以下のコマンドを実行し、ハンズオンで使用するディレクトリを作成します。

`$ sudo mkdir -p /opt/stackstorm/packs/handson/actions/chains`

`$ sudo mkdir /opt/stackstorm/packs/handson/rules`

## ActionChain形式のWorkflowを作成する
`/opt/stackstorm/packs/handson/actions/chains/port_up.yaml`を作成します。

`$ sudo vim /opt/stackstorm/packs/handson/actions/chains/port_up.yaml`

```yaml
---
chain:
  - name: admin_up_interface
    ref: napalm.loadconfig
    parameters:
      hostname: '{{ hostname }}'
      config_text: set interfaces {{ interface }} enable
    on-success: get_interface_status
    
  - name: get_interface_status
    ref: napalm.get_interfaces
    parameters:
      hostname: '{{ hostname }}'
      interface: '{{ interface }}'
    on-success: notify_slack
    
  - name: notify_slack
    ref: slack.post_message
    parameters:
      message: |
        exec admin up {{ host }}/{{ interface }} is completed.
        
        {{ interface }} status:
        ```
        {{ get_interface_status.result }}
        ```
```

## Metadataを作成する
`/opt/stackstorm/packs/handson/actions`以下に作成していきます。

`sudo vim /opt/stackstorm/packs/handson/actions/port_up.yaml`

```yaml
---
name: port_up
pack: handson
enabled: true
runner_type: action-chain
entry_point: chains/port_up.yaml

parameters:
    hostname:
      type: string
    interface:
      type: string
```

workflow、metadataの両方を作成し終わったら、以下のコマンドでWorkflowを有効にします。

`$ st2 action create /opt/stackstorm/packs/handson/actions/port_up.yaml`

## Ruleを作成する

**課題:Part3で実施したように、`handson.port_up`を自動実行するRuleを作成してみる**

`$ vim ~/ge002_up_workflow.yaml`






解答:

```yaml
name: ge002_up
pack: handson
enabled: true

trigger:
  type: sensu.event_handler

criteria:
    trigger.check.name:
        type: equals
        pattern: 'check_SRX_inet4'
    trigger.check.status:
        type: equals
        pattern: 2

action:
  ref: handson.port_up
  parameters:
    hostname: '172.16.0.101'
    interface: 'ge-0/0/2'
```

作成し終わったら、Part3で作成したRuleを無効化しましょう。

`$ st2 rule delete handson.ge002_up`

その後、今回作成したRuleを以下のコマンドで有効化します。

`st2 rule create ~/ge002_up_workflow.yaml`

## 動作確認

先ほど実行したように、`ge-0/0/2`をadmin downしてみます。

```
# r1にログイン
cli
# オペレーションモードに入っておく

# 現状確認
show interface terse ge-0/0/2
show bgp summary

# ge-0/0/2を落とす
configure
set interfaces ge-0/0/2 disable
show | compare
commit check
commit and-quit
```

その後、Slackで以下のメッセージが届くはずです。
+ sensuのアラート
+ `exec admin up 172.16.0.101/ge-0/0/2 is completed.` から始まる文章

2つ目のメッセージが今回作成したWorkflowから出力されたものです。
`ge-0/0/2`が本当にUPしているか確認してみましょう。

$ st2 run napalm.get_interfaces hostname='172.16.0.101' interface='ge-0/0/2'

ポートが上がっていたら、「自動復旧(AR)+担当者への通知」が成功です。