# ARCHITECTURE.md

## 全体構成
ビルドステップ無しの静的PWA。フレームワーク不使用、素のJS/HTML/CSS。
GitHub Pagesで静的ファイルをそのまま配信して公開している。

```
index.html      … UI・状態管理・Supabase呼び出しを含む単一SPA
config.js       … Supabase URL / anon(publishable) keyのみ。空なら体験版
schema.sql      … Supabaseテーブル定義・RLSポリシー（SQL Editorで実行）
manifest.webmanifest, sw.js, icon.png … PWA化（ホーム画面追加対応）
index_backup.html … 旧バージョン(v3)の控え
```

GitHub Pagesはこれらのファイルをそのまま配信するだけなので、ビルド/
デプロイの仕組みを前提にした変更（バンドラ導入等）は行わない。

## index.html 内部構成（読み方のガイド）
1. **教材データ**: `BANK`（5教科の問題バンク）、`ENGLISH_TOPICS`
   （3テーマ×5日の英語教材: フレーズ/クイズ/Liveミッション）。現在も
   将来も当面はこの固定JSデータのまま運用し、DB化は着手しない
2. **状態**: グローバル変数 `state`（five/english/done/reviews）、
   `role`（guest/demo/student/guardian/unlinked/error）、`view`
   （画面名の文字列）で管理。Reduxやルーターは使わず素の変数+再描画
3. **Supabase I/O**:
   - `loadTable()` : ページネーション付き全件取得（500件単位）
   - `latestPerQuestion()` : APPEND ONLYの履歴から、問題ごとの最新1件
     だけを抜き出してUI集計に使う（進捗が重複カウントされないため）。
     履歴の保存方式・集計方式ともに変更しない
   - `loadCloud()` : 4テーブルを並列取得し `state` に反映
   - `send(table,row,conflict)` : insert（five/english系）もしくは
     upsert（completions/reviews系、`onConflict`指定）。role==='demo'
     の場合はSupabaseを呼ばずlocalStorageに同じ形で保存
4. **レンダリング**: `render()` が `role`/`view` から表示する関数を
   選び、`el.innerHTML`に書き込んで `bind()` でイベントを再バインド
   （フルSPA再描画方式。差分更新なし）
5. **ChatGPT Live連携**: `englishPrompt()` / `evaluationPrompt()` が
   日ごとに異なる指示文を生成 → `copyText()` でクリップボードにコピー
   → ユーザーがChatGPTに貼付 → 評価文を `evalText` に貼付 →
   `parseScore()` が正規表現で3項目のスコアを抽出 → `live_reviews`に
   upsert保存

## Supabaseデータモデル（schema.sql）
既存のテーブル構造・RLSは維持する。変更が必要な場合は内容の大小を
問わず事前承認を必須とする。

| テーブル | 役割 | 書込 | 読取 |
|---|---|---|---|
| `learners` | 学習者プロフィール | 管理者SQLのみ | 本人・紐付き保護者 |
| `guardian_links` | 保護者↔学習者の紐付け | 管理者SQLのみ | 本人・紐付き保護者 |
| `five_answers` | 5教科の回答（APPEND ONLY） | 本人のみINSERT | 本人・紐付き保護者 |
| `english_answers` | 英語クイズ回答（APPEND ONLY） | 本人のみINSERT | 本人・紐付き保護者 |
| `english_completions` | レッスン完了記録（UPSERT, lesson_no単位） | 本人のみINSERT | 本人・紐付き保護者 |
| `live_reviews` | ChatGPT Live評価（UPSERT, lesson_no単位） | 本人のみINSERT/UPDATE | 本人・紐付き保護者 |

RLSは全テーブルで有効。`auth.uid()`ベースでACLを判定し、`guardian_links`
を介して保護者の読取のみを許可する。anon/authenticatedロールへの
`grant`も最小権限（INSERT/SELECT/UPDATEのみ、DELETE権限は付与しない）。

five_answers / english_answers は追記型（APPEND ONLY）であり、再挑戦でも
過去の行を削除・上書きしない。画面側の集計は `latestPerQuestion` により
問題ごとの最新1件のみを使う。この保存方式・集計方式は変更しない。

## 認証・ロール遷移
```
未ログイン → guest（ログイン画面 or 体験版へ）
ログイン成功
 ├─ guardian_links にレコードあり → guardian（閲覧専用）
 ├─ learners にレコードあり       → student（本人）
 └─ どちらもなし                 → unlinked（管理者による紐付け待ち）
Supabase接続エラー → error
config.js 未設定 → demo（localStorageのみ、クラウド同期なし）
```

## 将来拡張に向けた設計メモ（いずれも現段階では着手しない）
- **教材DB化**: `BANK`/`ENGLISH_TOPICS`は当面JS内の固定データのまま
  運用する。オフライン体験版（demo）も同じ固定教材を使い続ける。将来
  DB化を検討する場合も、demoモードとの整合性を事前に設計してから着手する
- **Python最適化（将来: GCP Cloud Run + FastAPI想定）**: 学習履歴を
  使った苦手分野の再出題や難易度調整は、将来 GCP Cloud Run 上に
  FastAPIサービスを構築し、そこから分析を行う想定とする。アプリ本体
  （JS/Supabase anon key経由）の書込専用の運用は崩さない。分析側は
  別経路（Supabaseの読取専用ロールやエクスポート）で行い、アプリの
  書込ロジックに分析結果を混ぜる場合もAPPEND ONLY設計を壊さない形に
  限定する。現段階ではこの仕組み・依存関係を一切導入しない
- Supabaseの既存テーブル構造・RLSポリシー・権限は、拡張の際も「本人:
  書込可/保護者:読取専用」の原則を維持し、変更には事前承認を必須とする

## 変更時の動作確認
GitHub Pagesで公開中のアプリに影響する変更を行う場合は、公開前に
ローカル環境（または同等のステージング）で以下を確認する。
- ログイン/ロール分岐（guest/demo/student/guardian/unlinked/error）が
  想定どおり動作すること
- 5教科・英語クイズの回答保存と、進捗集計（最新回答のみの表示）が
  正しく動作すること
- ChatGPT Live用プロンプトのコピーと評価保存が正しく動作すること
