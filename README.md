# SampleDepthBerth | PNGの元精度・色情報を保つ厳密bit深度縮小

[配布ZIPをダウンロード](./SampleDepthBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


English（配布ZIP内: README.en.md） · 比較見本（配布ZIP内: examples/native-comparison.png） · 検証と反例（配布ZIP内: docs/VERIFICATION.md） · [MIT](LICENSE)

16-bit PNGのサンプルが、実は8-bit相当の値の繰り返しであることがあります。SampleDepthBerthは、**正規化した全サンプルが厳密同値になる場合だけ**非indexed PNGのbit深度を縮小するローカルツールです。透明ピクセル下のRGB/grayも変更しません。元精度を表すsBIT、透明鍵tRNS、推奨背景bKGD、色管理chunkを捨てて縮小することはありません。

## 使用方法

Python 3.10以上、標準ライブラリのみ（本体）。オプション --magick には公式ImageMagick Q16/Q32、--gimp にはGIMP 3のPython batch機能が必要。合成例生成にはPillowを利用（別途公式配布元から導入）。通信・アカウント・有料API不要。

```sh
# 全合法下位深度を探索し、成立したものの中で最小出力を採用
python sampledepth.py examples/rgba16/source.png my-copy
# 8bitを明示し、実ImageMagickのRGBA16も全画素照合
python sampledepth.py examples/rgb16-trns/source.png my-copy2 --depth 8 --magick
# GIMPワークフローなら両ネイティブ照合も必須にできる
python sampledepth.py examples/gray4-1-adam7/source.png my-strict --depth 1 --magick --gimp
# GIMP実変換値に差がある実測反例（HOLD）
python sampledepth.py examples/rgb16-adam7/source.png my-hold --depth 8 --magick --gimp
```

新規出力先にPASS: reduced.png + receipt.json、HOLD（終了2）:receiptのみ。入力・既存出力先は上書きしません。自動探索は全合法下位深度を候補にし、成立した深度に対して6種類のfilter方式＋zlib level9を試行し最小ファイルを採用。最低成立深度と採用深度は別記します。--depth を指定した場合、別深度への暗黙の切替なし。元ファイルより小さいときだけ出力します。最適な全圧縮候補を探索するものではありません。

--magick は実ImageMagick Q16/Q32の展開RGBA16全バイトを比較。--gimp は実GIMP3のGEGL R'G'B'A u16、native layer sampleの正規化、XCF保存再読込を比較。どちらも指定すれば不一致時HOLD。デフォルトPASSは数学的サンプル/metadata同値・保存再読込・縮小であって、任意アプリケーションの内部変換まで保証するものではありません。

## 原理とmetadata

変換元の型/深度を D、先を T、サンプルを v とすると、q = v × (2^T−1)/(2^D−1)。q が整数の時だけ成立。16→8は v が257の倍数の時のみ。全サンプル（alpha=0の色も含む）で判定し、逆側からの厳密積等式を保存後に再照合。sBITが存在すればTは全チャネルの有意bit数以上で、元値の高位sBITビットも全サンプル一致を検査します。見た目の近似や丸めは行いません。

bKGD/tRNSの2-byte値は同じ比率で厳密に再尺度化。未使用透明鍵でも非格子値ならHOLD（鍵の除去や別色への変更なし）。tRNSの一致判定が変わらないことも独立検証。sBIT、gAMA、cHRM、sRGB、iCCP、pHYsは元chunk payloadそのもの・順序を維持（ICCは基本整合確認）。IHDR深度、IDAT圧縮データ、必要なbKGD/tRNSのみ再生成。既存Adam7 interlace設定・color type・画像寸法を維持。サンプルではないpacked scanline末尾padはゼロに再生成します。

## 既存最適化との差

PNGのdepth reductionは既存機能。oxipng 10.2.1公式manualではbit深度/色型変更時にbKGD/sBIT/hISTを削除し、明示keep時は削減を止めると記載。本作は非indexedの限定範囲でbKGD/tRNSの値を厳密に変換し、sBITと色情報を維持する場合だけ縮小する方針。--alpha のような透明下RGB変更や、強制16→8 scaling/量子化はしません。oxipngそのものの実行・速度/圧縮率比較は未実施。

## 重要な実GIMP反例

RGB16のAdam7/gAMA-only合成例は、数学的sample一致とImageMagick Q16 RGBA16一致、GIMP内native16bit vs native8bit×257の直接sample一致・XCF保存再読込の完全一致にもかかわらず、GIMPのGEGL RGBA16変換で91画素（最大1/65535）差。同じサンプルのnoninterlaced対照も91画素、sRGBタグのAdam7対照は差0。interlaceだけでは説明できず、色metadataと内部精度変換に関連した実測差です。実装内部の原因を断定しません。

両gAMA-onlyの合成例は厳密native HOLDとし、縮小PNGを同梱せず、gimp-difference-mask.png（差画素を赤）とreceiptを添付。数学的同値とGIMP内部変換値の完全一致は別の判定です。

## 範囲と実測

- 非indexed静止PNGのgray/RGB/GA/RGBA（合法1/2/4/8/16bit）、非interlace・Adam7。APNG、PLTE、未知chunk、EXIF/text等、非対応後置metadata、壊れたCRC/zlib/行データ、上限超過、sBIT保護や非格子値、全体非縮小はHOLD。
- 32MiB以下、最大200万サンプル、iCCP展開4MiB以下、8192chunk以下。PNG全仕様のsecurity sanitizerではありません。
- 合成20例。数理＋ImageMagick 12合格/8 HOLD。GIMP 2件追加HOLD、最終10 PASS/10 HOLD。厳密合格分115,160 RGBA16画素、223,136 sample、94,084B縮小。全12例でGIMP24本XCF保存・再読込一致。全ネイティブ比較136,694画素（GIMP差182）。独立720 PNG、262,948全格子sample、94,587正規化sample、52,308有意bit回復、9,642 tRNS画素、390filter方式別実ファイル、22不正HOLD。合成のみ、無音、外部素材なし。

```sh
python -B tests/oracle.py
python -B tests/native.py fresh-examples
```

切断時は段階ステージ --stage stage-folder --prepare-only、次いで --stage stage-folder --gimp-only、最後に --stage stage-folder で再開可。ステージには検証候補やXCFが残るため、最終 fresh-examples のみを厳密合格出力として使用してください。
