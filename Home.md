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

今回はお試しで 1 つ作るだけなので、このまま `作成` をクリックしたくなりますが・・  
ちょっと待ってください。ハンズオンの都合でリージョンを **us にしたい** ため  
いったん `アプリ` の画面に移動してください。

![1.2.1](https://github.com/pottava/gemini-enterprise-handson/wiki/images/1-2-5.png)

現在地の `編集` ボタンを押し `マルチリージョン` を **us** に変更し、保存してください。

![1.2.2](https://github.com/pottava/gemini-enterprise-handson/wiki/images/1-2-2.png)

現在地が `us` に変わっていることが確認できたら `新しいアプリを作成` をクリックしてください。

![1.2.3](https://github.com/pottava/gemini-enterprise-handson/wiki/images/1-2-3.png)

名前はそのまま、**リージョンが us であることw確認し**、`作成` をクリックします。

![1.2.4](https://github.com/pottava/gemini-enterprise-handson/wiki/images/1-2-4.png)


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


## 1.5. 構成の変更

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


## 3. おわり

Gemini Enterprise app ハンズオンは以上です。

お疲れさまでした 🎉
