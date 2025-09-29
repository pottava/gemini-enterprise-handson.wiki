# [Agentspace](https://cloud.google.com/products/agentspace?hl=ja) ハンズオン

Agentspace を管理者視点で作り、ユーザー視点で実際に使ってみるまでの流れを体験してみましょう！

# 1. Agentspace のセットアップ

まずは管理者として、ユーザーに提供する Agentspace アプリケーションを準備していきます。

## 1.1. サービスの有効化

[Google Cloud のコンソール](https://console.cloud.google.com/)にログインし、画面上部の検索窓をクリックしてください。

![1.1.1](https://github.com/pottava/agentspace-handson/wiki/images/1-1-1.png)

"Agent.." と書き始めると `**Agentspace** プロダクト・ナレッジワーク向けの..` というメニューが表示されます。  
これをクリックしてください。

![1.1.2](https://github.com/pottava/agentspace-handson/wiki/images/1-1-2.png)

[NotebookLM for Enterprise](https://cloud.google.com/resources/notebooklm-enterprise?hl=ja) と Agentspace という選択肢がでてきますが  
右の `Agentspace` の `Manage` をクリックしてください。

![1.1.3](https://github.com/pottava/agentspace-handson/wiki/images/1-1-3.png)

利用規約を読みつつ  
`Continue and activate the API` をクリックします。

![1.1.4](https://github.com/pottava/agentspace-handson/wiki/images/1-1-4.png)

これで、このプロジェクトの Agentspace サービスが利用できるようになりました ✨

## 1.2. アプリの作成

Agentspace は **1 つのプロジェクトで複数アプリケーションを起動できる**ようになっています。  
例えば、ユーザー部門別や店舗別に準備するといった使い方が想像できるかと思います。

ひとつ作ってみましょう！  
Agentspace アプリの `作成` をクリックします。

![1.2.1](https://github.com/pottava/agentspace-handson/wiki/images/1-2-1.png)

今回はお試しで 1 つ作るだけなので、名前やリージョンはそのまま `作成` をクリックします。

![1.2.2](https://github.com/pottava/agentspace-handson/wiki/images/1-2-2.png)

## 1.3. 認証

アプリができました！

とはいえ、このままでは誰もアクセスできません。エンドユーザーの ID 管理を設定しましょう。  
画面左下の `ID を設定する` をクリックしてください。

![1.3.1](https://github.com/pottava/agentspace-handson/wiki/images/1-3-1.png)

認証設定は **社内のデータ連携とも関わってくる** ので本来しっかり設計すべきなのですが  
今回はお試しということで、Google 製品群と相性のよい Google の ID を指定し  
`Workforce Identity を確認する` をクリックしてください。

![1.3.2](https://github.com/pottava/agentspace-handson/wiki/images/1-3-2.png)

ここまでで最低限の設定は完了です！！

すでに以下のようなことができます。

- ユーザー向け Web UI の提供
- [Google 検索によるグラウンディング](https://cloud.google.com/vertex-ai/generative-ai/docs/grounding/grounding-with-google-search?hl=ja)
- [Deep Research によるレポート作成](https://cloud.google.com/agentspace/docs/research-assistant?hl=ja)
- 動画の生成
- 画像の生成

## 1.4. データストア

情報の検索対象を充実させていきましょう。  
今回は [Google ドライブ](https://workspace.google.com/intl/ja/products/drive/)と [Cloud Storage](https://cloud.google.com/storage?hl=ja) を連携してみます。

画面の右下の `データストアの作成` を押してください。

![1.4.1](https://github.com/pottava/agentspace-handson/wiki/images/1-4-1.png)

`Google ドライブ` を選択します。

![1.4.2](https://github.com/pottava/agentspace-handson/wiki/images/1-4-2.png)

同期するドライブは `すべて` のまま `続行` をクリックします。

![1.4.3](https://github.com/pottava/agentspace-handson/wiki/images/1-4-3.png)

データコネクタに任意の名前（例えば google-drive-connector など）を付け、`作成` をクリックします。

![1.4.4](https://github.com/pottava/agentspace-handson/wiki/images/1-4-4.png)

Google ドライブの連携設定ができました。

続けて Cloud Storage も設定しましょう。`新しいデータストア` をクリックします。

![1.4.5](https://github.com/pottava/agentspace-handson/wiki/images/1-4-5.png)

画面を下にスクロールして `Cloud Storage` を見つけたら `Select` をクリックします。

![1.4.6](https://github.com/pottava/agentspace-handson/wiki/images/1-4-6.png)

‼️ ここで **重要な設定** をしていきます ‼️

Cloud Storage はさまざまなファイルを保管するサービスであるため  
テキストファイルだけでなく、PDF や HTML もアップロードできます。

今回 Agentspace から PDF を情報として扱えるようにしたいのですが  
Agentspace で **より正確に情報を整理し、適切な検索が行える** ように  
CSV や JSONL といった `構造化データ` と区別して扱うための設定をします。

ここれは PDF の扱いに適した `特殊データ` の `Unstructured document` を選択してください。

![1.4.7](https://github.com/pottava/agentspace-handson/wiki/images/1-4-7.png)

少しスクロールしてください。

今度は **ファイルをどのくらいの頻度で Agentspace に認識させるか** という設定です。

この設定も実務上は厳密さと費用などを考慮して決める必要がありますが  
今回は "継続的に Agentspace 側のデータが更新される" `ストリーミング` を選択してください。

その上でデータストアとしたい Cloud Storage [バケット](https://cloud.google.com/storage/docs/buckets?hl=ja)を選択します。

バケットは、ファイルの所有チームやユースケースなどによって分けて管理するのが一般的ですが  
今回はバケットを 1 つだけ作って Agentspace に認識させてみます。  
画面右下の `参照` をクリックしてください。

![1.4.8](https://github.com/pottava/agentspace-handson/wiki/images/1-4-8.png)

画面右上の、新しいバケットを作るボタンをクリックしてください。
 
![1.4.9](https://github.com/pottava/agentspace-handson/wiki/images/1-4-9.png)

バケットに任意の名前（例えば sample-your-full-name など）を付け、`続行` をクリックします。  
（**この名前は世界で唯一の名前にする必要がある** ため、ハイフンとお名前などをご利用ください）

![1.4.10](https://github.com/pottava/agentspace-handson/wiki/images/1-4-10.png)

その先は設定はそのまま `続行` で進み `作成` をクリックしてください。

![1.4.11](https://github.com/pottava/agentspace-handson/wiki/images/1-4-11.png)

`公開アクセスの防止` というモーダルが表示されるので `確認` をクリックしてください。

![1.4.12](https://github.com/pottava/agentspace-handson/wiki/images/1-4-12.png)

もどった画面に `設定したバケットの名前` が表示されていることを確認できたら  
`選択` をクリックしてください。

![1.4.13](https://github.com/pottava/agentspace-handson/wiki/images/1-4-13.png)

もどった画面の `インポートするバケットを選択` に設定したバケットが表示されていたら  
`続行` をクリックしましょう。

![1.4.14](https://github.com/pottava/agentspace-handson/wiki/images/1-4-14.png)

データコネクタに任意の名前（例えば cloud-storage-connector など）を付け、`作成` をクリックします。

![1.4.15](https://github.com/pottava/agentspace-handson/wiki/images/1-4-15.png)

データストアも設定されました！

## 1.5. 構成の変更

エンドユーザがより安心して使えるための設定を加えていきます。

左のメニューから `構成` を選び、上部のタブメニューにある `アシスタント` を選択してください。

![1.5.1](https://github.com/pottava/agentspace-handson/wiki/images/1-5-1.png)

現在インターネット上の情報は [Google 検索によるグラウンディング](https://cloud.google.com/vertex-ai/generative-ai/docs/grounding/grounding-with-google-search?hl=ja) 経由で利用できますが  
企業コンプライアンスや[利用規約](https://cloud.google.com/terms/service-terms)の観点から、よりエンタープライズでも安心してご利用いただける  
[エンタープライズ向けウェブ グラウンディング](https://cloud.google.com/vertex-ai/generative-ai/docs/grounding/web-grounding-enterprise?hl=ja) を利用しましょう。

`Enterprise web search` を選択して `Save and publish` をクリックしてください。

![1.5.2](https://github.com/pottava/agentspace-handson/wiki/images/1-5-2.png)

Agentspace アプリケーションの Web 画面や API 呼び出しに関する設定も変更します。

左のメニューから `統合` を選んで `ユーザー インターフェイスの言語` を `日本語` に変更し  
`保存` をクリックしてください。

![1.5.3](https://github.com/pottava/agentspace-handson/wiki/images/1-5-3.png)

管理者としての初期設定は以上です！  
お疲れさまでした 🎉

# 2. Agentspace の利用

今度はユーザとして、Agentspace アプリケーションを使ってみましょう。
