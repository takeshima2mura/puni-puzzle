ぷにぷに Android版（全画面・ホーム画面アプリ対応）
====================================================

このZIPは、元のゲームをベースにPWA設定とスマホ向け表示を強化したものです。

変更点:
- アプリ名を「ぷにぷに」に変更
- ホーム画面インストール用のPWA設定を強化
- 全画面表示を優先する manifest 設定
- ゲーム内に「全画面」ボタンを追加
- Androidの画面サイズ・セーフエリアに合わせたレイアウト
- Service Workerのキャッシュを v2 に更新

GitHub Pagesで公開する手順:
1. ZIPを解凍し、中のファイル6点をGitHubリポジトリの一番上（root）にアップロード。
2. GitHubの Settings > Pages を開く。
3. Build and deployment を「Deploy from a branch」にする。
4. Branchを「main」、フォルダを「/(root)」にしてSave。
5. 公開URLをChromeで開く。
6. Chromeの︙メニューから「アプリをインストール」または「ホーム画面に追加」を選ぶ。
7. ホーム画面の「ぷにぷに」アイコンから起動する。

全画面について:
- インストールしたPWAは manifest の fullscreen 表示を要求します。
- ゲーム内の「全画面」ボタンでもブラウザのFullscreen APIを呼び出します。
- Android/Chromeのバージョンや端末設定によって、ステータスバーやナビゲーションバーの表示は異なる場合があります。

注意:
- これはPWAです。Google Play公開用のAPKではありません。
- まずGitHub Pagesで公開し、Android Chromeからインストールして動作確認してください。
