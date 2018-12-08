# *create_app*
アプリを作成します。作成されたアプリはそのインスタンスでのみ使用できます。

## 引数

### instanceAddress
インスタンスアドレス。Misskeyが使用されているインスタンスを入力します。

### appName
アプリ名。Note投稿時に表示されます。

### description
説明。アプリ認証画面で表示されます。

### permission (省略可能)
権限。list型で定義する必要があります。
以下は使用される権限のリストです。省略した場合、以下のリストがすべて付与されます。

```python3
[
    'account-read',
    'account-write',
    'account/read',
    'account/write',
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
    'account/read',
    'account/write',
    'messaging-read',
    'messaging-write',
    'vote-read',
    'vote-write'
]
```

### callbackUrl (省略可能)
認証時にリダイレクトされるURLです。アプリに応じて任意で使用してください。

省略した場合はリダイレクトはされません。

## 返り値
APIの結果がそのまま返ります。

特に必要なのは"secret"キーになります。必要に応じて控えてください。

## 使用例
```python3
returnAppCreate = Misskey.create_app("misskey.xyz", "Misskey.py_App", "Misskey.py is the Python Library.")
```

# *auth_session_generate*
アプリをユーザーに認証するためのトークンとURLを発行します。

## 引数

### instanceAddress
インスタンスアドレスです。アプリ作成時に使用したアドレスにしてください。

### appSecret
アプリシークレットキーです。アプリ作成時に控えたキーを代入します。

## 返り値
APIの結果がそのまま返ります。

"url"キーをウェブブラウザで開きます。"token"はアクセストークンを発行するときに必要になります。

## 使用例
```python3
returnAppToken = Misskey.auth_session_generate("misskey.xyz", "abcABC123...")
```