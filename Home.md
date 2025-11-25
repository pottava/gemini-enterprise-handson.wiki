# [Gemini Enterprise](https://cloud.google.com/products/agentspace?hl=ja) ハンズオン

Gemini Enterprise を「1. 管理者視点で作り、2. ユーザー視点で実際に使う」までの流れを体験してみましょう！

# 1. Gemini Enterprise のセットアップ

まずは**管理者として**、ユーザーに提供する Gemini Enterprise アプリケーションを準備していきます。

## 1.1. サービスの有効化

[Google Cloud のコンソール](https://console.cloud.google.com/)にログインしたら  
まずは必要に応じて[日本語に変更](https://console.cloud.google.com/user-preferences/languages)しましょう。

画面上部の検索窓をクリックしてください。

![1.1.1](https://github.com/pottava/gemini-enterprise-handson/wiki/images/1-1-1.png)

"Gemini.." と書き始めると `**Gemini Enterprise** プロダクト・ナレッジワーク向けの..` というメニューが表示されます。  
これをクリックしてください。

![1.1.2](https://github.com/pottava/gemini-enterprise-handson/wiki/images/1-1-2.png)

`30 日間の無料トライアルを始める` をクリックしてください。

![1.1.3](https://github.com/pottava/gemini-enterprise-handson/wiki/images/1-1-3.png)

`続行して API を有効にする` をクリックします。

![1.1.4](https://github.com/pottava/gemini-enterprise-handson/wiki/images/1-1-4.png)

これで、このプロジェクトの Gemini Enterprise サービスが利用できるようになりました ✨

## 1.2. アプリの作成

Gemini Enterprise は **1 つのプロジェクトで複数アプリケーションを起動できる**ようになっています。  
例えば、ユーザー部門別や店舗別に準備するといった使い方が想像できるかと思います。

今回はお試しで 1 つ作るだけなので、名前やリージョンはそのまま `作成` をクリックします。

![1.2.2](https://github.com/pottava/gemini-enterprise-handson/wiki/images/1-2-1.png)

## 1.3. 認証

アプリができました！

次にエンドユーザーがこのアプリにアクセスできるよう、ID 管理を設定しましょう。  
画面左下の `ID を設定する` をクリックしてください。

![1.3.1](https://github.com/pottava/gemini-enterprise-handson/wiki/images/1-3-1.png)

認証設定は **社内のデータ連携とも関わってくる** ので本来はしっかり設計すべきですが  
今回はお試しということで、Google 製品群と相性のよい `Google Identity` を選び、  
`Workforce Identity を確認する` をクリックしてください。

![1.3.2](https://github.com/pottava/gemini-enterprise-handson/wiki/images/1-3-2.png)

これで最低限の設定は完了です！！

ここまでで、すでに以下のようなことができます。

- ユーザー向け Web UI の提供
- [Google 検索によるグラウンディング](https://cloud.google.com/vertex-ai/generative-ai/docs/grounding/grounding-with-google-search?hl=ja)
- [Deep Research によるレポート作成](https://cloud.google.com/gemini/enterprise/docs/research-assistant?hl=ja)
- エージェントの作成と利用
- 動画の生成
- 画像の生成

## 1.4. データストア

情報の検索対象を充実させていきましょう。  
今回は [Google ドライブ](https://workspace.google.com/intl/ja/products/drive/) を連携してみます。

画面の右下の `データストアの作成` を押してください。

![1.4.1](https://github.com/pottava/gemini-enterprise-handson/wiki/images/1-4-1.png)

`Google ドライブ` を選択します。

![1.4.2](https://github.com/pottava/gemini-enterprise-handson/wiki/images/1-4-2.png)

同期するドライブは `すべて` のまま `続行` をクリックします。

![1.4.3](https://github.com/pottava/gemini-enterprise-handson/wiki/images/1-4-3.png)

データコネクタに任意の名前（例えば `google-drive-connector` など）を付け、`作成` をクリックします。

![1.4.4](https://github.com/pottava/gemini-enterprise-handson/wiki/images/1-4-4.png)

これで Google ドライブをデータストアとして設定できました！


## 1.5. 構成の変更

エンドユーザにより安心し、便利に使ってもらうための設定を加えていきます。

左のメニューから `構成` を選び、上部のタブメニューにある `アシスタント` を選択してください。

![1.5.1](https://github.com/pottava/gemini-enterprise-handson/wiki/images/1-5-1.png)

現在インターネット上の情報は [Google 検索によるグラウンディング](https://cloud.google.com/vertex-ai/generative-ai/docs/grounding/grounding-with-google-search?hl=ja) 経由で利用できますが  
企業コンプライアンスや[利用規約](https://cloud.google.com/terms/service-terms)の観点から、エンタープライズでもより安心してご利用いただける  
[エンタープライズ向けウェブ グラウンディング](https://cloud.google.com/vertex-ai/generative-ai/docs/grounding/web-grounding-enterprise?hl=ja) を使ってみましょう。

`Enterprise web search` を選択して `Save and publish` をクリックしてください。

![1.5.2](https://github.com/pottava/gemini-enterprise-handson/wiki/images/1-5-2.png)

続いて、2 つ隣のタブ `機能管理` の設定を変更します。

`機能管理` に移動したら `エージェント デザイナーを有効にする` を `on` に切り替えましょう。

![1.5.3](https://github.com/pottava/gemini-enterprise-handson/wiki/images/1-5-3.png)

画面を一番下までスクロールしたら `Gemini 3 pro (preview)` も `on` に切り替え  
`Save` ボタンで設定を保存してください。

![1.5.4](https://github.com/pottava/gemini-enterprise-handson/wiki/images/1-5-4.png)

管理者としての初期設定は以上です！  
お疲れさまでした 🎉


# 2. Gemini Enterprise の利用

今度はユーザとして、Gemini Enterprise アプリケーションを使ってみましょう。

## 2.1. URL の取得

といいつつ、接続先の確認と配布は管理者にしかできません・・

`アプリの概要` ページにもどり、Gemini Enterprise ウェブ アプリケーションの URL をコピーしてください。

![2.1.1](https://github.com/pottava/gemini-enterprise-handson/wiki/images/2-1-1.png)

## 2.2. ようこそ！

URL をブラウザで開くと以下のような画面が表示されると思います。

![2.2.1](https://github.com/pottava/gemini-enterprise-handson/wiki/images/2-2-1.png)

では実際にチャットをしてみましょう！

ただその前に  
入力欄のすぐ下に設置されている `ツール` ボタンをクリックし  
`エンタープライズ ウェブ検索で検索` を選択してください。

![2.2.2](https://github.com/pottava/gemini-enterprise-handson/wiki/images/2-2-2.png)

その状態で聞きたいことを入力し、Enter を押すと

![2.2.3](https://github.com/pottava/gemini-enterprise-handson/wiki/images/2-2-3.png)

以下のような結果が返ってくると思います。

実際に各応答に利用された検索ソースは地球儀マークから確認できますし  
応答の一番下をクリックすると右側のペインからその一覧をご参照いただくこともできます。

![2.2.4](https://github.com/pottava/gemini-enterprise-handson/wiki/images/2-2-4.png)

ツールやデータをあれこれ変えて動かしてみたり  
サイドメニューの **NotebookLM for Enterprise** もぜひお試しください！

特に NotebookLM for Enterprise は `ソースを追加` において  
[NotebookLM in Pro](https://notebooklm.google/plans?hl=ja) でも利用可能な

- PDF
- .txt
- Markdown
- 音声（例: mp3）

に加え、

- Microsoft Word
- Microsoft PowerPoint
- Microsoft Excel
- 画像 (.png, .jpg, .jpeg)

といったファイルも扱えます！ぜひお試しください 💪

![2.2.5](https://github.com/pottava/gemini-enterprise-handson/wiki/images/2-2-5.png)

# 3. データストアの利用

Google ドライブや Cloud Storage に保存したデータを検索対象にしてみましょう。

## 3.1. Google ドキュメントの作成

Google ドライブの [ホーム画面](https://drive.google.com/drive/home) にアクセスし  
必要に応じて[日本語に変更](https://myaccount.google.com/language)してください。

![3.1.1](https://github.com/pottava/gemini-enterprise-handson/wiki/images/3-1-1.png)

左上の `新規` 作成ボタンを押し、`Google ドキュメント` を選択してください。

![3.1.2](https://github.com/pottava/gemini-enterprise-handson/wiki/images/3-1-2.png)

`ドキュメントを生成` をクリックし

![3.1.3](https://github.com/pottava/gemini-enterprise-handson/wiki/images/3-1-3.png)

Gemini に指示を与えます。内容は..

![3.1.4](https://github.com/pottava/gemini-enterprise-handson/wiki/images/3-1-4.png)

こちらをコピペしてお使いください。

```text
# あなたへの役割指示
あなたは、Google Japan の Pixel マーケティングチームに所属する優秀なプロジェクトマネージャーです。これから、私が指示する設定に基づいて、チームの定例会議の議事録を作成してください。議事録は、架空の人物によるリアルな議論が展開されているように、具体性と臨場感を持たせてください。

# プロジェクトの背景
- **プロジェクト名:** 日本市場における Google Pixel の販売戦略強化プロジェクト
- **目的:** 若年層（18〜29 歳）における Pixel の市場シェアを現在の 15% から 2 年以内に 25% まで引き上げる。
- **現状の課題:**
    - iPhone のブランド力が依然として強い。
    - Pixel 独自の AI 機能（消しゴムマジック、リアルタイム翻訳など）の価値がターゲット層に十分に伝わっていない。
    - コストパフォーマンスよりも「クールさ」「ステータス」でスマートフォンを選ぶ層へのアプローチが弱い。

# チームメンバー（架空）
- **佐藤 健太（議事進行役, あなた）:** プロジェクトマネージャー
- **鈴木 美咲:** マーケティング部長。全体戦略と予算に責任を持つ。
- **高橋 雄大:** デジタルマーケティング担当。SNS や Web 広告の戦略を立案。
- **田中 真理:** キャリア営業担当。ドコモ、au、ソフトバンクとの連携を担当。
- **伊藤 翼:** 広報・PR 担当。メディアやインフルエンサーとのリレーションを構築。
- **渡辺 直人:** プロダクト担当。製品の機能や特徴に関する深い知識を持つ。

# 議事録のフォーマット
以下のフォーマットに沿って、Markdown 形式で出力してください。

---
## 第 [回数] 回 Google Pixel 販売戦略定例会議 議事録

- **日時:** 2025 年 10 月 [日付]（火） 10:00 - 11:30
- **場所:** オンライン（Google Meet）
- **出席者:** 鈴木、高橋、田中、伊藤、渡辺、佐藤（記）
- **アジェンダ:**
    1. [議題1]
    2. [議題2]
    3. [議題3]
- **決定事項:**
    - [決定事項を箇条書き]
- **宿題（Next Action）:**
    - [担当者名]：[タスク内容]（期限：YYYY/MM/DD）

### 1. [議題 1 のタイトル]
（ここに、各出席者の発言を要約したリアルな議論内容を記述。「誰が何を言ったか」が分かるように記述すること。）

### 2. [議題 2 のタイトル]
（同上）

### 3. [議題 3 のタイトル]
（同上）
---

# 第 1 回会議の指示
上記設定に基づき、まず**第 1 回目の会議の議事録**を生成してください。

- **会議の日付:** 2025 年 10 月 7 日（火）
- **アジェンダ:**
    1. プロジェクトキックオフと目標の再確認
    2. 現状の課題と競合（特に iPhone）の分析
    3. 今後の戦略の方向性に関するブレインストーミング
- **議論のポイント:**
    - 鈴木部長から、プロジェクトの重要性と期待が語られる。
    - 田中さんから、キャリアショップでの販売現場の声（例：「お客様はカメラよりブランド名で選ぶ傾向がある」など）が共有される。
    - 高橋さんと伊藤さんから、若年層に響くデジタル施策や PR のアイデア出しが行われる。
    - 渡辺さんから、あまり知られていないが若者に刺さりそうな Pixel の便利機能について紹介がある。
    - 議論は活発に行われるが、具体的な施策まではまだ決まらない。まずは課題の洗い出しと分析を深めることで合意する。
```

本文が生成されたら、もう少し続きを書かせてみます。  
画面右上の Gemini アイコンをクリックし、右下のプロンプトに入力して Enter を押してください。内容は..

![3.1.5](https://github.com/pottava/gemini-enterprise-handson/wiki/images/3-1-5.png)

以下をお使いください。

```text
前回（10 月 7 日）の議事録に続く、**第 2 回目の会議の議事録**を生成してください。

- **会議の日付:** 2025 年 10 月 14 日（火）
- **アジェンダ:**
    1. 前回の宿題事項の進捗確認
    2. ターゲットペルソナの深掘り
    3. マーケティングコンセプト案の検討
- **議論のポイント:**
    - **宿題の確認:**
        - [（第 1 回の宿題をここに貼り付け）例：高橋さん担当の競合 SNS 分析レポート] の結果が報告され、それに基づいて議論が始まる。
        - [（第 1 回の宿題をここに貼り付け）例：田中さん担当のキャリア各社のインセンティブ調査] の結果が共有される。
    - **ペルソナの深掘り:**
        - チームで「大学 3 年生のトレンドに敏感な女性」と「ガジェット好きの社会人1年目の男性」など、具体的なペルソナを 2〜3 体設定する議論を行う。
    - **コンセプト案の検討:**
        - 「AI で、毎日がちょっと楽しくなる。」のような、機能性を前面に出す案と、「"自分らしさ"を表現するカメラ」のような、クリエイティブ性を訴求する案で意見が分かれる。
        - 鈴木部長から、両方の要素を組み合わせた、より強力なコンセプトを次回までに練るよう指示が出る。
```

応答が返ってきたら、一番下までスクロールして `挿入` をクリックします。  

![3.1.6](https://github.com/pottava/gemini-enterprise-handson/wiki/images/3-1-6.png)

`第 2 回 Google Pixel ..` というタイトルが前回の文章の地続きになってしまっていたら  
改行しつつ、文頭で `#` スペースを入力してあげるとタイトルとして見栄えもよくなると思います。

さて、サンプルの議事録ができました。

## 3.2. データストアに対する検索

Gemini Enterprise にもどり、左上の `新規` ボタンから新しいチャットを開き、  
ツールから `内部ソースを検索` を選択します。

その上で "Google Pixel の販売戦略は現状どうなっていますか？" といった問い合わせをお試しください。

![3.2.1](https://github.com/pottava/gemini-enterprise-handson/wiki/images/3-2-1.png)

先ほど作った議事録が情報源となった応答が返ってきましたか？  
データソースへのリンクは Google ドライブのアイコンとして表示されます。

![3.2.2](https://github.com/pottava/gemini-enterprise-handson/wiki/images/3-2-2.png)

ちなみにですが、敢えてツールで `内部ソースを検索` を選択しない場合  
以下のように、インターネットへの検索結果など、複数の情報源を活用した回答が作られます。

![3.2.3](https://github.com/pottava/gemini-enterprise-handson/wiki/images/3-2-3.png)

## 3.3 中級編へ・・

Cloud Storage を使った問い合わせや、カスタムエージェントの登録など  
クラウドの別サービスを利用した応用編は以下から実施いただけます。  
https://github.com/pottava/gemini-enterprise-handson

お疲れさまでした 🎉
