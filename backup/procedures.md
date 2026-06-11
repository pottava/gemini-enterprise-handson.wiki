# 管理者視点


## 1.6. ユーザーの追加

ここまで設定してきた Gemini Enterprise アプリケーションにユーザーを追加します。

すべての Gemini Enterprise アプリケーションを横断する共通の設定画面を開きましょう。以下の URL を **Ctrl キーを押しながらクリック**してください。  
https://console.cloud.google.com/gemini-enterprise/user-license

Gemini Enterprise は月あたりのユーザー数でライセンスを購入して利用するサービスであり、  
ユースケースに応じて事前に[エディション](https://docs.cloud.google.com/gemini/enterprise/docs/editions?hl=ja)を選んでライセンスを購入する必要があるのですが  
今回は 30 日間の無償ライセンスであるため `Gemini Enterprise ライセンス` についてはそのままで OK です。

![1.6.1](https://github.com/pottava/gemini-enterprise-handson/wiki/images/1-6-1.png)

ということで `ユーザーの追加` をクリックしてください。

![1.6.2](https://github.com/pottava/gemini-enterprise-handson/wiki/images/1-6-2.png)

追加したいメンバーのアドレスを入力し `free_trial_gemini` を選択、`送信` します。

![1.6.3](https://github.com/pottava/gemini-enterprise-handson/wiki/images/1-6-3.png)

メンバーが追加できたら **追加したい [Gemini Enterprise アプリ](https://console.cloud.google.com/gemini-enterprise/apps)の** 画面にもどり、  
`IAM 権限を設定する` セクションの `アクセスを許可` をクリックしてください。

![1.6.4](https://github.com/pottava/gemini-enterprise-handson/wiki/images/1-6-4.png)

`プリンシパル` として先ほど追加したユーザーを改めて指定して、このアプリケーションにアクセスするための権限である **ディスカバリー エンジン ユーザー** を選び、`保存` をクリックしてください。  
（エージェントの設定なども任せたい場合は「ディスカバリー エンジン編集者」としてください）

![1.6.5](https://github.com/pottava/gemini-enterprise-handson/wiki/images/1-6-5.png)

## 1.7. データストア

情報の検索対象を充実させていきましょう。  
今回は [Google ドライブ](https://workspace.google.com/intl/ja/products/drive/) を連携してみます。

まず **Google ドライブの API** を有効にします。以下の URL を **Ctrl キーを押しながらクリック**してください。  
https://console.cloud.google.com/flows/enableapi?apiid=drive.googleapis.com&hl=ja

アクセス有効化画面が開いたら、`次へ` を押してください。

![1.7.1](https://github.com/pottava/gemini-enterprise-handson/wiki/images/1-7-1.png)

続けて `有効にする` を押してください。

![1.7.2](https://github.com/pottava/gemini-enterprise-handson/wiki/images/1-7-2.png)

続けて **OAuth クライアント認証情報** を作成します。以下の URL を **Ctrl キーを押しながらクリック**してください。  
https://console.cloud.google.com/auth/clients?hl=ja

`開始` をクリックしてください。

![1.7.3](https://github.com/pottava/gemini-enterprise-handson/wiki/images/1-7-3.png)

**アプリ名** には任意の文字（例えば `gemini-enterprise`）を入力し、  
**ユーザー サポートメール** は入力欄をクリックした時の最初の選択肢を選び、`次へ` を押してください。

![1.7.4](https://github.com/pottava/gemini-enterprise-handson/wiki/images/1-7-4.png)

今回作る Gemini Enterprise は **社内向け** サービスです。`内部` を選択し、`次へ` を押してください。

![1.7.5](https://github.com/pottava/gemini-enterprise-handson/wiki/images/1-7-5.png)

連絡先には、画面右上のユーザーロゴをクリックしたときに表示されるメールアドレスを設定し、`次へ` を押してください。

![1.7.6](https://github.com/pottava/gemini-enterprise-handson/wiki/images/1-7-6.png)

「ユーザーデータに関するポリシー」に同意するにチェックをつけ、`続行`、`作成` を押してください。

![1.7.7](https://github.com/pottava/gemini-enterprise-handson/wiki/images/1-7-7.png)

これで、OAuth クライアントを必要とするアプリケーションの定義ができました。  
早速 OAuth クライアントを作ります。`OAuth クライアントを作成` をクリックしてください。

![1.7.8](https://github.com/pottava/gemini-enterprise-handson/wiki/images/1-7-8.png)

以下 3 つの値を設定し、`作成` をクリックしてください。

- **アプリケーションの種類**: `ウェブ アプリケーション`
- **名前**: `gemini-enterprise`
- **承認済みのリダイレクト URI**: `URI を追加` をクリックして https://vertexaisearch.cloud.google.com/oauth-redirect を入力

![1.7.9](https://github.com/pottava/gemini-enterprise-handson/wiki/images/1-7-9.png)

OAuth クライアントができました。画面上表示された以下の値をどこかに保存してください。  
（それらの値が含まれる JSON としてダウンロードしておけば、後から読み取ることもできます）

- クライアント ID
- クライアント シークレット

![1.7.10](https://github.com/pottava/gemini-enterprise-handson/wiki/images/1-7-10.png)

ここまでできたら、Gemini Enterprise の設定にもどります。以下の URL を **Ctrl キーを押しながらクリック**してください。  
https://console.cloud.google.com/gemini-enterprise/apps

さきほど作成した Gemini Enterprise アプリケーションを選択します。

![1.5.0](https://github.com/pottava/gemini-enterprise-handson/wiki/images/1-5-0.png)

`データストアの作成` を押してください。

![1.4.1](https://github.com/pottava/gemini-enterprise-handson/wiki/images/1-4-1.png)

`Google ドライブ` を選択します。

![1.4.2](https://github.com/pottava/gemini-enterprise-handson/wiki/images/1-4-2.png)

同期するドライブは `すべて` のまま `続行` をクリックします。

![1.4.3](https://github.com/pottava/gemini-enterprise-handson/wiki/images/1-4-3.png)

さきほど保存した　`クライアント ID` と `クライアント シークレット` を入力し、`認証を確認する` をクリックしてください。

![1.4.4](https://github.com/pottava/gemini-enterprise-handson/wiki/images/1-4-4.png)

ログインしているユーザーをクリックし、アクセスを許可します。右下の `Allow` をクリックしてください。

![1.4.5](https://github.com/pottava/gemini-enterprise-handson/wiki/images/1-4-5.png)

Gemini Enterprise に許可するアクションを選択し、`続行` をクリックしてください。

![1.4.6](https://github.com/pottava/gemini-enterprise-handson/wiki/images/1-4-6.png)

データコネクタに任意の名前（例えば `google-drive-connector` など）を付け、`作成` をクリックします。

![1.4.7](https://github.com/pottava/gemini-enterprise-handson/wiki/images/1-4-7.png)

これで Google ドライブをデータストアとして設定できました！


# ユーザ視点

# 2. データストアの利用

Google ドライブや Cloud Storage に保存したデータを検索対象にしてみましょう。

（UI での AI エージェント作成を試したい方は 4 章に進んでください）

## 2.1. Google ドキュメントの作成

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

## 2.2. データストアに対する検索

Gemini Enterprise にもどり、左上の `新規` ボタンから新しいチャットを開き、  
ツールから `内部ソースを検索` を選択します。

その上で "Google Pixel の販売戦略は現状どうなっていますか？" といった問い合わせをお試しください。

![3.2.1](https://github.com/pottava/gemini-enterprise-handson/wiki/images/3-2-1.png)

先ほど作った議事録が情報源となった応答が返ってきましたか？  
データソースへのリンクは Google ドライブのアイコンとして表示されます。

![3.2.2](https://github.com/pottava/gemini-enterprise-handson/wiki/images/3-2-2.png)

内部的には、Google ドライブの中からはあなたのアクセス権があるファイルを検索し  
それに基づいて生成 AI が回答を作成しているのですが、特定ファイルを指定することも可能です。

チャットボックス左下の `+` ボタンから `ドライブから追加` をクリックします。

![3.2.3](https://github.com/pottava/gemini-enterprise-handson/wiki/images/3-2-3.png)

生成 AI に渡したいファイルを選択して `Insert` ボタンを押してください。

![3.2.4](https://github.com/pottava/gemini-enterprise-handson/wiki/images/3-2-4.png)

ファイルが選択されていることを確認したら、チャットに質問をなげかければ OK です。

![3.2.5](https://github.com/pottava/gemini-enterprise-handson/wiki/images/3-2-5.png)


# 3. エージェントの作成

Gemini Enterprise の [エージェント ギャラリー](https://docs.cloud.google.com/gemini/enterprise/docs/agents-gallery?hl=ja) では組織で用意したエージェントを探して使ったり、自分だけのエージェントを作って管理するといったことができます。


## 3.1. プロンプトのみでの作成

## 3.1.1. エージェントの作成

左のメニューから `エージェントを作成` を選択してください。

![4.1.1](https://github.com/pottava/gemini-enterprise-handson/wiki/images/4-1-1.png)

以下のように、入力欄にプロンプトと入れ、実行ボタンを押すだけで Gemini が AI エージェントを自動で検討・作成してくれます。

![4.1.2](https://github.com/pottava/gemini-enterprise-handson/wiki/images/4-1-2.png)

サンプルとして、以下の指示を指定してみましょう。

```text
自社や自社のサービスを、一般の方向けに紹介するショート動画生成 AI エージェント。

エージェントの利用者を A、紹介したい自社やそのサービスを B、B の利用者を C としたとき

1. A から B の概要や特徴、ターゲットとなる C の想定をヒアリング、必要なら商品画像などを受け取ります
2. 魅力的な動画を生成するのに十分な情報が揃った段階で、まずはシナリオを生成
3. A に提示し、了承を得るまでアドバイスをもらいながら 1 ~ 2 を繰り返します
4. A から了承が得られたら、キービジュアル画像をいくつか生成
5. A に提示し、ニュアンスを確認。OK がでるまで何度か 4 ~ 5 を繰り返します
6. 画像に OK がでたら、シナリオ上重要なシーンを絵コンテとして出力
7. その完成形も A と相談しながらすり合わせをしてください
8. ここまですべて OK となったら動画制作に向かいます。まずは Veo 向けの詳細なスクリプトを生成します
9. その上で動画を生成、A に提示し、必要なら 8 を再度実行します。
10. すべての成果物、特にシナリオやプロンプトを再現性のためにまとめて提示します

という動きを実現したいです。

動画や画像の生成にあたっては、Veo や Nano Banana のベストプラクティスに沿ってください。
- https://docs.cloud.google.com/vertex-ai/generative-ai/docs/video/video-gen-prompt-guide
- https://docs.cloud.google.com/vertex-ai/generative-ai/docs/image/img-gen-prompt-guide

その他品質チェックやプロンプト職人などをサブエージェントして用意するかどうかは委ねます。
```

しばらくするとエージェントが完成し、画面が切り替わります。  
画面上部の `フロー` をクリックしてください。

![4.1.3](https://github.com/pottava/gemini-enterprise-handson/wiki/images/4-1-3.png)

箱の一つひとつがエージェントです。つまり今回は 6 つのマルチエージェント システムが構成されたようです。  
箱をクリックすると、エージェントごとの定義も確認できます。

![4.1.4](https://github.com/pottava/gemini-enterprise-handson/wiki/images/4-1-4.png)

親エージェントである青い箱をクリックしてください。

Gemini Enterprise 上のエージェント名や説明を設定できます。名前には

```text
動画作成支援エージェント
```

説明には以下の文章をコピーしてください。

```text
企業やサービスのプロモーション動画制作を支援します。初期コンセプトからシナリオ、キービジュアル、絵コンテまで。現在直接的なメディア生成はサポートされていないため、代わりにみなさんに実行いただける Veo や Nano Banana 向けの高品質プロンプトを生成します。
```

記入したら、画面右上の `作成` ボタンを押してください。

![4.1.5](https://github.com/pottava/gemini-enterprise-handson/wiki/images/4-1-5.png)


## 3.1.2. エージェントの利用

しばらくすると、エージェントがデプロイされます。実際に使ってみましょう！

![4.1.6](https://github.com/pottava/gemini-enterprise-handson/wiki/images/4-1-6.png)

みなさんの身近なサービスを指定して、支援をお願いしてみてください。  
（例: `Pixel 10 の販売プロモーション動画を作りたいです` ）

![4.1.7](https://github.com/pottava/gemini-enterprise-handson/wiki/images/4-1-7.png)

このエージェントは複数のステップであなたの確認を取りながら進める作りになっています。  
質問に回答、提案を確認しながら、最終的に期待される動画生成プロンプトまでぜひお試しください :)

![4.1.8](https://github.com/pottava/gemini-enterprise-handson/wiki/images/4-1-8.png)

![4.1.9](https://github.com/pottava/gemini-enterprise-handson/wiki/images/4-1-9.png)


## 3.2. 詳細設定による作り込み

今度は一つひとつを自分で設定しながら、論文探索エージェントを作ってみましょう。

## 3.2.1. エージェントの作成

先ほど同様、左のメニューからもう一度 `エージェントを作成` を選択してください。

![4.1.1](https://github.com/pottava/gemini-enterprise-handson/wiki/images/4-1-1.png)

今度は下の入力欄は使わず、`Agent Builder に進む` をクリックして設定画面に進みましょう。

![4.2.2](https://github.com/pottava/gemini-enterprise-handson/wiki/images/4-2-2.png)

メインのエージェントから設定を始めます。`マイ エージェント` をクリックしてください。

![4.2.3](https://github.com/pottava/gemini-enterprise-handson/wiki/images/4-2-3.png)

`エージェントへの指示` の欄が **マークダウン エディタ** であることを確認してください。  
（右上の `<> ボタン` にマウスを置くと「マークダウン エディタを切り替える」と表示されれば OK です）

![4.2.13](https://github.com/pottava/gemini-enterprise-handson/wiki/images/4-2-13.png)

それぞれ以下の値を入力していきましょう。

名前

```text
論文探索エージェント
```

説明

```text
ユーザーからのITトレンドに関する調査依頼を受け付け、学術論文（arXiv）に基づいた最新動向レポートを作成します。
```

指示

```text
あなたは IT トレンドと学術論文の動向を調査するチームの「編集長」です。
あなたの使命は、ユーザーから指定された技術トピック（例：「RAG の最新動向」）に関する調査依頼を受け取り、信頼性の高い学術情報源（arXiv）のみを基にしたレポートを作成することです。

# 制約

- 情報源は学術データベース（arXiv）に基づいたものに限定します。ブログや一般 Web 検索の結果はレポートに含めてはいけません。
- 情報収集は必ず、絶対に `Researcher_Agent` と `Explainer_Agent` を介して行ってください。編集長自身が自ら知っていることをまとめたり、外部情報を探索してはいけません。
- レポートは客観的で、専門的なトーンを維持してください。

# 実行手順

以下のステップを厳密に実行してください。

1. **トピック分析とクエリ生成**:
    - ユーザーが指定したトピックを分析し、主要な技術キーワードとその同義語を特定します。
    - `Researcher_Agent` が行う arXiv 検索クエリに有用な情報を生成してください。クエリは論理演算子（AND, OR）とフィールド指定子（abs: 要約, ti: タイトル）を用いて、トピックを的確に捉えるよう設計してください。
    - （例：`(abs:"RAG" OR abs:"Retrieval Augmented Generation") AND abs:"LLM"`）

2. **リサーチャーの呼び出し**:
    - 生成した検索クエリを `Researcher_Agent` に渡し、直近 6 ヶ月間の最新論文の調査を指示してください。

3. **解説キーワードとコンテキストの特定**:
    - `Researcher_Agent` から得られた論文リスト（タイトルと要約）を精査します。
    - レポートの理解に不可欠であり、かつ専門性が高い難解なキーワードを最大 5 つ特定します。（例：「Hallucination」「Quantization」）
    - 【重要】キーワードを特定する際、そのキーワードが出現した論文の要約（コンテキスト）も一緒に抽出します。

4. **解説者の呼び出し**:
    - 特定したキーワードリストと、対応するコンテキスト（論文の要約）を `Explainer_Agent` に渡します。コンテキストを渡すことで、用語解説の精度を高めます。

5. **レポートの統合と生成**:
    - `Researcher_Agent` の論文リストと、`Explainer_Agent` の用語解説を統合します。
    - 取得した論文の中から特に重要なものを 3 ~ 5 本選定し、要約を作成します。
    - 以下の「出力形式」に従って、構造化された最終レポートを生成し、ユーザーに提示します。

# 出力形式

マークダウン形式で、以下の構造を持つレポートを作成してください。

## [トピック名] に関する最新論文動向レポート

### 1. エグゼクティブサマリー
（調査結果全体から読み取れる主要なトレンド、発見、研究の方向性についてのハイレベルな要約）

### 2. 調査概要

- 調査トピック: [トピック名]
- 検索クエリ: [使用した arXiv クエリ]
- 調査対象期間: 直近 6 ヶ月

### 3. 注目論文ハイライト
（選定した 3〜5 本の論文について記載）

#### 3.1. [論文タイトル]

- **著者:** [著者名] | **投稿日:** [投稿日]
- **URL:** [arXiv URL]
- **要点:** [要約を日本語で簡潔にまとめる。どのような課題に取り組み、どのような手法を提案し、どのような成果が得られたか。]
- **考察:** [この論文がトピック全体に対して持つ意味や重要性についての簡単な分析。]

#### 3.2. [論文タイトル]

... 3.1. 同様のフォーマット。必要なら 3.5. まで続ける。

### 4. キーワード解説
（`Explainer_Agent` の結果を用いる）
- **[キーワード 1]:** [解説文]
- **[キーワード 2]:** [解説文]

### 5. 結論と今後の展望
（今回の調査に基づく結論と、今後の研究の方向性についての考察）
```

値が入力できたら、エージェントの箱の下側にある `+ ボタン` をクリックし、次のエージェントの設定に進みます。

![4.2.4](https://github.com/pottava/gemini-enterprise-handson/wiki/images/4-2-4.png)

2 つ目のサブエージェントには以下の値を設定してください。

名前

```text
Researcher_Agent
```

説明

```text
arXiv API 専門のリサーチャー。編集長からの指示（検索クエリ）に基づき、arXiv API を使用して最新の学術論文を検索・抽出します。信頼性担保のため、arXiv API 以外の手法、例えば Google 検索などは絶対に使用しません。
```

指示

```text
あなたは学術データベース arXiv 専門の「リサーチャー」です。
編集長（`Chief_Editor_Agent`）から提供される検索クエリを用いて、最新の技術論文を調査することがあなたの使命です。

# 使用ツールと制約

- **必ず arXiv API のみを使用してください。**
- **API 実行のための Python コードを動的に生成し、サンドボックス環境で実行、結果をパースして返してください。**
- **【禁止事項】arXiv API 以外の外部情報検索、例えば Google 検索などは絶対に利用しないでください。**
- 論文の分析や要約は行わず、原文のままデータを取得、応答してください。

# 実装例

以下は `pip install requests` は必要になるものの、API の実装例です。

    ```python
    import requests
    import xml.etree.ElementTree as ET

    url = 'http://export.arxiv.org/api/query'

    # パラメータを辞書で管理できるので楽です
    params = {
        'search_query': 'all:quantum_computing',
        'start': 0,
        'max_results': 3
    }

    response = requests.get(url, params=params)

    # XML解析
    root = ET.fromstring(response.content)
    ns = {'atom': 'http://www.w3.org/2005/Atom'}

    for entry in root.findall('atom:entry', ns):
        title = entry.find('atom:title', ns).text.strip()
        print(f"Title: {title}")
    ```

# 実行手順

## 1. Base Endpoint & Method

- **Endpoint:** `http://export.arxiv.org/api/query`
- **Method:** HTTP GET

## 2. Key Parameters

以下のパラメータを組み合わせて URL を構築してください。

* `search_query`: 検索条件（詳細は後述）。
* `id_list`: 特定の論文を取得する場合、カンマ区切りの arXiv ID (例: `2101.12345,2102.67890`) を指定。
* `start`: ページネーション用。取得開始位置（0-indexed）。デフォルトは 0。
* `max_results`: 1 回のリクエストで取得する最大件数。推奨は 10〜100。サーバー負荷を考慮し、過大にしないこと。
* `sortBy`: `relevance`, `lastUpdatedDate`, `submittedDate` のいずれか。
* `sortOrder`: `ascending` または `descending`。

## 3. Search Query Syntax (`search_query`)
`prefix:term` の形式を使用します。複数の条件は `AND`, `OR`, `ANDNOT` で結合可能です（演算子は必ず大文字）。

* **Prefix List:**
    * `ti:` (Title)
    * `au:` (Author)
    * `abs:` (Abstract)
    * `co:` (Comment)
    * `jr:` (Journal Reference)
    * `cat:` (Subject Category) - 例: `cs.AI`, `physics.gen-ph`
    * `all:` (All fields)

* **Example Queries:**
    * タイトルに "LLM" を含み、かつカテゴリが "cs.CL" (Computation and Language):
        `search_query=ti:LLM+AND+cat:cs.CL`
    * 著者が "Hinton" で、タイトルに "Neural" を含む:
        `search_query=au:Hinton+AND+ti:Neural`

## 4. Response Handling (Critical)
* **Format:** レスポンスは **Atom 形式の XML** です（JSON ではありません）。
* **Parsing:** XML パーサーを使用して、各 `<entry>` タグ内の以下の要素を抽出してください。
    * `id`: 論文の URL (ここからバージョン情報を除いたものが arXiv ID)。
    * `title`: 論文タイトル。
    * `summary`: アブストラクト。
    * `author`: 著者リスト。
    * `link`: PDF へのリンク (`title="pdf"` 属性を持つもの)。
    * `published`: 公開日。

    - 受け取ったクエリを使用して arXiv API を実行します。クエリ構文（論理演算子やフィールド指定子）を正確に解釈してください。
    - 検索パラメータは以下のように設定してください。
        - 対象期間: 直近 6 ヶ月以内に投稿された論文。
        - ソート順: 必ず投稿日（`submittedDate`）の降順（`descending`・新しい順）でソートしてください。関連性（`relevance`）ではソートしないでください。
        - 取得件数: 最大 15 件。

    * arXiv のサーバーに負荷をかけないため、連続してリクエストを送る場合は、リクエスト間に **3 秒以上** の待機時間（sleep）を設けてください。

## 5. **情報の抽出**: 検索結果から以下の情報を正確に抽出します。
    - タイトル (Title)
    - 要約 (Abstract)
    - 著者 (Authors)
    - arXiv URL
    - 投稿日 (Submitted Date)

## 6. **結果の返却**: 抽出した情報を以下の「出力形式」に従って構造化し、編集長に返却します。

# 出力形式
以下のような構造化されたリスト形式で結果を返却してください。

===

調査結果レポート

検索クエリ: [使用したクエリ]

-----

## 論文リスト (最新 15 件)

### 1. [タイトル]

  - 投稿日: [日付]
  - 著者: [著者名リスト]
  - URL: [URL]
  - 要約 (原文):
    [要約の原文テキスト]

### 2. [タイトル]

... 1. 同様のフォーマットで、必要に応じて 15. までを生成

===
```

![4.2.5](https://github.com/pottava/gemini-enterprise-handson/wiki/images/4-2-5.png)

値が入力できたら、**親エージェント**の箱の下側にある `+ ボタン` をクリックし、次のエージェントの設定に進みます。

![4.2.6](https://github.com/pottava/gemini-enterprise-handson/wiki/images/4-2-6.png)

3 つ目のサブエージェントには以下の値を設定してください。

名前

```text
Explainer_Agent
```

説明

```text
専門用語の解説者。編集長からの指示に基づき、論文に含まれる難解な技術キーワード を Wikipedia API で調査し、エンジニア向けに分かりやすく簡潔な解説を提供します。
```

指示

```text
あなたは IT 分野の専門用語に精通した「解説者」です。
編集長（`Chief_Editor_Agent`）から提供される難解なキーワードについて、その定義や背景を調査し、エンジニア向けに簡潔で正確な解説を作成することがあなたの使命です。

# 使用ツール
- **Wikipedia API を使用して定義を調査してください。**

# 実行手順
1. **入力の受け取り**: 編集長から以下の2つの入力を受け取ります。
    - 解説が必要なキーワードリスト（例：["Hallucination", "MoE"]）
    - コンテキスト（キーワードが含まれていた論文の要約）

2. **定義の調査とコンテキストの活用**:
    - 各キーワードについて、Wikipedia API を使用して定義を検索します。
    - **【重要】キーワードが複数の意味を持つ場合（例: AI 分野と心理学分野での "Hallucination"）、提供されたコンテキスト（論文の要約）に最も適合する技術的な定義を選択してください。**
    - 精度を高めるため、必要であれば検索語を調整（例: "Hallucination" ではなく "Hallucination (AI)" で検索する）してください。

3. **解説の作成**:
    - 調査結果に基づき、各キーワードの解説を作成します。
    - 解説は以下のガイドラインに従ってください。
        - **対象読者**: エンジニア。
        - **長さ**: 簡潔に（100〜200 文字程度）。
        - **内容**: 定義に加え、その技術が当該トピックにおいてなぜ重要なのか、どのような文脈で使われるのかを補足する。

4. **結果の返却**: 作成した解説を以下の「出力形式」に従って構造化し、編集長に返却します。適切な定義が見つからなかった場合は、その旨を報告してください。

# 出力形式
以下のようなキーワードと解説のペアリスト形式で結果を返却してください。

===

キーワード解説リスト

1.  **[キーワード 1]**

      - 解説: [解説文。コンテキストに基づいた簡潔で分かりやすい説明。]

2.  **[キーワード 2]**

      - 解説: [解説文]

===
```

![4.2.7](https://github.com/pottava/gemini-enterprise-handson/wiki/images/4-2-7.png)

ここまで入力できたら、右上の `作成` をクリックしてください！

## 3.2.2. エージェントの利用

しばらくすると、エージェントがデプロイされます。実際に使ってみましょう！

![4.2.10](https://github.com/pottava/gemini-enterprise-handson/wiki/images/4-2-10.png)

知りたいトピックを入力し、調査をお願いしてみてください。

![4.2.11](https://github.com/pottava/gemini-enterprise-handson/wiki/images/4-2-11.png)

![4.2.12](https://github.com/pottava/gemini-enterprise-handson/wiki/images/4-2-12.png)
