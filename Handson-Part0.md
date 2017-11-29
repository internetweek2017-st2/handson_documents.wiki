# ハンズオン環境の動作確認

まずはじめに、ハンズオン環境の動作確認と、各VMへのログイン方法の確認を行います。

進める前に、以下の情報が揃っているか確認してください。

- 自身に割り当てられたインスタンスのIPアドレス
- インスタンスにログインする際に使うSSH秘密鍵
- パスワード
    - StackStorm、Sensu Dashboard(Uchiwa)のログインに必要です
    - また、後ほどst2からr1へのログインに使います

## インスタンスにログインする

- 自身のPCからSSHで割り当てられたインスタンスにログインします。
- SSHクライアントは何でも構いません。好みのものをお使いください。
- ユーザー名は stormer で全員共通です。
- SSHの秘密鍵も全員共通です。
- IPアドレスを間違えると他の人のインスタンスにログイン出来てしまうので、気をつけてください！

```
# OpenSSHの場合
ssh -o UserKnownHostsFile=/dev/null -o StrictHostKeyChecking=no <VMのIPアドレス> -i stormer.id_rsa -l stormer
```

PuTTY, TeraTermの方はスライドの方で手順を確認してください。
それ以外の方は、各自使用するソフトの手法に従ってログインしてください。


## 間違ってログインしていないかチェック

ログイン後、他の人のインスタンスに間違ってログインしていないかを確認します。
`last` コマンドを実行します。

```
last
```

コマンド実行後、次のように stormer から始まる行が1行であれば大丈夫です。

```
stormer  pts/0        XXX.XXX.XXX.XX   Fri Nov 24 22:08   still logged in
reboot   system boot  4.10.0-38-generi Fri Nov 24 22:07   still running
```

もし2行以上ある場合は、TAに申告してください！
なお自身で2セッション以上開いていた場合は2つ以上あってもおかしくありません。
最初の1セッション目にログインした直後のlastで2行以上あった場合は確実に誰かと衝突していますので、TAに申告してください！


## 各VM動作確認

自身のインスタンスにログインしたら、まずVMの動作確認をします。
Vagrantで4台のVMがインスタンスの中で動いています。

```
cd /path/to/vagrantfile # TODO: FIX THIS!!
vagrant status
```

以下のように表示されていたらOK (4台全て running になっている)

```
Current machine states:

st2                       running (virtualbox)
sensu                     running (virtualbox)
r1                        running (virtualbox)
r2                        running (virtualbox)

This environment represents multiple VMs. The VMs are all listed
above with their current state. For more information about a specific
VM, run `vagrant status NAME`.
```

続いて、4台のVMそれぞれで簡単に動作確認と環境のチェックをします。
vagrant sshで順にログインしていきますが、1VMずつ別のセッションを開いておくと後で楽です。

### VM: st2 動作確認

```
# インスタンスにログインしている状態で
cd /path/to/vagrantfile
vagrant ssh st2
```

```
# VM: st2で実施

st2 --version
# バージョンが表示される

st2ctl status
# st2の各コンポーネントの状態が表示される
# st2chatops のみ not running となっていてもOK

ip addr show
# eth1に 172.16.0.10/24 のアドレスがついている
# ※eth0はVagrantが自動的に設定するインターフェースなので気にしない

ping 172.16.0.12
# sensu VMにmgmtでpingが通ること

ping 172.16.0.101
# r1 にmgmtでpingが通ること

ping 172.16.0.102
# r2 にmgmtでpingが通ること
```

手元のPCでブラウザを開き、以下のアドレスにアクセスしてStackStormのWeb UIが見れるか確認します。

https://<自身のインスタンスのIP>:8443/

ユーザー名は `st2admin` 
パスワードはアナウンスした物を使ってください。


### VM: sensu 動作確認

```
# インスタンスにログインしている状態で
cd /path/to/vagrantfile
vagrant ssh sensu
```

```
# VM: sensuで実施

systemctl status sensu-server
# sensu-serverの状態確認
# active (running) になっていればOK

ip addr show
# eth0はVagrantが自動設定するインターフェースなので気にしない
# eth1にmgmtの 172.16.0.12/24 がついている
# eth2にr1と接続している 10.1.234.12/24 | 2001:db8:1:234::12/64 がついている

ping 10.2.0.102
ping6 2001:db8:2::102
# r2のloに対してpingが飛ぶこと

tracepath 10.2.0.102
traceroute6 2001:db8:2::102
# r1を経由していること
# 1ホップ目が 10.1.234.101 | 2001:db8:1:234::101 になっていること
```

手元でブラウザを開き、以下のアドレスにアクセスしてUchiwa (SensuのWeb UI)が見れることを確認します。

https://<自身のインスタンスのIP>:3000/

ユーザー名は `admin` 
パスワードはアナウンスした物を使ってください。



### VM: r1 動作確認

```
# インスタンスにログインしている状態で
cd /path/to/vagrantfile
vagrant ssh r1
```

```
# VM: r1で実施

cli
# vagrant sshでログイン直後はシェルモードになっている
# オペレーションモードに入るために cli と入力する

# インターフェースの状態を見る
show interface terse
show interface ge-0/0/2
show interface ge-0/0/3

# BGPの状態を見る
show bgp summary
# r2とv4/v6どちらもBGPセッションがはれていることを確認

# ルーティングテーブルを確認
show route
show route protocol bgp

# コンフィグを確認
show config

# ping
# r2のlo
ping 10.2.0.102
ping 2001:db8:2::102

# sensu
ping 10.1.234.12
ping 2001:db8:1:234::12

# その他、コンフィグの変更方法等は、後ほどハンズオンの中で都度説明します
```


### VM: r2 動作確認

```
# インスタンスにログインしている状態で
cd /path/to/vagrantfile
vagrant ssh r2
```

```
# VM: r2で実施

cli
# vagrant sshでログイン直後はシェルモードになっている
# オペレーションモードに入るために cli と入力する

# r1と同様、インターフェースやBGPの状態等を確認してください。
show interface terse
show interface ge-0/0/2
show bgp summary
show route
show route protocol bgp
show config
ping 10.1.0.101
ping 2001:db8:1::101
ping 10.1.234.12
ping 2001:db8:1:234::12
```
