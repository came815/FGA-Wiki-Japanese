## ワイドスクリーンアップデート後のFGOの表示について

**JP, CN, KR, NA:** ノッチを含めて画面全体に表示される必要があります。\
**TW:** FGOでノッチ部分が黒くならない場合は、`More options/Advanced/Ignore notch calculation` をオンにしてください。

TWサーバーでのみ「ノッチ計算を無視」を使用してください。それ以外では効果がありません。

画面上に黒い帯があってはいけません。

## 自分の端末でFGOの表示が異なる場合

### ケース 1: FGOの周囲が黒い

一部のデバイスでは、FGOが全画面表示されない場合があります。これはシステム設定やAndroid 12のジェスチャーナビゲーションが原因の可能性があります。

これはFGAに問題を引き起こす例です：\ <img src="img/samsung-black.jpg" width="300">

Huawei、LG、Samsung、Xiaomi製のデバイスを使用している場合は、システム設定で黒い帯を修正できます。

メーカーごとの全画面設定：

<table>
  <tr>
    <th>メーカー</th>
    <th>ガイド</th>
  </tr>
  <tr>
    <td>Huawei</td>
    <td>
      <ul>
        <li><em>設定</em>アプリを開く</li>
        <li><em>画面と明るさ > その他の画面設定 > 全画面表示</em>へ移動</li>
        <li>FGOのスイッチをオンにする</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>LG</td>
    <td>
      <ul>
        <li><em>設定</em>アプリを開く</li>
        <li><em>画面 > アプリのアスペクト比補正</em>へ移動</li>
        <li>FGOを全画面に設定</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Samsung</td>
    <td>
      <ul>
        <li><em>設定</em>アプリを開く</li>
        <li><em>全画面アプリ</em>を検索して選択</li>
        <li>FGOのスイッチをオンにする</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Xiaomi</td>
    <td>
      <ul>
        <li><em>設定</em>アプリを開く</li>
        <li><em>ディスプレイ > フルスクリーンモード</em>へ移動</li>
        <li>FGOのスイッチをオンにする</li>
      </ul>
    </td>
  </tr>
</table>

他のデバイスを使用している場合は、3ボタンナビゲーション（三角、丸、四角）への切り替えを試してください。それでも解決しない場合やジェスチャーナビゲーションモードを使い続けたい場合は、[Custom Game Area megathread](https://github.com/Fate-Grand-Automata/FGA/issues/1347)を確認してください。

### ケース 2: 画面下部でもFGOの周囲に枠がある場合

LGv60                                  | Google Pixel 4L
\---------------------------------------|----------------------- <img src="img/lg-v60.png" width="300"> | <img src="img/pixel-4L.png" width="300">

黒い枠はジェスチャーナビゲーション用のものです。

これを取り除くには：

*   `設定 > システム > ジェスチャー > システムナビゲーション`へ移動します。
*   `3ボタンナビゲーション`に変更します。

それでも解決しない場合は、[Custom Game Area megathread](https://github.com/Fate-Grand-Automata/FGA/issues/1347)を確認してください。

### ケース 3: Android 7または8を使用していてノッチがある場合

ノッチ検出はAndroid 9以上でのみ可能です。スマホをアップデートするか、設定でノッチを無効にする方法を見つけてください。
