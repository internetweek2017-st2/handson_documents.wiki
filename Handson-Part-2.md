## 概要
[IW2017 ST2 プログラムセッション](https://www.nic.ad.jp/iw2017/program/h3/) における、Sensu を活用した監視と障害検知の設定方法

## 設定方法
### StackStorm pack のインストール (@st2-node)
```
$ st2 pack install sensu
```

### Sensu のインストール (@sensu-node)
Ubuntu 14.04 の場合
```
wget -q https://sensu.global.ssl.fastly.net/apt/pubkey.gpg -O- | sudo apt-key add -
export CODENAME=your_release_codename_here # e.g. "trusty"
echo "deb     https://sensu.global.ssl.fastly.net/apt trusty main" | sudo tee /etc/apt/sources.list.d/sensu.list
sudo apt-get update
sudo apt-get install sensu
```
(more info: https://sensuapp.org/docs/latest/platforms/sensu-on-ubuntu-debian.html)

### sensu-stackstorm-plugin のインストール (@sensu-node)
```
$ sudo sensu-install -p stackstorm
```

### Sensu Checks の設定 (@sensu-node)
r2 の lo0 に対して疎通確認を行う
#### IPv4 の疎通確認
"`/etc/sensu/conf.d/check_SRX_ipv4.json`" に設定を記述。Nagios プラグイン (check_icmp) を利用
```/etc/sensu/conf.d/check_SRX_ipv4.json
{
  "checks": {
    "check_SRX_inet4": {
      "command": "/usr/lib/nagios/plugins/check_icmp -H 10.1.12.102 -s 10.1.234.12 -w 500,10% -c 1000,25%",
      "interval": 30,
      "subscribers": ["SRX"],
      "handlers": ["st2"]
    }
  }
}
```
#### IPv6 の疎通確認
"`/etc/sensu/conf.d/check_SRX_ipv6.json`" に設定を記述。Nagios プラグイン (check_ping) を利用
```/etc/sensu/conf.d/check_SRX_ipv6.json
{
  "checks": {
    "check_SRX_inet6": {
      "command": "/usr/lib/nagios/plugins/check_ping -6 -H 2001:db8:1:12::102 -w 500,10% -c 1000,25%",
      "interval": 30,
      "subscribers": ["SRX"],
      "handlers": ["st2"]
    }
  }
}
```

### StackStorm Rule の設定 (@st2-node)

#### Part1. すべてのイベントを検知する

1. メッセージを出力する Slack Channel を作成

Private Channel `test-<お名前>` を作成
![](https://github.com/sukiyaki/iw2017-st2/blob/master/docs/images/handson_sensu01.png?raw=true)

2. 検知したイベントの詳細を作成した Channel に出力する Rule (`rule1.yaml`) を作成
```rule1.yaml
---
name: "sensu-example"
pack: "sensu"
description: "An example rule for sensu event handler"
enabled: true

trigger:
    type: "sensu.event_handler"

action:
    ref: "slack.post_message"
    parameters:
        message: ">> {{trigger | to_yaml_string}}"
        channel: test-hiroyasu-ohyama
```

3. 作成した Rule (`rule1.yaml`)　を登録
```
$ st2 rule create rule1.yaml
```

#### Part2. r1<~>r2 の BGP peering session が切れたことを検知する
BGP ピアダウンを検知する Rule を作成
```
---
name: "sensu-example-only-SRX"
pack: "sensu"
description: "An example rule for sensu event handler"
enabled: true

trigger:
    type: "sensu.event_handler"

criteria:
    trigger.check.subscribers:
        type: contains
        pattern: SRX
    trigger.check.status:
        type: equals
        pattern: 2

action:
    ref: "slack.post_message"
    parameters:
        message: |
            An error was occurred
            ```
            $ {{ trigger.check.command }}
            {{ trigger.check.output }}
            timestamp: {{ trigger.timestamp }}
            ```
        channel: test-hiroyasu-ohyama
```

BGPを切ってみる

```
vagrant ssh r1
```

```
# r1
cli
show bgp summary
show route protocol bgp

configure
deactivate protocols bgp group ebgp neighbor 10.1.12.102
show | compare
commit check
commit and-quit

show bgp summary
show route protocol bgp
```

Uchiwa (Sensu Web UI)で確認

http://<マシンのIPアドレス>:3000/

StackStormで確認

https://<マシンのIPアドレス>:8443/

元に戻す

```
vagrant ssh r1
```

```
# r1
cli
configure
activate protocols bgp group ebgp neighbor 10.1.12.102
show | compare
commit check
commit and-quit

show bgp summary
show route protocol bgp
```

