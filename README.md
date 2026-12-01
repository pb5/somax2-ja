**Somax2**

**活用ガイド　完全版**

IRCAM Forum Somax2 for Max — 全操作・全パラメータ解説

2026年12月公開

対象バージョン：Somax2 v2.7（Max 8／Max 9）。v2.7で加わった MFCC（音色）と atom は 5-6 にまとめています。v2.6.1以前では 5-6 の機能は使えません。

この資料はIRCAM Somax2（Max版）の全操作を一冊で参照できるように編集したガイドです。

インストールから起動・コーパス作成・パラメータの詳細設定・複数Playerによるアンサンブルまで、必要な情報を順に解説します。概念図や操作手順・パラメータ表・実験レシピを中心に構成しています。

overviewパッチのタブ構成（app1〜3 / max1〜8 / Performance Strategies / Help Center）に対応した内容を含みます。

## 用語対照表（日本語 ／ 画面の英語）

Somax2の画面やメッセージは英語です。このガイドでは画面に出る語は英語のまま書き、章の最初に日本語の訳語を添えています。

| 日本語 | 画面・ドキュメントの英語 | 意味 |
|---|---|---|
| サーバー | Server（somax.server） | 全体を管理する中枢。最初に起動する |
| プレイヤー | Player（somax.player） | 実際に演奏するエージェント |
| コーパス | Corpus | 演奏の素材。MIDIや音声を分析したデータ |
| コーパスを作る | build | 素材ファイルを分析してコーパスにする |
| 読み込む | load | 作ったコーパスをPlayerに渡す |
| インフルエンサー | Influencer | 外からの入力（MIDI・マイク）をServerに送る入口 |
| 影響 | influence | Playerが次の音を選ぶときの手がかり |
| 内部／外部 | internal ／ external | 自分の演奏を手がかりにするか、外の入力を手がかりにするか |
| 旋律の／和声の | melodic ／ harmonic | influenceの種類 |
| 音高 | pitch | 旋律の手がかりになる特徴 |
| 和音の構成音 | chroma | 和声の手がかりになる特徴（12音それぞれの強さ） |
| 音色 | MFCC | 音色の手がかりになる特徴（v2.7.0以降） |
| 比べる単位 | atom | pitch・chroma・MFCC・自作ラベルなど、断片どうしを比べるときの単位 |
| 演奏モード | play mode（reactive ／ continuous） | 入力に反応して弾くか、自分で弾き続けるか |
| 連続性 | continuity | 直前の位置の近くから次の音を選ぶ強さ |
| （訳語なし） | Cut ／ Sparse | オン／オフのスイッチ。働きは要確認 |
| 釣り合い | Balance | internal／external × mel／harm／mfcc の6本の重み |
| 入力元 | Influence Sources | Player が受け取る入力と特徴を選ぶ表 |
| 発音確率 | probability | 各ステップで実際に音を出す確率 |
| 模倣／和声付け／設置展示 | Mimetism ／ Harmonization ／ Installation | overviewのPerformance Strategiesのタブ名 |
| ひな形 | templates | 1〜4player用パッチの入ったフォルダ |

# 目次

**1. システム概念図**　Server / Player / Influencer / Corpus の関係

**2. インストールと起動**　Package Manager確認・server起動・app1の操作

**3. コーパスを作る**　midicorpusbuilder / audiocorpusbuilder / 比較

**4. Influencerを接続する**　midiinfluencer / audioinfluencer / OSC接続

**5. 全パラメータ詳解**　Playerパネルの見方 / play mode / Timeout / Continuity / Quality / Probability / Cut / Sparse / Balance（6本） / Influence Sources / Time Stretch・Beat align・Region Filter / MFCC（音色）と atom

**6. overviewタブ全解説**　app1〜3 / max1〜8 / Mimetism / Harmonization / Installation

**7. 複数Playerでアンサンブル**　templates 2〜4player / 役割設計 / 相互接続

**8. 録音**　audiorecord / sfrecord~ / DAW録音

**9. 付録**　オブジェクト一覧 / トラブルシューティング / 参考リンク

# 1. システム概念図

Somax2は複数のコンポーネントが連携して動作します。全体像を把握してから操作を始めましょう。

## 1-1 コンポーネントの役割

|                           |                                                                                                                                       |
|---------------------------|---------------------------------------------------------------------------------------------------------------------------------------|
| **somax.server**          | 中枢システム。コーパス（Corpus）管理・音楽分析エンジン・生成アルゴリズムを担当。複数のPlayer・Influencerを管理。OSCで通信。必ず最初に起動する。 |
| **somax.player**          | 実際に音楽を生成・出力するエージェント。コーパスを参照し、パラメータに従って次の音符を選択して演奏する。MIDIまたはオーディオで出力。  |
| **somax.audioplayer**     | 音声コーパス専用のPlayer。グレイン（grain）合成でオーディオを直接出力。                                                                        |
| **somax.midiinfluencer**  | 外部MIDIノート（キーボード・MIDI楽器）をServerに送るブリッジ。演奏者の旋律（melodic）・ハーモニー情報をリアルタイム分析。                        |
| **somax.audioinfluencer** | 外部オーディオ（マイク・ファイル）をServerに送るブリッジ。音声から pitch（音高）・chroma（和音の構成音）を、v2.7.0以降は MFCC（音色）も分析してServerへ。                                  |
| **Corpus（コーパス）**    | MIDIまたは音声ファイルを分析したデータベース。Playerが音符選択の参照元として使用。.json形式で保存される。                             |

## 1-2 信号の流れ

基本的な信号フローは以下の通りです：

- 外部演奏者 → Influencer → Server（分析・記憶）

- Player → Server（コーパス参照・次の音符クエリ）→ Player（発音）

- Playerの出力が再びServerの内部Influencerとしてフィードバックされる（内部インフルエンス）

💡 ServerはPlayerからも情報を受け取り続けます。PlayerはServerに「今どこにいるか」を常に報告しながら、次の音符をServerに問い合わせています。

## 1-3 Server・Playerの関係

1つのServerに対して複数のPlayerを接続できます。各PlayerはServerに登録された個別のエージェントとして動作します。

- Player同士は直接通信しません。すべてServerを介して情報をやり取りします

- Playerが別のPlayerをInfluencerとして参照するときも、Serverを経由します

- ServerをシャットダウンするとすべてのPlayerが停止します

**⚠ ServerウィンドウとPlayerウィンドウは別ウィンドウで開きます。これらを誤って閉じないよう注意。**

# 2. インストールと起動

## 2-1 インストール確認

### Package Managerで確認

- Max起動 → メニュー「Max」→「Package Manager」

- 検索欄に「somax2」と入力

- 「Somax2」が表示され、インストール済みになっていることを確認

**⚠ インストールされていない場合は「Install」ボタンをクリック。IRCAMフォーラムアカウントが必要な場合があります（無償会員可）。**

### overviewパッチを開く

- Package Manager →「Open in Finder」→「Somax2 overview.maxpat」を開く

- またはMaxの Extras メニュー →「Somax2 Overview」（追加されていれば）

- overviewが開いたらタブを確認：app1 / app2 / app3 / max1〜8 / Mimetism / Harmonization / Installation / Help Center

## 2-2 起動手順（Template 1 Player を例に）

templates フォルダの1Player用パッチ（ウィンドウ名「Template 1 Player (presentation)」）は、Server・Player1・AudioInfluencer・MidiInfluencer が1画面に並んだ構成です。v2.7 の画面に合わせて、ここではこのパッチで説明します。

- Step 1：パッチを開く（左列に AudioInfluencer／MidiInfluencer／Server、右列に Player1 が並ぶ）
- Step 2：Server パネルの大きな ✕（Run）を押す → Status が **RUNNING** になる
- Step 3：Max のオーディオをオンにする。オフのままだと「Audio output is not enabled!」と赤字で出る
- Step 4：Player1 の Player Controls で、コーパスのメニューからコーパスを選ぶ（例：(A) Fabbrizio2c）。Corpus の **Enable** をオンにする
- Step 5：入力を使う場合は、使う Influencer の **Enabled** をオンにし、Player1 の Influence Sources でその Influencer を選ぶ

💡 画面の ✕ はスイッチです。オレンジ色の ✕ がオン、灰色の ✕ がオフです（Server の Run がオレンジで RUNNING になっているのが目安）。

## 2-3 コーパス（Corpus）を作る入口

- Server パネルの一番下に **Corpus Builders** があり、**Audio** と **MIDI** の2つのボタンがある
- 素材が音声ファイルなら Audio、MIDIファイルなら MIDI を押して、コーパスを作る（詳しくは3章）
- 作ったコーパスは Player1 のコーパスメニューに出る。出てこないときは **refresh** を押す

## 2-4 MIDIアウトプットの設定

Somax2のMIDI出力先を設定しないと音が聞こえません。Macなら出力先に内蔵の AU DLS Synth を選べば、外部の機器なしで鳴らせます。

- app1内の「MIDI output」欄でMIDIポートを選択

- 外部音源へ送る場合：IAC Driver（Mac）またはloopMIDI（Windows）を仮想MIDIポートとして使用

- DAWで受けてSoftSynthを鳴らす場合はDAWのMIDI入力を同じポートに設定

**⚠ Windowsはデフォルトで仮想MIDIポートが存在しません。loopMIDI（無料）をインストールしてください。**

# 3. コーパス（Corpus）を作る

コーパスはSomax2の「楽譜であり記憶」です。MIDIファイルや音声ファイルを分析し、音符・リズム・ハーモニー情報をデータベース化したものです。コーパスの内容がそのままSomax2の演奏スタイルを決定します。

## 3-1 somax.midicorpusbuilder

### 基本操作

- Max新規パッチ → \[somax.midicorpusbuilder\] オブジェクトを配置

- MIDIファイルをドラッグ＆ドロップ、またはメッセージ「open」でファイル選択

- メッセージ「build」を送るとコーパス生成開始

- 生成完了後、「write」メッセージで .json ファイルとして保存

- 保存した .json をPlayerの「load corpus」で読み込む

### overviewでの操作（app1・app2タブ）

- app1内またはapp2タブに midicorpusbuilder が組み込まれたパッチあり

- 「Build corpus」ボタンクリック → ファイル選択ダイアログ

- 自動的にビルドして同フォルダに .json を保存するように設定されている場合あり

### MIDIコーパス向け素材の選び方

- 単旋律（モノフォニック）から始めると安定しやすい

- 和声（harmonic）情報を持たせたい場合は複数パートのMIDIを使用（パートごとに別コーパスも可）

- ジャンルの特徴が明確なMIDIほどSomax2の出力がキャラクター的になる

- 自分で打ち込んだMIDIでも問題ない

💡 ファイルパスに日本語・スペースが含まれているとエラーになる場合があります。英数字のみのパスで保存してください。

## 3-2 somax.audiocorpusbuilder

### 基本操作

- \[somax.audiocorpusbuilder\] オブジェクトを配置

- 音声ファイル（.aif / .wav）をドラッグ＆ドロップ

- 「build」メッセージで分析・コーパス生成

- 生成された .json をaudioplayerに読み込む

### 分析の仕組み

audiocorpusbuilderは音声を短い断片（セグメント）に区切り、断片ごとに次の特徴を分析して記録します。Somax2はこの特徴を単位（atom）にして、いまの演奏に合う断片を探します。

| atom | 日本語 | 何を見ているか |
|---|---|---|
| pitch | 音高 | 旋律（melodic）の手がかり |
| chroma | 和音の構成音 | 和声（harmonic）の手がかり |
| MFCC | 音色 | 音色の手がかり（v2.7.0以降。詳しくは5-6） |

⚠ v2.6.1以前のSomax2で作ったオーディオコーパスには MFCC が入っていません。audiocorpusbuilder の Version Update で新しい形式に更新できます。

## 3-3 MIDIコーパスとオーディオコーパスの比較

|                    | **MIDIコーパス**                   | **オーディオコーパス**       |
|--------------------|------------------------------------|------------------------------|
| **出力形式**       | MIDIノート列                       | オーディオ（グレイン再生）   |
| **分析情報**       | pitch（音高）・chroma（和音の構成音） | pitch・chroma、v2.7.0以降は MFCC（音色）も |
| **出力（鳴らし方）** | MIDI音源で鳴らす。Max内のシンセ、Mac内蔵のAU DLS Synth、外部シンセ、DAWのどれでもよい | コーパスの音そのものをMax内で再生する |
| **入力（Influencer）** | MIDI（キーボード・MIDIファイル）でも、オーディオ（マイク・音声ファイル）でもよい | 同左 |
| **向いている素材** | 旋律（melodic）・和音の明確な音楽             | テクスチャー・環境音・声     |
| **リアクティブ性** | 旋律・ハーモニー追従が精密         | タイムブレンドが自然         |
| **使うPlayer**     | somax.player (MIDI out)            | somax.audioplayer            |

# 4. Influencerを接続する

InfluencerはSomax2を外部音楽入力に「反応」させるためのブリッジです。これを使わない場合、Somax2は内部インフルエンス（自己参照）のみで自律演奏します。

## 4-1 somax.midiinfluencer

### 配置と接続

- \[somax.midiinfluencer\] を配置

- 左インレット → MIDIノート入力を接続（\[notein\]、MIDIコントローラなど）

- オブジェクト内のServerアドレス設定でServerのポートを指定（デフォルト: 4765）

- 接続後、ServerウィンドウでInfluencerとして登録されていることを確認

- 演奏するとSomax2がリアルタイムに反応

### 分析している情報

- 直近のピッチ（旋律情報）

- 直近の和音・音程関係（ハーモニー情報）

- 演奏のリズム・タイミング

💡 MIDIコントローラで演奏しながらSomax2の反応を観察すると、どのパラメータが何に効いているかが実感しやすいです。

## 4-2 somax.audioinfluencer

### 配置と接続

- \[somax.audioinfluencer\] を配置

- 左インレット → オーディオ信号を接続（adc~ でマイク入力、sfplay~ でファイル）

- DSPをオンにする（option+/ または MaxウィンドウのDSPボタン）

- MIDIinfluencer同様にServerポートを設定して接続

**⚠ audioinfluencerはDSPがオンでないと動作しません。起動時に必ず確認してください。**

### 分析している情報

- pitch（音高）：旋律（melodic）の手がかり

- chroma（和音の構成音）：和声（harmonic）の手がかり

- MFCC（音色）：v2.7.0以降。声やギターの音色の違いを手がかりにできる（5-6）

マイクで入れた音も、Somax2はまず pitch と chroma に置き換えて受け取ります。v2.7.0以降は、これに音色（MFCC）が加わります。

## 4-3 OSCによる接続確認

Somax2はOSCプロトコルで通信します。接続トラブル時は以下を確認：

- ServerウィンドウのInfluencer一覧に登録されているか

- InfluencerとServerのポート番号が一致しているか（デフォルト4765）

- Maxのネットワーク設定でlocalhostへのUDP通信が許可されているか

- 複数のSomax2インスタンスを起動する場合は異なるポートを使用

# 5. 全パラメータ詳解

Playerウィンドウで操作できるパラメータをすべて解説します。各パラメータは独立して機能しますが、組み合わせで音楽的効果が大きく変わります。

## 5-0 Playerパネルの見方（v2.7）

Template 1 Player の Player1 パネルは、上から次の順に並んでいます。

| 区画 | 画面の名前 | 役割 |
|---|---|---|
| 入力の選択 | Influence Sources | どの Influencer（入力）を、どの特徴で受け取るかを選ぶ |
| 録音してコーパスにする | Corpus Recording | 演奏しながらコーパスを作る（要確認） |
| 素材と反応の調整 | Player Controls | コーパスの選択、Balance（6本のスライダー）、Timeout・Continuity など |
| 時間 | Time Stretch ／ Beat align | 再生速度と、拍への揃え |
| 範囲の制限 | Region Filter ／ State | コーパスのどこを使うかを決める |
| 一致の数 | Number of matches ／ Match | いま候補になっている断片の数（特徴ごと） |
| 出力される特徴 | Outgoing Influences | Player1 自身の Onset・Pitch・Chroma・MFCC |
| 出力 | Output Control | Attack・Release・Pan・Width・Gain、Audio Out |

## 5-1 再生制御（Player Controls の右側）

| 画面の名前 | 見え方 | 説明 |
|---|---|---|
| **play mode**（Reactive の表示） | 左右の < > で切り替え | Reactive：入力（Influencer）に反応して演奏を進める。ほかのモード名と動きは要確認 |
| **Timeout** | 数値＋スイッチ（テンプレートでは 2.00、オン） | 入力が途切れてから止まるまでの時間（秒）と思われる。要確認 |
| **Continuity** | 数値（テンプレートでは 1.50） | 直前に鳴らした位置の続きを選びやすくする強さ。値の範囲は 0〜1 ではない（1.50 が入っている）。範囲は要確認 |

## 5-2 Quality ／ Probability ／ Cut ／ Sparse

| 画面の名前 | 見え方 | 説明 |
|---|---|---|
| **Quality** | off ／ 数値 | 候補にする断片の「合い具合」の下限。高くすると候補が減り、止まりやすくなる |
| **Probability** | off ／ 数値 | 各ステップで実際に音を出す確率。下げると休みが増える |
| **Cut** | スイッチ（オン／オフ） | 数値ではなくスイッチ。何が切り替わるかは要確認 |
| **Sparse** | スイッチ（オン／オフ） | 数値ではなくスイッチ。何が切り替わるかは要確認 |

⚠ 以前の版では Cut と Sparse を「0〜1 の値」として説明していましたが、v2.7 の画面ではオン／オフのスイッチです。

## 5-3 Balance：influence の6本のスライダー【最重要】

Player Controls の **Balance** に、6本のスライダーがあります。左の3本が internal（自分の演奏を手がかりにする）、右の3本が external（入力を手がかりにする）です。それぞれ mel（旋律＝pitch）、harm（和声＝chroma）、mfcc（音色）の重みです。

| 色 | 画面の名前 | 手がかり | テンプレートの値 |
|---|---|---|---|
| 🟩 緑 | internal **mel** | 自分が直前に弾いた旋律 | 0.25 |
| 🟪 紫 | internal **harm** | 自分が直前に弾いた和声 | 0.25 |
| ⬜ 淡い水色 | internal **mfcc** | 自分が直前に出した音色 | 0.25 |
| 🟥 赤 | external **mel** | 入力の旋律 | 1. |
| 🟦 青 | external **harm** | 入力の和声 | 0.5 |
| 🟦 水色 | external **mfcc** | 入力の音色 | 0.5 |

- スライダーの下の数字（▸2）は **Memory length**：どれだけ前までの流れを手がかりにするか（要確認）
- その下の **Pitch match**（mod12）は、音高を比べるときにオクターブ違いを同じ音とみなす設定と思われる（要確認）
- 以前の版の「4レイヤー（緑・紫・赤・青）」は、v2.7 では mfcc の2本が加わって6本になっています

### 組み合わせの出発点（目安）

実機で確かめながら調整するための出発点です。mfcc の2本は、まず 0 にして mel・harm だけで違いを聴き、そのあと上げてみてください。

| 演奏スタイル | internal mel | internal harm | external mel | external harm |
|---|---|---|---|---|
| 入力に頼らず自分の流れで弾く | 高 | 高 | 0 | 0 |
| 入力の旋律を追いかける | 低 | 低 | 高 | 中 |
| 入力の和声に合わせる | 低 | 中 | 低 | 高 |
| 入力と自分の流れを半々に | 中 | 中 | 中 | 中 |

## 5-4 Influence Sources：どの入力を受け取るか

Player1 パネルの一番上の表です。行ごとに入力元を選び、列で受け取る特徴を選びます。

| 列 | 意味 |
|---|---|
| 入力元のメニュー | AudioInfluencer、MidiInfluencer など。使わない行は &lt;None&gt; |
| **P** | Pitch（音高） |
| **O** | Onset（音の出だし） |
| **C** | Chroma（和音の構成音）。数値は重み（テンプレートでは 1.0） |
| **CO** | 要確認 |
| **M** | MFCC（音色）。数値は重み（テンプレートでは 1.0） |
| **delay** | 入力を遅らせる量と思われる（要確認） |
| **i/o** | 要確認 |

P・O・C・M の並びは、Influencer パネルと Outgoing Influences に出ている4つの表示（Onset・Pitch・Chroma・MFCC）と対応しています。

## 5-5 時間・範囲の設定

| 画面の名前 | 場所 | 説明 |
|---|---|---|
| **Time Stretch** | Player1 | 再生速度。Manual で数値（テンプレートでは 1.00）を指定、Reset で戻す |
| **Beat align** | Player1 | 拍に揃えるスイッチ |
| **Tempo** | Server | テンポ（テンプレートでは 120） |
| **External Tempo Source** | Server | テンポを外から受け取るときの入力元 |
| **Beat Tracking Active** | Server | 入力から拍を検出してテンポを追う |
| **Tap with Spacebar** | Server | スペースキーでテンポを叩いて入れる |
| **Region Filter** | Player1 | 波形の上で、コーパスのどの範囲を使うかを決める。Enabled／Editable の 1〜6 で範囲を切り替える |
| **State** | Player1 | 「0 / 235」のように表示。いま使っている断片の番号／断片の総数と思われる（要確認） |
| **Number of matches** | Player1 | 特徴ごとに、いま候補になっている断片の数 |

## 5-6 MFCC（音色）と atom【v2.7.0以降】

### MFCCとは

MFCC（Mel-Frequency Cepstral Coefficients、メル周波数ケプストラム係数）は、音色の特徴を十数個の数値にまとめたものです。同じ高さの音でも、声とギター、こすった音とはじいた音では値が違います。音声認識や楽器の判別で広く使われています。

### Somax2での扱い

- v2.6.1以前のSomax2は、主に pitch（音高）と chroma（和音の構成音）の2つを手がかりにしていて、音色は見ていませんでした
- v2.7.0 で MFCC が atom（比べる単位）に加わりました。コーパスを作る（build）ときに分析され、各断片に記録されます
- 演奏中の入力からも MFCC を取り出し、influence として使えます
- MFCCは音声から計算する値です。主に、オーディオコーパスとオーディオ入力（マイク・音声ファイル）で意味を持ちます

### 使いどころ

- 音の高さではなく、音色の近さで返したいとき：声で囁くと囁きに近い断片が、叩くと打撃音に近い断片が返ってくる、という反応をねらえます
- 環境音や声など、音高がはっきりしない素材をコーパスにするとき：pitch や chroma だけでは手がかりが少ない素材です

### 自分で作る atom（custom atoms）

- Reaper や Audacity で素材にラベル（区間の名前）を付けておくと、そのラベルを pitch・chroma・MFCC と同じように atom として使えます
- somax.atom：ラベルを atom として扱うオブジェクト
- somax.filter：Playerの出力をラベルで絞り込むオブジェクト

### 画面での場所（v2.7）

- Player1 の **Balance**：internal mfcc と external mfcc の2本のスライダー（5-3）
- Player1 の **Influence Sources**：**M** の列（5-4）
- Player1 の **Outgoing Influences**：MFCC の表示（Player1 自身の音色）
- **AudioInfluencer**：MFCC の表示（入力の音色）。MidiInfluencer には MFCC の表示がありません

# 6. overviewタブ全解説

Somax2 overviewパッチには多くのタブがあります。各タブの内容と目的を解説します。

## 6-1 appチュートリアル

### app1 — 最もシンプルな構成

- 1 Server + 1 Player のシンプルな構成

- server起動→corpus読み込み→playの基本フローを学ぶ

- MIDIアウトプット設定が含まれる

- 初めて使うときはここから始める

### app2 — MIDIPlayer詳細

- MIDIコーパス（Corpus）に特化した詳細設定

- MIDIチャンネル設定・複数コーパスのマッピング

- より細かいMIDI出力設定が可能

### app3 — オーディオPlayer

- somax.audioplayerを使ったオーディオ出力

- グレイン（grain）合成パラメータ（grain size、overlap）が調整可能

- somax.audiorecordで演奏録音が可能

- DSPオンが必須

## 6-2 maxチュートリアル（max1〜max8）

MaxのPatchingレベルでSomax2をカスタマイズする方法を学ぶ上級チュートリアルです。

|                |                                                                                                            |
|----------------|------------------------------------------------------------------------------------------------------------|
| **max1〜max2** | server・playerのOSC接続のカスタマイズ。メッセージの種類と書式。serverへの直接コマンド送信。                |
| **max3〜max4** | corpusbuilderのパラメータ設定（分析の詳細度、セグメント設定など）。コーパスをMax内で動的に切り替える方法。 |
| **max5〜max6** | influencerの応用（複数ソース同時使用、フィルタリング、state/regionへのマッピング）。                       |
| **max7〜max8** | 複数Playerの相互接続パターン。PlayerがPlayerをInfluencerとして参照するパッチの組み方。                     |

💡 maxチュートリアルはapp/Performanceで基本操作を身につけてから取り組むことを推奨します。OSCメッセージの知識があると理解しやすいです。

## 6-3 Performance Strategies — Mimetism（模倣）

演奏者の旋律（melodic）・リズム・ハーモニーをSomax2が模倣・反響するアプローチです。演奏者がリードし、Somax2がシャドウ（影）として追いかけます。

### パラメータの傾向

- 外部インフルエンス（赤・青）：高め

- play mode：reactive

- continuity：中〜高（旋律線の一貫性を保つ）

- timeout：やや短め（演奏者の停止にすぐ反応）

- beat alignment：演奏者のリズムに合わせるためonが効果的

### 音楽的特徴と使いどころ

演奏者と「会話」するようなインタラクションが生まれます。演奏者が出すフレーズをSomax2がエコー・変形・応答します。デュエット形式のライブパフォーマンスに適しています。

## 6-4 Performance Strategies — Harmonization（和声付け）

演奏者の旋律に対してSomax2がコード・ハーモニーを付ける役割を担うアプローチです。

### パラメータの傾向

- 外部ハーモニー（青）：特に高く設定

- 外部旋律（赤）：低め（旋律の模倣より和声付けを優先）

- MIDIコーパスに和声（harmonic）的コンテンツを使用（ピアノ曲、弦楽曲など）

- probability：やや抑えて伴奏が主張しすぎないように

### 音楽的特徴と使いどころ

旋律楽器（ヴァイオリン、フルートなど）の演奏にリアルタイムで伴奏を付けるイメージです。コーパスのジャンル（クラシック、ジャズなど）を変えることで和声の色彩が変わります。

**⚠ Harmonizationはコーパスの品質に大きく依存します。和音情報が明確なMIDIファイルを使用してください。**

## 6-5 Performance Strategies — Installation（インスタレーション）

演奏者がほぼ不在でもSomax2が自律的に音楽を生成し続けるアプローチです。展示空間やアンビエント環境に適しています。

### パラメータの傾向

- play mode：continuous（自律演奏）

- 内部インフルエンス（緑・紫）：高め

- 外部インフルエンス（赤・青）：低め〜ゼロ

- continuity：高め（長いフレーズの流れを維持）

- probability：低め（間（ま）の多いサウンドスケープ）

### 音楽的特徴と使いどころ

展示作品・自動演奏装置のプロトタイプとして機能します。複数のPlayerをInstallationモードで並列起動すると重層的なテクスチャーが生まれます。

## 6-6 Help Center

overviewのHelp Centerタブはドキュメント・FAQ・IRCAMフォーラムへのリンクを提供します。英語ドキュメントですが、パラメータの定義を直接確認するのに使えます。

# 7. 複数Playerでアンサンブル

Somax2パッケージの「templates」フォルダには1〜4Player用のpatchが用意されています。複数Playerを使うとSomax2同士が互いを参照し合う「対話」が生まれます。

## 7-1 templatesフォルダの場所

- Package Manager →「Open in Finder」でSomax2フォルダを開く

- 「templates」フォルダを確認：

  - somax2-1player.maxpat → ソロ用

  - somax2-2players.maxpat → 2人用

  - somax2-3players.maxpat → 3人用

  - somax2-4players.maxpat → 4人用

**⚠ テンプレートは直接編集せず、自分のフォルダにコピーしてから使用してください。**

## 7-2 2Player構成の起動

- somax2-2players.maxpatを自分のフォルダにコピーして開く

- DSPをオン

- server起動 → Player1・Player2のウィンドウを開く

- 各Playerに異なるコーパス（Corpus）を読み込む（音楽的対比を作るとよい）

- 各PlayerのInfluencer設定：Player2がPlayer1の出力を外部インフルエンス（external influence）として参照するように設定（またはその逆）

- 両方start → Somax2のアンサンブルが始まる

## 7-3 役割設計のパターン

|                            |                                                                                                                                 |
|----------------------------|---------------------------------------------------------------------------------------------------------------------------------|
| **リード＋フォロー**       | Player1：内部influence高め（自律リード）。Player2：Player1を外部influenceとして参照（追従フォロー）。リーダーとシャドウの関係。 |
| **対話型**                 | Player1とPlayer2が互いを外部influenceとして参照。影響しあいながら発展する対称的な会話。                                         |
| **旋律（melodic）＋ハーモニー**       | Player1：Mimetismモード（旋律担当）。Player2：Harmonizationモード（和声付け担当）。コーパスも役割に合わせて選択。               |
| **インスタレーション多重** | 全PlayerをInstallationモードに設定。互いを薄く参照しながら長時間自律演奏。コーパスのテクスチャーを変えて音の層を作る。          |
| **ヒューマン＋2 Somax2**   | Influencer経由でリアル演奏者がServerに入力。2つのSomax2 Playerがそれぞれ異なる側面（旋律/和声）で反応。トリオ構成。             |

## 7-4 Player同士の相互参照（max7〜8の内容）

Player同士の相互Influenceはoverviewのmax7〜8チュートリアルで詳しく扱われます。OSCメッセージでPlayer Aの出力をPlayer BのInfluencerとして登録する設定です。

- Serverウィンドウで各Playerの出力をInfluencerとして登録

- 重みを変えることで「どのくらい互いに影響しあうか」を調整

- 影響が強すぎると同期しすぎてモノトニックになる点に注意

💡 相互influenceの強度を低めに設定して始め、徐々に高めながら音楽的変化を観察するのが実験的アプローチとして有効です。

# 8. 録音

## 8-1 somax.audiorecord

app3またはオーディオテンプレート使用時に利用できる録音オブジェクトです。

- \[somax.audiorecord\] を配置（またはapp3に組み込み済み）

- メッセージ「start」で録音開始

- メッセージ「stop」で停止

- メッセージ「write ファイル名.aif」でAIFFファイルとして保存

## 8-2 sfrecord~ （Max標準録音）

MIDIコーパス（Corpus）使用時など、Somax2のオーディオアウトプットをMaxパッチ内で録音する場合はsfrecord~を使います。

- \[sfrecord~ 2\] を配置（ステレオの場合）

- Somax2の最終オーディオ出力をsfrecord~の入力へ接続

- メッセージ「open ファイル名.aif」で保存先を設定

- メッセージ「1」で録音開始 → 「0」で停止

- 自動的にAIFFファイルが保存される

💡 録音ファイルはすぐ再生して音質・レベルを確認しましょう。クリッピングがある場合はゲイン調整してから再録音。

## 8-3 DAWで録音する

- MIDIコーパス使用時：MaxのMIDI出力をDAWのMIDIトラックへ → DAW側のソフトシンセを鳴らして録音

- オーディオの場合：Max Audio OutをDAWのオーディオ入力へルーティング（BlackHoleなどの仮想オーディオデバイスを使う。IAC DriverはMIDI専用なので音声には使えない）

**⚠ 外部ルーティングを使う場合はサンプリングレートをMaxとDAWで一致させてください。**


# 9. 付録

## A. 主要オブジェクト一覧

| **オブジェクト名**       | **役割**                                                                       |
|--------------------------|--------------------------------------------------------------------------------|
| somax.server             | 中枢システム。コーパス（Corpus）管理・分析エンジン・生成アルゴリズム。必ず最初に起動。   |
| somax.player             | MIDIを生成・出力するエージェント本体。コーパス参照・パラメータによる音符選択。 |
| somax.audioplayer        | オーディオコーパスを再生するPlayer。グレイン（grain）合成で出力。                   |
| somax.midiinfluencer     | MIDIノート入力をリアルタイム分析してServerに送るブリッジ。                     |
| somax.audioinfluencer    | オーディオ入力を分析してServerに送るブリッジ。DSP必須。                        |
| somax.midicorpusbuilder  | MIDIファイルからコーパス（.json）を生成。                                      |
| somax.audiocorpusbuilder | オーディオファイルからコーパス（.json）を生成。                                |
| somax.audiorecord        | Somax2のオーディオ出力を録音・保存。                                           |
| somax.atom               | 素材に付けたラベルを atom として扱う（v2.7.0以降）。                            |
| somax.filter             | Playerの出力をラベルで絞り込む（v2.7.0以降）。                                  |

## B. overviewタブ対応表

| **タブ名**    | **内容**                   | **学習目的**                               |
|---------------|----------------------------|--------------------------------------------|
| app1          | 1Server + 1Player基本      | 最初の起動・サンプルコーパス・MIDI出力設定 |
| app2          | MIDIPlayer詳細         | MIDIチャンネル設定・複数コーパスマッピング |
| app3          | オーディオPlayer＋録音 | audioplayer・audiorecord・DSP設定          |
| max1〜2       | OSC接続カスタマイズ        | Serverへの直接コマンド・接続設定           |
| max3〜4       | corpusbuilder詳細          | コーパス分析パラメータ・動的切り替え       |
| max5〜6       | influencer応用             | 複数ソース同時・state/regionフィルター     |
| max7〜8       | Player相互接続             | Player同士のInfluencer参照パターン         |
| Mimetism      | 模倣戦略パッチ             | 演奏者追従・デュエット型パフォーマンス     |
| Harmonization | 和声（harmonic）付け戦略パッチ         | 旋律（melodic）+伴奏型・ハーモニー追従                |
| Installation  | 自律演奏パッチ             | 展示・インスタレーション・長時間自律       |
| Help Center   | ドキュメント・FAQ          | 公式ドキュメント確認・IRCAMフォーラム      |

## C. トラブルシューティング

| **症状**                                  | **確認・対処**                                                                                                                                                         |
|-------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Somax2が動かない / Playerが反応しない** | serverが起動しているか確認。PlayerウィンドウのステータスがConnectedか。serverが先に起動しているか。                                                                    |
| **音が出ない（MIDI）**                    | MIDIアウトプットの設定を確認。Max環境設定→MIDIでポートが認識されているか。外部音源のMIDI受信チャンネルと一致しているか。外部のシンセやDAWに送る場合は、IAC Driver（Mac）またはloopMIDI（Win）が必要。 |
| **音が出ない（Audio）**                   | DSPがオンになっているか（option+/）。Audio Statusでサンプリングレートを確認（44100 or 48000）。                                                                        |
| **Influencerが反応しない**                | ServerのURLとInfluencerの接続先URLが一致しているか。InfluencerのConnectボタンを押したか。ServerウィンドウでInfluencer一覧を確認。                                      |
| **演奏がすぐ止まる（reactive）**          | timeoutが0になっていないか。Influencer接続が切れていないか確認。                                                                                                       |
| **演奏が変化しない・単調** | Continuity を下げる。Balance の external を上げて入力に反応させる。コーパスの素材を変える。 |
| **コーパスが読み込めない**                | ファイルパスに日本語・スペースが含まれていないか（英数字のみのパスを推奨）。ファイルが .mid / .aif / .wav の正しい形式か。                                             |
| **Buildが終わらない**                     | ファイルサイズが大きすぎる可能性。5〜10分程度のMIDI/音声から始める。                                                                                                   |
| **複数起動でポートが衝突**                | 2つ目のSomax2インスタンスはポートを変更（例：4766）。各PlayerのServerアドレスを対応するポートに設定。                                                                |

## D. 参考リンク

- IRCAM Forum Somax2公式　https://forum.ircam.fr/projects/detail/somax2/

- Somax2 GitHub　https://github.com/DYCI2/Somax2

- Somax2 リリースノート（v2.7.0のMFCC・atom）　https://github.com/DYCI2/Somax2/releases

- 日本語参考記事（DSガレージ）　https://note.com/dsgarage/n/n7c138a3fbec4

- Max/MSP公式　https://cycling74.com/

Somax2活用ガイド　完全版

---

## 要確認リスト（授業で検証中）

以下は実機での動作確認が必要な項目です。授業で学生と触りながらブラッシュアップします。

- [x] **state / region filter** — v2.7 の Player1 パネルに Region Filter と State がある（5-5）
- [x] **MFCC の influence** — Balance の mfcc 2本と、Influence Sources の M 列（5-6）
- [x] **授業環境のバージョン** — 大学のPCは v2.7（MFCCが使える）
- [ ] **play mode** — Reactive 以外のモード名と動き
- [ ] **Timeout** — 単位と、スイッチをオフにしたときの動き
- [ ] **Continuity** — 値の範囲（テンプレートでは 1.50）
- [ ] **Cut ／ Sparse** — スイッチで何が切り替わるか
- [ ] **Memory length ／ Pitch match（mod12）** — 意味
- [ ] **Influence Sources の CO ／ delay ／ i/o 列** — 意味
- [ ] **State の表示（0 / 235）** — 何の数か
- [ ] **Corpus Recording** — 使い方
- [ ] **somax.player と somax.audioplayer** — v2.7 のテンプレートでは Player1 がオーディオコーパスを鳴らしている。audioplayer が別にあるのか
- [ ] **OSCポート番号** — デフォルト 4765 が正しいか（画面には出ていない）
- [ ] **max7〜8 Player相互参照** — Influence Sources で別の Player を選べるか
- [ ] **入力と素材の組み合わせ** — MIDIコーパスをマイク入力で、オーディオコーパスをMIDI入力で反応させられるか（3-3の表）
