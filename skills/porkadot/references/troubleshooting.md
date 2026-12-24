# porkadot トラブルシューティング

設定パスとノード指定は [操作](operations.md)「設定と対象」に従う。VIP の疎通確認は `curl -k https://<vip>:6443/healthz`。bootstrap kubeconfig は 127.0.0.1:6443 向けで bootstrap ノード上でのみ使える。

## クラスター再起動後に MetalLB が起動しない

全停止後、VIP が戻らず一部ノードが NotReady のままなら、MetalLB controller が bootstrap 以外に配置され、VIP がないとそのノードも起動を進められない可能性がある。

**Step 1**: bootstrap ノードに apiserver・controller-manager・scheduler の static Pod を起動し、既存の etcd に接続する。

```bash
porkadot install bootstrap node --config ./porkadot.yaml
```

**Step 2**: bootstrap ノードから MetalLB controller Pod を削除する

```bash
ssh ubuntu@<bootstrap-node-ip> \
  "/opt/bin/kubectl --kubeconfig /etc/kubernetes/bootstrap/kubeconfig-bootstrap.yaml \
   -n metallb-system delete pod -l component=controller"
```

**Step 3**: bootstrap ノードへの controller 再配置と VIP の有効化を確認する。

**Step 4**: 他のノードが順次 Ready になったら、VIP の背後の EndpointSlice に全マスターの apiserver が ready で入っていることを確かめる

```bash
ssh ubuntu@<bootstrap-node-ip> \
  "/opt/bin/kubectl --kubeconfig /etc/kubernetes/bootstrap/kubeconfig-bootstrap.yaml \
   -n kube-system get endpointslices -l kubernetes.io/service-name=porkadot-kubernetes \
   -o jsonpath='{range .items[*].endpoints[*]}{.nodeName}{\"\t\"}{.targetRef.name}{\"\t\"}{.conditions.ready}{\"\n\"}{end}'"
```

全マスターの `kube-apiserver-*` が `true` になるまで待つ（`bootstrap-kube-apiserver-*` は除外）。削除条件・期限は [操作](operations.md)「install bootstrap cleanup」を参照。

**Step 5**: cleanup し、成功後だけ bootstrap の kubelet を VIP に戻す。

```bash
porkadot install bootstrap cleanup --config ./porkadot.yaml
porkadot install kubelet --config ./porkadot.yaml --node <bootstrap-node>
```

cleanup が「Bootstrap static Pods were not removed」で止まったら、表示された項目（どのマスターの
endpoint が ready でないかなど）を直してから再実行する。「Bootstrap static Pods were already removed」で
止まったら（削除後に VIP が応答しない）、Step 1 からやり直す。

---

## bootstrap が完了しない・途中で kubelet が VIP に戻った

`install bootstrap kubernetes` のタイムアウトや VIP 不通なら、static Pod、MetalLB、CNI（Flannel / cnidaria）、etcd の健康状態を確認する。

```bash
ssh ubuntu@<bootstrap-node-ip> \
  "/opt/bin/kubectl --kubeconfig /etc/kubernetes/bootstrap/kubeconfig-bootstrap.yaml get pods -A"
ssh ubuntu@<bootstrap-node-ip> \
  "/opt/bin/kubectl --kubeconfig /etc/kubernetes/bootstrap/kubeconfig-bootstrap.yaml \
   -n kube-system get pods -l component=etcd"
```

途中で全台に `install kubelet` を再実行し、bootstrap の kubelet が 127.0.0.1:6443 でなく VIP を向いていれば、`porkadot install bootstrap node --config ./porkadot.yaml` で戻す。[操作](operations.md)「install と set-config」の bootstrap フェーズを続ける。

## API サーバー証明書が期限切れでクラスターに接続できない

`kubectl get nodes` が `x509: certificate has expired or not yet valid` で失敗し、VIP に届いても TLS エラーになる場合、API サーバー証明書の期限を確認する。

**Step 1**: 期限切れなら既存 CA で再発行し、依存マニフェストを再生成する。

```bash
porkadot render certs kubernetes --no-ca --config ./porkadot.yaml
porkadot render kubelet --config ./porkadot.yaml
porkadot render bootstrap --config ./porkadot.yaml
porkadot render kubernetes --config ./porkadot.yaml
```

**Step 2**: 通常 API が使えれば次を実行して Step 5 の kubeconfig 確認へ。使えなければ Step 3 へ。

```bash
porkadot rotate-certs kubernetes --config ./porkadot.yaml --node <control-plane-node>
```

**Step 3**: 通常APIが使えない場合は bootstrap 経由で DaemonSet を更新する

```bash
porkadot install bootstrap node --config ./porkadot.yaml
porkadot install bootstrap kubernetes --config ./porkadot.yaml
```

**Step 4**: 古い kube-apiserver Pod を bootstrap kubeconfig を使って手動削除する

```bash
# bootstrap ノード上で実行
ssh <user>@<bootstrap-node-ip> \
  "/opt/bin/kubectl --kubeconfig /etc/kubernetes/bootstrap/kubeconfig-bootstrap.yaml \
   -n kube-system get pod | grep kube-apiserver"

ssh <user>@<bootstrap-node-ip> \
  "/opt/bin/kubectl --kubeconfig /etc/kubernetes/bootstrap/kubeconfig-bootstrap.yaml \
   -n kube-system delete pod <old-kube-apiserver-pod-name>"
```

Pod を削除すると kubelet が新しい DaemonSet spec から Pod を再生成し、新しい証明書が読み込まれる。

**Step 5**: cleanup と必要な kubeconfig 更新を実行する

bootstrap 経由の場合だけ、新証明書での再生成と「クラスター再起動後に MetalLB が起動しない」Step 4 の EndpointSlice を確認し、同 Step 5 で cleanup・kubelet 復旧を行う。

admin kubeconfig を更新するとき、または復旧後も 127.0.0.1:6443 向きなら `porkadot set-config --config ./porkadot.yaml` で VIP に切り替える。

---

## kube-proxy が "too many open files" で CrashLoopBackOff

ログに `too many open files` / `failed to create inotify instance` があり ClusterIP が不通なら、対象ノードの `fs.inotify.max_user_instances`（既定128）を増やす。

```bash
# 即時反映
ssh <user>@<node-ip> "sudo sysctl -w fs.inotify.max_user_instances=8192"

# 永続化
ssh <user>@<node-ip> "echo 'fs.inotify.max_user_instances = 8192' | sudo tee /etc/sysctl.d/99-inotify.conf"
```

設定後、kube-proxy Pod を削除して再起動させる。kube-proxy が回復すれば、
そのノードでの Service IP 経由通信（kube-state-metrics 等）も自動回復する。

---

## Longhorn VolumeAttachment がスタックして Pod が ContainerCreating のまま

長時間停止後、`kubectl describe pod` の Events に `FailedAttachVolume: DeadlineExceeded` があれば再アタッチを妨げる古い VolumeAttachment を探す。

```bash
kubectl get volumeattachment
# ATTACHED=false かつ長時間経過しているものを特定
kubectl describe volumeattachment <name>
# AttachError に DeadlineExceeded が含まれていれば該当
```

### 対処

実行前に Longhorn の manager/engine DaemonSet が全ノードで Running か確認する。

```bash
kubectl delete volumeattachment <stuck-attachment-name>
```

削除後、新しい VolumeAttachment と再アタッチを確認する。

---

## drain の後に古い iSCSI セッションが残り、同じボリュームのアタッチが失敗する

### 症状

- drain したノードの `sudo iscsiadm -m session` に、もう居ない instance-manager の IP への Longhorn のセッション（`iqn.2019-10.io.longhorn:`）が残る
- そのノードに同じボリュームがアタッチされると、エンジンが `Failed to init frontend ... failed to logout target` で落ち、ボリュームが faulted になって Pod が作り直され続ける
- iscsid のログに `session N cannot be terminted because it's trying to reconnect`、logout が `32 - target likely not connected`

### 原因

Longhorn v1.11.3・v1.12.1 より前はエンジン起動時の iscsid の PID を使う。アタッチ中の iscsid 再起動（porkadot 0.31 までは install kubelet のたび）で detach 時にセッションが残り、再度の再起動で logout できなくなる。

### 対処

iscsid を再起動する前（drain の後、そのノードに Longhorn のボリュームがアタッチされていない状態）なら、ノードの上で logout すれば消える。

```bash
sudo iscsiadm -m session
# 残っている Longhorn のセッションごとに
sudo iscsiadm -m session -r <sid> -u
sudo iscsiadm -m node -T <iqn> -p <古い IP>:3260 -o delete
sudo iscsiadm -m session   # iscsiadm: No active sessions.
```

logout が `32` で失敗する（iscsid を再起動した後）なら、drain したまま、残ったセッションの node の記録の
`node.session.reopen_max` を 1 にして iscsid を再起動し、iscsid に諦めさせる（1 本 16 秒ほど）。
ノードの再起動でも消える。

```bash
sudo iscsiadm -m node -T <iqn> -p <古い IP>:3260 -o update -n node.session.reopen_max -v 1
sudo systemctl restart iscsid.service
sudo iscsiadm -m session   # Longhorn のセッションが消えるまで待つ
sudo iscsiadm -m node -p <古い IP>:3260 -o delete
```

---

## porkadot 実行時に SSH 接続が fingerprint mismatch で失敗する

`Host key of <user>@<node>:22 does not match known_hosts` なら鍵の変更を調べる。現在の net-ssh は hashed 行や同一ホストの複数鍵にも対応。porkadot 0.30.0 以前は hashed 行の先頭一致しか見ず、正しい鍵でも失敗することがある。

```bash
# 登録されている鍵とノードが出す鍵を比べる
ssh-keygen -F <node-ip>
ssh-keyscan <node-ip>

# ホスト鍵が変わったと確かめてから、古いエントリを削除して入り直す
ssh-keygen -R <node-ip>
ssh <user>@<node-ip> true
```

---

## porkadot 実行時に SSH の認証で失敗する

### 症状

- `ssh` では入れるのに、porkadot は `SSH authentication failed for <user>@<node>:22 (...)` で止まる

### 原因と対処

porkadot はメッセージに、ssh-agent の状態、使う鍵、net-ssh が読めなかった鍵ファイルを出す。

- `ssh-agent: SSH_AUTH_SOCK is not set` / `not available` — ssh-agent が使えない（サンドボックスがソケットを塞いでいる場合など）。
  鍵ファイルを直接読むので、その鍵がノードに登録されていれば入れる
- `keys: ...` — `connection.keys` を書くと、その鍵ファイルしか読まない。ノードに登録されている鍵を足すか、`keys` を外して `~/.ssh/config` の `IdentityFile` と既定の鍵ファイル（`~/.ssh/id_ed25519` など）に任せる
- `net-ssh: could not load private key file ...` — その鍵ファイルを読めなかった。パスフレーズ付きの鍵は ssh-agent に載せて使う

---

## ノードが NotReady のまま

### 確認コマンド

```bash
# ノードの kubelet 状態確認
ssh <user>@<node-ip> "systemctl status kubelet"
ssh <user>@<node-ip> "journalctl -u kubelet --since '5 minutes ago'"

# bootstrap ノードから全ノード確認
ssh ubuntu@<bootstrap-node-ip> \
  "/opt/bin/kubectl --kubeconfig /etc/kubernetes/bootstrap/kubeconfig-bootstrap.yaml get nodes"
```

### よくある原因

- containerd が起動していない → `systemctl status containerd` で確認
- ノードが cgroup v1 で起動している → Kubernetes 1.35 以降の kubelet は cgroup v1 では起動しない（`failCgroupV1` の既定値が `true`）。`stat -fc %T /sys/fs/cgroup` が `cgroup2fs` でなければ、カーネルの起動オプション（`systemd.unified_cgroup_hierarchy=0` など）を外して cgroup v2 で起動し直す
- containerd と kubelet の cgroup driver が食い違っている（kubelet は `systemd`）→ `containerd config dump | grep SystemdCgroup` で runc の値が `true` か確認する。`false` なら `setup-containerd` をやり直す（→「setup-containerd が runc options セクションが無いと言って止まる」）
- kubelet の設定に誤りがある（apiserver 向き先）
- CNI（Flannel または cnidaria）が起動していない

## setup-containerd が runc options セクションが無いと言って止まる

kubelet と cgroup driver を揃えるため、次のセクションが無ければ `is not found in /etc/containerd/config.toml` で再起動せず停止する。

- config version 2: `[plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc.options]`
- config version 3 / 4: `[plugins.'io.containerd.cri.v1.runtime'.containerd.runtimes.runc.options]`

runc の options を inline table（`[...runtimes.runc]` の下の `options = { SystemdCgroup = false }`）で書いている場合も、セクションが無い扱いになる。`setup-containerd` は inline table を書き換えない。セクションのヘッダ行の末尾にコメントがあるだけなら止まらない。

### 対処

次のどちらかを行い、`setup-containerd` を再実行する。

- `/etc/containerd/config.toml` に、エラーに出たセクションを `SystemdCgroup = true` 付きで足す。inline table で書いている場合は、そのセクションの形に書き直す。
- `/etc/containerd/config.toml` を退避（例: `config.toml.porkadot-bak`）して消す。`setup-containerd` が `containerd config default` で作り直す。退避した config に独自の設定（registry mirror、NVIDIA の runtime など）があれば、作り直した config に戻す。

---

## setup-containerd が config version 4 に対応していないと言って止まる

config version 4 を残して containerd を 2.3 未満に戻すと起動できず、setup は変更・再起動せず停止する。2.3 以降に上げて再実行するか、上記の退避・削除と再生成で現行版に合わせ、独自設定を戻す。

## `Legacy secrets layout found` で render / install が止まる

secret の欠落や CA 再生成を防ぐため旧ツリーがあると停止する。[操作](operations.md)「旧レイアウトからの移行」に従う。

## sops の暗号化・復号に失敗する

### 症状

- `sops encrypt failed for ...` または `sops decrypt failed for ...` で render / install / set-config が止まる
- `sops command not found: sops`

### 確認ポイント

- `sops` がインストールされ PATH にあるか
- `porkadot.yaml` と同じディレクトリ（または `local.sops.config`）に `.sops.yaml` があり、`creation_rules` の `path_regex` が `assets/...` に一致するか（encrypt 失敗時）
- 復号用の鍵が使えるか（age なら `SOPS_AGE_KEY_FILE` か `~/.config/sops/age/keys.txt`）（decrypt 失敗時）
- `local.sops.enabled: false` でも、暗号化済みのファイルを読むときは復号が必要になる
