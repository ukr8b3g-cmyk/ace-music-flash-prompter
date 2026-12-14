[English ↓](#english)

# ACE Music Flash Prompter

[ACE Music V1 Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash) 向けの音楽生成プロンプトを作成・調整する、LLM用のスキルです。

作りたい曲のジャンルや雰囲気、参考にしたいアーティスト、楽器編成、歌唱スタイルなどを伝えると、英語の曲調説明 **Caption** と、歌詞や曲の構成を記した **Lyrics** を作成できます。

[公式プロンプトガイド](https://github.com/ACE-Music/ACE-Music-V1-Flash/blob/main/docs/PROMPTING.md)と公開作例をベースに、幅広いジャンルに対応しています。特に日本のポピュラー音楽と欧米のロック・ポップスに力を入れています。

- **日本のポピュラー音楽**　J-POP、J-ROCK、ニューミュージック、シティポップ、昭和歌謡、アイドル、アニメソング
- **欧米のロック・ポップス**　1960年代以降のロック、ハードロック、パンク、ニューウェーヴ、オルタナティブロック、グランジ、MTV時代のポップス
- **ジャンルを横断する音楽**　ファンク、ソウル、ヒップホップ、R&B、ジャズ、ミクスチャーロック
- **電子音楽・インストゥルメンタル**　エレクトロニカ、アンビエント、EDM、Kawaii Future Bass、ゲーム音楽、映画音楽

同じジャンルでも、年代、楽器編成、奏法、録音の質感によって異なる特徴をプロンプトに反映できます。たとえば、70年代のニューミュージックを現代のクリアな録音で、といった組み合わせも指定できます。

新しく作詞するほか、手持ちの歌詞を維持しながら、指定した曲の長さに合わせて Verse、Chorus、Bridge、Guitar Solo などの構成タグを追加できます。

## 試聴

[▶ 京橋 ― Kawaii Future Bass を聴く（MP3・約2分）](https://raw.githubusercontent.com/ukr8b3g-cmyk/ace-music-flash-prompter/main/samples/kyobashi-kawaii-future-bass.mp3) ｜ [音声ファイル](samples/kyobashi-kawaii-future-bass.mp3)

手持ちの歌詞と120秒の指定から、このスキルでCaptionと構成タグ付きのLyricsを作り、ComfyUIでACE Music V1 Flashを使って生成しました。ベルの音と、サビのあとに弾むシンセが聴きどころです。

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

> 120秒のギターロック。声は40/100、演奏は90/100。サビで伴奏を広げて、最後のギターソロを一番の聴きどころに。下の歌詞は変えず、構成タグだけ足して。

この依頼の下に歌詞を貼ります。次は短いオリジナル歌詞を使った出力例です。

**Caption**

```text
Melodic guitar rock with a warm, steady lead vocal in Japanese. The singer maintains the same gentle delivery as the fuzz guitar opens into broad chords and the drums switch to crashing cymbals. The bass fills out the chords as the guitar takes the vocal melody into a long closing solo. Slow bends spill into feedback.
```

**Lyrics**

```text
[Intro - Fuzz Guitar]
[Verse - Warm Lead]
引っ越しの朝に
アンプだけ残した

[Chorus - Steady Vocal, Full Band]
もう一度だけ
この部屋を鳴らそう
[Extended Guitar Solo]
[Outro - Feedback]
```

**声と楽器の勢いは別々に指定できます。** 上の例では、サビの高揚感をギターとドラムが作り、歌声は穏やかなままです。逆に「ピアノは静かに、声だけ力強く」でも構いません。数字はLLMが演奏の言葉に変換する目安です。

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
|[ポップスと一般ジャンル](skills/ace-music-flash-prompter/references/sound.md)|70|MTV時代のダンスポップ、AOR、ジャズ、カントリー、ブルース、ラテン、クラシック。踊れる低音と甘いハモリを選び分ける|
|[日本の音楽](skills/ace-music-flash-prompter/references/japan.md)|88|昭和歌謡、演歌、ニューミュージック、シティポップ、J-POP、邦楽ロック、アニメの劇中バンド、ネット発の歌い手やVTuber。津軽三味線の強い撥と小唄の爪弾きも書き分ける|
|[ギターとバンド](skills/ace-music-flash-prompter/references/rock.md)|64|60年代のサイケからパンク、グランジ、シューゲイザー、メタル、ミクスチャーへ。歌のフック、音程の濁り、長いソロのどれを前に出すか|
|[ビートと電子音](skills/ace-music-flash-prompter/references/beats.md)|55|R&B、ラップ、ジャズヒップホップ、ハウス、エレクトロニカ、アンビエント、ゲーム音楽。拍を緩めてもピアノの音は澄んだままにできる|
|[ポッドキャスト](skills/ace-music-flash-prompter/references/production.md#ポッドキャスト)|8|番組のオープニング、雑談・解説・実話のBGM、ひとり語り、対談、ジングル、エンディング。声を別録りする場合にも対応|

[歌唱](skills/ace-music-flash-prompter/references/vocals.md)・[奏法](skills/ace-music-flash-prompter/references/instruments.md)・[年代と録音](skills/ace-music-flash-prompter/references/production.md)の資料も用意しました。参考アーティストの名前は、実際に聴かせたい音や演奏の説明に置き換えます。

**編曲例285項目**は、組み合わせて使えるアイデアです。掲載外のスタイルも頼めます。「シティポップのコードをドラムンベースの上に」「ラップの直後に短い叫び、サビは長く伸ばす歌」のように、どの楽器や区間に何を任せるかを伝えると、狙いが明確になります。

[スキル本体](skills/ace-music-flash-prompter/SKILL.md)から、必要に応じて[歌詞と構成](skills/ace-music-flash-prompter/references/arrangement.md)、[ComfyUIのプランとABC楽譜](skills/ace-music-flash-prompter/references/controls.md)、[公式200作例の索引](skills/ace-music-flash-prompter/references/examples.tsv)を参照します。索引は[公式データ](https://github.com/ACE-Music/ACE-Music-V1-Flash/blob/main/acemusic/data/examples.json)の28分類・88スタイルを収録し、構成タグは抜粋です。各ジャンルの生成精度や学習曲を示す資料ではありません。

---

## English

**ACE Music Flash Prompter** is an LLM skill for writing and refining prompts for [ACE Music V1 Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash). Describe a mood, genre, reference artist, ensemble or vocal style. The skill turns those details into a **Caption** in English and, when requested, a **Lyrics** field with words and section tags.

The skill draws on the [official prompting guide](https://github.com/ACE-Music/ACE-Music-V1-Flash/blob/main/docs/PROMPTING.md) and published examples. It covers a wide range of genres, with particular attention to Japanese popular music and Western rock and pop.

- **Japanese popular music** includes J-pop, J-rock, Japanese New Music, city pop, Showa-era kayōkyoku, idol pop and anime themes.
- **Western rock and pop** spans the 1960s onward, including hard rock, punk, new wave, alternative rock, grunge and MTV-era hits.
- **Crossover styles** draw from funk, soul, hip-hop, R&B, jazz and rap rock.
- **Electronic and instrumental music** includes electronica, ambient, EDM, kawaii future bass, game soundtracks and film scores.

Choose the era, instruments, playing techniques and recording texture independently. For example, try a 1970s Japanese singer-songwriter arrangement with the clarity of a modern studio recording.

You can request original lyrics or supply your own. Give the skill a target duration and it can preserve your lines while adding tags such as Verse, Chorus, Bridge and Guitar Solo.

### Listen

[▶ Kyobashi — Kawaii Future Bass (MP3 · 2 min)](https://raw.githubusercontent.com/ukr8b3g-cmyk/ace-music-flash-prompter/main/samples/kyobashi-kawaii-future-bass.mp3) · [Audio file](samples/kyobashi-kawaii-future-bass.mp3)

Given existing lyrics and a 120-second target, the skill prepared a caption and section tags. ACE Music V1 Flash rendered the song in ComfyUI. Listen for the bell hook and the bouncy synth chords after the chorus.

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

> Write a 120-second guitar rock arrangement. Vocal energy 40/100, band energy 90/100. Let the band lift the chorus. Make the closing guitar solo the high point. Preserve my words and add section tags.

Paste your lyrics below the request. Here is a short example with original lyrics.

**Caption**

```text
Melodic guitar rock with a warm, steady lead vocal in English. The singer maintains the same gentle delivery as the fuzz guitar opens into broad chords and the drums switch to crashing cymbals. The bass fills out the chords as the guitar takes the vocal melody into a long closing solo. Slow bends spill into feedback.
```

**Lyrics**

```text
[Intro - Fuzz Guitar]
[Verse - Warm Lead]
Moving day at sunrise
Just the amp left on the floor

[Chorus - Steady Vocal, Full Band]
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
|[Pop and other genres](skills/ace-music-flash-prompter/references/sound.md)|70|MTV-era dance-pop, soft rock, jazz, country, blues, Latin styles and classical music. Choose a danceable bass line or close vocal harmonies.|
|[Japanese music](skills/ace-music-flash-prompter/references/japan.md)|88|Showa-era pop, enka, New Music, city pop, J-pop, Japanese rock, anime bands, online singers and VTubers. Contrast forceful Tsugaru shamisen strokes with gentle kouta fingerpicking.|
|[Guitars and bands](skills/ace-music-flash-prompter/references/rock.md)|64|Psychedelia, punk, grunge, shoegaze, metal and rap rock. Decide whether the listener remembers the sung hook, the clash of guitar notes or the closing solo.|
|[Beats and electronics](skills/ace-music-flash-prompter/references/beats.md)|55|R&B, rap, jazz hip-hop, house, electronica, ambient and game scores. Keep the groove loose while preserving a clear piano sound.|
|[Podcasts](skills/ace-music-flash-prompter/references/production.md#ポッドキャスト)|8|Openers, conversation beds, news, documentaries, solo narration, interviews, stings and outros. Choose between spoken lines and music for separately recorded voices.|

Explore [vocals](skills/ace-music-flash-prompter/references/vocals.md), [playing techniques](skills/ace-music-flash-prompter/references/instruments.md) and [eras and production](skills/ace-music-flash-prompter/references/production.md). The skill translates artist references into descriptions of the sounds and performances you want to hear.

The **285 arrangement ideas** are starting points. Try a style outside the tables, blend city pop chords with drum and bass, or switch from tightly phrased rap to a sustained sung chorus.

The [skill](skills/ace-music-flash-prompter/SKILL.md) consults [lyrics and arrangement](skills/ace-music-flash-prompter/references/arrangement.md), [ComfyUI plans and ABC notation](skills/ace-music-flash-prompter/references/controls.md) and an [index of 200 official examples](skills/ace-music-flash-prompter/references/examples.tsv) as needed. The index covers 28 families and 88 style labels from the [official examples](https://github.com/ACE-Music/ACE-Music-V1-Flash/blob/main/acemusic/data/examples.json) and includes selected section tags. These counts describe the references. They do not measure generation quality or establish what music the model trained on.
