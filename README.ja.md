
# [English](README.md)

# TriCord
![License](https://img.shields.io/badge/license-GPLv3-green)
![Platform](https://img.shields.io/badge/platform-Nintendo%203DS-red)
![Downloads](https://img.shields.io/github/downloads/2b-zipper/TriCord/total?style=flat&color=blue)
[![Discord](https://img.shields.io/badge/Discord-%235865F2.svg?style=flat&logo=discord&logoColor=white)](https://discord.gg/quYy9fK8tJ)

ニンテンドー3DS向けの非公式Discordクライアントです。

## 免責事項

> **本プロジェクトは教育目的のみで開発されています。**
> これは非公式のDiscordクライアントであり、Discord Inc. とは一切関係がなく、承認も受けていません。

本ソフトウェアは**「現状有姿（as is）」**で提供され、利用はすべて自己責任となります。本アプリケーションの使用は完全にユーザー自身の責任において行われるものとし、開発者は以下について一切の責任を負いません：
- いかなる損害、データの損失、またはアカウントに関連する問題。
- 本ソフトウェアの使用に起因するDiscordの**利用規約（ToS）**違反。

## スクリーンショット
![login](screenshots/1.png)
![serverlist](screenshots/2.png)
![hamburger](screenshots/3.png)
![chat](screenshots/4.png)

## 主な機能
- QRコードおよびメールアドレス／パスワードによる認証
- 絵文字、添付ファイル、埋め込み（Embed）、リアクション、返信に対応したテキストメッセージ機能
- SDカードからの画像・動画のアップロード（チャンネル内で R ボタン）
- 他のチャンネルやDMへのメッセージ転送（X メニュー）
- フルスクリーン画像ビューア（L ボタン）、および `sdmc:/TriCord/saved/` への画像・動画の保存（X メニューまたはビューア内で A ボタン）
- マルチアカウント対応
- サーバー、チャンネル、フォーラムスレッドの閲覧・移動
- カスタマイズ可能な[テーマ](THEME_FORMAT.md)と多言語対応（英語／日本語など）

## カスタムテーマ
TriCordはカスタムテーマに対応しています。**[テーマフォーマット仕様書](THEME_FORMAT.md)**に従って独自のテーマを作成できます。
サンプルテーマについては、[TriCord-Themes](https://github.com/2b-zipper/TriCord-Themes) リポジトリをご覧ください。

## インストール方法
1. 最新リリース（CIA または 3DSX）をダウンロードします。
2. FBI経由でインストールする（CIA）か、SDカードの `/3ds/` フォルダに配置します（3DSX）。
3. アプリを起動し、QRコードまたはメールアドレス／パスワードでログインします。

### ログイン方法

**QRコード** — スマートフォン版Discordアプリでスキャンしてログインします。

**メールアドレス / パスワード** — 3DSの下画面で直接認証情報を入力します。

**token.txt** — 上記の方法が利用できない場合、Discordトークンを使用してログインできます：
1. `sdmc:/3ds/TriCord/token.txt` に `token.txt` という名前のファイルを作成します。
2. 中にDiscordトークンを貼り付けます（プレーンテキスト、余分な空白や改行なし）。
3. TriCordを起動すると、自動的にトークンを読み込んでログインし、ファイルを削除します。

> ⚠️ Discordトークンは絶対に他人と共有しないでください。パスワードと同様に厳重に管理してください。

### ⚠️ セキュリティに関する注意
アカウント情報は `/3ds/TriCord/accounts` に保存されます。**このファイルは暗号化されていますが、絶対に他人と共有しないでください。** ファイルを共有すると、あなたのDiscordアカウントに不正アクセスされる恐れがあります。

## ソースからのビルド

### 前提条件
- devkitARM を含む [devkitPro](https://devkitpro.org/wiki/Getting_Started)

### ビルド手順

```bash
git clone https://github.com/2b-zipper/TriCord.git
cd TriCord
make -j$(nproc)
```

出力ファイル: `TriCord.3dsx`、`TriCord.cia`、`TriCord.elf`

## ライブラリ

### devkitPro ライブラリ（devkitPro pacman 経由）
- [libctru](https://github.com/devkitPro/libctru) (zlib License)
- [citro3d](https://github.com/devkitPro/citro3d) (zlib License)
- [citro2d](https://github.com/devkitPro/citro2d) (zlib License)
- [libcurl](https://curl.se/libcurl/) (curl License)
- [mbedtls](https://github.com/Mbed-TLS/mbedtls) (Apache-2.0 OR GPL-2.0-or-later)
- [zlib](https://zlib.net/) (zlib License)

### バンドルライブラリ（`library/` に同梱）
- [RapidJSON](https://github.com/Tencent/rapidjson) (MIT License)
- [stb_image](https://github.com/nothings/stb) (Public Domain / MIT License)
- [qrcodegen](https://github.com/nayuki/QR-Code-generator) (MIT License)
- [mlspp](https://github.com/cisco/mlspp) (BSD 2-Clause License)
- [libdave](https://github.com/discord/libdave) (MIT License)
- [WebRTC AECM](https://github.com/webrtc-mirror/webrtc) (BSD 3-Clause License)
- [libopus](https://opus-codec.org/) (BSD 3-Clause License)
- [ThorVG](https://github.com/thorvg/thorvg) (MIT License)

### その他のリソース
- CAバンドル: [cacert-2025-12-02.pem](https://curl.se/docs/caextract.html) (Mozilla の CA 証明書バンドル)
- [Twemoji](https://github.com/jdecked/twemoji) (CC-BY 4.0 / MIT License)

## 操作方法

**DM / サーバー / チャンネルリスト**
- 十字ボタン: 移動 | A: 選択 | B: 戻る

**メッセージ画面**
- 十字ボタン: スクロール | B: 戻る | X: メニューを開く | Y: テキスト入力 | R: 画像・動画の送信 | L: 画像をフルスクリーン表示

**全般**
- Start: アプリを終了 | Select: ハンバーガーメニューを開く | L+R: デバッグログの切り替え | R+L: 統計オーバーレイの切り替え

設定ファイル: `sdmc:/3ds/TriCord/config.json`

## よくある質問（FAQ）

### アカウントがBAN（凍結）される可能性はありますか？
WebSocketが適切に実装されているため、従来の3DS向けDiscordクライアントと比べるとリスクは比較的低くなっています。ただし、非公式クライアントである以上、リスクがゼロであるとは保証できません。BANされるリスクは常にあるとお考えください。免責事項に記載のとおり、アカウントのBANや凍結について開発者は一切の責任を負いません。

### サーバー一覧の読み込み中にアプリがクラッシュします
アカウントが参加しているサーバー数が多すぎることが原因です。参加サーバー数の少ない別のアカウントをご使用ください。今後のアップデートで可能な限り改善する予定です。

### 動作が重い／頻繁にクラッシュします
これは3DS本体のハードウェア性能の限界によるものであり、対処が困難です。特に旧3DS（Old 3DS）はNew 3DSに比べてRAMが半分であり、CPUも大幅に非力なため、動作が遅くなりやすくなっています。最も快適に利用するにはNew 3DSの使用をおすすめします。今後New 3DS専用機能を追加する可能性はありますが、旧3DSのサポートを終了することはありませんのでご安心ください。

### 質問があります
[Discordサーバー](https://discord.gg/quYy9fK8tJ)にてお気軽にお尋ねください。

### バグを見つけました
[GitHub Issue](https://github.com/2b-zipper/TriCord/issues) を作成するか、Discordサーバーの `bug-reports` チャンネルにてご報告ください。

### 翻訳の追加や改善に協力したいです
[Crowdinプロジェクト](https://crowdin.com/project/tricord) にて、お使いの言語への翻訳にご協力ください。リストに言語がない場合は、Crowdinページの「Request New Language」ボタンから直接リクエストできます。

## ライセンス
本プロジェクトは GNU General Public License v3.0 の下でライセンスされています。詳細は [LICENSE](LICENSE) ファイルをご覧ください。

TriCordおよび同梱されているすべてのソフトウェアのライセンステキストは [romfs/licenses](romfs/licenses) に含まれており、`.3dsx` および `.cia` に組み込まれています。

## クレジット
- [2b-zipper](https://github.com/2b-zipper) — メイン開発
- [Str4ky](https://github.com/Str4ky) — フランス語翻訳
- [AverageJohtonian](https://github.com/AverageJohtonian) — スペイン語翻訳
- [RossoDev](https://github.com/RossoDev) — イタリア語翻訳
- [MorrisTheGamer](https://github.com/MorrisTheGamer) — ドイツ語翻訳
- [ReisuErx](https://github.com/ReisuErx) — ポーランド語翻訳
- [wiretoscreen](https://github.com/wiretoscreen) — ブラジルポルトガル語翻訳
- [murloc-tinyfin](https://github.com/murloc-tinyfin) — 簡体字中国語翻訳
- [Discord Userdoccers](https://github.com/discord-userdoccers/discord-userdoccers) — Discord API ドキュメント
- その他すべてのコントリビューターの皆様！
