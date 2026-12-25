# Wild Island Quest 日本語化パッチ

『Wild Island Quest』の非公式日本語化パッチです。
公式のものではありません。

対応は Steam 版（UE5 版）です。クラシック版では使えません。

## ダウンロード

右側の Releases から、最新の `WildIslandQuest_JP_patch_v1.0.zip` をダウンロードしてください。

## 入れ方

1. zip の中の3ファイル
   - `WildIslandQuestUE-Windows_JP_P.pak`
   - `WildIslandQuestUE-Windows_JP_P.ucas`
   - `WildIslandQuestUE-Windows_JP_P.utoc`

   を、ゲームフォルダの `WildIslandQuestUE\Content\Paks` に入れてください。
   元のファイルは上書きしません。
2. ゲームを起動し、言語選択で「日本語」を選んでください。

## 外し方

入れた3ファイルを消せば元に戻ります。

## 注意

- 画質の Low/Medium/High/Custom など、一部は英語のままです。

## 内容

- 本編テキスト全35ファイル・595行を日本語化
  （英語訳が微妙らしいため、ロシア語原文の方から訳しています）
- メニュー・オプション等の画面表示も日本語化
- 操作説明画面の画像も日本語化

## おまけ（任意）

ファンがうるさい場合は、FPS制限をかけると静かになります。
`%LOCALAPPDATA%\WildIslandQuestUE\Saved\Config\Windows\GameUserSettings.ini`
を開いて、FrameRateLimitの値を次のように変えてください。項目がなければ1行追加してください。

```
FrameRateLimit=30.000000
```

フォントは IPAexゴシックを使っています。
ライセンス文は zip の中の `IPA_Font_License_Agreement_v1.0.txt` を見てください。

## 権利者の方へ

問題があれば、GitHub の Issue で連絡してください。
指摘があれば、公開を停止します。
