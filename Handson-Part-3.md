# パート3: vSRXにコマンドを送る(Napalm)
## 設定方法
### Napalm packのインストール(@st2-node)
以下のコマンドを実行してください。

※現時点で未だPRがマージされていないため、レポジトリ指定でインストール

`$ st2 pack install https://github.com/userlocalhost/stackstorm-napalm=action/loadconfig`

<strike>`$ st2 pack install napalm`</strike>

インストールが完了したら、以下のコマンドでActionが追加されたことを確認してください。

`$st2 action list -p napalm`

以下のような出力が出れば、正常にインストールされています。

```
+-------------------------------+--------+-------------------------------+
| ref                           | pack   | description                   |
+-------------------------------+--------+-------------------------------+
| napalm.bgp_prefix_exceeded_ch | napalm | Action Chain to process a BGP |
| ain                           |        | neighbor prefix limit         |
|                               |        | exceeded event.               |
| napalm.check_consistency      | napalm | Check that the device's       |
|                               |        | configuration is consistent   |
|                               |        | with the 'golden' config in a |
|                               |        | Git repository                |
| napalm.cli                    | napalm | Run CLI commands on a device  |
|                               |        | using NAPALM.                 |
| napalm.configuration_change_w | napalm | Workflow to process a         |
| orkflow                       |        | configuration change on a     |
|                               |        | device.                       |
| napalm.get_arp_table          | napalm | Get the ARP table from a      |
|                               |        | device using NAPALM.          |
| napalm.get_bgp_config         | napalm | Get BGP configuration from a  |
|                               |        | device using NAPALM.          |
| napalm.get_bgp_neighbors      | napalm | Get the BGP neighbors from a  |
|                               |        | device using NAPALM.          |
| napalm.get_bgp_neighbors_deta | napalm | Get a detailed BGP neighbor   |
| il                            |        | from a device using NAPALM.   |
| napalm.get_config             | napalm | Get configuration from the    |
|                               |        | device using NAPALM.          |
| napalm.get_environment        | napalm | Get the environment sensor    |
|                               |        | output from a device using    |
|                               |        | NAPALM.                       |
| napalm.get_facts              | napalm | Get the various facts         |
|                               |        | (Version, Serial Number,      |
|                               |        | Vendor, Model, etc.) from a   |
|                               |        | device using NAPALM.          |
| napalm.get_firewall_policies  | napalm | Get firewall policies from a  |
|                               |        | device using NAPALM.          |
| napalm.get_interfaces         | napalm | Get interfaces from a device  |
|                               |        | using NAPALM.                 |
| napalm.get_lldp_neighbors     | napalm | Get the LLDP Neighbors from a |
|                               |        | device using NAPALM.          |
| napalm.get_log                | napalm | Get logs from devices using   |
|                               |        | NAPALM.                       |
| napalm.get_mac_address_table  | napalm | Get the MAC Address table     |
|                               |        | from a device using NAPALM.   |
| napalm.get_network_instances  | napalm | Get details of                |
|                               |        | network/routing               |
|                               |        | instances/vrfs from a network |
|                               |        | device using NAPALM.          |
| napalm.get_ntp                | napalm | Gets NTP information from a   |
|                               |        | network device using NAPALM.  |
| napalm.get_optics             | napalm | Fetches the power usage on    |
|                               |        | the various transceivers      |
|                               |        | installed on the device (in   |
|                               |        | dbm) using NAPALM.            |
| napalm.get_probes_config      | napalm | Get RPM (JunOS) or IP SLA     |
|                               |        | (IOS-XR) probe configuration  |
|                               |        | from a device using NAPALM.   |
| napalm.get_probes_results     | napalm | Get RPM (JunOS) or IP SLA     |
|                               |        | (IOS-XR) probe results from a |
|                               |        | device using NAPALM.          |
| napalm.get_route_to           | napalm | Shows an IP route on a        |
|                               |        | network device using NAPALM.  |
| napalm.get_snmp_information   | napalm | Get the SNMP information from |
|                               |        | a device using NAPALM.        |
| napalm.interface_down_workflo | napalm | Workflow to process an        |
| w                             |        | interface down event on a     |
|                               |        | device.                       |
| napalm.loadconfig             | napalm | Loads (merge) a configuration |
|                               |        | to a network device using     |
|                               |        | NAPALM.                       |
| napalm.ping                   | napalm | Run a ping from a network     |
|                               |        | device using NAPALM.          |
| napalm.traceroute             | napalm | Run a traceroute from a       |
|                               |        | network device using NAPALM.  |
+-------------------------------+--------+-------------------------------+
```
### Napalm packの設定(@st2-node)
`/opt/stackstorm/configs/napalm.yaml`を作成します。

`sudo vim /opt/stackstorm/configs/napalm.yaml`

```yaml
credentials:
  junos:
    username: st2
    password: 所定のパスワード
devices:
- credentials: junos
  driver: junos
  hostname: 172.16.0.101
  port: 22
- credentials: junos
  driver: junos
  hostname: 172.16.0.102
  port: 22
html_table_class: table
```

上記を記述し終わったら、以下のコマンドを実行してください。

`$ sudo st2ctl reload --register-configs`

### Napalm pack動作確認

以下のコマンドを実行してください。

`$ st2 run napalm.get_facts hostname='172.16.0.101'`

以下のように表示された場合、正常に動作しています。

```
vagrant@st2:~$ st2 run napalm.get_facts hostname='172.16.0.101'
....
id: 5a09a1c4bda1906b9535ec0f
status: succeeded
parameters: 
  hostname: 172.16.0.101
result: 
  exit_code: 0
  result:
    raw:
      fqdn: r1
      hostname: r1
      interface_list:
      - ge-0/0/0
      - gr-0/0/0
      - ip-0/0/0
      - lsq-0/0/0
      - lt-0/0/0
      - mt-0/0/0
      - sp-0/0/0
      - ge-0/0/1
      - ge-0/0/2
      - ge-0/0/3
      - .local.
      - dsc
      - gre
      - ipip
      - irb
      - lo0
      - lsi
      - mtun
      - pimd
      - pime
      - pp0
      - ppd0
      - ppe0
      - st0
      - tap
      - vlan
      model: FIREFLY-PERIMETER
      os_version: 12.1X47-D15.4
      serial_number: 6dae7671ee8f
      uptime: 3549
      vendor: Juniper
  stderr: ''
  stdout: ''
```

## NapalmでvSRXを操作する

`lo0`をadmin down, admin upしてみましょう。

まず現状を確認します。以下のコマンドで現在のインターフェースの状況を取得します。

`$ st2 run napalm.get_interfaces hostname='172.16.0.101' interface='lo0'`

出力された結果の中で `is_enabled: true` となっているのが確認出来ます。

では早速落とします。以下のコマンドでadmin downを実行できます。

`$ st2 run napalm.loadconfig hostname='172.16.0.101' config_text='set interfaces lo0 disable'`

きちんとdownしているか確認してみます。

`$ st2 run napalm.get_interfaces hostname='172.16.0.101' interface='lo0'`

結果の出力で `is_enabled: false` と変わっているのが確認出来ます。

今度はadmin upしてみます。

`$ st2 run napalm.loadconfig hostname='172.16.0.101' config_text='set interfaces lo0 enable'`

きちんとupしているか確認してみます。

`$ st2 run napalm.get_interfaces hostname='172.16.0.101' interface='lo0'`

`is_enabled: true` に戻ったことが確認出来ます。

## sensuアラートを検知してadmin upを自動実行する(AR)

Part2で実習したように、Ruleを作成することによってvSRXへの操作を自動実行してみましょう。

「sensuのアラートを検知したらr1のge-0/0/2をadmin upする」ように、
Ruleに↓の内容を書いていきます。

$ vim ~/handson.ge-002_up.yaml
```yaml
---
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
  ref: napalm.loadconfig
  parameters:
    hostname: '172.16.0.101'
    config_text: 'set interfaces ge-0/0/2 enable'
```

書き終わったら、以下を実行して有効化します。

`$ st2 rule create ~/handson.ge-002_up.yaml`

これで準備が整いました。
さて、それでは早速、効果を確認してみましょう。ここでは仮に「ミスオペレーションでr1のge-0/0/2をshutdownしてしまった！」というストーリーを実施して、仕掛けたARが正しく動作するかどうかを確認してみます。

早速ミスオペレーションするために、r1にログインし設定を変えます。

```
# r1で
cli
# オペレーションモードに入っておく

# 現状確認
show interface terse ge-0/0/2
show bgp summary

# それでは設定します
configure
set interfaces ge-0/0/2 disable
# ...あっ！
show | compare
commit check
commit and-quit
```

(ちなみに、もうご存じの通りst2からnapalmを使ってインターフェースをdisableすることも出来ます。)
`$ st2 run napalm.loadconfig hostname='172.16.0.101' config_text='set interface ge-0/0/2 disable'`

しばらくすると、Part2で「sensuからアラートが飛んだらslackに通知する」Ruleを有効にしているため、Slackにメッセージが通知されるはずです。

同時にadmin upが実行されて、admin upされているはずなので、確認してみましょう。

```
# r1で
cli
# オペレーションモードに入っておく
show interface terse ge-0/0/2
show bgp summary
```

(または、st2を使って情報を取得することも可能です。)
`$ st2 run napalm.get_interfaces hostname='172.16.0.101' interface='ge-0/0/2'`

ポートが上がっていたら、自動復旧(AR)成功です。

---

以上で、napalmによるvSRXの操作ハンズオンは終了です。

時間の余った方は、napalm packの他のActionを調べて実行してみてください。

+ 他のActionの調べ方: `$ st2 action list -p napalm`
+ Actionの引数などの調べ方: `$ st2 action get <action名>`

## Action実行例
BGPのピアリング状況を確認してみましょう。
`napalm.get_bgp_neighbors`というActionを実行することで、BGPの全てのピアと状態を確認することができます。

`$ st2 run napalm.get_bgp_neighbors hostname='172.16.0.101'`

```
vagrant@st2:~$ st2 run napalm.get_bgp_neighbors hostname='172.16.0.101'
...
id: 5a099f36bda1906b9535ec00
status: succeeded
parameters: 
  hostname: 172.16.0.101
result: 
  exit_code: 0
  result:
    raw:
      10.1.12.102:
        address_family:
          ipv4:
            accepted_prefixes: 1
            received_prefixes: 1
            sent_prefixes: 1
          ipv6:
            accepted_prefixes: -1
            received_prefixes: -1
            sent_prefixes: -1
        description: ''
        is_enabled: true
        is_up: true
        local_as: 65001
        remote_as: 65002
        remote_id: 10.2.0.102
        uptime: 2486
      2001:db8:1:12::102:
        address_family:
          ipv4:
            accepted_prefixes: -1
            received_prefixes: -1
            sent_prefixes: -1
          ipv6:
            accepted_prefixes: 1
            received_prefixes: 1
            sent_prefixes: 1
        description: ''
        is_enabled: true
        is_up: true
        local_as: 65001
        remote_as: 65002
        remote_id: 10.2.0.102
        uptime: 2485
  stderr: ''
  stdout: ''
```

BGPと同じように、各インターフェースポートの状態も俯瞰して確認することができます。
`napalm.get_interfaces`を実行してみましょう。

`$ st2 run napalm.get_interfaces hostname='172.16.0.101'`

各ポートに設定されたIPアドレスを表示するには、`ipaddresses=true`という引数を渡します。

`$ st2 run napalm.get_interfaces hostname='172.16.0.101' ipaddresses=true`

特定のポートの状態のみを確認したい場合は、`interface='<interface名>'`という引数を渡すことで出力が絞り込まれます。

`$ st2 run napalm.get_interfaces hostname='172.16.0.101' interface='ge-0/0/1'`

上記までの実行履歴はWebUI上から確認することができます。チェックしてみてください。
