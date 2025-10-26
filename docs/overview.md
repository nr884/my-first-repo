# 公開API・関数・コンポーネント一覧

現在、コードベース内のプログラム言語ファイル（TS/JS/Py/Go/Java）から検出された公開要素はありません。

このリポジトリでは、`cooking/` ディレクトリに計画・スケジュール・買い物リストのMarkdownが存在します。これらは「ドキュメントAPI」として利用可能です。

## ドキュメントAPI（擬似的な公開要素）
- Cooking Guides
  - `cooking/curry_plan.md`: 辛いカレー作りの計画とタスク
  - `cooking/curry_schedule.md`: 当日のタイムライン
  - `cooking/shopping_list.md`: 購入リスト

## 今後の追加対象
- 新規でコード（スクリプトやライブラリ）が追加された場合、以下の規約に従い公開要素を追加:
  - 命名: 意味のある関数名・クラス名
  - 可視性: `export`（TS/JS）、`public`（Java）などで外部公開
  - ドキュメント: JSDoc/Docstring を併記
  - 使用例: `usage-examples.md` に最低1例
