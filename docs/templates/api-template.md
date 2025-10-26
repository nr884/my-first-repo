# 公開API/関数/コンポーネント記述テンプレート

## 名前
- 例: `makeCurry`

## 概要
- 1-3文で機能を説明

## 公開方法
- TS/JS: `export` / `export default`
- Python: モジュールに定義（`__all__` 推奨）
- Go: 先頭大文字で公開
- Java: `public` 修飾子

## シグネチャ
```
// 例: (ingredients: Ingredient[]) => Curry
```

## 引数
- 引数名: 説明（型、必須/任意、デフォルト）

## 返り値
- 型と意味

## 例外/エラー
- 発生条件と対処

## 使用例
```ts
// 例（TypeScript）
import { makeCurry } from "./lib/curry";

const curry = makeCurry([{ name: "chicken" }]);
```

## 注意点/制約
- 制約やパフォーマンス上の注意
