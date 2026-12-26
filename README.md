# IcoEntryBerth 1.0

[配布ZIPをダウンロード](./IcoEntryBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**既存ICOのdirectory寸法・色深度の誤記を、元画像データに触れず修復。**

English（配布ZIP内: README.en.md） · 実選択比較見本（配布ZIP内: examples/contact-sheet.png） · 仕様・検証（配布ZIP内: docs/VERIFICATION.md）

ICOは複数のサイズ・色深度の画像を格納し、先頭のdirectoryがどの画像を選ぶか伝えます。元画像が正しくても、16pxを32pxと記載したり、32bit透明画像を24bitと記載すると、サイズ選択・半透明の扱いが誤ることがあります。Microsoftの公式解説にも、色数の誤記による画像選択をentryの手修正で直した事例があります。

IcoEntryBerthは、各埋込PNG/DIBの形式、実寸法、色深度、透明処理を検査し、確定できる場合だけdirectoryの該当8バイトをcanonical形式に揃えます。画像の圧縮データ、画像順、offset、length、AND mask、透明下RGB、余白・未参照データは変更しません。画像を再エンコード・リサイズしません。

## 利用

Python 3.10以降。本体は標準ライブラリ。通常の実アプリ検証には別途Pillow、ImageMagickのmagickコマンドが必要（Linux検証）。ネット、アカウント、有料API不要。

    python -B icoentry.py examples/swapped-size/source.ico my-output

新しい出力先を指定。原本は変更しません。

- PASS：repaired.ico、report.json。元・修正directory、payload offset/length/SHA-256、AND mask・RGBAのSHA-256、実サイズ・深度選択の結果を記録。
- HOLD：report.jsonのみ。すでに整合している、実寸法や透過解釈が曖昧、壊れたpayload、未対応形式、または実デコーダ不一致/検証不可。
- `--spec-only`：実アプリを明示的に省略した構造・モデル候補（SPEC_PASS）。通常のPASSと区別します。

## 実測の見本

- **swapped-size**：16/32pxのdirectoryを入れ替えた誤記。Pillow実16px選択が32px画像を返したが、修正後は16px画像へ。
- **dib32-depth-mislabel**：正しい19×17の32bit部分透明DIBを24bppと誤記。Pillow元選択のalpha274画素差を、bit深度1バイト修正で解消。
- **same-size-depths**：同じ16pxに4bitと32bit画像。修正で深度を明示した選択が両方成立。ただし実Pillowの深度省略size-only選択は4bitを選ぶ実装。既定の優先順位を変更するツールではありません。
- **color-count-only**：色数の誤記のみ修復。この環境のPillow/ImageMagickで元から正しく選択・読込できたことも記録。Windows選択の改善を実機で検証したとは主張しません。
- **size-256**：256pxをdirectory値0とする規則を修復。
- **aliased-slot / ambiguous-slot**：まったく同じpayloadの共有は保持。他の画像データが同じ実寸法＋深度で競合する場合は選択を推測せずHOLD。

全素材はオリジナルの合成アイコン。実読込と原画像モデルの比較見本はexamples/contact-sheet.png、厳密PASSだけにresult/repaired.icoがあります。

## 対応範囲と安全性

- 単一ICO（cursor/PEのresource group/ICNSは非対応）。32 MiB、64 entry、合計200万画像画素、各辺1〜256。
- 埋込非インターレースRGBA8 PNG（sRGB/pHYs以外の追加チャンクを除く）。PNG CRC、zlib・全フィルター0〜4を検証。alpha=0下のRGBも変更しません。
- 40バイトBITMAPINFOHEADERのbottom-up BI_RGB DIB 1/4/8/24/32bpp、indexedは完全な色表。各行の32bit境界paddingとXOR/AND領域、正の2倍高さを検証。色表非ゼロreserved、部分色表、top-down/bitfields等を保留。
- DIB32のalpha値がすべて0、alphaとAND不整合、透明下非黒XORは別の旧式解釈があり得るのでHOLD。DIB32の明確な部分alphaは対応。DIBのmaskや画像を補修しません。
- directoryのwidth/height/colorCount/reserved/planes/bitCountのみcanonical化。0の寸法は256、1/4bppは色数2/16、8bit以上は0、planes=1、bitCountは実payload。旧式のゼロplane/bitCount表記も、canonical非ゼロ表記へ明示します。サイズ/深度指定での変化に注意。
- payloadが完全同一なら同じ実slotの重複は許容し順序や範囲を維持。異なるpayloadが同じ実slotなら全面HOLD、部分重複・参照破損もHOLD。曖昧なグラフィックを勝手に選びません。
- Pillowの実深度付き選択/size-only選択、ImageMagickの各entryの実画像、単独canonical参照を元payloadの独立RGBAモデルと照合。実Windows Shell、GDIローダ、リソースコンパイラーや他端末は未検証で、すべての選択実装の優先順位を保証しません。

## 既存手法と差分

[Microsoft公式ICO解説](https://devblogs.microsoft.com/oldnewthing/20101018-00/?p=12513/)に誤色数とdirectory修正の実例があり、[ImageMagick](https://usage.imagemagick.org/formats/)は複数サイズのICO作成・再保存を提供しています。IconMaskBerthは別PNGから新規ICOを構成・符号化する作品です。本作の差は既存ファイルのdirectory-only修復に限定し、元データ全byte保全、曖昧なslot保留、実選択と厳密RGBA証拠を提供すること。一般的なICO編集器・全Windows検証を代替しません。

再検証（新規フォルダー）:

    python -B tests/oracle.py
    python -B tests/native_cases.py replay

MIT（コード、ドキュメント、合成例）。別途利用ソフトの通知 licenses/NOTICE.md。
