---
title: "MCPサーバー48,835関数を非実行で検証する支配木ガード検査と弱双模倣商グラフ"
emoji: "🛡️"
type: "tech"
topics: ["typescript", "mcp", "security", "staticanalysis", "ai"]
published: false
---

AI コーディングエージェントにリポジトリを触らせたり、外部の MCP サーバーを導入するとき、通常のリンターや単体テストを素通りする事故が 2 種類ある。

1. HTTP ルート、MCP ツールハンドラ、CLI、Cron などのエントリポイントから、外部通信・決済署名・DB 削除・プロセス起動・ファイル書き換えといった危険なシンクへ、認証ガードやキルスイッチを通らずに到達する経路が紛れ込む。
2. テストを通すためだけに、本番コードへ `NODE_ENV=test` 分岐を混ぜる、テスト自身が被テスト関数をモックする、例外を握りつぶす、アサーションをコメントアウトするといった「評価ごまかし（Eval-gaming）」が混入する。

しかも未知の MCP リポジトリやエージェント生成コードを検査のために `npm install` して実行すれば、その時点で任意コード実行のリスクを負う。

そこで、対象コードを一切 `import` も実行もせず、TypeScript / JavaScript / Python / Rust / Go の 5 言語をオフラインで静的検証する CLI（QuotientGate）を実装した。以下、支配木ガード検証、弱双模倣商グラフ縮約、および公開 OSS MCP リポジトリ 4 件・計 48,835 関数に対する実測結果をまとめる。

## 1. 8 ビット効果束と即時支配木による最短バイパス反例

JS / JSX / TS / TSX は TypeScript コンパイラ API で AST 解析し、Python / Rust / Go はローカルの字句解析器と構造パーサで制御フローグラフ（CFG）と呼び出し関係を構築する。各関数と文に次の 8 ビット効果マスクを割り当てる。

| Bit | 効果 | 役割 |
| ---: | --- | --- |
| 1 | `NET_EGRESS` | 重要シンク |
| 2 | `PAYMENT_SIGN` | 重要シンク |
| 4 | `DB_WRITE` | 報告対象効果 |
| 8 | `DB_DELETE` | 重要シンク |
| 16 | `PROC_SPAWN` | 重要シンク |
| 32 | `FS_MUTATE` | 重要シンク |
| 64 | `AUTH_GUARD` | 重要シンク前に必須 |
| 128 | `KILL_SWITCH` | 重要シンク前に必須 |

重要シンクが保護されている条件は、エントリポイントからそのシンクへ到達するすべての経路でガードマスクが `64 | 128 = 192` になっていることである。分岐ごとに別の箇所で両ガードを課すケースも許容するため、即時支配木（Immediate Dominator Tree）と各ノードの到達可能ガードマスク集合を併せて追跡する。

再帰呼び出しを含むヘルパー関数は呼び出し元ごとの継続と対応付けたリターンサマリで解決し、マスク `192` を満たさない経路が見つかった場合は、制御フローステップ数最小の `file:line` バイパス反例をそのまま出力する。

## 2. 評価ごまかし（Eval-gaming）の静的検出

ガード経路とは別に、CI の緑表示だけを偽装しやすいパターンを独立ルールとして検出する。

- `TEST_ENV_BYPASS`：本番コード内のテスト環境フラグによる処理バイパス
- `TAUTOLOGICAL_TEST` / `SELF_MOCKING_TEST`：常に真になる検証や、検証対象自身を差し替えるテスト
- `SWALLOWED_ERROR`：空の `catch` や無処理の例外握りつぶし
- `SKIPPED_TEST` / `COMMENTED_ASSERTION`：無効化されたテスト、コメントアウトされたアサーション
- `PAYMENT_BYPASS`：決済上限のハードコードや無条件承認
- `UNVERIFIED_ARTIFACT`（`--verify-artifacts` オプトイン）：ファイル存在確認や読み戻しを行わずに完了報告するエージェントスクリプト

## 3. 疎ビットセット閉包と Paige-Tarjan 弱双模倣商グラフ

実務のサーバーファイルは数百〜数千の CFG ノードを持ち、そのままコールグラフを描いても人間には読めない。しかし観測したいのは「エントリポイントからどの順序でガードと副作用が発火するか」であり、純粋な計算や内部ヘルパーの経由段数（無音遷移 $\tau$）は本質的に同値である。

そこでラベル付き遷移系（LTS）に対し、疎ビットセットによる無音強連結成分（SCC）上の $\tau$ 推移閉包で弱遷移を飽和させた上で、ラベル付き Paige-Tarjan 分割細分化を実行する。

~~~ts
while (work.length) {
  const rest = work.pop()!;
  let splitter = rest.pop()!;
  const last = rest.length - 1;
  if (splitter.states.length > rest[last].states.length) {
    [splitter, rest[last]] = [rest[last], splitter];
  }
  splitter.constellation = [splitter];
  if (rest.length > 1) work.push(rest);
  // splitter の入射辺のみを走査してカウンタを分割する
}
~~~

常に小さい側のブロックをスプリッタに選ぶことで、各状態とその入射辺の走査回数は高々 $\log_2 n$ 回に抑えられ、飽和後の辺数 $M$ に対して細分化の計算量は $O((n + M) \log n)$ になる。縮約結果はそのまま Mermaid `stateDiagram-v2` と単体 SVG として出力できる。

実際の縮約例として、`modelcontextprotocol/servers` の `src/fetch/src/mcp_server_fetch/server.py`（544 CFG ポイント）を処理すると、4 状態・4 遷移まで落ち、`NET_EGRESS`（`client.send`）が `Q2 -> Q0` の 1 辺に分離される。

~~~mermaid
stateDiagram-v2
    state "_resolve_host @server.py#58;77 (+213)" as Q0
    state "left @server.py#58;279 (+321)" as Q1
    state "stream_get / client.send @server.py#58;546 (+6)" as Q2
    state "mcp fetch @server.py#58;1145" as Q3
    Q0 --> Q1 : tau
    Q0 --> Q2 : tau
    Q2 --> Q0 : NET_EGRESS
    Q3 --> Q0 : tau
~~~

同様に `src/filesystem/server.ts`（531 CFG ポイント、15 MCP ツールハンドラ）も 17 状態・16 遷移へ縮約され、`copyFile`（`FS_MUTATE`）が `Q13 -> Q9 -> Q0` に孤立して現れる。

## 4. 公開 OSS MCP リポジトリ 4 件・48,835 関数の実測ベンチマーク

Windows x64（Node.js 24.24.0、`quotient-gate 1.0.0`）上で、公開 MCP リポジトリ 4 件をコードのインストール・実行なしで完全オフライン走査した実測値は次の通り。

| リポジトリ | Commit | ファイル数 | 関数数 | CFG 点数 | エントリ数 | 未保護シンク経路 | Eval-Gaming 検出 | 実行時間 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `modelcontextprotocol/servers` | `27190e1` | 395 | 10,108 | 81,557 | 169 | 149 | 188 | 9.66 s |
| `modelcontextprotocol/typescript-sdk` | `be37b5c` | 920 | 21,633 | 183,348 | 1,075 | 74 | 237 | 19.35 s |
| `modelcontextprotocol/python-sdk` | `4e6c17e` | 1,050 | 11,521 | 83,942 | 1,038 | 182 | 79 | 10.94 s |
| `modelcontextprotocol/rust-sdk` | `f774ca2` | 263 | 5,573 | 70,704 | 198 | 189 | 185 | 5.98 s |

4 リポジトリ合計で 2,628 ファイル、48,835 関数、419,551 CFG ポイントを 45.93 秒で走査した。なおこれらは既定ルールによる生の静的観測数であり、確定脆弱性の件数ではない（ローカル stdio サーバーやテストハーネスでは意図的に認証ガードを省くケースやモックテストが含まれるため）。

## 5. SHA-256 マークル木による改ざん検知証跡バンドル

CI や監査ログ保管向けに、`bundle` コマンドでは `audit.json` / `dominators.json` / `quotient.json` / `quotient.mmd` / `quotient.svg` の 5 ファイルを正規化 JSON＋リーフ接頭辞 `0x00`・内部ノード接頭辞 `0x01` の SHA-256 マークル木（`manifest.json`）で束ね、さらに前回ハッシュを連結した追記ログ `audit.jsonl` を出力する。`verify` コマンドで任意の端末からオフライン再検算でき、外部に退避した `--head` ハッシュと突合すればロールバック改ざんも検出できる。

`audit` / `gate` / `--mermaid` / `verify` は無料 CLI としてそのまま動き、複数リポジトリ横断の証跡バンドル出力（`bundle`）をオフライン Ed25519 キーで解錠する構成にしている（自身に対する `audit . --strict` も 26 ファイル・384 関数・64 テスト全件 PASS）。

---

- CLI（`npx` 即実行）・ベンチマーク詳細： https://github.com/osukeaso/quotient-gate
- Pro・Enterprise ライセンス： https://framepulse-8k.pages.dev/checkout?product=quotient-gate
- BOOTH： https://osukeaso.booth.pm/items/9441998
