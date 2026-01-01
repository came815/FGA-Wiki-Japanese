## Nox

Noxでは、MediaProjectionが動作しないようで、FGAにはRootが必要です。

*   **Android 7** インスタンスを使用していることを確認してください。
    Noxインスタンスの管理/作成には [MultiDrive](https://www.bignox.com/blog/how-to-run-multiple-android-instances-with-nox-app-player/) を使用してください。
*   アプリの `More options` へ移動し、`Use Root for Screenshots` をオンにしてください。
*   また、Noxの設定から `Root` を有効にする必要があります。[How to root Nox](https://www.bignox.com/blog/how-to-root-nox-app-player/) を参照してください。

## Bluestacks

これらの設定はテスト済みですが、他の設定でも動作する可能性があります：

*   Bluestacks X をインストール
*   マルチインスタンスマネージャーを管理者として起動し、64-bit Pie インスタンスを作成してください
*   スクリーンショットにRootを使用**しない**でください
*   高パフォーマンスモードに変更してください：
    *   Bluestacksの設定を開く
    *   `パフォーマンス`タブへ移動
    *   `パフォーマンスモード` を `高パフォーマンス` に設定（一部のインストールでは、FGAサービスを開始するとすぐにBluestacksが破損するため、代わりに `互換性` モードを有効にする必要があります）
    *   設定を保存してBluestacksを再起動
*   FGAはGithubからではなく、Playストアからインストールしてください
*   FGAサービスを開始するには、まず画面を縦向きに回転させてください。詳細は[このコメント](https://github.com/Fate-Grand-Automata/FGA/issues/967#issuecomment-974652785)を参照してください。

## MEmu

*   MEmuの `エンジン` 設定でRootモードを有効にする
*   `More options` -> `Advanced` の `Use Root for Screenshots` を有効にする

## LDPLAYER

*   ldplayerの設定を変更することなく動作します

## MuMu 

*  再生ボタンを表示させるには、メインのエミュレーター設定で「バックグラウンドで実行し続ける」を無効にする必要があります
<img width="903" height="229" alt="image" src="https://github.com/user-attachments/assets/9686d245-97d0-4842-ae2d-21f8b6f41550" />
