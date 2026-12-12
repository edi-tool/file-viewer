# 進捗

## 2026-12-12 配信完了

- 本番は `9cd6b64`。キーボード用スキップリンクとSVGの試験対応を含む。Pages用ビルド、配布物の検証、SVG・JTDのブラウザ試験、配信が通過。 [配信ログ](https://github.com/edi-tool/file-viewer/actions/runs/48914146698)
- 公開画面のEdge（320px・1280px）で、Tab→Enterの移動、合成SVGの描画、テキスト表示を確認。試験中に外部オリジンとの通信はなく、LICENSE・NOTICE・JTD用WASMはHTTP 200。 [edi-tool共通の作業記録](https://github.com/edi-tool/.github/blob/main/records/2026-12-12-ui-review.md#ファイル閲覧さんの本番配信)
- 今回の配信作業は完了。スマホ実機と実ファイルによる受入確認は [Issue #1](https://github.com/edi-tool/file-viewer/issues/1) に引き継ぐ。

## 2026-12-12 キーボード操作

- ページ先頭のスキップリンクから主操作領域へ移動できるようにした。

## 2026-11-27 — 事前調査
- 元Issue #12、ハブの開発規約、立体書影のAGENTS、JTD WASM API・ビルド手順、ag-psd、pscat、統合ビュワーの対応表を確認。
- 調査・仕様・形式判定モジュールと合成テストを追加。

## 2026-11-27 — 検証基盤の追加
- PSD/PDF/EPS/TIFF等の合成9ファイルを再現生成するスクリプト、参照描画スクリプト、追加の構造テストを追加。
- Pillow・PyMuPDF・Ghostscriptで合成素材の7参照描画が期待通り。候補レンダラー本体の描画テストとは別。
- pscat の実行上限API、JTDのHTML挿入リスクを確認。docs/VALIDATION.mdに記録。
- npmレジストリ名前解決失敗のため、実際のJS/WASM依存導入とブラウザ検証は未実施。
- 次: P0のライブラリ比較、真正ファイル比較、配布ライセンス確認。

## セッション管理・テスト
- src/session.mjs: ファイル切替・ページ描画のAbortSignal、世代管理、古い描画結果の破棄、エラー伝播。Worker自体の停止とリソース解放は各アダプターが実装する。
- 合成形式判定19件、試料構造4件、セッション6件の計29件がローカルNode22.16.0で成功。GitHub Actionsの結果は未確認。
- 依存なしの暫定CIを追加。UI導入時に組織共通テンプレートに統合する。

## MVP実装
- PR #2をCI成功後にmainへマージ。
- PR #3で共通UI、PDF.js/ag-psd/UTIF/pscat/JTD接続、上限ガード、ブラウザ統合CIを追加。npm依存とlockは取得済み。
- Ubuntu 26.04とPlaywrightの不整合をUbuntu 24.04固定で解消。最初のブラウザ試験はPDFキャンバス待ちで失敗、形式別診断を追加して再試験。
- JTDはWASMビルド・合成文書本文ラウンドトリップをCIで検証する。ページレイアウトは未実装。公開・ハブ登録は未実施。

- CI run 45925582157: Node 42件成功。ChromiumでPSD、TIFF、EPS本体、EPS埋込TIFF、PNGの5描画に成功。PDF/AIはMap#getOrInsertComputed非対応。PDF.jsをlegacy/buildへ変更し再検証。

- PR #3は全CI成功後に main へマージ（49f11fa）。PDF・AI含む合成描画、JTD本文表示が成功。
- 次段階: 上流JTDのMIT描画コードをWorker向けに適応し、ページ近似表示とTIFFページ切替を追加。新CI結果待ち。

## 対応形式拡張
- PR #6は全CI成功後mainへマージ（a2215fc）。PC/スマホ4プロファイルの閲覧操作が成功。
- PR #8: illustrator-pgf 0.1.0原生AI試験、PDF案内検出からのフォールバック、AIT/BMP/テキスト。CI 45928516134で初回合成描画成功。lockを取り込み、PSB/JTD複数ページ試験を追加。最新CIと実ファイル・公開監査は未完。

- 2026-11-27: ライセンス再点検。プレビュー配布物への LICENSE・NOTICE 収録とフッターからの参照を追加。第三者ライセンスの配布監査・実際のビルド確認は公開前の残作業。

- PR #8はmainへマージ（b1c5e35）。配布環境で描画ライブラリ未準備エラーの報告。vendorはgitignoreであり、ブランチ直接配信では含まれない。配布物の必須資産、ハッシュ、Pagesサブパスの描画試験、明示的手動デプロイを追加。公開設定の実測・公開は未実施。

- 2026-11-27: 本番確認。Pages distribution run 45942264610（publish、build/deploy成功）で https://edi-tool.github.io/file-viewer/ を配信中。vendor資産（psd/tiff/pscat/jtd/illustrator）・LICENSE・NOTICEが200、合成PDFを本番でキャンバス描画（中心画素が期待色）。Pages APIのlatest build「errored」は旧ブランチ配信の残り表示で、配信方式はworkflow。未完: 実機iPhone/Android、真正ファイル照合、第三者ライセンスの最終承認、ハブ登録。


## 2026-11-28 — SVG隔離表示と閲覧堅牢化
- SVGを5MiB上限で試験対応。XML事前検査後にBlob URLの画像コンテキストでCanvas描画し、元SVGをDOMへ直接挿入しない。
- DOCTYPE、script、foreignObject、イベント属性、SMILアニメーション、外部href、CSS外部参照を拒否。外部URLを含む合成SVGがネットワーク要求を発生させず拒否されるブラウザ試験を追加。
- ファイル追加は最大50件のまま、超過件数を画面上で通知する。
- 選択中ファイル削除後、次ファイルに保存済みのEPS表示方式を保持するよう修正。
