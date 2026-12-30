# AWS Amplify Gen 3でHTML 1枚を公開してみた

2026年11月30日、AWSが新しいAmplifyを発表しました。今回は、`index.html` 1枚を手元のターミナルからデプロイして、どんなコマンドでURLが発行されるのか試してみました。フレームワークもGit連携も使いません。

https://aws.amazon.com/about-aws/whats-new/2026/11/reintroducing-aws-amplify-for-web-apps/

## Amplify Gen 3でできること

Amplify Gen 3は、Webアプリのホスティングに加えて、必要に応じてマネージドPostgreSQL、認証、Data APIも使えるサービスです。アプリを作ると `preview` と `production` の2つの環境が用意されます。今回はホスティングだけを使い、東京リージョン（`ap-northeast-1`）の `preview` に公開しました。

https://docs.aws.amazon.com/amplify/latest/userguide/welcome.html

## 1. AWS CLI v2と認証情報を確認する

使うコマンドは `aws amplifygen3` です。手元に入っていたAWS CLI v1では認識されなかったので、検証では公式パッケージを一時ディレクトリに展開し、AWS CLI v2.43.1を使いました。以下は、`aws` で対応するAWS CLI v2を呼び出せる状態を前提とします。

```bash
aws --version
aws amplifygen3 help
aws sts get-caller-identity --region ap-northeast-1
```

最後のコマンドで、デプロイ先として意図したAWSアカウントが表示されることを確認します。アプリ作成時にはAmplifyアプリに加え、実行用のIAMロールを作成する権限も必要です。

https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html

https://docs.aws.amazon.com/cli/latest/reference/amplifygen3/

## 2. `public/index.html` を作る

```bash
mkdir -p amplify-gen3-static-site/public
cd amplify-gen3-static-site
```

`public/index.html` に次の内容を保存します。

```html
<!doctype html>
<html lang="ja">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Hello, Amplify Gen 3!</title>
  </head>
  <body>
    <main>
      <h1>Hello, Amplify Gen 3!</h1>
      <p>HTML 1枚で作ったシンプルなデモサイト。</p>
    </main>
  </body>
</html>
```

## 3. Amplifyアプリを作成する

`public` の親ディレクトリで以下を実行します。`APP_NAME` には、自分のAWSアカウント内でまだ使っていない名前を指定します。

```bash
APP_NAME=amplify-gen3-static-demo
aws amplifygen3 create --name "$APP_NAME" --region ap-northeast-1
```

`create` がAWS上にアプリと環境を作成し、手元に `amplify.jsonc` を生成します。今回生成された設定ファイルは次のとおりです。サイトのURLは次のデプロイで発行されます。

```json
{
  "name": "amplify-gen3-static-demo",
  "env": {
    "production": {},
    "preview": {}
  }
}
```

https://docs.aws.amazon.com/amplify/latest/userguide/deploy-your-app-app.html

## 4. `public` をそのままデプロイする

```bash
aws amplifygen3 deploy --prebuilt public --env preview --region ap-northeast-1
```

`--prebuilt public` を付けると、Amplifyは依存関係のインストールやビルドを省き、指定したディレクトリを配信します。`public/index.html` はサイトのトップページになります。`preview` という名前でも、アクセス制御を有効にするまではURLを知っている人が開けます。

https://docs.aws.amazon.com/amplify/latest/userguide/manual-deploys.html

https://docs.aws.amazon.com/amplify/latest/userguide/migrate-app.html

## 5. 公開URLを確認する

デプロイが完了すると、CLIの `Visit:` にURLが表示されます。今回のデプロイでは、次のURLが発行されました。

https://preview-d37e--amplify-gen3-static-demo.amplify.app/

今回は `curl` でHTTP 200を確認し、`cmp` で配信されたHTMLが `public/index.html` と一致するところまで確認しました。自分のアプリで試す場合は、以下のURLを `Visit:` に出たURLに置き換えます。

```bash
SITE_URL='https://preview-d37e--amplify-gen3-static-demo.amplify.app/'
DOWNLOADED_HTML=$(mktemp)
curl -fsS -o "$DOWNLOADED_HTML" -w 'HTTP %{http_code}\n' "$SITE_URL" &&
  cmp "$DOWNLOADED_HTML" public/index.html
```

HTMLを書き換えたら、手順4の `deploy` をもう一度実行すれば更新できます。`create` はアプリを作るときに1回だけ実行します。

## ハンズオンで作ったアプリを削除する

自分で作った検証用アプリが不要になったら、作成時と同じ `APP_NAME` を指定して削除できます。確認プロンプトで対象を確かめてから実行します。アプリと環境、デプロイは削除すると復元できません。今回の記事で使ったデモの削除は実行していません。

```bash
aws amplifygen3 app delete --app "$APP_NAME" --region ap-northeast-1
```

https://docs.aws.amazon.com/amplify/latest/userguide/deploy-your-app-delete-app.html
