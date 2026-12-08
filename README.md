**Somax2**

**活用ガイド　完全版**

IRCAM Forum Somax2 for Max — 全操作・全パラメータ解説

2026年12月公開

対象バージョン：Somax2 v2.7（Max 8／Max 9）。v2.7で加わった MFCC（音色）と atom は 5-6 にまとめています。v2.6.1以前では 5-6 の機能は使えません。

| ファイル | 内容 |
|---|---|
| README.md | このガイド（最新版） |
| somax2_guide_v2.7.docx | このガイドの Word 版（README.md と同じ内容） |
| old/somax2_complete_old.docx | 旧版（2026年12月1日、v2.7 の画面で確認する前のもの）。存在しないタブやパラメータの記述を含むため、参照しないでください |

紹介記事（note）：[IRCAM「Somax2」の日本語ガイドを公開しました（v2.7対応）](https://note.com/pb5/n/nf99b98d10384)

## Somax2 とは

> Max application and library for live co-creative interaction with musicians in improvisation, composition or installation scenarios.
> Developed by the Music Representation team at IRCAM.
>
> — Somax2 Overview より

即興・作曲・インスタレーションの場面で、演奏者とライブで共に音楽を創り出すための、Max のアプリケーションおよびライブラリです。IRCAM の Music Representation チームが開発しています。

このガイドは、Somax2 の操作を一冊で参照できるようにまとめたものです。インストールと起動、コーパスの作成、Influencer、全パラメータ、Overview の全タブ、複数 Player でのアンサンブル、録音までを扱います。

Overview の5つのタブ（App Tutorials ／ Max Tutorials ／ Performance Strategies ／ Help Center ／ Credits）の中身と、Help Center にあるパラメータ一覧（somax_parameter_docs.txt）をもとにしています。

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
| 演奏モード | Mode（reactive ／ continuous） | 入力に反応して弾くか、自分で弾き続けるか |
| 連続性 | Continuity | 直前に鳴らした断片の続きを選びやすくする強さ（0〜∞） |
| 途中で切る | Cut（Cut Mid-event） | 鳴っている音（イベント）を途中で切るかどうかのスイッチ |
| （訳語なし） | Sparse | オン／オフのスイッチ。働きは要確認 |
| 記憶の長さ | Memory length（n-gram order） | 何個前までの流れを比べるか |
| タブー | Taboo | 直前に使った断片をしばらく使わない仕組み（実験的機能） |
| 釣り合い | Balance | internal／external × mel／harm／mfcc の6本の重み |
| 入力元 | Influence Sources | Player が受け取る入力と特徴を選ぶ表 |
| 発音確率 | Probability（Output Probability） | 各ステップで実際に音を出す確率（0〜1） |
| 模倣／和声付け／設置展示 | Mimetism ／ Harmonization ／ Installation | Performance Strategies タブにある3つのパッチ |
| ひな形 | Template 1〜4 Players | Player の数ごとのひな形パッチ（Performance Strategies タブ） |

# 目次

**1. 全体の構成**　オブジェクトの役割 / 音の流れ / app と abstraction

**2. インストールと起動**　Package Manager確認・Template 1 Player での起動・コーパスの入口・MIDI出力

**3. コーパス（Corpus）**　ファイルと名前 / MIDIから作る / 音声から作る / 演奏しながら作る / 比較

**4. Influencer（入力）**　MidiInfluencer / AudioInfluencer / Player につなぐ

**5. 全パラメータ詳解**　Playerパネルの見方 / Mode / Cut / Timeout / Continuity / Quality / Probability / Sparse / Taboo / Balance / Memory length / Influence Sources / Time Stretch / Beat / Region / Transposition / MFCC と atom

**6. Overview の全タブ**　App Tutorials / Max Tutorials / Performance Strategies / Help Center / Credits

**7. 複数Playerでアンサンブル**　Template 2〜4 Players / 役割の例 / Advanced Players Interaction

**8. 演奏の録音**　Quick Record / from Max 1 で Logic へ / Logic でまとめる / sfrecord~

**9. 手で確かめる**　入力の4つの特徴 / 手がかりを1本に / MFCC / internal と external / Onset Limiter / Memory length / Continuity・Quality / スイッチ類 / 記録表

**10. 付録**　オブジェクト一覧 / Overview対応表 / トラブルシューティング / 参考リンク / 主なメッセージ

# 1. 全体の構成

## 1-1 オブジェクトの役割

Help Center に載っている Somax2 のオブジェクトです。

| オブジェクト | 役割 |
|---|---|
| **somax.server** | 全体を動かす中心。Run（active）で時間を進め、テンポとコーパスの保存場所（corpuspath）を持つ |
| **somax.player** | 演奏するエージェント。コーパスから、いまの状況に合う断片を選んで出力する。音声のコーパスも MIDI のコーパスもこれで鳴らす |
| **somax.audioinfluencer** | 音声の入力（マイク・音声ファイル）を分析して Player に渡す |
| **somax.midiinfluencer** | MIDI の入力（キーボード・MIDIファイル）を分析して Player に渡す |
| **somax.audiorenderer** | Player が選んだ断片を音声として鳴らす部分（Attack・Release・Timestretch Mode・Num Voices などの設定を持つ） |
| **somax.midirenderer** | Player が選んだ断片を MIDI として出す部分。noteout につないで MIDI 音源で鳴らす |
| **somax.audiocorpusbuilder** | 音声ファイルからコーパスを作る |
| **somax.midicorpusbuilder** | MIDI ファイルからコーパスを作る |
| **somax.audiorecord** | 演奏しながら音声を録り、その場でコーパスにする（3-4） |
| **somax.regions** | コーパスの範囲（Region）を扱う（要確認） |
| **somax.filter** | Player の出力をラベルで絞り込む（v2.7） |
| **somax.atom** | 素材に付けたラベルを atom として扱う（v2.7） |

Player の画面は、音声のコーパス (A) でも MIDI のコーパス (M) でも同じです。ただし、つなぐ renderer はコーパスの種類に合わせます（音声なら audiorenderer、MIDI なら midirenderer）。

名前の最後に **.app** が付いたもの（somax.server.app、somax.player.app、somax.audioinfluencer.app、somax.midiinfluencer.app、somax.atom.app）は、画面つきですぐ使える版です（1-3）。

## 1-2 音の流れ

- **入力**：Influencer が入力を分析し、Onset（音の出だし）・Pitch（音高）・Chroma（和音の構成音）・MFCC（音色）として出す
- **受け取り**：Player は Influence Sources（5-4）で、どの Influencer のどの特徴を受け取るかを選ぶ
- **選択**：Player はコーパスの中から、受け取った特徴と自分の直前の演奏に合う断片を選ぶ。重み付けは Balance（5-3）
- **出力**：選んだ断片を音声または MIDI で鳴らす。Player 自身の Onset・Pitch・Chroma・MFCC も Outgoing Influences として出ている
- **時間**：Server が Run で時間（Ticks）を進め、テンポ（Tempo）を管理する

## 1-3 app と abstraction

- **app（.app の付いたオブジェクト）**：画面つき。Template や App Tutorials のパッチはこれでできている。すぐ演奏できる
- **abstraction（.app の付かないオブジェクト）**：Max でパッチを組むための部品。app と同じことができ、組み合わせを自由に変えられる
- 両者の違いは Max Tutorials の「6 - Introducing User Interfaces」「7 - UI versus App」で扱われている

# 2. インストールと起動

## 2-1 インストール確認

### Package Managerで確認

- Max起動 → メニュー「Max」→「Package Manager」

- 検索欄に「somax2」と入力

- 「Somax2」が表示され、インストール済みになっていることを確認

**⚠ インストールされていない場合は「Install」ボタンをクリック。IRCAMフォーラムアカウントが必要な場合があります（無償会員可）。**

### overviewパッチを開く

- Package Manager →「Open in Finder」→「somax2.overview」を開く

- またはMaxの Extras メニュー →「somax2.overview」（追加されていれば）

- Overview が開いたら上のタブを確認：App Tutorials ／ Max Tutorials ／ Performance Strategies ／ Help Center ／ Credits（中身は6章）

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

## 2-4 MIDI の出力先

MIDI のコーパスを鳴らすには、MIDI の出力先を選びます。

- 出力先のメニューで、Mac 内蔵の **AU DLS Synth 1** を選べば、外部の機器なしで鳴る
- 外部のシンセや DAW に送る場合は、IAC Driver（Mac）または loopMIDI（Windows）を出力先にする
- メッセージで指定する場合：`midioutput device "Name of Device"`、チャンネルは `midioutput channel <0..16>`（0 は元のチャンネルのまま）

# 3. コーパス（Corpus）

コーパスは Somax2 の演奏の素材です。MIDI ファイルや音声ファイルを短い断片に区切って分析したもので、Player はこの中から断片を選んで鳴らします。コーパスに何を入れるかで、演奏の性格がほぼ決まります。

## 3-1 コーパスのファイルと名前

- コーパスは Server の **corpuspath**（コーパスの保存場所）に、.pickle（または .gz）のファイルとして保存される。音声のコーパスは .wav も一緒に保存される
- Player のコーパスのメニューには、音声のコーパスは **(A)**、MIDI のコーパスは **(M)** が頭に付いて並ぶ（例：(A) Fabbrizio2c）
- 新しく作ったコーパスがメニューに出ないときは **refresh** を押す
- 保存場所を変えるときは Server に `corpuspath /absolute/path/to/folder`

💡 ファイルやフォルダの名前に日本語や空白が入っていると、うまく読めないことがあります。英数字だけの名前にしてください。

## 3-2 MIDI からコーパスを作る

- Server パネルの一番下の **Corpus Builders** で **MIDI** を押す（somax.midicorpusbuilder が開く）
- MIDI ファイルを指定してコーパスを作る
- Max で組む場合の手順は Max Tutorials の「3 - Building a Corpus」

### MIDI の素材の選び方

- 単旋律（モノフォニック）から始めると安定しやすい

- 和声（harmonic）情報を持たせたい場合は複数パートのMIDIを使用（パートごとに別コーパスも可）

- ジャンルの特徴が明確なMIDIほどSomax2の出力がキャラクター的になる

- 自分で打ち込んだMIDIでも問題ない

## 3-3 音声からコーパスを作る

- Server パネルの **Corpus Builders** で **Audio** を押す（somax.audiocorpusbuilder が開く）
- 音声ファイル（.wav ／ .aif）を指定してコーパスを作る
- 手順は App Tutorials の「2 - Audio Corpus Builder」と、そこからリンクされている Video Tutorial 2

### 分析の仕組み

audiocorpusbuilderは音声を短い断片（セグメント）に区切り、断片ごとに次の特徴を分析して記録します。Somax2はこの特徴を単位（atom）にして、いまの演奏に合う断片を探します。

| atom | 日本語 | 何を見ているか |
|---|---|---|
| pitch | 音高 | 旋律（melodic）の手がかり |
| chroma | 和音の構成音 | 和声（harmonic）の手がかり |
| MFCC | 音色 | 音色の手がかり（v2.7.0以降。詳しくは5-6） |

⚠ v2.6.1以前のSomax2で作ったオーディオコーパスには MFCC が入っていません。audiocorpusbuilder の Version Update で新しい形式に更新できます。

## 3-4 演奏しながらコーパスを作る（Corpus Recording）

Player パネルの **Corpus Recording** を使うと、マイクなどの入力を録りながら、その場でコーパスを作れます（somax.audiorecord）。Max Tutorials の「8 - Real Time Corpus Recording」で扱われています。

| やること | メッセージ |
|---|---|
| 準備する | `audiorecord initialize <秒数>` |
| 分析に使う Influencer を選ぶ | `audiorecord source <Influencer名>` |
| 録る音声の入力を選ぶ | `audiorecord audiodevice "デバイス名"` |
| 録音の開始・停止 | `audiorecord record <1/0>` |
| 無音のあいだ止める | `audiorecord autopause <1/0>` |
| 録ったコーパスを保存する | `savecorpus <コーパス名>`（corpuspath に .wav と .pickle を書き出す） |

⚠ somax.audiorecord は「コーパスを作るための録音」です。Somax2 の演奏を録音して提出するときは、8章の方法を使います。

## 3-5 MIDI のコーパスと音声のコーパスの比較

|                    | **MIDI のコーパス (M)**                   | **音声のコーパス (A)**       |
|--------------------|------------------------------------|------------------------------|
| **出力形式** | MIDI のノート | コーパスの音声の断片をつないで再生（audiorenderer） |
| **分析情報**       | pitch（音高）・chroma（和音の構成音） | pitch・chroma、v2.7.0以降は MFCC（音色）も |
| **出力（鳴らし方）** | MIDI音源で鳴らす。Max内のシンセ、Mac内蔵のAU DLS Synth、外部シンセ、DAWのどれでもよい | コーパスの音そのものをMax内で再生する |
| **入力（Influencer）** | MIDI（キーボード・MIDIファイル）でも、オーディオ（マイク・音声ファイル）でもよい | 同左 |
| **向いている素材** | 旋律（melodic）・和音の明確な音楽             | テクスチャー・環境音・声     |
| **鳴らす Player** | somax.player | somax.player（音声は audiorenderer が鳴らす） |

# 4. Influencer（入力）

Influencer は、外からの入力を分析して Player に渡す入口です。Influencer を使わなくても Player は演奏できますが、そのときは自分の直前の演奏（internal）だけを手がかりにします。

## 4-1 MidiInfluencer

### 画面

- **Enabled**：オンにすると入力を受け付ける
- **MIDI In**：キーボードなどからの入力を使う
- **MIDI File** ／ **Read**：MIDI ファイルを読み込んで再生し、入力として使う
- **Onset ／ Pitch ／ Chroma**：入力から取り出した特徴の表示
- **MIDI Out**：入力した音を鳴らす出力先（例：AU DLS Synth 1）

### 設定（Settings）

| 項目 | メッセージ | 内容 |
|---|---|---|
| Onset Limiter | `midiinfluencer onsetlimit <ms>` | 出だしとみなす間隔の下限 |
| Chord Onset Threshold | `midiinfluencer chordthreshold <ms>` | この時間内に弾いた音を1つの和音とみなす |
| Continuous Chroma | `midiinfluencer continuouschroma <0/1>` | 和音の構成音を出だしのたびではなく連続して送る |

## 4-2 AudioInfluencer

### 画面

- **Enabled**：オンにすると入力を受け付ける
- **Audio In**：マイクなどの入力を使う
- **Audio File** ／ **Read**：音声ファイルを読み込んで再生し、入力として使う
- **Onset ／ Pitch ／ Chroma ／ MFCC**：入力から取り出した特徴の表示
- **Audio Out**、**Pan**、**Delay**、**Gain**：入力した音をそのまま聞くための出力

⚠ Max のオーディオがオフだと動きません（「Audio output is not enabled!」と出る）。

### 分析のしかた

- **音高（Pitch）**：Yin というアルゴリズムで取り出す（`yinminfreq`、`yinquality` などで調整）
- **出だし（Onset）**：Yin か Bonk のどちらかで検出する（`audioinfluencer onsetmethod <yin/bonk/external>`）
- **和音の構成音（Chroma）**：`audioinfluencer continouschroma <0/1>` で連続して送るかを選ぶ
- **音色（MFCC）**：v2.7 から（5-6）

## 4-3 Player につなぐ

Influencer を用意しただけでは Player は反応しません。Player パネルの **Influence Sources**（5-4）で、使う Influencer を選びます。

| やること | メッセージ |
|---|---|
| N 行目の入力元を選ぶ | `router N source <入力元の名前>` |
| N 行目を使う／使わない | `router N enable <1/0>` |
| 入力元を消す | `router N clear` ／ `router clearall` |

# 5. 全パラメータ詳解

Player で操作できるパラメータです。画面の名前に加えて、Help Center の somax_parameter_docs.txt にあるメッセージ名と値の範囲を書いています。実際に動かして確かめる手順は9章にあります。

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

## 5-1 演奏のしかた（Mode・Cut・Timeout）

| 画面の名前 | メッセージ（値） | 説明 |
|---|---|---|
| **Mode**（Reactive の表示） | `mode <"continuous" / "reactive">` | reactive：入力（Influencer）に反応して演奏を進める。continuous：入力がなくても演奏を続ける。画面では < > で切り替える |
| **Cut** | `cut <1/0>` | 正式名は Cut Mid-event。鳴っている音（イベント）を、次の音が出るときに途中で切るかどうか |
| **Timeout** | `timeoutenable <1/0>`、`timeout <0..∞>` | 入力が途切れてから演奏を止めるまでの時間。スイッチで有効／無効を切り替える（テンプレートでは 2.00） |
| （Settings 内） | `recombine <0/1>` | Timeout 後の振る舞い（Timeout Behaviour） |
| （Settings 内） | `timeoutrelease <0..∞>` | Timeout で止めるときの消え方の長さ。0 で従来どおり |
| （Settings 内） | `midinotebynote <0/1>` | MIDI Reactive Mode。MIDI の1音ごとに反応するか |

## 5-2 選び方（Continuity・Quality・Probability・Sparse・Taboo）

| 画面の名前 | メッセージ（値） | 説明 |
|---|---|---|
| **Continuity** | `continuity <0..∞>` | 正式名は Continuity Factor。直前に鳴らした断片の続きを選びやすくする強さ。上限はない（テンプレートでは 1.50） |
| **Quality** | `quality <0..∞>` | 正式名は Quality Threshold。候補にする断片の合い具合の下限。上げると候補が減り、止まりやすくなる。off で制限なし |
| **Probability** | `outputprobability <0..1>` | 正式名は Output Probability。各ステップで実際に音を出す確率。下げると休みが増える |
| **Sparse** | `sparse <1/0>` | オン／オフのスイッチ。働きはパラメータ一覧に説明がない（要確認） |
| （Settings 内） | `enforcetaboo <1/0>` | Enforce Taboo。直前に使った断片をしばらく使わないようにする |
| （Settings 内） | `outputfrom <1/0>` | Output Selection（要確認） |

💡 Taboo は実験的機能（Experimental）です。何個の断片のあいだ使わないかは `tabooduration <0..∞>`（0 で無効）。

## 5-3 Balance：influence の重み【最重要】

Player Controls の **Balance** に、6本のスライダーがあります。左の3本が internal（自分の直前の演奏を手がかりにする）、右の3本が external（入力を手がかりにする）です。それぞれ mel（旋律＝pitch）、harm（和声＝chroma）、mfcc（音色）の重みです。

| 色 | 画面の名前 | 手がかり | テンプレートの値 |
|---|---|---|---|
| 🟩 緑 | internal **mel** | 自分が直前に弾いた旋律 | 0.25 |
| 🟪 紫 | internal **harm** | 自分が直前に弾いた和声 | 0.25 |
| ⬜ 淡い水色 | internal **mfcc** | 自分が直前に出した音色 | 0.25 |
| 🟥 赤 | external **mel** | 入力の旋律 | 1. |
| 🟦 青 | external **harm** | 入力の和声 | 0.5 |
| 🟦 水色 | external **mfcc** | 入力の音色 | 0.5 |

スライダーの下の設定は、パラメータ一覧では次の名前です（mel・harm の4本ぶん。mfcc の2本はパラメータ一覧にまだ載っていません）。

| 画面 | メッセージ | 説明 |
|---|---|---|
| 各スライダーの値 | `weights <0..1> <0..1> <0..1> <0..1>` | internal mel・internal harm・external mel・external harm の重み |
| スライダーの on／off | `selfmelodicenable`、`selfharmonicenable`、`melodicenable`、`harmonicenable` | 層ごとに使う／使わない |
| **Memory length**（▸2） | `selfngramorder` など `<1..∞>` | 何個前までの流れを比べるか（n-gram の長さ）。大きいほど長いフレーズで一致を探す |
| （Settings 内） | `selfpeakdecay` など `<1..∞>` | Decay Time。手がかりが効き続ける時間 |

### 組み合わせの出発点（目安）

実機で確かめながら調整するための出発点です。mfcc の2本は、まず 0 にして mel・harm だけで違いを聴き、そのあと上げてみてください。

| 演奏スタイル | internal mel | internal harm | external mel | external harm |
|---|---|---|---|---|
| 入力に頼らず自分の流れで弾く | 高 | 高 | 0 | 0 |
| 入力の旋律を追いかける | 低 | 低 | 高 | 中 |
| 入力の和声に合わせる | 低 | 中 | 低 | 高 |
| 入力と自分の流れを半々に | 中 | 中 | 中 | 中 |

## 5-4 Influence Sources：どの入力を受け取るか

Player パネルの一番上の表です。行ごとに入力元を選び、列で受け取る特徴を選びます。

| 列 | メッセージ | 意味 |
|---|---|---|
| 入力元のメニュー | `router N source <名前>` | AudioInfluencer、MidiInfluencer など。使わない行は &lt;None&gt; |
| **P** | `router N pitch <1/0>` | Pitch（音高）を受け取るか |
| **O** | `router N onset <1/0>` | Onset（音の出だし）を受け取るか |
| **C** | `router N chroma <0..1>` | Chroma（和音の構成音）の重み |
| **CO** | `router N chromaonset <1/0>` | Chroma Onset。和音の変わり目を出だしとして受け取るか |
| **M** | （パラメータ一覧に記載なし） | MFCC（音色）の重み（v2.7） |
| **delay** | （記載なし） | 要確認 |
| **i/o** | `router N enable <1/0>` と思われる | その行を使うか（要確認） |
| **limiter** | `router limiter <0..1000>` | Onset Limiter。出だしとみなす間隔の下限（ms） |

## 5-5 時間・範囲・移調

| 画面の名前 | メッセージ（値） | 説明 |
|---|---|---|
| **Time Stretch** | `timestretchmode <1/0>`、`timestretch` | 再生速度。Manual で数値（テンプレートでは 1.00）を指定、Reset で戻す |
| **Beat align** | `beat enabled <1/0>` | 正式名は Beat Phase Filter。拍の位置が合う断片を選びやすくする |
| （Settings 内） | `beat gridsize <1..∞>`、`beat factor <0..∞>`、`beat hardfilter <1/0>`、`beat round <1/0>` | 拍のグリッドの細かさ、効き具合、合わない断片を完全に除くか、丸め方 |
| **Tempo**（Server） | `tempo <1..∞>` | テンポ。手で設定すると Tempo Source は None に戻る |
| **External Tempo Source**（Server） | `temposource <Player名 / Influencer名>` | テンポを Player や Influencer から受け取る |
| **Tap with Spacebar**（Server） | `enabletap <1/0>` | スペースキーでテンポを叩いて入れる |
| **Region Filter** | `region enabled <1..6> <1/0>`、`region bounds <1..6> <開始ms> <終了ms>` | コーパスのどの範囲を使うかを、6つまで決める。Editable で波形の上で範囲を動かせる |
| **State** | — | 「0 / 235」のように表示（要確認） |
| **Number of matches** | — | 特徴ごとに、いま候補になっている断片の数 |
| （Settings 内） | `transpositions <-5..6> ...`、`transpositionbias <0..1>` | 移調して使ってよい幅（-5〜+6半音）と、移調をどれだけ許すか |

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

# 6. Overview の全タブ

Overview（somax2.overview）の上に5つのタブがあります。

## 6-1 App Tutorials：画面つきの Somax2 を使う

Somax2 を「アプリ」としてすぐ使うためのチュートリアルです。終えたら Max Tutorials と Performance Strategies に進むよう案内されています。

| パッチ | 内容 | 動画 |
|---|---|---|
| **1 - First Steps with Somax2** | 全体の流れ。音声と MIDI の入力にすぐ反応させてみる | Video Tutorial 1 |
| **2 - Audio Corpus Builder** | 自分の音声素材からコーパスを作り、それで演奏する | Video Tutorial 2 |
| **3 - Script your Environment** | 自分用の環境を用意し、メッセージでパラメータを動かす | — |
| **4 - Save and Load Presets** | Player のパラメータを保存し、演奏中に呼び出す | Video Tutorial 4 |
| **5 - Using Custom Labels** | Reaper ／ Audacity でラベルを付け、コーパスを作り、ラベルで絞り込んで演奏する | Video Tutorial 5 |

## 6-2 Max Tutorials：部品（abstraction）で組む

Somax2 を Max のライブラリとして使い、自分でパッチを組むためのチュートリアルです。app と同じことができ、組み合わせを自由に変えられます。

| パッチ | 内容（タイトルから） |
|---|---|
| **1 - Basic Workflow** | 基本の流れ |
| **2 - Introducing Parameters** | パラメータの紹介 |
| **3 - Building a Corpus** | コーパスを作る |
| **4 - Mastering Somax Interaction Parameters** | 反応のしかたを決めるパラメータ |
| **5 - Advanced Players Interaction** | Player どうしのやりとり |
| **6 - Introducing User Interfaces** | 画面（UI）の部品 |
| **7 - UI versus App** | UI と app の違い |
| **8 - Real Time Corpus Recording** | 演奏しながらコーパスを作る（3-4） |

## 6-3 Performance Strategies：ひな形とレシピ

演奏の出発点になるひな形（Templates）と、特定の振る舞いを作るためのレシピ（Performance Strategies）が入っています。

| 区分 | パッチ | 内容 |
|---|---|---|
| Templates | **Template 1 Player** | Server・Player 1つ・AudioInfluencer・MidiInfluencer の基本形（2-2） |
| Templates | **Template 2 ／ 3 ／ 4 Players** | Player を2〜4つにしたもの（7章） |
| Performance Strategies | **Mimetism** | 入力を「まねる」振る舞いのレシピ |
| Performance Strategies | **Harmonization** | 入力に「和声を付ける」振る舞いのレシピ |
| Performance Strategies | **Installation** | 展示のように「自分で鳴り続ける」振る舞いのレシピ |

3つの Strategy パッチは、どれも番号つきの手順（オレンジの丸数字）に沿って動かします。共通の始め方は、① DSP（オーディオ）をオン、② START SERVER、③〜⑤ Player のパラメータを初期化（Initialize Player's parameters）して Server の Run、です。初期化の中身は、パッチの中の `p player_init` を開くと見られます。

### Mimetism：入力をまねる

- **素材**：Somax2 に付属の音声 Fabbrizio2c.wav（Fabrizio Cassol のサックスの即興）を、入力（AudioInfluencer）とコーパスの両方に使う
- **手順**：③ AudioInfluencer に `onsetlimit 0` を送る → ⑥ Fabbrizio2c.wav を再生する
- **試すこと**：⑦ AudioInfluencer の Settings で **Onset Limiter** を 500 ms、1000 ms に上げる。まねる感じは残ったまま、変化が加わる。⑧ そのときは Player の **Timeout** も上げる（`timeout 2` など）と、ペースがゆるむ
- **出力**：somax.audiorenderer（音声）

### Harmonization：入力に和声を付ける

- **素材**：入力は Fabbrizio2c.wav（サックス）。コーパスは MIDI のピアノ（Carine Bonnefoy の演奏によるジャズのコード進行）
- **手順**：③ AudioInfluencer に `onsetlimit 50` を送る → ⑥ Fabbrizio2c.wav を再生する。50 ms だと、入力とほぼ同じリズムで和音が付く
- **試すこと**：⑦ **Onset Limiter** を 200、500、1000 ms に上げて、和声付けのペースの変化を聴く。⑧ コーパスを `corpus Ligeti_Etudes.gz`（リゲティの練習曲）に替えると、ジャズの和声から現代的な和声に変わる
- **出力**：somax.midirenderer → noteout → AU DLS Synth 1（MIDI）

### Installation：Player どうしが反応し続ける

- **素材**：付属の音声 Fabbrizio2c.wav と Marco_guitar.wav（Marco Fiorini のギターの即興）を、2つの Player のコーパスにする
- **しくみ**：AudioInfluencer も MidiInfluencer も使わない。2つの Player が互いを入力にして聴き合うように初期化されていて、やりとりが止まらずに続く
- **手順**：③ Player の初期化 → ④ Run → ⑤ どちらかの Player に一度 bang を送って、やりとりを始める。何か1回のきっかけが必要で、途中で止まったときも bang で再開する
- **試すこと**：パラメータを変えてやりとりの性格を変える。自分の素材でコーパスを作って試す

### Onset Limiter（3つのパッチに共通する鍵）

AudioInfluencer の Settings にあるパラメータで、続けて来る2つの出だし（onset）のあいだの、最小の間隔（ms）を決めます。この時間内に続いた出だしは捨てられます。入力と Player の「時間の関係」を決める値で、0 にすると入力にすぐ反応し、上げるほど反応がまばらになります。メッセージは `onsetlimit <ms>`（AudioInfluencer に `prepend influence` を通して送る）。

💡 Mimetism と Harmonization は、.app と .ui のオブジェクトを混ぜて作られています。組み合わせ方で、いろいろなやりとりや演奏の形が作れることを示すためです。

## 6-4 Help Center：リファレンス

- **Max Abstractions**：12のオブジェクトの説明（付録A）
- **Max Application**：5つの .app の説明
- **Parameters Documentation**：somax_parameter_docs.txt。全パラメータのメッセージ一覧（このガイドの5章と付録Eのもと）

## 6-5 Credits

Somax2 の概要と開発者。開発は IRCAM の Music Representation チーム（Joakim Borg、Marco Fiorini ほか）。

# 7. 複数Playerでアンサンブル

## 7-1 Template 2〜4 Players

Overview → Performance Strategies → **Template 2 Players**（3、4 も同じ）を開きます。Player が2〜4つ並んだひな形です。

- 起動のしかたは Template 1 Player と同じ（2-2）。Server の Run、オーディオのオン、各 Player のコーパスと Enable
- Player ごとに違うコーパスを選ぶと、役割の違いが出しやすい
- 改造するときは、ひな形を別名で保存してから変える

## 7-2 役割の例

次は、Balance（5-3）と Influence Sources（5-4）の組み合わせで考えられる役割の例です。Player が別の Player を入力にできることは、Installation のパッチ（6-3）で確かめられます。

| 役割 | 考え方 |
|---|---|
| **リード＋フォロー** | Player1 は internal を高めにして自分の流れで弾く。Player2 は Player1 を入力元にして追いかける |
| **対話** | 2つの Player が互いを入力元にする |
| **旋律＋和声** | 一方は external mel を、もう一方は external harm を高くする |
| **重ねる** | 全 Player を continuous にして、違う素材のコーパスで層を作る |
| **人＋2つの Player** | 演奏者の入力を、2つの Player がそれぞれ別の手がかり（旋律／和声）で受け取る |

## 7-3 Player どうしのやりとり

Max Tutorials の「5 - Advanced Players Interaction」で扱われています。テンポは Server の `temposource <Player名>` で、ある Player に合わせられます。

# 8. 演奏の録音

Somax2 の演奏を録音して残す方法です。somax.audiorecord はコーパスを作るための録音なので（3-4）、演奏の録音には使いません。

Somax2 の音の出口は2通りあり、それによって録り方が変わります。

| | A：Max の中で鳴る | B：MIDI で外に出る |
|---|---|---|
| 見分け方 | パッチに somax.audiorenderer がある（例：Mimetism、Installation） | パッチに somax.midirenderer と noteout がある（例：Harmonization） |
| 録り方 | Max の Quick Record | from Max 1 で Logic に送り、Logic の音源で鳴らして録る |

## 8-1 Quick Record（Max の中で鳴る音）

Max のメニュー **Extras → Quick Record** は、Max のオーディオから出ている音をそのままファイルにします。パッチを書き換える必要はありません。

- **Choose a directory** で保存先を選ぶ
- **Ch 1** を 1、**Ch 2** を 2 にする（ステレオ）
- **Record** で録音開始、もう一度押して停止
- Sample rate（44100 など）と Sample type（16-bit integer など）も選べる

⚠ Quick Record に入るのは Max のオーディオから出る音だけです。noteout で Max の外のシンセ（AU DLS Synth など）を鳴らしている音は入りません。

## 8-2 from Max 1 で Logic に送る（MIDI で外に出る音）

- パッチの noteout の出力先のメニュー（初めは AU DLS Synth 1）を **from Max 1** に替える
- Logic でソフトウェア音源のトラックを作ると、Somax2 の MIDI でその音源が鳴る
- Logic のトラックを録音待機にして録る。MIDI として録れるので、あとから音色も変えられる

## 8-3 Logic でまとめる

Harmonization のように、入力（サックス）は Max の中で、Somax2（ピアノ）は MIDI で外に出るパッチでは、両方を同時に録って Logic でまとめます。

- Logic で録音を始め、続けて Quick Record の Record を押してから、パッチを鳴らす
- Quick Record のファイルを Logic のオーディオトラックに置き、サックスの波形の頭とピアノの MIDI の頭を合わせる
- 音量を整え、ファイル → バウンス → プロジェクトまたはセクション（File → Bounce → Project or Section）で書き出す

💡 Quick Record のファイルは、どのパッチのものでも Logic に入れて、音量を整えたり他の録音と重ねたりできます。

## 8-4 ほかの方法

- **sfrecord~**：Max のパッチの中で録る。`[sfrecord~ 2]` に最終出力をつなぎ、`open ファイル名.wav` → `1` で開始、`0` で停止
- **BlackHole**：Max の音声を、仮想オーディオデバイスで DAW の入力に送って録る（IAC Driver は MIDI 専用なので音声には使えない）

# 9. 手で確かめる

5章の説明を読むだけでは、パラメータが音にどう効くのかはつかめません。この章では、Template 1 Player を使って、1つずつ動かしながら確かめていきます。

## 9-0 確かめ方の決まり

- **一度に変えるのは1つだけ**。2つ同時に変えると、どちらが効いたのか分からなくなる
- **毎回、同じ3か所を見る**

| 見るところ | 場所 | 分かること |
|---|---|---|
| 入力の特徴 | AudioInfluencer の Onset ／ Pitch ／ Chroma ／ MFCC の表示 | Somax2 が入力をどう聴いているか |
| 候補の数 | Player1 の **Number of matches**（Balance と同じ色の数字が6つ並ぶ） | どの手がかりで、いくつの断片が候補になっているか |
| 音 | スピーカー | 実際にどう変わったか |

- **記録を残す**：試すたびに、変えたもの・見えたこと・聴こえたことを1行ずつ書く（9-9 の記録表）

### 準備

- Overview → Performance Strategies → **Template 1 Player** を開く
- Server の Run をオン、Max のオーディオをオン
- Player1 のコーパスに **音声のコーパス (A)** を選ぶ（例：(A) Fabbrizio2c）。MFCC は音声から計算するので、この章では音声のコーパスを使う
- AudioInfluencer の **Enabled** をオンにし、Player1 の Influence Sources の1行目で **AudioInfluencer** を選ぶ
- 入力は2通り用意しておく。**Audio In**（マイク）と、**Audio File** ／ **Read**（音声ファイル）

💡 始める前に、Balance の6本の値を書き写しておくと、いつでも元に戻せます（テンプレートの値は 0.25 ／ 0.25 ／ 0.25 ／ 1. ／ 0.5 ／ 0.5）。

## 9-1 入力の4つの特徴を見る

**目的**：Somax2 が音を「出だし・高さ・和音・音色」の4つに分けて聴いていることを、目で見る。

**操作**：マイク（Audio In）に向かって、次の音を順に出す。
1. 「あー」と一定の高さで歌う
2. 高さを上下させて歌う
3. 手を叩く
4. 「しー」とささやく
5. 楽器があれば和音を弾く

**見るところ**：AudioInfluencer の Onset ／ Pitch ／ Chroma ／ MFCC の表示

**確かめること**
- 手を叩いたとき、どの表示が動くか。Pitch は動くか
- 「あー」と「しー」で、MFCC の表示はどう違うか
- 和音を弾いたとき、Chroma のどこが光るか

## 9-2 手がかりを1本だけにする

**目的**：Balance の6本が、それぞれ何を手がかりにしているかを聴き分ける。

**操作**：Balance の6本のうち、1本だけを 1 にして、残りの5本を 0 にする。入力は同じ音声ファイルを繰り返し使う。次の順に1本ずつ試し、それぞれ30秒ほど聴く。

| 試す順 | 1 にするスライダー | 手がかり |
|---|---|---|
| ① | external **mel**（赤） | 入力の旋律 |
| ② | external **harm**（青） | 入力の和声 |
| ③ | external **mfcc**（水色） | 入力の音色 |
| ④ | internal **mel**（緑） | 自分が直前に弾いた旋律 |

**見るところ**：Number of matches の、その色の数字。ほかの色の数字

**確かめること**
- ①〜③で、入力にいちばん「合わせてくる」と感じたのはどれか
- ④（internal だけ）では、入力を変えても演奏は変わるか

## 9-3 音色（MFCC）で反応させる

**目的**：v2.7 で加わった MFCC が、高さではなく音色に反応することを確かめる。

**操作**
1. Balance を external **mfcc** だけ 1、残りを 0 にする
2. マイクに向かって、ささやく → 手を叩く → 歌う、を順に繰り返す
3. 次に external **mel** だけ 1 にして、同じことをする

**見るところ**：AudioInfluencer の MFCC の表示と、Player1 の Outgoing Influences の MFCC の表示

**確かめること**
- mfcc だけのとき、ささやくと Somax2 はどんな断片を返してくるか。手を叩いたときと違うか
- mel だけのとき、ささやきや手拍子に反応するか
- 入力の MFCC の表示と、Player1 の MFCC の表示は似てくるか

💡 コーパスの素材の音色の幅が狭いと、差は出にくくなります。声やいろいろな音が入った素材でコーパスを作ると、MFCC の効き方がよく分かります（3-3）。

## 9-4 internal と external の釣り合い

**目的**：「自分の流れ」と「入力」のどちらに従うかを、釣り合いで変えられることを確かめる。

**操作**
1. external の3本を 0、internal の3本を 1 にする
2. internal の3本を 0、external の3本を 1 にする
3. 全部を 0.5 にする

**確かめること**
- 1 のとき、入力を止めても演奏は続くか（Mode が reactive のままだと止まることもある。そのときは 9-8 の Mode を参照）
- 2 と 3 で、入力への付いてき方はどう違うか

## 9-5 Onset Limiter：反応の間隔

**目的**：入力の「出だし」をどれだけ間引くかで、反応のペースが変わることを確かめる。

**操作**：AudioInfluencer の Settings で **Onset Limiter** を 0 → 200 → 500 → 1000 ms と変える。入力は同じ音声ファイル。

**見るところ**：AudioInfluencer の Onset の点滅、演奏のペース

**確かめること**
- 値を上げると、Onset の点滅の数はどう変わるか
- 0 のときと 1000 ms のときで、Somax2 の「まね方」はどう違うか（Mimetism のパッチの⑦と同じ実験）

## 9-6 Memory length：どれだけ前まで比べるか

**目的**：何個前までの流れを比べるかで、候補の数と演奏のつながり方が変わることを確かめる。

**操作**：external mel の下の Memory length（▸2）を 1 → 2 → 4 → 8 と変える。

**見るところ**：Number of matches の赤の数字

**確かめること**
- 値を上げると、候補の数は増えるか、減るか
- 長くしたとき、入力のフレーズに対する返し方はどう変わるか

## 9-7 Continuity と Quality：つながりと選び方

**目的**：直前の続きを選ぶ強さと、候補の合い具合の下限を確かめる。

**操作**
1. **Continuity** を 0 → 1.5 → 5 と変える
2. **Quality** を off → 小さい値 → 大きい値と変える

**見るところ**：音、Number of matches、Player1 の **State**（いま使っている断片の番号と思われる。要確認）

**確かめること**
- Continuity を上げると、State の番号の進み方はどう変わるか（順番に進むか、飛ぶか）
- Quality を上げると、候補の数と演奏の止まり方はどう変わるか

## 9-8 スイッチ類：Mode・Cut・Sparse

| 操作 | 確かめること |
|---|---|
| **Mode** を Reactive ↔ Continuous（< > で切り替え） | 入力を止めたとき、演奏は続くか |
| **Cut** をオン ↔ オフ | 鳴っている音が途中で切れるか。音の重なり方はどう変わるか |
| **Sparse** をオン ↔ オフ | 何が変わるか（パラメータ一覧に説明がない。気づいたことを記録する） |

## 9-9 記録表

試すたびに1行書きます。うまくいかなかったことも書きます。この記録が、そのまま理解の跡になります。

| 何を変えたか | 前の値 → 後の値 | 見えたこと（表示・数字） | 聴こえたこと |
|---|---|---|---|
| 例：Balance を external mfcc だけにした | 全部 → mfcc 1 | ささやくと水色の数字が増えた | 息のような音の断片が返ってきた |
| | | | |
| | | | |

⚠ この章の「確かめること」は、答えを決めていない問いです。授業で確かめた結果は、順次このガイドに書き足していきます。

# 10. 付録

## A. オブジェクト一覧

| オブジェクト | 役割 |
|---|---|
| somax.server ／ .app | 全体を動かす中心。Run、テンポ、corpuspath |
| somax.player ／ .app | 演奏するエージェント |
| somax.audioinfluencer ／ .app | 音声の入力を分析して渡す |
| somax.midiinfluencer ／ .app | MIDI の入力を分析して渡す |
| somax.audiorenderer | 選んだ断片を音声で鳴らす |
| somax.midirenderer | 選んだ断片を MIDI で出す |
| somax.audiocorpusbuilder | 音声ファイルからコーパスを作る |
| somax.midicorpusbuilder | MIDI ファイルからコーパスを作る |
| somax.audiorecord | 演奏しながら録ってコーパスにする |
| somax.regions | コーパスの範囲を扱う（要確認） |
| somax.filter | 出力をラベルで絞り込む（v2.7） |
| somax.atom ／ .app | ラベルを atom として扱う（v2.7） |

## B. Overview 対応表

| タブ | 入っているもの | 使いどころ |
|---|---|---|
| App Tutorials | 1 First Steps ／ 2 Audio Corpus Builder ／ 3 Script your Environment ／ 4 Save and Load Presets ／ 5 Using Custom Labels | 最初に。画面つきで使い方を覚える |
| Max Tutorials | 1 Basic Workflow 〜 8 Real Time Corpus Recording | 自分でパッチを組むとき |
| Performance Strategies | Template 1〜4 Players ／ Mimetism ・ Harmonization ・ Installation | 演奏の出発点、振る舞いのレシピ |
| Help Center | オブジェクトの説明、somax_parameter_docs.txt | 調べるとき |
| Credits | 概要と開発者 | — |

## C. トラブルシューティング

| 症状 | 確認・対処 |
|---|---|
| **動かない・反応しない** | Server が RUNNING か。Player の Corpus の Enable がオンか。入力を使うなら Influencer の Enabled と、Player の Influence Sources で選んでいるか |
| **音が出ない（音声）** | Max のオーディオがオンか（「Audio output is not enabled!」が出ていないか）。Audio Out のチャンネル |
| **音が出ない（MIDI）** | MIDI の出力先（AU DLS Synth 1 など）を選んでいるか。外部に送る場合は IAC Driver（Mac）／ loopMIDI（Windows） |
| **すぐ止まる（reactive）** | 入力が来ているか。Timeout の値と、Timeout のスイッチ |
| **変化しない・単調** | Continuity を下げる。Balance の external を上げて入力に反応させる。コーパスの素材を変える |
| **止まりがち** | Quality を off にする。Region Filter で範囲を狭めすぎていないか |
| **コーパスがメニューに出ない** | refresh を押す。corpuspath の場所に保存されているか。ファイル名に日本語や空白がないか |
| **作るのに時間がかかる** | 素材が長すぎる可能性。5〜10分程度から始める |

## D. 参考リンク

- IRCAM Forum Somax2公式　https://forum.ircam.fr/projects/detail/somax2/

- Somax2 GitHub　https://github.com/DYCI2/Somax2

- Somax2 プロジェクトページ（IRCAM）　http://repmus.ircam.fr/somax2

- Somax2 リリースノート（v2.7.0のMFCC・atom）　https://github.com/DYCI2/Somax2/releases

- 日本語参考記事（DSガレージ）　https://note.com/dsgarage/n/n7c138a3fbec4

- Max/MSP公式　https://cycling74.com/

## E. 主なメッセージ（somax_parameter_docs.txt より）

Max でパッチを組むときや、メッセージで操作するときに使います。全項目は Help Center の somax_parameter_docs.txt にあります。

| 対象 | やること | メッセージ |
|---|---|---|
| Server | 起動 ／ Run | `initialize` ／ `active <1/0>` |
| Server | テンポ ／ テンポの入力元 | `tempo <1..∞>` ／ `temposource <名前>` |
| Server | コーパスの保存場所 | `corpuspath /path/to/folder` |
| Player | 有効にする | `enabled <1/0>` |
| Player | コーパスを選ぶ ／ 一覧を更新 | `corpus symbol <名前>` ／ `corpus refresh` |
| Player | モード | `mode <continuous / reactive>` |
| Player | 重み（4層） | `weights <0..1> <0..1> <0..1> <0..1>` |
| Player | 音を出す確率 | `outputprobability <0..1>` |
| Player | 1回出力させる | `bang` |
| Player | N 番目の断片へ飛ぶ ／ ランダムに飛ぶ | `jump N bang` ／ `jump -1 bang` |
| Player | 入力を手で与える | `influence pitch <0..127>` ／ `influence chroma <12個の0..1>` |
| Player | パラメータをすべて表示 | `dump` |
| Player（音声出力） | 鳴らす ／ 音量 | `audiooutput enabled <1/0>` ／ `audiomixer gain <-70..6>` |
| Player（MIDI出力） | 出力先 ／ チャンネル | `midioutput device "名前"` ／ `midioutput channel <0..16>` |
| AudioInfluencer | 有効にする ／ 出だしの検出方法 | `audioinfluencer enabled <1/0>` ／ `audioinfluencer onsetmethod <yin/bonk/external>` |
| MidiInfluencer | 有効にする ／ 和音とみなす時間 | `midiinfluencer enabled <1/0>` ／ `midiinfluencer chordthreshold <ms>` |

---

## 要確認リスト（授業で検証中）

以下は実機での動作確認が必要な項目です。授業で学生と触りながらブラッシュアップします。

- [ ] **Sparse** — スイッチで何が切り替わるか（パラメータ一覧に説明なし）
- [ ] **Output Selection（outputfrom）** — 何を選ぶ設定か
- [ ] **Influence Sources の M ／ delay ／ i/o 列** — パラメータ一覧に記載なし
- [ ] **Pitch match（mod12）** — 意味
- [ ] **State の表示（0 / 235）** — 何の数か
- [ ] **Timeout の単位** — 秒か
- [ ] **somax.regions** — 役割
- [ ] **player_init の中身** — 3つの Strategy パッチで、Player のどのパラメータをどう初期化しているか
- [ ] **入力と素材の組み合わせ** — MIDI のコーパスを音声入力で、音声のコーパスを MIDI 入力で反応させられるか（3-5 の表）
- [x] **授業環境のバージョン** — 大学のPCは v2.7
- [x] **Mimetism ／ Harmonization ／ Installation の手順** — パッチの画面で確認（6-3）
- [x] **Player を別の Player の入力にできるか** — できる（Installation）
- [x] **Region ／ MFCC ／ Cut ／ Continuity の範囲 ／ CO 列 ／ Memory length** — パラメータ一覧と画面で確認（5章）

Somax2活用ガイド　完全版
