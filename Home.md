# [Gemini Enterprise app](https://cloud.google.com/gemini-enterprise?hl=ja) ハンズオン

Gemini Enterprise app を「1. 管理者視点で作り、2. ユーザー視点で実際に使う」流れを体験してみましょう！

# 0. 環境準備

Qwiklabs で体験されている場合、作業をしやすくするため、シークレット ウインドウでこの Web ページを開き直してください。  
https://github.com/pottava/gemini-enterprise-handson/wiki

手順中のリンクは「Ctrl キーを押しながらクリック」で開くと作業が捗ります。


# 1. Gemini Enterprise アプリの作成

まずは**管理者として**、ユーザーに提供する Gemini Enterprise アプリケーションを準備していきます。


## 1.1. サービスの有効化

[Google Cloud のコンソール](https://console.cloud.google.com/)にログインしたら  
まずは必要に応じて[日本語に変更](https://console.cloud.google.com/user-preferences/languages)しましょう。

日本語にできたら、画面上部の検索窓をクリックし、

![1.1.1](https://github.com/pottava/gemini-enterprise-handson/wiki/images/1-1-1.png)

"Gemini.." と書き始めると `**Gemini Enterprise** プロダクト · ナレッジワーク向けの..` というメニューが表示されます。  
これをクリックしてください。

![1.1.2](https://github.com/pottava/gemini-enterprise-handson/wiki/images/1-1-2.png)

`30 日間の無料トライアルを始める` をクリックしてください。

![1.1.3](https://github.com/pottava/gemini-enterprise-handson/wiki/images/1-1-3.png)

`続行して API を有効にする` をクリックします。

![1.1.4](https://github.com/pottava/gemini-enterprise-handson/wiki/images/1-1-4.png)

これで、このプロジェクトの Gemini Enterprise app が利用できるようになりました ✨


## 1.2. アプリの作成

Gemini Enterprise app は **1 つのプロジェクトで複数アプリケーションを起動できる**ようになっています。  
例えば、ユーザー部門別や店舗別に各業務に特化したアプリを配布するといった使い方です。

今回はお試しで 1 つ作るだけなので、このまま `作成` をクリックしてください。


## 1.3. 認証

アプリができました！

次にエンドユーザーがこのアプリにアクセスできるよう、ID 管理を設定しましょう。  
画面左下の `ID を設定する` をクリックしてください。

![1.3.1](https://github.com/pottava/gemini-enterprise-handson/wiki/images/1-3-1.png)

認証設定は **社内のデータ連携とも関わってくる** ので本来はしっかり設計すべきですが  
今回はお試しということで、Google 製品群と相性のよい `Google Identity` を選び、  
`Workforce Identity を確認する` をクリックしてください。

![1.3.2](https://github.com/pottava/gemini-enterprise-handson/wiki/images/1-3-2.png)

これで最低限の設定は完了です。

実はもう基本的なエージェントとは話し始められますが、  
エンドユーザにより安心し、便利に使ってもらうための設定を加えていきましょう。


## 1.4. 構成の変更

左のメニューから `構成` を選び、上部のタブメニューにある `アシスタント` を選択してください。

![1.5.1](https://github.com/pottava/gemini-enterprise-handson/wiki/images/1-5-1.png)

現在インターネット上の情報は [Google 検索によるグラウンディング](https://cloud.google.com/vertex-ai/generative-ai/docs/grounding/grounding-with-google-search?hl=ja) 経由で利用できますが  
企業コンプライアンスや[利用規約](https://cloud.google.com/terms/service-terms)の観点から、エンタープライズでもより安心してご利用いただける  
[エンタープライズ向けウェブ グラウンディング](https://cloud.google.com/vertex-ai/generative-ai/docs/grounding/web-grounding-enterprise?hl=ja) を使ってみましょう。

`Enterprise web search` を選択して `Save and publish` をクリックしてください。

![1.5.2](https://github.com/pottava/gemini-enterprise-handson/wiki/images/1-5-2.png)

続いて、2 つ隣のタブ `機能管理` の設定を変更します。

`機能管理` に移動したら `エージェント デザイナーを有効にする` を `on` に切り替え `Save` ボタンで設定を保存してください。

![1.5.5](https://github.com/pottava/gemini-enterprise-handson/wiki/images/1-5-5.png)


管理者としての初期設定は以上です！  
お疲れさまでした 🎉


# 2. Gemini Enterprise の利用

今度はユーザとして、Gemini Enterprise アプリケーションを使ってみましょう。

## 2.1. URL の取得

といいつつ、接続先の確認と配布は管理者のお仕事です。

`概要` ページにもどり、一般ユーザーがアクセスする先となる `Gemini Enterprise ウェブ アプリの URL` をコピーしてください。

![2.1.1](https://github.com/pottava/gemini-enterprise-handson/wiki/images/2-1-1.png)


## 2.2. ようこそ！

ユーザーとして URL をブラウザで開くと、以下のような画面が表示されると思います。  
`使ってみる` をクリックして使い始めましょう！

![2.2.1](https://github.com/pottava/gemini-enterprise-handson/wiki/images/2-2-1.png)

では実際にチャットをしてみましょう！

チャット欄に「Alphabet の前会計年度の業績を教えて」と入力し、送信してみましょう。

回答内の引用部分や、下部の「ソース」ボタンをクリックすれば、引用元も確認できます。

![2.2.2](https://github.com/pottava/gemini-enterprise-handson/wiki/images/2-2-2.png)

回答の一部をドラッグして選択し、「Gemini に相談」をクリックしてみましょう。

![2.2.3](https://github.com/pottava/gemini-enterprise-handson/wiki/images/2-2-3.png)

引用された部分の下にコメントして送信するのも簡単です。

![2.2.4](https://github.com/pottava/gemini-enterprise-handson/wiki/images/2-2-4.png)

チャットに「2023 年の業績と比較して、パーセンテージも付けて表形式でまとめて。」とお願いしてみましょう。

回答が表示されたら、続けて「主要な財務指標をグラフにして」と送信します。

グラフは表示されましたか？  
実はこれ、Gemini くんが裏でソースコードを書き、その結果を表示していたりします。

![2.2.5](https://github.com/pottava/gemini-enterprise-handson/wiki/images/2-2-5.png)



## 2.3. ファイルの取り扱い

[この手書きメモ画像](https://drive.google.com/file/d/1tIybHXf2CsMXnBL3DuBZduJLKNGekW4J/view)をダウンロードしてください。

続けて `新しいチャット` をクリックし、

![2.3.1](https://github.com/pottava/gemini-enterprise-handson/wiki/images/2-3-1.png)

`ファイルをアップロード` を選択して手書きメモ画像をアップロードします。

![2.3.2](https://github.com/pottava/gemini-enterprise-handson/wiki/images/2-3-2.png)

「この画像を文字に起こして、適切な構成にまとめて。」と頼んでみましょう。

![2.3.3](https://github.com/pottava/gemini-enterprise-handson/wiki/images/2-3-3.png)

チャットの回答内容をコピーして

![2.3.4](https://github.com/pottava/gemini-enterprise-handson/wiki/images/2-3-4.png)

新しいチャットを開き、以下のプロンプトを加えて送信してみてください。  
（Gemini からの不要なコメントは削除してください）

```text
以下の内容に基づいて PDF を作成して:
[ここにコピーした内容を貼り付け]
```

PDF は作成できましたか？

ここまでが基本的な使い方でした。次にドキュメント検索を試しましょう！


# 3. ドキュメントの連携と活用

## 3.1. 管理者視点: 連携設定をする

[Google ドライブ](https://workspace.google.com/intl/ja/products/drive/) を連携してみます。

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

ここまでできたら、Gemini Enterprise app の設定にもどります。以下の URL を **Ctrl キーを押しながらクリック**してください。  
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


## 3.2. ユーザ視点: ドキュメントを作る

Google ドライブに保存したデータを検索対象にしてみましょう。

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

## 3.3. ユーザ視点: ドキュメントの参照による回答生成

Gemini Enterprise app にもどり、左上の `新規` ボタンから新しいチャットを開き、  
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


# 4. エージェントの作成

Gemini Enterprise app では組織で用意したエージェントを探して使ったり、自分だけのエージェントを作って管理するといったことができます。


## 4.1. エージェントの作成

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


## 4.2. エージェントの利用

しばらくすると、エージェントがデプロイされます。実際に使ってみましょう！

![4.1.6](https://github.com/pottava/gemini-enterprise-handson/wiki/images/4-1-6.png)

みなさんの身近なサービスを指定して、支援をお願いしてみてください。  
（例: `Pixel 10 の販売プロモーション動画を作りたいです` ）

![4.1.7](https://github.com/pottava/gemini-enterprise-handson/wiki/images/4-1-7.png)

このエージェントは複数のステップであなたの確認を取りながら進める作りになっています。  
質問に回答、提案を確認しながら、最終的に期待される動画生成プロンプトまでぜひお試しください :)

![4.1.8](https://github.com/pottava/gemini-enterprise-handson/wiki/images/4-1-8.png)

![4.1.9](https://github.com/pottava/gemini-enterprise-handson/wiki/images/4-1-9.png)


## 5. おわり

Gemini Enterprise app ハンズオンは以上です。

お疲れさまでした 🎉
