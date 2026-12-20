---
title: "8000HzマウスのUSBパケット結合を2成分EMとアラン偏差で分離する"
emoji: "📡"
type: "tech"
topics: ["rust", "windows", "usb", "dsp", "performance"]
published: true
---

8000 Hz 対応のゲーミングマウスは公称 $125\ \mu\text{s}$ 間隔で HID レポートを送る。しかし USB ハブ、チップセット経由の xHCI コントローラ、あるいは Windows の割り込み・スケジューリングの都合で、2 パケットがまとめて配送される現象が珍しくない。

たとえば連続するレポート間隔が $15\ \mu\text{s}$ と $235\ \mu\text{s}$ を交互に繰り返す場合、2 パケット合計で $250\ \mu\text{s}$ になるため、単純に「1 秒間のイベント数」を数えるだけの一般的なポーリングレート計測器は平均 $8000\ \text{Hz}$ と表示する。実際の独立した更新頻度は $4000\ \text{Hz}$ であり、残りの半数は時間分解能に寄与していない。

この問題を、カーネルドライバ・グローバルフック・オーバーレイ・プロセス監視を一切使わずに Windows x64 でパッシブ計測し、公称レートと実効独立レート、時間安定度（オーバーラッピング・アラン偏差）、フレーム時間・DPC 割り込みとのラグ相関まで算出する Rust ツール（FramePulse 8K）を書いた。以下、計測系と統計モデルの実装詳細をまとめる。

## 1. フックなしのパッシブ計測（`RIDEV_INPUTSINK` + QPC）

競技 FPS 環境では `SetWindowsHookEx` や `OpenProcess` 系の API をリンクしただけでアンチチートの監視対象になりうる。そのため計測側は以下の最小構成に絞った。

1. 非表示のメッセージ専用ウィンドウ（`HWND_MESSAGE`）を作る。
2. `RegisterRawInputDevices` に `RIDEV_INPUTSINK` を指定して相対マウス移動（`RIM_TYPEMOUSE`）だけを購読する。
3. デキュー時点で `QueryPerformanceCounter`（QPC）の 64-bit モノトニックカウンタを読み、有界のロックフリーリングバッファへ積む。

静的監査では PE32+ のインポートテーブルを直接パースし、制限 API が 1 シンボルも入っていないことと、依存 DLL が標準 Windows DLL 8 本（136 名前付きインポート）に収まることを毎ビルドで確認している。

連続移動区間を切り出す際は、停止ポーズで統計が壊れないよう、正の間隔の中央値 $m$ に対して

$$
\Delta t_{\text{cutoff}} = \max(4m,\ 2500\ \mu\text{s})
$$

を超えるギャップで分割し、最長の連続移動ランを対象にする（`--max-gap-us 0` で全区間を保持可能）。

## 2. 2成分混合ガウス EM による結合バースト分離

観測したレポート間隔を平均周期 $d$ で無次元化した系列 $x_i = \Delta t_i / d$ に対し、単一ガウスモデル $\mathcal{M}_1$ と 2 成分混合ガウスモデル $\mathcal{M}_2$（短い結合ギャップ成分と長い待機ギャップ成分）を EM 法で競合させる。

Windows の QPC 取得では同一タイムスタンプ（$\Delta t_i = 0$）が多数発生しうるため、分散に下限 $\sigma_{\min}^2 = 0.005^2$ を設けて対数尤度の発散を防いでいる。

~~~rust
const VAR_FLOOR: f64 = 0.005 * 0.005;

struct Gaussian {
    mean: f64,
    var: f64,
    log_amplitude: f64,
}
~~~

2 成分側が単一ガウスに勝ったと判定する条件は、対数尤度比の 2 倍が BIC 相当のペナルティにマージンを足した閾値を超えること、および 2 成分の分離度・母集団比率・短ギャップ補償条件を通ることとした。

$$
2(\ell_2 - \ell_1) > 3 \ln n + 10
$$

結合が検出された場合、短ギャップ側に分類された比率 $p_{\text{short}}$ を結合損失（`coalesced_loss_pct`）とみなし、実効独立レートを次式で出す。

$$
f_{\text{eff}} = f_{\text{nom}} (1 - p_{\text{short}})
$$

$15\ \mu\text{s}$ と $235\ \mu\text{s}$ のペア結合では $f_{\text{nom}} = 8000\ \text{Hz}$ に対して $p_{\text{short}} = 0.5$、$f_{\text{eff}} = 4000\ \text{Hz}$ になる。

## 3. オーバーラッピング・アラン偏差（125 µs 〜 16 ms）

ジッタの標準偏差 $\sigma$ だけでは、白色位相雑音なのか、USB フレーム周期（$1\ \text{ms}$ / $125\ \mu\text{s}$）のうねりなのか、低周波ドリフトなのかが区別できない。そこで NIST SP 1065 の位相データ版オーバーラッピング・アラン偏差を採用した。

平均化時間 $\tau \in \{125, 250, 500, 1000, 2000, 4000, 8000, 16000\}\ \mu\text{s}$ の各オクターブについて、平均周期 $d$ に最も近い整数サンプル数 $m = \operatorname{round}(\tau / d)$ を取る。$|md - \tau| > 0.1\tau$ となるオクターブ（たとえば 1000 Hz マウスに対する $125\ \mu\text{s}$）はアップサンプリングせず明示的に `NA` とする。

$$
\sigma_y(\tau) = \frac{1}{m d}\sqrt{\frac{1}{2(N - 2m)} \sum_{i=0}^{N - 2m - 1} \bigl(t_{i+2m} - 2 t_{i+m} + t_i\bigr)^2}
$$

二階差分により一定のクロック周波数オフセットは厳密に相殺される。

## 4. 非一様サンプリングのスペクトルと PresentMon / DPC 遅延相関

マウス移動の到達時刻は等間隔ではないため、通常の FFT ではなく以下の 2 系統を別個に当てはめる。

- 時刻列に対する有限窓・非ビニング正弦波フィット（ポーリングキャリア周波数と位相雑音フロア $\text{dBc/Hz}$ の推定）
- 2 軸変位 $(dx, dy)$ に対する浮動平均 Lomb-Scargle ペリオドグラム（$80$〜$10{,}000\ \text{Hz}$、$2\ \text{Hz}$ 刻み＋局所ピーク精密化）

さらに「8000 Hz で動かしたときだけフレーム時間がスパイクする」原因を切り分けるため、PresentMon CSV（または読み取り専用のライブ DXGI ETW セッション）のフレーム時間・GPU Busy と、コア別 DPC/ISR 割り込みトレースを QPC 基準で突合する条件付きラグ相関を入れた。

各フレーム時刻 $T_k$ に対し、ラグ $\Delta \in [-2000, +16000]\ \mu\text{s}$（既定 $125\ \mu\text{s}$ 刻み、最小 $1\ \mu\text{s}$）だけずらした直前 $500\ \mu\text{s}$ 窓内の HID レポート数と、重複区間を和集合化した DPC/ISR 占有時間の積を露出量とし、フレーム時間の中央値超過分とのピアソン相関 $r(\Delta)$ を評価する。両側 Student-$t$ 検定の $p$ 値は正則化不完全ベータ関数 $I_{1-r^2}\bigl(\frac{n-2}{2}, \frac{1}{2}\bigr)$ の連分数展開で直接計算し、探索ラグ数×系列数の Bonferroni 補正を併記する。

## 5. 合成ベンチマークの実測出力

`FramePulse8K.exe demo` で生成する 1.5 秒・12,001 レポートの合成系列（8 kHz 基準クロック＋ドリフト＋ペア結合＋250 Hz 2軸運動信号）での実測値は次の通り。

| 項目 | 実測値 |
| --- | ---: |
| `nominal_hz` | 8000.000 Hz |
| `effective_independent_hz` | 4922.000 Hz |
| `coalesced_loss_pct` | 38.4750 % |
| `2 Δℓ` (EM 対数尤度比) | 24425.9217 |
| `short_mean_us` / `long_mean_us` | 15.00 µs / 193.71 µs |
| `polling_peak_hz` / `motion_peak_hz` | 8000.007 Hz / 250.001 Hz |
| `phase_noise_dbc_hz` | -61.93 dBc/Hz |
| Allan deviation (`125 µs` → `16 ms`) | `1.078e0` → `2.178e-3` |

USB トポロジ側も SetupAPI と CfgMgr32 で親ノードを辿り、xHCI ルート直結候補とハブ共有候補をコマンド一つで比較できる。

## 6. ブラウザ側での簡易計測

ネイティブ版を入れる前に傾向を見たい用途として、`pointerrawupdate` と `getCoalescedEvents()` だけで 5 秒間の実効配送レート・まとめ送り率・間隔ヒストグラムをローカル計測する静的ページも置いた（`CSP connect-src 'none'`、外部送信ゼロ）。ブラウザ計測は OS の配送丸めや表示リフレッシュの影響を受けるため、USB ポート比較や DPC 遅延の切り分けには Raw Input 版を使う。

---

- ブラウザ即時計測（通信ゼロ）： https://framepulse-8k.pages.dev/
- Windows x64 CLI・ソース： https://github.com/osukeaso/framepulse-8k
- BOOTH（Pro 版 1200×675 PNG 出力・ETW/DPC 遅延相関）： https://osukeaso.booth.pm/items/9441989
