# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed
- コメントのアバター表示を `_partials/avatar.html` に切り出し、`icon` がないときや画像を読み込めないときは名前の頭文字を丸に入れて表示するよう変更（これまでは壊れた画像になっていた）
  - `icon` にサイト内の相対パス（例: `avatars/<accountId>.png`）を渡すと `relURL` で baseURL を付けて参照する
  - 画像は `loading="lazy"`・`referrerpolicy="no-referrer"` で読み込む
  - 頭文字は、ラテン文字の名前なら先頭と末尾の語から 2 文字、それ以外は最初の文字か数字 1 文字。文字も数字もない名前は `?`
  - 丸の背景色は名前から決まり、白文字とのコントラスト比はどの色でも 4.5:1 以上（WCAG AA）
- README.md の comment ショートコードの説明を実際のパラメータ（`icon`・`name`・`created`・`reply`）に合わせて修正

### Added
- `make test-avatar`: `testdata/avatar-site` をビルドし、Gravatar・ローカル画像・頭文字（日本語・ラテン文字・返信・名前なし・空白だけ・絵文字）の出力と、不正な icon・name のエスケープを、コメントごとに確認するテスト。`make test` からも実行する

### Fixed
- issue key ダイレクトジャンプが動作しない不具合を修正: pagefind-ui が input の Enter イベントを `stopPropagation` するため、MutationObserver で input 生成を待ち、直接 keydown リスナーを付ける方式に変更
- issue key ダイレクトジャンプが小文字・混在大小文字の入力（例: `kt-1`, `Kt-1`）で動作しない不具合を修正: 判定前に `toUpperCase()` を適用し大小文字を統一

### Added
- issue key ダイレクトジャンプ: 検索バーに `BOFL-123` 形式で入力して Enter を押すと、pagefind を介さず即座に該当 issue ページへ遷移
- `baseof.html` の `<html>` タグに `data-baseurl` 属性を追加（JS から Hugo の baseURL を取得するため）
- `pagefind.yml` をテーマルートに追加: `force_language: ja` と不要要素の `exclude_selectors` を設定し、インデックスサイズとビルド時間を削減。`cp themes/hugo-theme-issues/pagefind.yml .` でプロジェクトルートにコピーして使用
- `README.md` のセットアップ手順に `pagefind.yml` のコピー手順と issue key ダイレクトジャンプの説明を追記

### Fixed
- section.html / sidebar-left.html で issue_key が未設定のページでビルドエラーが発生する問題を修正
  - `$page.Params.issue_key | default ""` で nil ガードを追加

### Changed
- section/taxonomy/term ページの sidebar-left を sidebar-nav.html に変更
  - メニュー + プロジェクト一覧 + タクソノミーナビを統合表示
  - partialCached "global" キーでキャッシュ可能（ページ非依存、アクティブ状態はJS）
  - sidebar-taxonomy.html の呼び出しを sidebar-nav.html に置換
- section.html / sidebar-left.html の O(n²) ループを newScratch インデックスで O(n) に最適化
  - `where` による重複スキャンを parent→children 辞書に置換
  - `in` スライス線形探索を `Scratch.Get` の O(1) ルックアップに置換
  - 表示ループと孤立issue検出を1パスに統合
- menu.html の静的化: IsMenuCurrent/HasMenuCurrent を除去し、アクティブ状態を JavaScript で付与
- header.html を partialCached 化（menu.html 静的化により全ページ共通出力になったため）
- head.html の title タグを baseof.html に移動し、head.html を "global" キーで partialCached 化（4,215回→1回に削減）
- baseof.html の footer.html を partialCached 化（全ページ同一内容のため "global" キー）
- head.html の css.html / js.html の partialCached キーを "global" に変更（全ページ共通）
- sidebar-left.html に partialCached を導入してビルド高速化
  - 同じセクション内でサイドバー計算を1回に削減
  - アクティブページのハイライトをJavaScriptに移行

### Added
- taxonomy/termページのレイアウト改善
  - taxonomy.htmlとterm.htmlでチケットをテーブル形式で表示
  - sidebar-leftにタグクラウド、Fix Versions、Affected Versionsを表示
  - sidebar-rightを非表示にして2ペイン構成
- コード要素（`code` タグ）と `pre` タグのスタイルを追加
  - インラインコードにはグレーの背景と枠線を追加
  - コードブロックにはスクロール可能な背景を追加
  - `pre code` 要素の重複スタイルを回避
- メンション要素（`.mention` クラス）のスタイルを追加
  - GitHub風の青系背景でメンションを強調
  - ホバー時に背景色とボーダー色が変化
  - WCAG AA基準のコントラスト比に準拠
- 左サイドバーのレイアウト（`sidebar-left.html`）を実装
  - プロジェクトナビゲーション：3階層構造（エピック→子issue→孫issue）
  - Issue Type別アイコン表示：Epic、Story、Task、Sub-task、Bug、その他に対応
  - インデント機能：子issueと孫issueを視覚的に区別
  - アクティブページハイライト：現在のページを強調表示
  - 親階層へのナビゲーション：⬆️ボタンでエピック単位に遡航可能
  - 孤立issue管理：どのエピックにも属さないissueを分離表示
  - レスポンシブ対応：モバイル端末では非表示（768px以下）

## [0.1.0] - Previous releases

### Added
- Initial theme release
- List indentation and styling
- Epic grouping enhancements
