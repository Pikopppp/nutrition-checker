# 栄養成分チェッカー（自分で公開する版）

食品ラベルのエネルギー・タンパク質・脂質を入力すると、1食の目安と比べて判定するWebアプリ（PWA）です。

## ファイル構成
- `index.html` … アプリ本体
- `manifest.webmanifest` … PWA設定（アプリ名・アイコン・全画面表示）
- `sw.js` … オフライン用 Service Worker
- `apple-touch-icon.png` … iPhone用アイコン（180×180）
- `icon-192.png` / `icon-512.png` … Android等用アイコン

## 公開手順（GitHub → Vercel）
1. GitHub のリポジトリ（nutrition-checker）のページで「Add file → Upload files」を選び、このフォルダの中身を全部アップロードして「Commit changes」を押す
2. Vercel（vercel.com）に GitHub アカウントでログインし、「Add New → Project」でこのリポジトリを選んで「Deploy」を押す
3. 発行された `https://◯◯.vercel.app/` のURLをスマホで開く
4. iPhone（Safari）：共有ボタン →「ホーム画面に追加」／ Android（Chrome）：︙メニュー →「アプリをインストール」

更新したいときは、GitHub でファイルを差し替えるだけで Vercel が自動で新しい版を公開します。
