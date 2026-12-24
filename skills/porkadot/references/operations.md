# porkadot 操作リファレンス

## 設定と対象

- `porkadot <subcommand> [options] --config <path>`。例の `./porkadot.yaml` は指定パスに替える。`--config` は必ずサブコマンドの後に置く。先頭だと Thor が既定の `all` と解釈する。
- `--node` と例のノード名には設定の `nodes` のキーを使う。IP はキーの場合だけ。事前に照合する。未知のキーは `Unknown node` と候補一覧を出し無変更で停止。全台対象になり得るのは省略時だけ。
- `install kubernetes` と `rotate-certs kubernetes` はコントロールプレーン、`etcd` と `render etcd` は etcd メンバー以外の指定で停止。前二者は指定先のローカル API（127.0.0.1:6443）を使い、省略時は bootstrap ノードで実行する。bootstrap がワーカーなら **`--node <control-plane-node>` 必須**。

## 個別 render

通常は次の4群だけを生成する。証明書を再発行する `render all`・`render certs` は使わない。

```bash
porkadot render kubelet --config ./porkadot.yaml
porkadot render etcd --config ./porkadot.yaml
porkadot render bootstrap --config ./porkadot.yaml
porkadot render kubernetes --config ./porkadot.yaml
```

既存の証明書・鍵は保持し、不足分だけ作る。`render bootstrap` 単独でも必要な鍵・証明書は揃う。

## 初期セットアップ（新規クラスター）

個別 render → 全ノードの初期設定 → containerd 設定の順で進める。

```bash
porkadot setup-node --config ./porkadot.yaml
porkadot setup-containerd --config ./porkadot.yaml
```

### setup-containerd の挙動

- assets の `kubelet-default/` または `kubelet/<node>/` 配下に `containerd/config.toml` があればそのままコピーし、SystemdCgroup は変更しない。
- 通常は `/etc/containerd/config.toml` を保持。無ければ `containerd config default` で生成し、version 行が無ければ `config.toml.porkadot-bak.<日時>` に退避して再生成・ログ出力する。版上げ後に sandbox_image 等の新しい既定値を取り込むには[障害対応](troubleshooting.md) の runc options 節にある再生成手順を使う。
- 対応する config version は containerd 1.x で 2、2.0〜2.2 で 2/3、2.3 以降の 2.x で 2/3/4。それ以外は失敗する。
- runc options に `SystemdCgroup = true` を設定。セクションなし・inline table なら作成も再起動もせず停止する（[障害対応](troubleshooting.md)「setup-containerd」）。

### install と set-config

**中断後は全台の `install kubelet` や `install all` を再実行しない。** bootstrap の kubelet が VIP に戻り完了できなくなる。bootstrap だけやり直すときは下の「bootstrap フェーズ」から個別に実行し、cleanup 成功後にその1台だけ VIP に戻す。

```bash
# 全ノードに kubelet をインストール（apiserver = VIP に設定）
porkadot install kubelet --config ./porkadot.yaml

# bootstrap フェーズ
porkadot install bootstrap node --config ./porkadot.yaml
porkadot install bootstrap kubernetes --config ./porkadot.yaml
porkadot install bootstrap cleanup --config ./porkadot.yaml

# bootstrap ノードの kubelet を VIP に戻す
porkadot install kubelet --config ./porkadot.yaml --node <bootstrap-node>

# 初期構築の最後に admin kubeconfig を VIP に切り替える（bootstrap だけの再実行なら不要）
porkadot set-config --config ./porkadot.yaml
```

---

## bootstrap フェーズの詳細

### install bootstrap node

- bootstrap ノードの kubelet 設定を上書き（apiserver を `127.0.0.1:6443` に変更）
- bootstrap 用の static pod マニフェストを配置し install.sh を実行
- `https://127.0.0.1:6443/readyz` が返るまでポーリング

### install bootstrap kubernetes

bootstrap API 経由で以下をデプロイ:
- MetalLB（VIP を有効化）
- CNI（Flannel、または `addons.enabled` で選んだ cnidaria）
- Kubernetes コントロールプレーン（kube-apiserver, controller-manager, scheduler）

### install bootstrap cleanup

static pod を消す前に、本来の control-plane に引き継げることを次の順で確かめる（5 秒間隔、上限は `--timeout`、既定 600 秒）:

1. 全マスターノードの `https://<master>:6443/readyz` が返る
2. bootstrap apiserver 経由で見た `kube-system/porkadot-kubernetes`（VIP の背後の Service）の EndpointSlice に、全マスターの kube-apiserver が `ready: true` で入っている（bootstrap apiserver の endpoint は数えない）
3. Deployment `kube-controller-manager` と `kube-scheduler` に Ready のレプリカがある

揃ったら bootstrap 用 static pod を削除し、VIP（`<vip>:6443`）の `/readyz` が返ることを確かめる。

- 上限までに揃わなければ static pod を消さずに失敗する。表示されたコマンドで何が揃っていないかを確かめ、直してから cleanup を再実行する。マスターが 1 台落ちたままの状態では cleanup は通らない
- VIP の `/readyz` だけでは確認にならない。cleanup の時点では VIP の背後に bootstrap apiserver も居るため。またマスターの `/readyz` が ok でも、kubelet が Pod の Ready を報告するまで EndpointSlice は `ready: false` のままで、その間に bootstrap を消すと kube-proxy が VIP を REJECT して全ノードが NotReady になる（デッドロックになり自力では戻らない）
- 消した直後は VIP が数秒応答しないことがある（消えた bootstrap の endpoint が EndpointSlice から外れるまで）。削除後の VIP の待ちで吸収するので、`Still waiting` が数回出ても問題ない
- 削除後に VIP が応答しなければ失敗する。`install bootstrap node` から再実行して VIP を戻し、EndpointSlice を確かめてから cleanup をやり直す

## 証明書更新

CA は2年、サーバー・クライアント証明書は1年。`render certs [all|kubernetes|etcd]` はリーフを毎回、既定では CA 証明書も再発行する。秘密鍵は再利用し、CA 鍵の変更は対象外。

**Step 1**: 証明書を再生成する

```bash
# 推奨: CA は維持し、リーフ証明書だけ更新
porkadot render certs --no-ca --config ./porkadot.yaml

# または個別に
porkadot render certs kubernetes --no-ca --config ./porkadot.yaml
porkadot render certs etcd --no-ca --config ./porkadot.yaml
```

**Step 2**: 「個別 render」の4群で依存マニフェストを再生成する。

**Step 3**: CA 更新の有無によらず、次の順で反映する。etcd と control-plane Pod が再起動する。

```bash
porkadot rotate-certs etcd --config ./porkadot.yaml
porkadot rotate-certs kubernetes --config ./porkadot.yaml --node <control-plane-node>
porkadot rotate-certs kubelet-ca --config ./porkadot.yaml
```

**Step 4**: admin kubeconfig を更新する場合のみ実行する

```bash
porkadot set-config --config ./porkadot.yaml
```

API サーバーの TLS 期限切れで通常 API が使えないときは [障害対応](troubleshooting.md) の証明書復旧手順へ。

## バージョンアップ（k8s バージョン更新）

マイナー版を1つ上げるごとに、新版の「個別 render」（生成済みなら不要）から始める。
kubelet を kube-apiserver より先に上げない。kube-proxy は kubelet と前後3マイナーまで差があってよい。

**Step 1**: etcd のバックアップを取る

```bash
porkadot etcd backup --config ./porkadot.yaml
```

**Step 2**: コントロールプレーン（kube-apiserver・kube-controller-manager・kube-scheduler・kube-proxy・アドオン）を更新

```bash
porkadot install kubernetes --config ./porkadot.yaml --node <control-plane-node>
```

`install kubernetes` は kube-apiserver を先に適用し、DaemonSet の rollout が終わってから残りを適用する。
rollout が `--apiserver-timeout`（既定 600 秒）までに終わらないと、残りを適用せずに止まる。
kube-apiserver の Pod を確かめ、直してからもう一度流す。

**Step 3**: rollout 完了確認

```bash
kubectl rollout status daemonset/kube-apiserver -n kube-system
kubectl rollout status deployment/kube-controller-manager -n kube-system
kubectl rollout status deployment/kube-scheduler -n kube-system
kubectl rollout status daemonset/kube-proxy -n kube-system
kubectl version
```

**Step 4**: コントロールプレーンの kubelet を1台ずつ更新。etcd の static Pod マニフェストも置き換わり、版が変わればそのノードの etcd が再起動する。

```bash
porkadot install kubelet --config ./porkadot.yaml --node <control-plane-node>
```

1 台ごとに、Node が Ready で新しい版になったことと、etcd が全メンバー healthy であることを確かめてから次のノードに進む。
etcd はコントロールプレーンのノード上で確かめる（`/etc/etcd/etcd.env` に接続情報がある）。

```bash
kubectl get nodes -o wide
ssh <user>@<control-plane-ip> 'sudo bash -c ". /etc/etcd/etcd.env && /opt/bin/etcdctl endpoint health --cluster"'
ssh <user>@<control-plane-ip> 'sudo bash -c ". /etc/etcd/etcd.env && /opt/bin/etcdctl endpoint status --cluster -w table"'
```

**Step 5**: ワーカーノードの kubelet を 1 台ずつ更新

```bash
porkadot install kubelet --config ./porkadot.yaml --node <worker>
kubectl get nodes -o wide
```

Step 4・5 の `install kubelet` は、kubectl・kubelet・etcdctl・etcdutl・crictl の `/opt/bin/<名前>` を設定の版に張り替える。
ノードに残っている版はダウンロードせずに使うので、版を戻すときも上げ直すときも `--force` は要らない。
K8s の版を変えずに etcd・crictl・CNI plugins の版だけを変えた場合も追従する。
標準の CNI plugins（`bridge`・`host-local`・`portmap`・`loopback` など）を `/opt/cni/bin` に置くのは `install kubelet` だけ。
CNI plugins を上げるときは `kubernetes.networking.cni_version` を変えて `install kubelet` する。
`--force` はすべてをダウンロードし直したいとき（バイナリが壊れている疑いがあるときなど）に使う。

`install kubelet` は iscsid を再起動しない（`initiatorname.iscsi` の中身が変わったときだけ再起動する）。入っている open-iscsi などのパッケージも上げない。
Longhorn v1.11.3・v1.12.1 より前のノードで iscsid を再起動する（open-iscsi の更新、手での `systemctl restart iscsid` など）ときは、
先に drain し、`sudo iscsiadm -m session` に残った Longhorn のセッション（`iqn.2019-10.io.longhorn:`）を logout してから再起動する。
残った場合は [障害対応](troubleshooting.md)「drain の後に古い iSCSI セッションが残り…」を参照。

**Step 6**: 削除されたワーカーノードがある場合（porkadot.yaml から削除済み）

```bash
kubectl get nodes
kubectl delete node <node-name>
```

## install kubernetes の注意点

対象は `[all|apiserver|controller-manager|scheduler|proxy]`。

### prune と Namespace

`install kubernetes` は `kubectl apply --prune -l kubernetes.unstable.cloud/installed-by=porkadot` で適用するので、
`addons.enabled` から外したアドオンのリソースは削除される。ただし **Namespace は prune しない**
（中身ごと消える危険な操作で、`kube-system` のように共有される Namespace もあるため）。
アドオンを無効にしても、そのアドオンの Namespace（例: `metallb-system`、`kubelet-serving-cert-approver`）は残る。
不要なら中身が空であることを確かめてから手で消す。

```bash
kubectl get all,configmap,secret,serviceaccount -n metallb-system
kubectl delete namespace metallb-system
```

---

## secret の扱いと sops による暗号化

証明書・秘密鍵・kubeconfig・secret マニフェスト・`install.secrets.sh` は、通常の asset と同じ `assets/<group>/` に出力される（モード 0600）。

- `porkadot.yaml` に `local.sops.enabled: true` を設定すると、これらは sops の binary 形式で暗号化される。ファイル名は変わらず、中身が `data` と `sops` を持つ JSON になる。
- 鍵は `porkadot.yaml` と同じディレクトリ（または `local.sops.config`）の `.sops.yaml` の `creation_rules` で決まる。`path_regex` は `assets/.*` のように `.sops.yaml` からの相対パスで書く。
- render・install・rotate-certs・set-config を実行する環境では、sops が復号できるよう鍵（age なら `SOPS_AGE_KEY_FILE` など）を用意する。
- install 時はメモリ上で復号して upload するので、ノードには平文が届く。ローカルに平文は書かれない。

### secret を手で復号・編集するとき

secret は拡張子に関係なく binary 形式で暗号化されているので、sops に形式を明示する。

```bash
# 復号（標準出力は平文。画面やログに出さず利用先に渡す）
sops decrypt --input-type json --output-type binary assets/kubernetes/kubeconfig.yaml | kubectl --kubeconfig=/dev/stdin config current-context

# 編集（binary 形式のまま暗号化し直される）
sops edit --input-type binary --output-type binary assets/kubernetes/kubeconfig.yaml
```

拡張子が `.yaml` のファイル（`kubeconfig.yaml`、`*.secrets.yaml`）は、sops が拡張子から YAML 形式とみなす。

- `sops -d <file>` だけでは、中身全体が 1 つの文字列として `data: |+` で包まれた YAML が出力される。そのまま kubectl などに渡せない。
- `sops edit <file>` だけでは、エディタに `data: |+` で包まれた文字列が開き、保存すると YAML 形式で暗号化し直される。中身も JSON ではなくなる。
  porkadot はこの形式も復号できるが、`data:` で包まれた YAML が平文として扱われ、ノードに届く内容が壊れる。

`.crt` / `.key` / `.sh` などは sops が binary 形式とみなすので、オプションなしでも正しく復号・編集できる。

### 旧レイアウト（`assets/secrets/`）からの移行

`migrate-secrets` は旧ツリーを `assets/<group>/` へ移し、sops 有効時は暗号化する。
`assets/secrets/` が残っていると、render / install / rotate-certs / set-config / setup-node / setup-containerd は
`Legacy secrets layout found` で止まる。etcd サブコマンドは止まらない。

```bash
# sops を使う場合は先に local.sops.enabled と .sops.yaml を用意する
porkadot migrate-secrets --config ./porkadot.yaml

# 続けて「個別 render」の4群で移行後のスクリプトを再生成。CA を作り直さないよう render certs は実行しない。
```

移動先に内容の異なるファイルがあると、何も変更せずにエラーで止まる。どちらが正しいかを確認してから片方を退避して再実行する。

---

## etcd の backup・restore と etcdctl

```bash
# ./backup/etcd-<日時>.db に取る（モード 0600。Secret を含むので扱いに注意）
porkadot etcd backup --config ./porkadot.yaml

# メンバーを指定する場合は porkadot.yaml の nodes のキーを渡す
porkadot etcd backup --node <node> --config ./porkadot.yaml
```

- `/etc/etcd/pki` の証明書と鍵は root:root 0600。etcdctl は root で動かす（porkadot の `etcd backup` / `rotate-certs etcd` は自動で root で流す）。
- 古いノードの 0644 は `install kubelet` で 0600 にそろう。

### restore

事前に各対象で porkadot 0.34 以降の `install kubelet` を一度流し、`/opt/bin/etcdutl` を置く。

`porkadot etcd restore` は `--path`（既定 `./backup`）内の `etcd-*.db` を名前順で最後の1件から復元する。対象が意図した snapshot か実行前に確認する。

復元の順序（待ちは `--timeout`、既定600秒。超過時は確認コマンドを出して停止）:

1. etcd 3.5.10 以降（版不明のタグも同扱い）で幅を指定しない場合、稼働中の etcd から現在の revision を読み、幅を max(10億, 現在 − snapshot の revision + 10億) とする。値と幅はログに出る。
   どのメンバーからも revision を読めなければ停止処理前にエラー。`etcdutl snapshot status <file> -w json` で snapshot の revision を調べ、**クライアントが見た最大 revision − snapshot の revision より大きい**幅を `--bump-revision <幅>` で渡す。迷ったら10億単位で余裕を持たせる（revision は int64）。
2. etcd を止め、`etcdutl snapshot restore --bump-revision <幅> --mark-compacted` で戻す（3.5.10 未満では両オプションなし）。
3. etcd 起動後、全メンバー healthy を待つ。古い watch cache を残さないよう全 master の kube-apiserver を1台ずつ、次に kube-controller-manager、kube-scheduler を crictl で止め、kubelet に再起動させる。kubelet 自体は再起動しない。

### etcdctl

ノードで手で etcdctl を使うときは、`/etc/etcd/etcd.env` を読み込んでフラグを付けない。

```bash
ssh <node> "sudo bash -c '. /etc/etcd/etcd.env && /opt/bin/etcdctl member list -w table'"
```

`etcd.env` は `ETCDCTL_CACERT` / `ETCDCTL_CERT` / `ETCDCTL_KEY` / `ETCDCTL_ENDPOINTS` を export する。
読み込んだうえで `--endpoints` などを付けると、etcdctl（3.5 以降）は
`conflicting environment variable "ETCDCTL_ENDPOINTS" is shadowed by corresponding command-line flag` で止まる。
別のエンドポイントを使うときは `unset ETCDCTL_ENDPOINTS` してから `--endpoints` を渡す。

---

## アセット回帰確認（render 後の差分チェック）

```bash
# 現在の assets を退避
tmp_before=$(mktemp -d /tmp/porkadot-assets-before.XXXXXX)
cp -a assets "$tmp_before/assets"

# 上記「個別 render」の4コマンドをここで実行

# 差分確認
diff -rq "$tmp_before/assets" assets
```

secret 以外は対象ファイルごとに `diff -u` で内容を確認する。secret の平文は表示しない。sops 有効時は暗号文の比較になるが、内容が変わらない secret は書き換えられない。
