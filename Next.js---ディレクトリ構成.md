https://zenn.dev/yodaka/articles/eca2d4bf552aeb

```
├─ components/         （アプリケーション全体用）
│  ├─ elements/        （アプリケーション全体で使う共通コンポーネント）
│  │  └─ Button/       （ボタンなど。１つのコンポーネントに紐づく機能/CSSは同じディレクトリに）
│  │     ├─ Button.stories.tsx
│  │     └─ Button.tsx
│  └─ layouts/         （アプリケーション全体で使うレイアウトコンポーネント）
│     └─ Header/       （ヘッダ、フッタなど。１つのコンポーネントに紐づく機能/CSSは同じディレクトリに）
│        └─ Header.tsx
├─ pages/              （ページコンポーネント。ディレクトリ構成がURLのルーティング）
├─ features/           （機能ごとに分割）
│  └─ 機能名
│     ├─ api/           （API）
│     ├─ const/         （定数、型）
│     ├─ styles/        （CSSモジュール）
│     ├─ components/    （コンポーネント）
│     └─ hooks/          
│
├─ libs/                （外部ライブラリ）
│  （以下、共通用(機能ごとと同様)）
├─ stores/
├─ config/
├─ const/
├─ hooks/
└─ styles/
```