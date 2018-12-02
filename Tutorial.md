# インストールしよう

Misskey.pyはPypi(Python pipのレポジトリサイト)にアップロードされているため、そちらから簡単にインストールすることができます。

また、このライブラリはPython3専用です。Python2では動作しない場合があります。

```bash
pip install Misskey.py
```

もしくは

```bash
pip3 install Misskey.py
```

これをコンソール（コマンドプロンプト・端末）で実行すると自動的にpipが依存ライブラリをインストールし、本ライブラリがインストールされます。

# 使ってみよう

## 下ごしらえ
まずはライブラリを読み込みます。
```python3
from Misskey import Misskey
```
*大文字小文字の判別にご注意。*

## アプリを作成しよう
アプリキーを作成する関数もこのライブラリに搭載されています。

```python3
appCreate = Misskey.create_app("misskey.xyz", "アプリ名", "説明", ['account-read', 'account-write', 'note-read', 'note-write', 'reaction-read', 'reaction-write', 'following-read', 'following-write', 'drive-read', 'drive-write'], None)
```
create_appの引数は、左から順に、インスタンスアドレス、アプリ名、説明、権限、コールバックURL(コールバックURLは省略可能)です。

権限についてはlist型で記載する必要があります。以下の権限を設定をしておけばほとんどのAPIは操作できるでしょう。

```python3
[
  'account-read',
  'account-write',
  'note-read',
  'note-write',
  'reaction-read',
  'reaction-write',
  'following-read',
  'following-write',
  'drive-read',
  'drive-write',
  'notification-read',
  'notification-write',
  'favorite-read',
  'favorites-read',
  'favorite-write',
  'messaging-read',
  'messaging-write',
  'vote-read',
  'vote-write'
]
```

作成されるとAPIのデータがdict型として返ってきます。この例の場合、appCreateに代入されます。

その中にあるsecretというキーが特に必要になります。どこかに控えておいてください。

## アプリを認証しよう
作ったアプリキーを使ってユーザーに認証してもらいましょう。

```python3
appSessionGenerate = Misskey.auth_session_generate("misskey.xyz", "appSecret")
```

右から順にインスタンスアドレス、アプリシークレットキーです。先程のsecretキーを使用します。

そうすると変数にAPIからの返り値が出ます。その中のurlキーをブラウザで開きます。ブラウザを開く際は```webbrowser```ライブラリを使用しても構いません。tokenキーは後述で必要になります。

## アプリ認証
先程のURLを開き、ユーザー側が許可します。アプリがコールバックを設定している場合はコールバック先に飛びますが、コールバックを設定していない場合は許可したという趣旨がブラウザ上に表示されます。

アクセストークンを取得するには以下の関数を入力します。

```python3
appSession = Misskey.auth_session_userkey("misskey.xyz", "appSecret", "token")
```

右から、インスタンスアドレス、アプリシークレットキー、トークン(先程のtokenキー)です。

うまく行けば変数にaccessTokenキーと認証したユーザーの情報が返ります。使用するのはaccessTokenキーのみになります。

## オブジェクト定義
Pythonのコンソールやスクリプトで入力します。

```python3
misskey = Misskey("misskey.xyz", appSecret="appSecret", accessToken="accessToken")
```

appSecretにはアプリシークレットキー、accessTokenにはアクセストークンを入力してください。

misskeyという変数にMisskeyのオブジェクトが作成されます。この変数は任意で変更しても問題ありません。

appSecretとaccessTokenが代入されている場合、オブジェクト作成時に自動的にAPIで使用するハッシュが作成されます。また、任意でハッシュしたキーを作成する関数も備わっています。

```python3
apiToken = misskey.hash_apitoken("accessToken", "appSecret", False)
```
※オブジェクト作成している時のみ有効

この場合apiTokenにハッシュされたキーが代入されます。また、右のFalseをTrueに変更するとオブジェクト内の変数に代入することもできます。なお、３番目の引数は省略可能です。

Misskeyのオブジェクト作成時に自動的に入力したインスタンスの情報を読み出し、Misskeyのシステムであるかを読み取ります。

もしアドレスを間違えた場合や、Mastodon等の別システムのインスタンスである場合は```MisskeyInitException```
(正確には```Misskey.Exceptions.MisskeyInitException```)がraiseされます。

## 投稿してみよう
早速ですがMisskeyに投稿してみましょう。以下のスクリプトを入れると簡単に投稿できます。なお、投稿するには```note-write```の権限が必要です。

```python3
result = misskey.notes_create("Misskey.pyで投稿！GLHF！")
```

うまく行けば変数にその投稿したdict化した生データが返ります。ウェブでも投稿されているかぜひ見てみましょう。

うまく行かない場合は```MisskeyPermissionException```(```Misskey.Exceptions.MisskeyPermissionException```)や```MisskeyResponseException```(```Misskey.Exceptions.MisskeyResponseException```)がraiseされます。

紹介した他にも様々な関数があります。ぜひ試してみてください。