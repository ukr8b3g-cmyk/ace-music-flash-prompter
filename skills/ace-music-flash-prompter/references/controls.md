# Flash の制御と修正

## ComfyUI公式テンプレート

確認基準は2026年12月14日の [公式ワークフロー](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/audio_ace_music_flash.json) と [ノード実装](https://github.com/Comfy-Org/ComfyUI/blob/master/comfy_extras/nodes_ace.py)。別の版や拡張なら、提供されたグラフの配線と入力を先に確認する。

- Captionは必須。日本語の歌なら Japanese vocals と明示し、Lyricsに日本語を置く。Max Durationは秒で最大600。早く終わることがある。実際の長さはGenerate Musicのseconds出力が空の音声潜在に渡す。
- 公式例では Generate ABC が楽譜とYAMLのplanを作り、Generate Musicへ両方を渡す。接続時は後段の Plan mode を use supplied plan にする。後段で generate を選ぶと受け取ったプランを使わない。
- 楽譜を省く比較なら前段をバイパスして後段の generate missing ABC をオフ。オンなら後段で不足した楽譜を作る。前段の楽譜が届いているときにオフにするだけでは楽譜なしにならない。
- BPMをCaptionに書くのは希望値。指定をプランへ反映したいときは、Generate ABC 側の Plan mode で use supplied plan を選び、生成済みプランを基に bpm や language を修正して楽譜も再生成する。例として bpm を 128、language を ja にする。実音のテンポや発音は要確認。既存の調・拍子・尺と矛盾させない。CLI/API専用引数はCaptionに混ぜない。
- loop_depth は共有層を通る回数。手元の標準値は2。数を増やせば改善するとは限らない。比較では各段のSeedとサンプラー条件を揃え、一要素ずつ変更。生成の実行は別途依頼された場合のみ。

## Captionが反映されないとき

原文、生成プラン、実音を分けて調べる。[確認版のComfyUI処理](https://github.com/Comfy-Org/ComfyUI/blob/30764800f2e3f7459de852f2e9230c7beae1b386/comfy/text_encoders/ace_music_flash.py)では、有効な plan.caption があれば音声化でそちらが使われる。以前のプランを再利用する場合は、その中のcaptionも更新。言語違いなら language を確認。楽器が増えたら、プランに追加された音から調べる。独奏は楽器名、奏法、休符の位置を短く指定し、他の楽器を例示しない。

作曲LMの入力は確認版では先頭4,096文字。整形したCaptionと歌詞に見出しや改行も加わる。空欄やタグのみの歌詞は作曲LM側で [Instrumental] にまとまるので、重要な変化はCaptionにも残す。音声化側のトークン上限とは別。特定ジャンルに最適な設定値や、楽譜を使えば必ず改善するという保証はない。

## ABCを頼まれたとき

元の楽譜がある場合は拍子、基準音長、調号、声部、コード位置を読む。歌詞のタグやプランとは別欄にする。例は構文説明用の単旋律で、Flashの生成楽譜との互換性は未検証。

    X:1
    M:4/4
    L:1/8
    Q:1/4=120
    K:C
    "C"C2 E2 G2 E2 | "G"D2 G2 B2 G2 | "Am"A2 E2 C2 E2 | "F"F4 E2 D2 |

各小節は8分音符8個分。z は休符、引用符内はコード。実用時はモデルが出力したABCのヘッダーと声部を土台に、各声部の合計拍数とコードの切り替わりを確認。旋律を保持したい場合はリズムや音高を無断変更しない。

## 症状別に最初に試す変更

|症状|確認と変更|
|---|---|
|歌詞が詰まる、終盤が欠ける|上限と歌詞量を確認。保持時は尺を延ばすか間奏を減らし、作詞時は長い行を整理|
|長い空白がある|歌詞量と尺を合わせる。新規作詞ならフックを再掲、原文保持なら尺を短くする案|
|サビが弱い|サビだけを重くせず、直前を薄くして対比。サビで広がる楽器を指定|
|歌手が混ざる|一節一人にして交代を減らす。Captionとタグ両方で役割を合わせる|
|指示まで歌われる|丸括弧と裸の説明文を確認し、演奏指示を角括弧内へ移す|
|BGMに声が入る|歌詞欄の残りとコーラス系の語を確認。主旋律の楽器を明記|
|同じ構成に戻る|固定した楽譜・プランの有無を確認。曲調を残してABCのSeedだけを変える|

## 根拠の区別

[公式ガイド](https://github.com/ACE-Music/ACE-Music-V1-Flash/blob/main/docs/PROMPTING.md) は記法と単体版の制約、公式テンプレートは配線の根拠。索引は [ACE-Music公式作例](https://github.com/ACE-Music/ACE-Music-V1-Flash/blob/main/acemusic/data/examples.json) の分類とタグ抜粋。作詞上の目安と改善策は提案。RedditやX、旧ACE-Step、別実装の情報を使う場合は対象モデル・版・条件を確認し、未検証の手法は比較候補として示す。
