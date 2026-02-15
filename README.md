# ⚾ けいさんやきゅう (Baseball Math Game)

小学3年生向けの楽しい算数学習ゲーム！計算問題を解いてホームランを打とう！

## 🎮 ゲームの特徴

- **野球とゲーム**: 計算問題を解くとバッターがバットを振ります
- **スピードで評価**: 速く正解するほど良い打球（ヒット→ホームラン）
- **3回制の試合**: 本物の野球のようなゲーム進行
- **学習追跡**: 正答率や平均時間を記録
- **モバイル最適化**: スマホで快適にプレイ可能

## 🚀 デプロイ方法

### 方法1: Vercel（推奨・無料）

1. [Vercel](https://vercel.com)にアクセスしてGitHubでログイン
2. 「New Project」をクリック
3. このフォルダをGitHubにプッシュ
4. Vercelでインポート
5. 自動的にデプロイされます！

### 方法2: Netlify（無料）

1. [Netlify](https://netlify.com)にアクセス
2. 「Add new site」→「Deploy manually」
3. このフォルダをドラッグ&ドロップ
4. デプロイ完了！

### 方法3: GitHub Pages

1. GitHubリポジトリを作成
2. このフォルダの内容をプッシュ
3. GitHub Actionsで自動デプロイ

## 💻 ローカルで実行

```bash
# 依存関係のインストール
npm install

# 開発サーバー起動
npm run dev

# ブラウザで http://localhost:5173 を開く
```

## 📱 モバイルでテスト

ローカル開発時にモバイルでテストする：

```bash
npm run dev -- --host
```

スマホで `http://[あなたのIPアドレス]:5173` にアクセス

## 🎯 対象年齢

小学3年生（8〜9歳）

## 📚 学習内容

- 足し算（2〜3桁）
- 引き算（2〜3桁）
- 掛け算（九九）
- 割り算（基本）

## 🛠️ 技術スタック

- React 18
- Vite
- Tailwind CSS
- Lucide React Icons

## 📄 ライセンス

MIT License
