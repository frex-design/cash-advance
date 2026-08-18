# cash-advance（立替精算管理システム）

株式会社フレックスデザイン 社内向け・現金立替精算の申請／承認／精算管理ツール。

- 公開URL: https://frex-design.github.io/cash-advance/
- バックエンド: Supabase（プロジェクト `grhqmuqzpjwiuyexasmm` / 社内ツール共通）
- 構成: 単一 `index.html`（GitHub Pages 配信）。travel-allowance と同じ土台。

## 機能
- 新規申請（申請者・費用区分・支出日・金額の複数明細・備考）
- 申請一覧（検索・ステータス絞込・詳細／編集／削除・CSV出力）
- ステータス業務フロー: 未承認 → 承認済 → 精算 → 受領
- 集計レポート（費用区分別・申請者別）
- メンバー管理・受領書発行

## データ構造（Supabase）
- `members` … 申請者
- `expenses` … 申請（`R-0001` 形式ID）
- `expense_items` … 費用明細

## 運用メモ
- 認証なし（anonキー直・travel-allowance と同運用）。URLは社内限定で共有すること。
