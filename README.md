# HikeLoggrep（ポータブルCore / 無償版）

🌐 [English](./README.en.md)

高速なログ検索と行境界表示に特化した、ポータブルなログ調査ツールです。

![HikeLoggrep 26.09 GB 実ログ検索画面](./docs/screenshot.png)

* 🌐 **ブラウザで今すぐ試す（ポータブルHTML版）**: [https://kinoshita-keita3.github.io/HikeLoggrep/hike-loggrep-portable.html](https://kinoshita-keita3.github.io/HikeLoggrep/hike-loggrep-portable.html)
  * ※ リンクを右クリックして「名前を付けてリンク先を保存」（または開いた画面で `Ctrl+S`）で保存すれば、そのままオフライン環境や閉域網でも単体で動作します。
* 📖 **紹介ページ**: [https://kinoshita-keita3.github.io/HikeLoggrep/](https://kinoshita-keita3.github.io/HikeLoggrep/)
* ⬇️ **直接ダウンロード（v1.1.0）**:
  * [Releases (v1.1.0)](https://github.com/Kinoshita-Keita3/HikeLoggrep/releases/tag/v1.1.0)
  * [ポータブル HTML 版 (`hike-loggrep-portable.html`)](https://github.com/Kinoshita-Keita3/HikeLoggrep/raw/main/bin/hike-loggrep-portable.html)
  * [Windows GUI 版 (`hike-loggrep-prod.exe`)](https://github.com/Kinoshita-Keita3/HikeLoggrep/raw/main/bin/hike-loggrep-prod.exe)
  * [Linux GUI 版 (`hike-loggrep-linux`)](https://github.com/Kinoshita-Keita3/HikeLoggrep/raw/main/bin/hike-loggrep-linux)
  * [SHA-256 チェックサム (`SHA256SUMS.txt`)](https://github.com/Kinoshita-Keita3/HikeLoggrep/raw/main/bin/SHA256SUMS.txt)

## 対応文字コード・入力形式
* **対応文字コード**: **UTF-8** / **Shift_JIS**（混在・自動変換対応）
* **対応形式**: プレーンテキスト（`.log` / `.txt` / `.csv` 等）、圧縮ログ（ブラウザ版・GUI 版共通）
  * **`.gz`（`.tar.gz` 含む）**: `DecompressionStream('gzip')` によるストリーミング解凍・検索に対応（GNU tar base-256 対応により **8 GB 超のファイルも可**、任意で構造スキャン＆パスフィルタ利用可）。
  * **`.zip`**: 無圧縮（Stored）および Deflate 形式の複数エントリ（Data Descriptor 形式含む）を順にストリーミング解凍・検索可能（**最大 4 GB まで** / ZIP64・パスワード付き・ネスト圧縮は非対応）。**ZIP 内パスフィルタ**（`.zip` 専用）で指定パスのみ解凍し他をスキップできます。
  * **非対応**: `.7z` / `.rar` / `.bz2` / `.xz` / `.zst` 等（※解凍の CPU コストがかかるため、非圧縮より時間がかかります）。

## 動作要件（ブラウザ版 / GUI版共通）
* **対応ブラウザ**（WASM SIMD128 + Web Worker 対応）:
  * **Chrome / Edge**: 91 以降
  * **Firefox**: 89 以降
  * **Safari**: 16.4 以降
* **実行環境**: サーバー不要・オフライン動作可
* **推奨メモリ**: 空きメモリ 256 MB 以上（WASM 側ヒープは約 12.2 MB 固定ですが、ブラウザ本体・DOM/UI・ファイル読み込みバッファ等を含めて 256 MB 以上を推奨しています）

## 使い方
1. **ブラウザ版（`hike-loggrep-portable.html`）**: ページを開いてログファイルをドロップ（または選択）し、検索語・正規表現を入力して「検索」を押します（右クリック保存でオフライン環境での個人検証にも利用できます）。
   * **アーカイブ内の絞り込み検索（`.zip` / `.tar.gz`）**: `.zip` は選択時に最大 5 階層の折りたたみ木構造ツリーを即座に表示し、クリックまたは「正規パス指定」＋「正規パスチェック」で対象ファイルを絞り込めます。`.tar.gz` も検索完了時に自動で構造をキャッシュするため、2回目以降の絞り込み再検索が容易です。
2. **Windows / Linux GUI版**: [Releases (v1.1.0)](https://github.com/Kinoshita-Keita3/HikeLoggrep/releases/tag/v1.1.0)（または `bin/`）から `hike-loggrep-prod.exe`（Windows）または `hike-loggrep-linux`（Linux、`chmod +x hike-loggrep-linux` 後に実行）をダウンロードして起動します。

## 使える正規表現・検索パターン例
| 用途 | 正規表現パターン |
| :--- | :--- |
| エラー・警告の一括抽出 | `ERROR\|WARN\|FATAL\|Failed` |
| 大文字・小文字を含めた異常系 | `error\|warn\|fail\|exception` |
| IPv4 アドレスの抽出 | `\b\d{1,3}(\.\d{1,3}){3}\b` |
| タイムスタンプ（YYYY-MM-DD HH:MM:SS） | `\d{4}-\d{2}-\d{2}\s+\d{2}:\d{2}:\d{2}` |
| 5桁以上の数値（ID・ポート・タイムスタンプ等） | `\d{5,}` |

## パフォーマンス実測結果
* **実ファイル読み込み（[logpai/loghub](https://github.com/logpai/loghub) 実ログ）**：
  * **26.09 GB 非圧縮（`Windows.log` / Windows GUI 版 `hike-loggrep-prod.exe`）**：`Error`（506 件ヒット / 先頭 100 件表示）**122.42 秒（約 2 分 02 秒 / 約 218 MB/s）**
  * **1.82 GB 非圧縮（`HDFS_v3 normal_trace.csv` / ブラウザ版）**：`\d{5,}`（101,536 件ヒット）**9.82 秒** / `error|warn|fail|rpc`（1 件ヒット）**17.34 秒**
  * **541 MB 圧縮（`HDFS_v3_TraceBench.zip` / ブラウザ版 `\d{5,}`）**：全体検索 **138.83 秒**（21,573,386 件ヒット） / `preprocessed/normal_trace.csv` パス指定 **35.79 秒**（101,536 件ヒット・全体比 **約 3.9 倍高速**、非圧縮単体 9.82 秒比 **約 3.6 倍の解凍コスト**）
  * **1.56 GB 圧縮（`Windows.tar.gz` / ブラウザ版）**：`Error`（506 件ヒット / 先頭 100 件表示）**244.21 秒（約 4 分 04 秒）**
* **100 GB ログ検索（エンジン単体）**：**18.41 秒** / **5,563.6 MB/s** / **1% ヒット率・1,792万件ヒット** / **WASM メモリ 12.2 MB 固定（増加 0 B）**
  * ※ 4 MB チャンクをメモリ上で連続投入する**エンジン単体のストリーミング計測**結果です（実ファイル読み込み時はストレージ I/O およびデコード・UI 描画負荷が上限となります）。
  * ※ ブラウザのメモリ枯渇を防ぐため、**画面表示は先頭 100 件までに制限**しています（総ヒット件数は全件カウント表示）。

### 他ツールとの比較（導入形態・GUI・文字コードの立ち位置）
`GNU grep` や `ripgrep (rg)` もストリーミング処理により省メモリ・高速に動作します。HikeLoggrep Core の強みは **「単一 HTML / 単体 EXE での持ち込みやすさ」「GUI プレビュー」「Shift_JIS 自動変換」** にあります。

| ツール | 導入形態（単一HTML/EXE） | GUI プレビュー | Shift_JIS 自動変換 | 主な用途・立ち位置（CLI代替ではなくGUI/可搬性枠） |
| :--- | :---: | :---: | :---: | :--- |
| **Windows `findstr`** | ○（OS標準） | ×（CUIのみ） | △ | 標準簡易検索（巨大ファイルは低速・停止しやすい） |
| **GNU `grep` / `ripgrep`** | ×（要導入） | ×（CUIのみ） | ×（要事前変換） | **◎ 大量処理・自動化（CUI最速クラス・省メモリ）** |
| **HikeLoggrep (Core)** | **◎** | **◎（先頭100件）** | **◎** | **○ 持ち込み一次確認（GUI 約 218 MB/s・WASM 12.2 MB 固定）** |

## 無料版と有償版（Pro / Audit）の機能差

| 項目 | 無料版（ポータブルCore） | 有償版（Pro / Audit：現在作成予定・未提供） |
| :--- | :--- | :--- |
| **検索・表示** | 高速grep・行境界表示・画面内コピー | 同左 ＋ 保存済み条件の再実行・差分比較 |
| **出力・保存** | `.log` / `.csv` / `.tsv` / `.jsonl` 出力（表示中の先頭100件まで） | 証跡バンドル保存・前後コンテキスト付き抽出 |
| **秘匿・整形** | なし | PII / IP / トークン等のマスキング適用出力 |
| **改ざん検知** | なし | 元ファイル名 / サイズ / オフセット ＋ SHA-256署名 |
| **共有性** | 生ログをそのまま渡す必要あり | 閲覧専用ビューア同梱 HTML / JSONL アーカイブ |

## ライセンスと有償版（Pro / Audit）について
* 本リポジトリ（Core版）は OSI 定義のオープンソース（OSS）ではなく、**Source-Available（個人・自社内業務利用まで無償）** ライセンスです（詳細は [LICENSE](./LICENSE) をご確認ください）。
* **第三者への再配布・販売・SaaS 化、および顧客への有償案件・納品での利用は禁止** されています（自社内の閉域網・作業環境への持ち込み実行は可）。
* 対外有償案件での利用や、証跡保存・PIIマスキング・SHA-256改ざん検知・閲覧専用ビューア出力が必要な場合は、今後提供予定の **有償版（Pro / Audit）** をご利用ください（現在作成予定）。

## バグ報告・お問い合わせ
* バグ報告や機能要望は GitHub Issues へお寄せください（詳細は [CONTRIBUTING.md](./CONTRIBUTING.md) をご参照ください）。

## 制限事項・FAQ
* **Q. なぜ検索結果の表示が先頭 100 件までなのですか？（保存も 100 件までですか？）**
  * A. 数十 GB のログで数万〜数百万件ヒットした場合でもブラウザのメモリ枯渇（タブクラッシュ）を防ぐためです。総ヒット件数は全件カウントして表示しますが、**画面表示およびエクスポート（`.log` / `.csv` / `.tsv` / `.jsonl`）はいずれも先頭 100 件まで** が対象です（全件保存には非対応）。全件抽出が必要な場合は、検索条件を絞り込むか `ripgrep` / `GNU grep` 等の CLI ツールと併用してください。
* **Q. 社内の閉域網 PC や客先環境に持ち込んで調査に使ってもよいですか？**
  * A. **自社内の業務・障害調査目的** での持ち込み実行は可能です。ただし、顧客への納品・有償保守サービスとしての提供・第三者への再配布は禁止されています（対外有償案件での利用は書面許諾または有償版が必要です）。
* **Q. 対応していない文字コード（UTF-16 / EUC-JP 等）はどうなりますか？**
  * A. 現時点では UTF-8 と Shift_JIS のみ対応しています。その他の文字コードは文字化けする場合があります。
* **Q. 超長行や ReDoS 系正規表現、バイナリ混入でも止まりませんか？**
  * A. CUI 版での検証では、5 MB の単一行（13.9 ms）、`(a+)+b` 等の ReDoS 系パターン（0.7 ms）、LF/CRLF 混在・NUL バイト混入行いずれもクラッシュせず正常終了することを確認済みです。

## チェックサム検証（SHA256SUMS.txt）
```powershell
# Windows (PowerShell)
Get-FileHash hike-loggrep-prod.exe, hike-loggrep-linux, hike-loggrep-portable.html -Algorithm SHA256
Get-Content SHA256SUMS.txt  # 出力されたハッシュ値と一致することを確認
```
```bash
# Linux
sha256sum -c SHA256SUMS.txt
```

## 謝辞 / Built with HIKE
* 本ツールの内部検索エンジンおよびネイティブ GUI 版は、プログラミング言語 **HIKE** を使用して実装されています。素晴らしい言語環境を提供いただいている HIKE プロジェクトに感謝いたします。
  * 👉 [kanryu/hike-lang](https://github.com/kanryu/hike-lang)
* ベンチマークおよび動作確認には、大規模ログデータセット集 **Loghub** を利用させていただきました。公開いただいている関係者の皆様に感謝いたします。
  * 👉 [logpai/loghub](https://github.com/logpai/loghub)
