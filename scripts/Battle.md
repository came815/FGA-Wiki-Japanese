
- [はじめに](#はじめに)
- [動画紹介](#動画紹介)
- [バトル設定](#バトル設定)
  - [ステップ 1 - バトル設定メニューに入る](#ステップ-1---バトル設定メニューに入る)
  - [ステップ 2 - フローティングアクションボタンで新しいスクリプトを作成する](#ステップ-2---フローティングアクションボタンで新しいスクリプトを作成する)
  - [ステップ 3 - スクリプトに名前を付ける](#ステップ-3---スクリプトに名前を付ける)
  - [ステップ 4 - コマンドを編集する](#ステップ-4---コマンドを編集する)
- [コマンド](#コマンド)
  - [パーティ配置](#パーティ配置)
  - [スキル配置](#スキル配置)
  - [ターゲット](#ターゲット)
  - [特殊スキル](#特殊スキル)
    - [ククルカン/UDK-バーゲスト](#ククルカンudk-バーゲスト)
      - [ククルカン](#ククルカン)
      - [UDK-バーゲスト](#udk-バーゲスト)
    - [エミヤ/BBドバイ](#エミヤbbドバイ)
    - [スペース・イシュタル](#スペース・イシュタル)
    - [メリュジーヌ/プトレマイオス](#メリュジーヌプトレマイオス)
      - [メリュジーヌのオプションに関する警告](#メリュジーヌのオプションに関する警告)
    - [静希草十郎/シャルロット](#静希草十郎シャルロットハクノゴッホマイナー)
  - [エネミーターゲット](#エネミーターゲット)
  - [宝具 (NP) 順序](#宝具-np-順序)
    - [宝具前の通常カード](#宝具前の通常カード)
  - [マスタースキル](#マスタースキル)
  - [マスタースキル - オーダーチェンジ](#マスタースキル---オーダーチェンジ)
  - [同WAVE内の次ターン、および次WAVE](#同wave内の次ターンおよび次wave)
    - [次WAVE](#次wave)
    - [同WAVE内の次ターン](#同wave内の次ターン)
    - [WAVEとターンインジケーター](#waveとターンインジケーター)
    - [レイドバトル](#レイドバトル)
- [追加バトル設定 (オプション)](#追加バトル設定-オプション)
  - [素材](#素材)
  - [スパム](#スパム)
  - [サーバー](#サーバー)
  - [パーティ選択](#パーティ選択)
  - [カード優先度 (オプション)](#カード優先度-オプション)
    - [カード優先度の説明](#カード優先度の説明)
      - [カード優先度で使用される記号](#カード優先度で使用される記号)
    - [サーヴァント優先度](#サーヴァント優先度)
    - [カードの並べ替え](#カードの並べ替え)
    - [ブレイブチェイン](#ブレイブチェイン)
  - [サポート選択](#サポート選択)
    - [クラス選択](#クラス選択)
    - [サポート選択オプション](#サポート選択オプション)
    - [優先選択](#優先選択)
      - [優先選択 - 優先サーヴァント](#優先選択---優先サーヴァント)
      - [優先サーヴァント - 優先礼装](#優先サーヴァント---優先礼装)
      - [優先サーヴァント - 優先フレンド](#優先サーヴァント---優先フレンド)
      - [最終確認](#最終確認)
      - [フォールバック](#フォールバック)

# はじめに

まず初めに、FGAを初めて使う方は、正しい場所に来ました。

このバトルセクションは、FGAバトル設定専用です。

# 動画紹介

少し古い内容ですが、FGAの設定方法の概要を知ることができます。

<a href="https://youtube.com/watch?v=JOwupZ4W8AQ&feature=youtu.be" target="_blank"> FGA チュートリアル - Build 1437 </a>  

# バトル設定

動画紹介を見た前提で、このセクションではバトル設定のセットアップについてより詳しく解説します。

この詳細チュートリアルでは、「スキル」、「宝具」、「コマンドカード」、「サポート選択」を使用するスクリプトの作成について説明します。

## ステップ 1 - バトル設定メニューに入る

以下のアイコンとラベルを見つけて選択してください。

![Battle Configs image](https://i.imgur.com/gHvukdq.jpeg "Battle Configs")

## ステップ 2 - フローティングアクションボタンで新しいスクリプトを作成する

このアイコンをタップして新しいスクリプトを作成します

![Battle Configs - Create New Script](https://i.imgur.com/9zUDLWf.jpeg "Battle Configs - Create New Script")

## ステップ 3 - スクリプトに名前を付ける

![Battle Configs - Name Script](https://i.imgur.com/O108gg6.jpeg "Battle Configs - Name Script")

スクリプトに特別なメモ（オプション）を追加することもできます。

メモには、このスクリプトを使用するチームのサーヴァントなど、何でも記述できます。

## ステップ 4 - コマンドを編集する

ここで、FGAが戦闘で使用するコマンドを作成します。

![Battle Configs - Command](https://i.imgur.com/2pzGUNp.jpeg "Command")

# コマンド

## パーティ配置

バトルスクリプトを作成する際、サーヴァントの位置が重要であることを覚えておいてください。

パーティ内の各サーヴァントには、最初から最後まで1〜6の番号が割り当てられます。  
![Battle Configs - Servant Position in FGO ](https://i.imgur.com/w14U3rm.jpeg "Servant Position in FGO ")  
![Battle Configs - Servant Position Reference in FGA](https://i.imgur.com/v0Bllrk.jpeg "Servant Position Reference in FGA")

## スキル配置

スクリプトの「スキル」と「宝具」を作成するときは、サーヴァントの位置に基づいて作成し、各スキルはコマンド作成ツール上の文字で表されます。

![Battle Configs - FGO to FGA Command mapping | Servant skills](https://i.imgur.com/qsYHZBi.jpeg "FGO to FGA Command mapping | Servant skills")  
![Battle Configs - FGO to FGA Command mapping | Servant skills](https://i.imgur.com/O3WlnEK.jpeg "FGA Command | Servant skills")

## ターゲット

ターゲット可能なスキルは、サーヴァントの位置番号を使用してスキルを適用します。

![Battle Configs - FGA Command | Servant skills - targetable](https://i.imgur.com/CSwxJbX.jpeg "FGA Command | Servant skills - targetable")  
![Battle Configs - FGO to FGA Command mapping | Servant skills - targetable](https://i.imgur.com/48SRqqX.jpeg "FGO to FGA Command mapping | Servant skills - targetable")

## 特殊スキル

一部のスキルの性質上、それらに対応するために異なる/追加のコマンドマッピングが必要になります。

コマンドビルダーでスキルをクリックした後、FGAは下部に特殊スキルを処理するためのボタンを表示します。
![Special Skill Buttons](https://github.com/user-attachments/assets/2a0c7d82-44a7-4add-9c7d-60cb49b56977)

### ククルカン/UDK-バーゲスト
#### ククルカン
ククルカンの[第1スキル](https://fategrandorder.fandom.com/wiki/Kukulkan#First_Skill)と[第3スキル](https://fategrandorder.fandom.com/wiki/Kukulkan#Third_Skill)は、スターを消費することで追加効果を得られる自己ターゲットスキルです。

クリティカルスターを使用したくない場合は `Option 1` を使用します。

![Kukulkan use option 1](https://github.com/user-attachments/assets/5b25221d-98d9-49a4-ade6-9c59ed6ae4f5)

クリティカルスターを使用したい場合は `Option 2` を使用します。

![Kukulkan use option 2](https://github.com/user-attachments/assets/51091fab-ac7f-4bd3-86d4-2c27087d4405)

下のククルカンボタンをクリックすると、ボタンのラベルをより分かりやすいものに置き換えることができます。

注：特定のサーヴァントを使用する際に必ずクリックする必要はありません。これは視覚的な目的のためだけです。

![Updating Button labels for choices 2 option](https://github.com/user-attachments/assets/53f7d44b-9af8-4a49-a9ea-525e00eff1da)

**バトル**  
![Kuku s1/s3](https://i.imgur.com/JwD0rAe.gif)
  
---  
[第2スキル](https://fategrandorder.fandom.com/wiki/Kukulkan#Second_Skill)はターゲット可能なスキルで、これもスターを消費することで追加効果を得られます。

クリティカルスターを使用したくない場合は `Option 1`、使用したい場合は `Option 2` を使用します。その後、ターゲットにするサーヴァントを選択します。

**バトル**  
![kuku s2](https://i.imgur.com/b7Pdy4E.gif)

#### UDK-バーゲスト
UDK-バーゲストの[第3スキル](https://fategrandorder.fandom.com/wiki/UDK-Barghest#Third_Skill)は、オプションで宝具を全体攻撃から単体攻撃に変更できます。

全体攻撃と単体攻撃を選択するには、まず `Choices (2)` をクリックし、全体攻撃の場合は `Option 1`、単体攻撃の場合は `Option 2` をクリックします。

下部の `UDK-Barghest` ボタンをクリックすると、ボタンの説明をより適切なものに変更できます。
![Barghest s3](https://github.com/user-attachments/assets/d8cfd999-d6b8-493e-b967-ec9751db1477)

### エミヤ/BBドバイ
エミヤとBBドバイは、スキルによって宝具を2種類のバリエーションのいずれかに変更できます。コマンドビルダーで第3スキルをクリックすると、下部に `NP Type (2)` が表示されるので、これらのサーヴァントにはそれを選択する必要があります。

エミヤの第3スキルが完全に強化されている場合のみ、`"NP Type(2)"` オプションを使用してください。
![Emiya's Third Skill Max Upgrade](https://i.imgur.com/ZKH1qSV.png)  
![Emiya's Support Third Skill Max Upgrade](https://i.imgur.com/sFI8IQx.png)  
注：FGAにはスキルが完全に強化されているかどうかを検出する機能はありませんが、優先フレンドを使用して適切なサポートを確保できます。

`NP Type (2)` をクリックすると、2つのオプションが表示されます。下部のボタンをクリックすると、エミヤとBBドバイの各オプションの効果を確認できます。

注：特定のサーヴァントを使用する際に必ずクリックする必要はありません。これは視覚的な目的のためだけです。

![Emiya and BB Dubai Options](https://github.com/user-attachments/assets/3c608461-9809-4c8d-851c-9c8bdcb5e0f1)

**バトル**  
![Emiya](https://i.imgur.com/sYxXXO2.gif)
### スペース・イシュタル

スペース・イシュタルの[第2スキル](https://fategrandorder.fandom.com/wiki/Space_Ishtar#Second_Skill)も宝具タイプを変更できますが、彼女にはクイック、アーツ、バスターの3つの選択肢があります。

第2サーヴァントスキルをクリックすると、下部に `NP Type (3)` が表示され、3つのオプションのいずれかを選択できる新しい画面に移動します。下のボタンを押すと、そのオプションのスキルが何をするかを確認できます。

注：特定のサーヴァントを使用する際に必ずクリックする必要はありません。これは視覚的な目的のためだけです。

![Updating Button labels for three targets option](https://github.com/user-attachments/assets/43997d9f-154b-4c7c-89e7-a2d405c154df)

**バトル**  
![Ishtar](https://i.imgur.com/CuBYrDT.gif)

### メリュジーヌ/プトレマイオス
メリュジーヌの[再臨段階1および2での第3スキル](https://fategrandorder.fandom.com/wiki/M%C3%A9lusine#Third_Skill)と、プトレマイオスの[第3スキル](https://fategrandorder.fandom.com/wiki/Ptolemaios#Third_Skill)は、戦闘中にサーヴァントの再臨段階を変更します。

長いアニメーションと変更されたフェイスカードの両方を考慮するために、`Transform` オプションを使用してください。そうしないと、戦闘の残りの部分でサーヴァント優先度が機能しなくなります。
![Mélusine/Ptolemaios Option](https://github.com/user-attachments/assets/2b224ce2-48a6-4a21-9753-c328b207c7a2)

バトル

![Mélusine option](https://i.imgur.com/hX2mGjA.gif)

#### メリュジーヌのオプションに関する警告
メリュジーヌの再臨段階1および2での第3スキルを使用した後は、それ以降の第3スキルの使用には通常の第3スキルを使用する必要があります。つまり、メリュジーヌが1番目の位置にいる場合は、`c` を使用します。

メリュジーヌがすでに再臨段階3で戦闘を開始している場合は、形態変化しないため、`Transform` オプションを使用する必要はありません。

プトレマイオスの場合、第3スキルを使用するたびに形態が変化するため、`Transform` オプションを使用し続ける必要があります。

### 静希草十郎/シャルロット/ハクノ/ゴッホマイナー
一部のサーヴァントは3つの選択肢を持つ特殊スキルを持っており、FGAで `Choices (3)` ボタンをクリックする必要があります。

- 静希草十郎の[第3スキル](https://fategrandorder.fandom.com/wiki/Shizuki_S%C5%8Dj%C5%ABr%C5%8D#Third_Skill)は、1ターン後にコマンドカードを変更できます
- シャルロットの[強化済み第3スキル](https://fategrandorder.fandom.com/wiki/Charlotte_Corday#Third_Skill)は、選択した選択肢によって異なる効果を得られます。
- ハクノの[第3スキル](https://fategrandorder.fandom.com/wiki/Kishinami_Hakuno_(Female)#Third_Skill)は、3ターンの間ダメージを増加させることができます。
- ゴッホマイナーの[第1スキル](https://fategrandorder.fandom.com/wiki/Van_Gogh_(Miner)#First_Skill)は、3ターンの間カード性能を増加させることができます。

![Choice Three Option](https://github.com/user-attachments/assets/3eedd53f-d7ab-40ea-9e08-bc7dd1d55033)

下のボタンを押すと、そのオプションのスキルが何をするかを確認できます。

注：特定のサーヴァントを使用する際に必ずクリックする必要はありません。これは視覚的な目的のためだけです。
![Updating Button labels for choice three option slot 1](https://github.com/user-attachments/assets/3514c367-2170-4063-9f15-7fe923b479a4)

![Updating Button labels for choice three option slot 3](https://github.com/user-attachments/assets/efff0a9c-ad4c-40e8-af36-40139a8269ca)

**バトル**  
![Soujuurou](https://i.imgur.com/Dg3k6jM.gif)
## エネミーターゲット

味方のサーヴァントと同様に、敵にも番号があり、ターゲットにすることができます。

![Battle Configs - FGO to FGA Command mapping | Enemy Targeting](https://i.imgur.com/bWmlZxc.jpeg "FGO to FGA Command mapping | Enemy Targeting")![Battle Configs - FGA Command | Enemy Targeting](https://i.imgur.com/obg3W9d.jpeg "FGA Command | Enemy Targeting")

FGOと同様に、一度に選択できる敵は1体のみです。

![Battle Configs - FGA Command | Enemy Targeting](https://i.imgur.com/174JOiI.gif "FGA Command | Enemy Targeting")

## 宝具 (NP) 順序

宝具 (NP) はサーヴァントの位置を使用します。

**注:** NPは任意の順序で使用できます。  
ただし、__*選択した順序で使用される*__ことに注意してください。

![Battle Configs - FGO to FGA Command mapping | Noble Phantasm](https://i.imgur.com/QqAdwQO.jpeg "FGO to FGA Command mapping | Noble Phantasm")  
![Battle Configs - FGA Command | Noble Phantasm](https://i.imgur.com/wGC1mDx.jpeg "FGA Command | Noble Phantasm")

### 宝具前の通常カード

NPの前にカードを使用する必要がある場合は、以下のオプションを選択できます。

![Cards before NP](https://i.imgur.com/XTrJTZT.png)

## マスタースキル

マスタースキルは、オーダーチェンジを除き、すべての「魔術礼装」で同様に処理されます。

![Battle Configs - FGO to FGA Command mapping | Mystic Codes](https://i.imgur.com/2FTn2rj.jpeg "FGO to FGA Command mapping | Mystic Codes")

![Battle Configs - FGA Command | Mystic Code](https://i.imgur.com/c97pPEU.jpeg "FGA Command | Mystic Code")

## マスタースキル - オーダーチェンジ

オーダーチェンジ魔術礼装を使用する場合は、`l` コマンドを使用しないでください。代わりに、オーダーチェンジコマンドを使用してください。

![Battle Configs - FGA Command | Mystic Code - Plugsuit](https://i.imgur.com/LQVSDkA.png "FGA Command | Mystic Code - Plugsuit")

これにより、オーダーチェンジメニューが起動します。

![Order Change](https://i.imgur.com/BY5izMc.png)

## 同WAVE内の次ターン、および次WAVE

このステップでは、WAVEとターンの両方のオプションについて説明します。

![Battle Configs - FGA Command | Wave and Turn options](https://i.imgur.com/L1PhUKr.jpeg "FGA Command | Wave and Turn options")

### 次WAVE

右上に表示されるWAVEまたはバトルです。

![Battle Configs - FGA Command | Wave](https://i.imgur.com/2AKqyb4.jpeg)

WAVEのスキルやNPを設定した後、この「次WAVE」ボタンを押すことで次のWAVEに切り替えることができます。

![Battle Configs - FGA Command | Next Wave Symbol](https://i.imgur.com/1oxfjxB.jpeg "Next Wave Symbol")

上記の記号に注意してください。これは、次のWAVEにスキップしたことを示します。

WAVEをスキップすることで、次のWAVEになるまで他に何もしないことをFGAに指示します。

次のWAVEボタンを使用すると、それ以降に使用するすべてのスキルは次のWAVEでのみアクティブになるため、**注意**してください。  
スクリプトを再確認して間違いがないか確認してください。

___  

### 同WAVE内の次ターン

![Battle Configs - FGA Command | Next Turn Symbol](https://i.imgur.com/oLEXWYG.jpeg "Next Turn Symbol")

ターンはこの記号で示されます

![Battle Configs - FGA Command | Next Turn Symbol](https://i.imgur.com/YuEz0sl.jpeg "Next Turn Symbol")
  
---  

### WAVEとターンインジケーター

FGA [Build 2382](https://github.com/Fate-Grand-Automata/FGA/releases/tag/2382)以降、現在のWAVEとターンをコマンドで追跡できるようになりました。

![Main menu](https://i.imgur.com/yvcme5d.png)

![Attack Menu](https://i.imgur.com/x9Jzjxg.png)
  
---  

### レイドバトル

レイドバトルは1WAVEしかない場合があります。

![Raid](https://i.imgur.com/cCjdCIM.jpeg)

その場合は、`同WAVE内の次ターン`のオプションを選択する必要があります。

![Raid Option](https://i.imgur.com/oBUJcqJ.png)

___  

# 追加バトル設定 (オプション)

## 素材

特定の素材を周回したい場合に使用できます。

![Battle Configs - Material](https://i.imgur.com/ctteami.jpeg "Battle Configs - Material")

![Material Selection](https://i.imgur.com/2IQKvSj.png)

選択した素材はリストの一番上に表示されます。

![Selected Material](https://i.imgur.com/FGyjJng.png)

素材を選択して `OK` を押すと、最初に選択した3つの素材の概要が表示されます。

![Material Summary](https://i.imgur.com/LDrLxre.png)

## スパム

スパムオプションの仕組み

[https://github.com/Fate-Grand-Automata/FGA/issues/510](https://github.com/Fate-Grand-Automata/FGA/issues/510 "https://github.com/Fate-Grand-Automata/FGA/issues/510")

## サーバー

複数のサーバーでプレイしている場合、ゲーム内でポップアップメニューが表示されたときに、その特定のサーバーのスクリプトのみを表示するようにできます。

![Battle Configs - Server Selection](https://i.imgur.com/ihEg1WS.jpeg "Battle Configs - Server Selection")

## パーティ選択

パーティスロットの1つをスクリプトに割り当てることができます。これにより、FGAを起動するたびに、最後に使用したパーティが正しいスロットにあるかどうかを確認し、  
そうでない場合は正しいスロットに切り替えます。

![Battle Configs - Party Selection](https://i.imgur.com/ACFI8kc.jpeg "Battle Configs - Party Selection")

## カード優先度 (オプション)

カード優先度はオプション機能です。  
新しいスクリプトを作成するたびに設定する必要はないことに注意してください。

![Battle Configs - Card Priority](https://i.imgur.com/XbdSqhZ.jpeg "Battle Configs - Card Priority")

___  

### カード優先度の説明

カード優先度は、FGAにフェイスカードの処理方法を指示するために使用されます。

上位にあるカードは、下位にあるカードよりも優先的に使用されます。

![Battle Configs - Card Priority Interface](https://i.imgur.com/VGszBHI.jpeg)

#### カード優先度で使用される記号

- WB = 弱いバスター
- WA = 弱いアーツ
- WQ = 弱いクイック
- B - バスター
- A - アーツ
- Q - クイック
- RB = 抵抗バスター（バスター以外を優先）
- RA = 抵抗アーツ
- RQ = 抵抗クイック

カードは、次のようなさまざまなユースケースに合わせて変更できます。

- バスターカード優先の場合：

  ![Battle Configs - Card Priority | Buster](https://i.imgur.com/0I1BRzp.jpeg "Battle Configs - Card Priority | Buster")

- フェイスカードでNPチャージする場合（アーツカード優先）：

  ![Battle Configs - Card Priority | Art](https://i.imgur.com/c0IRnTr.jpeg "Battle Configs - Card Priority | Art")

- スター稼ぎの場合（クイックカード優先）：

  ![Battle Configs - Card Priority | Quick](https://i.imgur.com/2a483et.jpeg "Battle Configs - Card Priority | Quick")

異なるWAVEで異なるカード優先度を設定したい場合は、WAVEを追加して、カード優先度を好みに合わせて並べ替えることができます。

それ以外の場合は、すべてのWAVEでデフォルトが使用されるため、同じ優先度が必要な場合は、WAVE 1の優先度オプションを設定するか、そのままにしておくだけで済みます。

したがって、異なる目的で使用しない場合は、追加する必要はありません。  
![Battle Configs - Card Priority | Default](https://i.imgur.com/N6WfLVB.jpeg "Battle Configs - Card Priority | Default")
___  

### サーヴァント優先度

サーヴァント優先度は、カード優先度よりも優先されます。

サーヴァント優先度を有効にするには、オンにする必要があります。

![Servant priority on](https://i.imgur.com/KSXE36s.png)

その後、優先したいサーヴァントを選択できます。

![Servant priority](https://i.imgur.com/fz9BBtX.png)

[パーティ配置](#パーティ配置)の位置に従ってください。

___  

### ブレイブチェイン

サーヴァント優先度を使用しない限り、ブレイブチェインには3つのオプションしかありません。

![Battle Configs - Card Priority | Brave Chain options](https://i.imgur.com/nhPPIM0.jpeg "Battle Configs - Card Priority | Brave Chain options")
___  

### カードの並べ替え

FGOで3枚のフェイスカードを選ぶ際、カードの位置によってダメージと効果が決まります。  
例えば、クイックカードはスターを多く生成し、アーツカードはNPを多く生成し、バスターカードはより多くのダメージを与えます。

同時に、1枚目のカードはすべてのフェイスカードに適用されるボーナス効果を決定します。例えば、  
バスターカードが最初に選ばれると、すべてのフェイスカードのダメージが増加します。

カードの並べ替え機能は、2番目に強いカードが最後に使用されるように、3枚の最強カードを並べ替えます。

![Face Cards](img/face-cards.jpg)

デフォルトのカード優先度が使用される場合、FGAは次の3枚のカードを選択します：
- 水着ジャンヌ バスター (最強カード)
- キャストリア バスター (3番目に強いカード)
- 水着ジャンヌ アーツ (2番目に強いカード)

___  

## サポート選択

### クラス選択

クラスを選択しない場合、FGAは画面に表示されている現在のクラスからサポートを選択します。

![Battle Configs - Support Selection | Class Selection](https://i.imgur.com/fM3HW6p.png "Battle Configs - Support Selection | Class Selection")

選択したいクラスをクリックしてください。

![click class](https://i.imgur.com/yRsgVGU.png)

`All` オプションを確認したい場合は、このボタンを切り替えます。

![All](https://i.imgur.com/rKsjhgd.png)

:warn: この機能は、ソロモンをクリアしていないユーザーには確実に機能しません。「クエスト開始」ボタンは、  
左上の戻るボタンを手動でクリックするまで反応しなくなります。

### サポート選択オプション

サポートを選択するには3つの方法があります。

![Battle Configs - Support Selection](https://i.imgur.com/ZAJsjDK.png "Battle Configs - Support Selection")

1. First（最初）

   FGAは、サポート選択画面に表示される最初のサポートを選択します。

2. Manual（手動）

   FGAは終了し、手動でサポートを選択する必要があります。サポートを選択した後、再度FGAを実行してください。

3. Preferred（優先）

   FGAは、サポート選択の設定に一致するサポートをその順序で選択します。

### 優先選択

使用したいサポートを指定したい場合は、優先選択を使用できます。

![Battle Configs - Support Selection | Preferred Selection](https://i.imgur.com/VcKxqmu.png "Battle Configs - Support Selection | Preferred Selection")

優先設定を行うには、優先選択オプションをクリックする必要があります。

![Battle Configs - Support Selection | Preferred Selection](https://i.imgur.com/om1dM9K.png "Battle Configs - Support Selection | Preferred Selection")

その後、優先設定を行うことができます。

#### 優先選択 - 優先サーヴァント

優先サーヴァントオプションをクリックすると、希望するサーヴァントを選択できるダイアログが表示されます。

![Servants](https://i.imgur.com/G2aheeG.png)

その後、優先サーヴァントが `最終再臨` である必要があるか、どのスキルが `スキルマ` である必要があるかを選択できます。

![Servant Settings](https://i.imgur.com/NRpwsuV.png)

注：FGAはスキルレベルが最大レベル `Lv. 10` かどうかしか確実に検出できません。FGAは現在のスキルレベルを検出できません。

#### 優先サーヴァント - 優先礼装

優先礼装をクリックし、希望する礼装を選択します。

![CE](https://i.imgur.com/017VHsd.png)

その後、優先礼装が `最大解放` である必要があるかを選択できます。

![CE Settings](https://i.imgur.com/SimCcz4.png)

ただし、イベントの場合は、サポート画像作成でイベント礼装画像を作成するよりも、  
ゲーム内の特効礼装フィルターを使用する方が簡単です。

#### 優先サーヴァント - 優先フレンド

特定のフレンドのサポートサーヴァントを使用したい場合は、このオプションを有効にします。

これは、レベル90の宝具1サーヴァントでは周回クエストに十分な強さがない場合に役立ちます。FGAはサーヴァントのレベル、  
宝具レベル、アペンドスキルレベルを検出できないため、フレンド名を使用してそれらをフィルタリングできます。

もちろん、FGAはそれらの基準を満たすフレンド以外のサーヴァントを選択することはできません。

`support` -> `friends` ディレクトリに画像がない場合は、次のようになります：

![Preferred Friends](https://i.imgur.com/GAq5wIK.png)

サポート画像作成で画像を作成したら、フレンドを選択できます。

![Preferred Friends](https://i.imgur.com/yJGbnsn.png)

#### 最終確認

![Preferred Selection](https://i.imgur.com/DSjRziN.png)

#### フォールバック

優先サポートが見つからない場合、FGAは `More Options -> Advanced -> Fine-Tune -> Support` の設定に従って  
サポートリストを更新します。

![Battle Configs - Support Selection | Preferred Selection | Fine-Tune](https://i.imgur.com/Ewh6o4r.png "Battle Configs - Support Selection | Preferred Selection | Fine-Tune")

制限に達した後（例：更新回数）、FGAはフォールバックオプションでの設定に応じて動作します。

![Fallback](https://i.imgur.com/1z9dP1t.png)
