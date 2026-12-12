[![English](.github/assets/english-inactive.svg)](README.md) [![简体中文](.github/assets/chinese-inactive.svg)](README.zh-CN.md) [![日本語 — 選択中](.github/assets/japanese-active.svg)](README.ja.md) [![한국어](.github/assets/korean-inactive.svg)](README.ko.md) [![Русский](.github/assets/russian-inactive.svg)](README.ru.md)

# Flan's BN Art Assets

[![オンラインで見る](.github/assets/browse-ja.svg)](https://lettersama.github.io/Flan-s-BN-Art-Assets/?lang=ja)

**Flan's BN** のゲーム内で使われているドット絵をまとめました。オンラインでもオフラインでも使える図鑑は日本語、英語、簡体字中国語、韓国語、ロシア語に対応しています。

収録内容は **PNG 4,808 枚**、**Aseprite の原画 8 点**、**演出データ 5 点**です。ゲームの 8 シーンと実行時の読み込み処理から参照をたどり、Unity のビルドレポートと照合して、無関係な試作素材を除きました。ファイル名とスプライトシートは元のままです。

![輝夜のシーンで水面に映る月明かり](04%20Paper%20Theater/Events/Ev167_Kaguya/Ev167_void_moon_floor.png)

## 素材の入手方法

### 方法 1 · ZIP をダウンロード

1. [素材一式をダウンロード](https://github.com/lettersama/Flan-s-BN-Art-Assets/archive/refs/heads/main.zip)
2. すべてのファイルを展開してください。`index.html` と番号付きの 8 つのフォルダーは同じ階層に置いてください。

### 方法 2 · GitHub からクローン

```sh
git clone https://github.com/lettersama/Flan-s-BN-Art-Assets.git
```

## 図鑑の使い方

上の「オンラインで見る」ボタンから図鑑を開けます。オフラインでは、展開したフォルダー内の `index.html` をブラウザーで開いてください。Unity は不要です。上部のボタンで言語を切り替えても、選択中のフォルダーや絞り込み条件は変わりません。

- <kbd>D</kbd> で**フォルダー一覧**を開きます。`Ev163` と入力すると、そのイベントの舞台装置を探せます。
- <kbd>/</kbd> で検索欄に移動します。5 言語のどれでもカード名、キャラクター名、ファイル名を検索できます。
- スプライトシートを開くと、コマごとに確認できます。<kbd>←</kbd> と <kbd>→</kbd> でファイルを切り替え、<kbd>Esc</kbd> でプレビューを閉じます。

## フォルダー一覧

| フォルダー一覧 | ファイル数 |
| --- | ---: |
| [01 キャラクター](01%20Characters/) | 224 |
| [02 カード](02%20Cards/) | 1124 |
| [03 本編と館の背景](03%20Story%20and%20Mansion/) | 363 |
| [04 紙芝居の舞台](04%20Paper%20Theater/) | 1916 |
| [05 挿絵とムービー](05%20Illustrations%20and%20Cutscenes/) | 143 |
| [06 UIとアイコン](06%20UI%20and%20Icons/) | 391 |
| [07 バトルと演出](07%20Battle%20and%20Effects/) | 655 |
| [08 演出データ](08%20Sequence%20Data/) | 5 |

[素材一覧](Asset-Manifest.csv) には元のパス、画像サイズ、SHA-256 ハッシュを記載しています。[切り出し座標](Sprite-Slices.csv) には 697 ファイル分、計 7,405 個のスプライトとフレームを収録しています。座標は画像の左上を原点とし、単位はピクセルです。

## ライセンス

[MIT](LICENSE)

東方Project およびそのキャラクターの権利は上海アリス幻樂団に帰属します。第三者の作品にはそれぞれのライセンスが適用されます。
