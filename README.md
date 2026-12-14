[English ↓](#english)

# ACE Music Flash Prompter

「サビで急に音が大きくなる。でも、歌っている人は相変わらずぼそぼそしている」

こんな言い方から、[ACE Music V1 Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash) の **Caption** に貼れる英語の曲調説明を作るCodex用スキルです。手持ちの歌詞に曲の長さを添えると、原文を残して構成タグを加えた **Lyrics** も作れます。

幅広いジャンルに使えます。なかでも、日本の音楽とロックは、同じジャンルの中で何を聴かせたいかまで掘り下げました。たとえば昭和のアイドル歌謡なら、素朴な歌声の合間に生バンドの管楽器が応え、間奏では弦が前奏の旋律を拾う。そんな伴奏の面白さも言葉にできます。

## 使ってみる

1. GitHubの **Code → Download ZIP** から取得して展開します。
2. [skills/ace-music-flash-prompter](skills/ace-music-flash-prompter) をフォルダーごとCodexのスキル保存先にコピーします。この環境の例では `~/.codex/skills/ace-music-flash-prompter/SKILL.md` の隣に `agents` と `references` が並びます。
3. Codexで新しい会話を開き、次のように頼みます。

> $ace-music-flash-prompter で、80年代のMTVで流れていたような、軽快で踊れるアメリカのポップス。英語のCaptionだけ。

```text
Upbeat mid-80s American dance-pop with a playful English lead vocal. A springy synth bass bounces against clipped guitar and crisp handclaps. The beat pauses for a breath, then a bright, singable chorus lands with a big snare and answering harmonies.
```

返ってきた文をComfyUIなどのFlashワークフローのCaption欄へ貼ります。音楽生成はお使いの環境で行います。このリポジトリにはモデルやカスタムノードは含まれません。

## 自分の歌詞を120秒の曲にする

> Dinosaur Jr.を参考に、哀愁のある轟音トリオ。120秒。声は10/100、演奏は100/100。サビでも声を張らず、最後のギターソロを一番の聴きどころに。下の歌詞は変えず、構成タグだけ足して。

この依頼の下に歌詞を貼ります。参考名は歌い方や奏法に置き換えます。次は短いオリジナル歌詞を使った出力例です。

**Caption**

```text
A dry, slightly nasal Japanese vocal half-sings a wistful tune just above a mumble. The voice stays conversational through the chorus while one biting fuzz guitar and live drums surge around it. The bass fills out the chords as the guitar takes the vocal melody into a long closing solo. Slow bends spill into feedback.
```

**Lyrics**

```text
[Intro - Fuzz Guitar]
[Verse - Half-Sung Drawl]
引っ越しの朝に
アンプだけ残した

[Chorus - Same Quiet Voice, Full Band]
もう一度だけ
この部屋を鳴らそう
[Extended Guitar Solo]
[Outro - Feedback]
```

**声と楽器の勢いは別々に指定できます。** 上の例では、サビの高揚感をギターとドラムが作り、歌声は最後まで普段の話し声に近いままです。逆に「ピアノは静かに、声だけ力強く」でも構いません。数字はLLMが演奏の言葉に変換する目安です。

120 BPM、4/4なら120秒は60小節相当です。最後の16小節をソロ、4小節を余韻にすれば、ソロは約80秒地点から始まる計算です。秒数は生成側にも設定してください。実際の尺やタグの位置、声質、楽器の再現には幅があります。

|やりたいこと|頼み方|
|---|---|
|曲調だけ作る|「歌詞は自分で書くのでCaptionだけ」|
|手持ちの歌詞を構成する|「この歌詞で90秒。サビの後に短い間奏を入れて」|
|既存タグも維持する|「Lyricsは完全保持。演奏の指示はCaptionに」|
|作詞も任せる|「最終電車を逃した二人の日本語デュエット。2番まで作詞して」|
|インストにする|「声ネタなし。ベルの短い旋律がドロップで広がるKawaii Future Bass」|

## どんなジャンルに使える？

|資料|編曲例|聴きどころ|
|---|---:|---|
|[ポップスと一般ジャンル](skills/ace-music-flash-prompter/references/sound.md)|43|MTV時代のダンスポップ、AOR、ジャズ、カントリー、ブルース、ラテン、クラシック。踊れる低音と甘いハモリを選び分ける|
|[日本の音楽](skills/ace-music-flash-prompter/references/japan.md)|38|昭和歌謡、演歌、ニューミュージック、シティポップ、J-POP、邦楽ロック、アニメの劇中バンド。津軽三味線の強い撥と小唄の爪弾きも書き分ける|
|[ギターとバンド](skills/ace-music-flash-prompter/references/rock.md)|27|60年代のサイケからパンク、グランジ、シューゲイザー、メタル、ミクスチャーへ。歌のフック、音程の濁り、長いソロのどれを前に出すか|
|[ビートと電子音](skills/ace-music-flash-prompter/references/beats.md)|34|R&B、ラップ、ジャズヒップホップ、ハウス、エレクトロニカ、アンビエント、ゲーム音楽。拍を緩めてもピアノの音は澄んだままにできる|

**編曲例142項目**は、組み合わせて使えるアイデアです。掲載外のスタイルも頼めます。「シティポップのコードをドラムンベースの上に」「ラップの直後に短い叫び、サビは長く伸ばす歌」のように、どの楽器や区間に何を任せるかを伝えると、狙いが明確になります。

[スキル本体](skills/ace-music-flash-prompter/SKILL.md)から、必要に応じて[歌詞と構成](skills/ace-music-flash-prompter/references/arrangement.md)、[ComfyUIのプランとABC楽譜](skills/ace-music-flash-prompter/references/controls.md)、[公式200作例の索引](skills/ace-music-flash-prompter/references/examples.tsv)を参照します。索引は[公式データ](https://github.com/ACE-Music/ACE-Music-V1-Flash/blob/main/acemusic/data/examples.json)の28分類・88スタイルを収録し、構成タグは抜粋です。各ジャンルの生成精度や学習曲を示す資料ではありません。

---

## English

**ACE Music Flash Prompter** is a Codex skill that turns a song idea into an English **Caption** for [ACE Music V1 Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash). Give it lyrics and a target duration and it can also prepare a separate **Lyrics** field with section tags. The skill covers a broad range of genres, with extra detail for Japanese music and rock.

Try describing what you want to hear in everyday language. “The chorus gets huge, but the singer still sounds like he’s talking to himself” tells the skill which part of the band should carry the change.

### Getting started

1. Choose **Code → Download ZIP** on GitHub and extract the archive.
2. Copy the entire [skills/ace-music-flash-prompter](skills/ace-music-flash-prompter) folder into your Codex skills directory. For example, if you use `~/.codex/skills/`, you should have `~/.codex/skills/ace-music-flash-prompter/SKILL.md` alongside the `agents` and `references` directories.
3. Start a new Codex conversation. The skill instructions are primarily in Japanese. You can ask in English.

> Use $ace-music-flash-prompter for an upbeat American pop single you might have seen on MTV in the mid-80s. Give me just the Caption.

```text
Upbeat mid-80s American dance-pop with a playful English lead vocal. A springy synth bass bounces against clipped guitar and crisp handclaps. The beat pauses for a breath, then a bright, singable chorus lands with a big snare and answering harmonies.
```

Paste the result into the Caption field of your Flash workflow. You run audio generation separately in ComfyUI or another Flash environment. The repository contains the prompting skill only.

### Arrange your lyrics for two minutes

> Use Dinosaur Jr. as a reference for a bittersweet, loud three-piece band. Aim for 120 seconds. Vocal energy 10/100, band energy 100/100. Keep the singer subdued even in the chorus. Make the closing guitar solo the high point. Preserve my words and add section tags.

Paste your lyrics below the request. The skill translates the reference into performance details. Here is a short example with original lyrics.

**Caption**

```text
A dry, slightly nasal English vocal half-sings a wistful tune just above a mumble. The voice stays conversational through the chorus while one biting fuzz guitar and live drums surge around it. The bass fills out the chords as the guitar takes the vocal melody into a long closing solo. Slow bends spill into feedback.
```

**Lyrics**

```text
[Intro - Fuzz Guitar]
[Verse - Half-Sung Drawl]
Moving day at sunrise
Just the amp left on the floor

[Chorus - Same Quiet Voice, Full Band]
One more time
Let me hear this room roar
[Extended Guitar Solo]
[Outro - Feedback]
```

**Vocal energy and instrumental energy are independent.** You can also ask for a powerful voice over a softly played piano. The numbers are cues for the language model. Flash receives descriptive text.

At 120 BPM in 4/4, two minutes gives you 60 bars. Reserving 16 bars for the solo and four for the ending puts the solo near the 80-second mark. Set the duration in your generation workflow as well. Timing, section boundaries, vocal delivery and instrument sounds can vary.

|Goal|Try asking for|
|---|---|
|Caption only|“I’ll write the words. Give me just the Caption.”|
|Arrange existing lyrics|“Fit these lines into 90 seconds with a short instrumental break after the chorus.”|
|Preserve every tag|“Keep Lyrics exactly as supplied. Put all performance directions in the Caption.”|
|Write a song|“Write two verses and a chorus for a Japanese duet about missing the last train.”|
|Instrumental|“Kawaii future bass with a toy bell motif that opens up at the drop. No vocal samples.”|

### What’s inside

|Reference|Ideas|What to listen for|
|---|---:|---|
|[Pop and other genres](skills/ace-music-flash-prompter/references/sound.md)|43|MTV-era dance-pop, soft rock, jazz, country, blues, Latin styles and classical music. Choose a danceable bass line or close vocal harmonies.|
|[Japanese music](skills/ace-music-flash-prompter/references/japan.md)|38|Showa-era pop, enka, New Music, city pop, J-pop, Japanese rock and anime bands. Contrast forceful Tsugaru shamisen strokes with gentle kouta fingerpicking.|
|[Guitars and bands](skills/ace-music-flash-prompter/references/rock.md)|27|Psychedelia, punk, grunge, shoegaze, metal and rap rock. Decide whether the listener remembers the sung hook, the clash of guitar notes or the closing solo.|
|[Beats and electronics](skills/ace-music-flash-prompter/references/beats.md)|34|R&B, rap, jazz hip-hop, house, electronica, ambient and game scores. Keep the groove loose while preserving a clear piano sound.|

The **142 arrangement ideas** are starting points. Try a style outside the tables, blend city pop chords with drum and bass, or switch from tightly phrased rap to a sustained sung chorus.

The [skill](skills/ace-music-flash-prompter/SKILL.md) consults [lyrics and arrangement](skills/ace-music-flash-prompter/references/arrangement.md), [ComfyUI plans and ABC notation](skills/ace-music-flash-prompter/references/controls.md) and an [index of 200 official examples](skills/ace-music-flash-prompter/references/examples.tsv) as needed. The index covers 28 families and 88 style labels from the [official examples](https://github.com/ACE-Music/ACE-Music-V1-Flash/blob/main/acemusic/data/examples.json) and includes selected section tags. These counts describe the references. They do not measure generation quality or establish what music the model trained on.
