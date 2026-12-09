<h1 align="center">Awesome Moli</h1>

<p align="center">
  <a href="../README.md">English</a> | <a href="README.zh-CN.md">简体中文</a> | <strong>日本語</strong> | <a href="README.de.md">Deutsch</a> | <a href="README.fr.md">Français</a> | <a href="README.es.md">Español</a> | <a href="README.ko.md">한국어</a>
</p>

> [Moli](https://github.com/lexmount/moli) は AI エージェント向けのオープンソースのヘッドレスブラウザーです。Moli を活用・拡張・配布するプロジェクトを、ブラウザーの自動化ツールからフレームワークとの連携、派生プロジェクト、デプロイ方法、開発事例まで紹介します。

## 目次

- [フォークと派生プロジェクト](#forks-and-derivatives)
- [テスト・QA ツール](#testing-and-qa-tools)
- [ブラウザー自動化とワークフロー](#browser-automation-and-workflows)
- [MCP サーバー](#mcp-servers)
- [Web レンダリングとデータ抽出](#web-rendering-and-extraction)
- [エージェントフレームワークとワークスペース](#agent-frameworks-and-workspaces)
- [パッケージングとデプロイ](#packaging-and-deployment)
- [開発事例と評価](#development-examples-and-evaluations)

<a id="forks-and-derivatives"></a>

## フォークと派生プロジェクト

- **[Limo](https://github.com/Spxg/limo) - Moli が備えるすべてのブラウザー Web API を使って、ターミナルで JavaScript を実行できます。**
- [moli-stealth](https://github.com/Stravia-AI/moli-stealth) - Moli の HTTP 接続と WebSocket 接続に Chrome に近いネットワーク設定を適用します。
- [pilot](https://github.com/WSAdam/pilot) - Playwright MCP でエージェントがページを操作する様子をウィンドウで見られます。

<a id="testing-and-qa"></a>
<a id="testing-and-qa-tools"></a>

## テスト・QA ツール

- [CodeceptJS](https://github.com/codeceptjs/CodeceptJS) - 実験的な Moli バックエンドで E2E テストを実行できます。
- **[e2e](https://github.com/e2e-inc/e2e) - 自然言語の指示で購入手続きなどを Moli 上でテストでき、検証済みの操作はモデルを再度呼び出さずに再生できます。**
- [KMJ CodeBridge](https://github.com/kmjtechno/kmj-codebridge) - 指定の公開テストページから本文を抽出できるか、必要に応じて Moli で確認します。
- [mtw-e2e-runner](https://github.com/fastslack/mtw-e2e-runner) - `moli` ドライバーで JSON 定義の E2E テストを実行し、クリックやスクリーンショットに必要なレイアウトを有効にするため `moli serve --layout` を使います。
- [Taiko](https://docs.taiko.dev/experimental-features/#moli-support) - ローカルの Moli に実験的に対応し、タスクを追加して一覧に表示されることを確認する例を紹介しています。

<a id="browser-tools-and-mcp"></a>
<a id="browser-automation-and-workflows"></a>

## ブラウザー自動化とワークフロー

- [Browser Bridge for Muse](https://github.com/rehantheorylab-pixel/browser-bridge-for-muse) - Muse の Playwright ブラウザーとしてローカルの Moli を選べます。
- [chatctl](https://github.com/ironpark/toolz/tree/main/cli/chatctl) - Chrome でログインすれば、Moli を使ってターミナルからチャット履歴を読めます。
- [chrome-use](https://github.com/leeguooooo/chrome-use/blob/v1.5.297/README.md?plain=1#L326) - 別途起動した Moli サーバーに `--cdp` で接続し、フォーム入力、クリック、スクリーンショットの撮影を行う方法を紹介しています。
- [Delta Browser](https://github.com/DevAnimecx/deltabrowser) - x86_64 Linux 上で Moli をサンドボックスに隔離して MCP のブラウザーセッションを実行します。
- **[dsh-moli](https://github.com/27painter/dsh-moli) - Moli エンジンを基盤とし、DeepSeek Harness、Codex、OpenCode で使えるブラウザーツールです（エンジンは別途インストール）。**
- [Huginn](https://github.com/huginn/huginn/wiki/Browser-Emulation-using-Moli) - ローカルスクリプトで Moli がレンダリングした HTML を Huginn に送り、時刻表に変更があったときだけイベントを生成する例です。
- [Moli Job Apply](https://github.com/mcaupybugs/claude-job-apply-skill-moli) - 応募フォームに入力し、送信前に確認を求める実験的な求職アシスタントです。
- [Navigera](https://andrey-usa.github.io/navigera/concepts/obscura-moli.html) - 実験的な `--engine moli` オプションを選ぶと、Moli 1.1.28 以降ではリアルタイムレイアウトが自動的に有効になります。
- [Puppeteer Sharp](https://www.puppeteersharp.com/docs/ConnectToMoli/) - C# アプリからローカルの Moli に接続し、注文を確定してステータスの変化を確認する方法を紹介しています。

<a id="mcp-servers"></a>

## MCP サーバー

- [sessfork](https://github.com/wasabihu/sessfork) - ローカルの Chrome のログイン状態をエージェントのバックグラウンドブラウザーに引き継ぎ、Moli を選んだ場合は `sessfork-mcp` が macOS と Linux ではパイプ、Windows ではローカル WebSocket で接続します。

<a id="mcp-servers"></a>

## MCP サーバー

Moli を、エージェントがすでに話すプロトコルで使えるようにする MCP サーバーです。ブラウザーはローカルで動作し、Node.js のラッパーを挟まず DevTools パイプで直接操作します。

- **[sessfork-mcp](https://github.com/wasabihu/sessfork/tree/main/rust/sessfork-mcp) - 上記の sessfork プロジェクトに含まれるネイティブ Rust 製 MCP サーバー。Moli を起動し remote-debugging パイプで直接通信するため、Node.js ランタイムは不要です。**

<a id="web-extraction-and-research"></a>
<a id="web-rendering-and-extraction"></a>

## Web レンダリングとデータ抽出

- [888-url2md](https://github.com/tbdavid2019/888-url2md#3-docker-compose) - URL を Markdown や JSON に変換し、Docker 版では対応するブラウザー経由のテキスト抽出に Moli を優先し、必要に応じて Chrome に切り替えます。
- [A3S Search](https://github.com/A3S-Lab/Search) - 検索で見つけた JavaScript 依存のページを Moli で読み取ります。
- [Brains](https://github.com/YuniqueUnic/brains) - Moli を使って動的なページを履歴付きの Markdown ノートとして保存できます。
- [Browser4](https://github.com/platonai/Browser4/blob/main/docs/browser-kernel-support.md) - ローカルの Moli を起動し、ブラウザープロセスごとに 1 ページずつクロールしてコンテンツを抽出できます。
- **[CTI Expert](https://github.com/7onez/cti-expert) - 脅威情報の調査で、JavaScript の実行後に表示されるページ内容を Moli で取得します。 [Moli のインストール（第 4 節）](https://github.com/7onez/cti-expert/blob/main/scripts/platform-setup.md#4-fastest-path--run-the-bundled-installer-once)**
- [HEIS](https://github.com/u4399com-beep/heis) - Moli を使って動的に読み込まれるウェブ小説の章を収集できます。
- [hermes-dev](https://github.com/Sucotasch/hermes-dev#4-deepseek-harness-bridge-agents-own-web-tooling) - `mfetch` は Moli を直接呼んでページを Markdown で読み取り、`render` はブラウザーでの描画が必要なときに Moli を使い、どちらも HTTP に切り替えられます。
- [Lens](https://github.com/bysages/lens) - HTTP API 経由で Moli を使ってウェブページのスクリーンショットを撮れます。
- [ModalPrism](https://github.com/MistLoom/ModalPrism) - Moli で描画した動的ページを保存し、収集時の内容を後から確認できます。
- [Moli Web Research](https://github.com/assistifyai405/moli-webonderzoek) - 保存したウェブページのスナップショットを比較できる、ベータ版のローカル MCP ツールです。
- [molisnap](https://github.com/7a6163/molisnap) - シングルページアプリを事前に描画して、検索クローラーや AI ボットが読める HTML にします。
- [PageSift](https://github.com/YOLOW92/pagesift) - Lightpanda で読み取れない iframe の内容を Moli で取得します。
- [Smart Tool](https://github.com/AllanSantos-DV/smart-tool-dist) - Windows のコーディングエージェントが HTTP だけで本文を取得できないときに Moli を使えます。
- [stvdy](https://github.com/jettapindika/stvdy) - Exa で本文を取得できないときは、Moli でウェブページを学習資料として取り込みます。
- [Vanilla](https://github.com/easylearnfromtw/vanilla) - 外向きの通信を隔離した環境で、Moli を有効にして公開ウェブページの本文を取り込めます。

<a id="agents-and-workspaces"></a>
<a id="agent-frameworks-and-workspaces"></a>

## エージェントフレームワークとワークスペース

- [A3S Code](https://github.com/A3S-Lab/Code) - コーディングエージェントのウェブ検索用に、検証済みの Moli を自動で用意します。
- [agent-fabric](https://github.com/BlueTeam-OU/agent-fabric/blob/main/docs/moli.md) - 複数のコーディングエージェントを管理し、各エージェントが Moli で Web ページを Markdown として読み取れるようにします。
- [agnostic-router-kit](https://github.com/adelvillar1/agnostic-router-kit) - ワークフローで JavaScript ページを読み取るときは、まずローカルの Moli を使います。
- [AION](https://github.com/JayCRL/AION) - Moli で読み取った動的ページをエージェントの作業画面にカード形式で表示します。
- [dsh-qq-bot](https://github.com/arrow1031-dev/dsh-qq-bot) - QQ ボットが必要に応じてローカルの Moli でリンク先を Markdown として読み取れます。
- [Internkim](https://github.com/yeomyeonggeori/internkim) - チームの AI アシスタントがローカルの Moli を使って公開ウェブページを閲覧できます。
- [Lumen](https://github.com/Andrea17982/Lumen) - Claude Code や Codex がデスクトップで共用できる Moli ブラウザーツールを同梱します。
- [mem0-omp](https://github.com/millianlmx/mem0-omp/blob/main/omp-harness/README.md#avec-portainer) - セルフホスト型の OMP コーディングエージェント用サーバーで、Portainer でのデプロイ時にのみ Moli でプルリクエストのプレビューを検証します。
- [Qianxun](https://github.com/imxood/qianxun) - DeepSeek Harness のデスクトップアプリで、ローカルにある Moli とそのバージョンを検出します。
- [Relay](https://github.com/arcwright42/Relay) - Moli でリンク先を読み込み、ページがタイムアウトしてもプロンプトを送信できます。
- [SandVault](https://github.com/webcoyote/sandvault/blob/main/README-SV2.md#a-browser-in-the-sandbox) - macOS 向けのプレリリース版サンドボックス `sv2` では、エージェントが `moli` でスクリーンショットを撮影したり、`moli-lite` でレイアウト計算を省いてページを読んだりできます。
- [Wick](https://github.com/yogasw/wick) - Go エージェントが必要に応じてローカルの Moli でウェブページを Markdown として読めます。

<a id="deployment-and-packaging"></a>
<a id="packaging-and-deployment"></a>

## パッケージングとデプロイ

コミュニティによるインストール定義とデプロイテンプレート。

- [1Panel App](https://github.com/skingko/1panel_app/tree/localApps/apps/x-moli) - コミュニティ製のパッケージで、1Panel から Moli をデプロイできます。
- [A3S CLI](https://github.com/A3S-Lab/CLI) - A3S のコマンドラインツールに、対象プラットフォーム用の Moli ランタイムを同梱します。
- [Homebrew Moli](https://github.com/hoishing/homebrew-moli) - Moli と対応する公式エージェントスキルをまとめて導入できるコミュニティ製の Homebrew tap です。
- [Lattice](https://github.com/mytecor/lattice/tree/main/profiles/moli) - NixOS 上で Moli をホストし、DevTools からリモートでページをデバッグできます。
- [moli-snap](https://snapcraft.io/moli) - スクリーンショットと PDF 出力用のフォントを同梱した、非公式の Linux 向け Moli Snap パッケージです。
- [orbsh/nixos](https://github.com/orbsh/nixos/blob/main/modules/system/units/moli.nix) - Moli のバージョンとチェックサムを固定し、NixOS で同じバイナリをインストールできます。
- [Railway Moli](https://railway.com/deploy/moli?referralCode=sLjDXb) - Railway に Moli をデプロイし、トークン認証付きでブラウザーにリモート接続できます。

<a id="experimental-and-development-examples"></a>
<a id="development-examples-and-evaluations"></a>

## 開発事例と評価

プロトタイプ、開発スクリプト、評価レポート。テスト結果は各プロジェクトの作者による報告です。

- [Aveli](https://github.com/pkmdev-sec/aveli) - ブラウザーエージェントがローカルの Moli に接続できるかを試す実験的なチェックです。
- [govio-map](https://github.com/chenxinma/govio-map) - Moli で設定欄に一文字ずつ入力し、フォーカスが外れないか確かめます。
- [Hydra Downloader](https://github.com/juanpimg/hydradownloader) - スマートフォンの画面幅を変え、ダウンロード画面がはみ出さないか Moli で確認します。
- [laravel-domains](https://github.com/yepbro/laravel-domains) - Moli の複数のバージョンと Chromium でウェブクローラーの動作を比較します。
- [llama.rs](https://github.com/yablokolabs/llama.rs) - ローカルの WebAssembly チャットデモが質問に答えられるか Moli で確認します。
- [Master Maps](https://github.com/0bifthenelse/master-maps) - Moli で 3D 地図の E2E テストを実行し、必要ならローカルの Chromium に切り替えます。
- [Molifasi](https://github.com/A3S-Lab/Molifasi) - Apofasi が次の操作を決め、Moli がページ上で実行するエージェントの試作版です。
- [ScopePay AI](https://github.com/yablokolabs/scopepay-ai) - PayPal のサンドボックスで、購入者が支払いを承認する流れを Moli でテストします。
- [SmartSpecPro](https://github.com/naibarn/SmartSpecPro) - Linux で root 権限を使わない受け入れテストに限って Moli を起動します。

## 貢献

Moli のフォークや派生プロジェクト、新しい活用例を歓迎します。プロジェクトの追加や既存の説明の修正は[貢献ガイド](../CONTRIBUTING.md)をご覧ください。

## 注記

公開コードとドキュメントの初回確認日は **2026-11-19** です。本番での利用状況、顧客関係、テスト結果の独立した検証は対象外です。確認したコミットへのリンク、証拠のスナップショット、過去の言及や参照できなかったリポジトリは[確認記録](REVIEW.md)にまとめています。
