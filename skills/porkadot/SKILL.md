---
name: porkadot
description: |
  porkadot による Kubernetes（k8s）クラスタの構築・管理・障害対応。render、setup-node、install、bootstrap、MetalLB、ノードの操作や「起動しない」「どうすれば？」などの相談にも使う。
---

# porkadot クラスター管理

1. ユーザー指定の設定ファイル（既定 `./porkadot.yaml`）がなければ止めてパスを聞く。対象ノードの状態と障害パターンを調べる。
2. 対象と実行コマンドを順に示し、承認を得てから進める。**破壊的操作（install、cleanup、setup-node、setup-containerd、rotate-certs など）は必ず実行前に確認する。** 調査・render・状態確認は確認不要。
3. 各ステップの結果を確認・報告し、問題は随時伝える。最後に最終状態を確認して報告する。

## 手順の選び方

- [操作](references/operations.md)：設定・ノード指定、初期構築、bootstrap の中断・再開、版上げ、証明書更新、secret 移行・sops、etcd のバックアップと復元。通常の生成は「個別 render」に従う。
- [障害対応](references/troubleshooting.md)：全停止後の MetalLB・VIP 不通、bootstrap 停滞、API 証明書失効、NotReady、kube-proxy、Longhorn、SSH、containerd、secret のエラー。
