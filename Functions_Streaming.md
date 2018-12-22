# ***MisskeyStreamListener***
**クラス型**です。メッセージを受信したときの橋渡し役のクラスです。

## 引数
### channel
チャンネルを指定します。
- main
 基本的な情報が返るチャンネルです。主に通知が多いです。
- homeTimeline
 ローカルタイムラインです。
- hybridTimeline
 ソーシャルタイムラインです。
- globalTimeline
 グローバルタイムラインです。
### on_message_func
メッセージを受信したときに送られる関数名を入力します。

## 使用例
```python3
def msgprint(message):
  print(message)

listener = MisskeyStreamListener("hybridTimeline", msgprint)
```

# streaming
ストリーミングを開始します。

## 引数
### listener
この引数には*MisskeyStreamListener*のクラスを代入します。

### debug (省略可能)
デバッグ情報を表示することができます。通常時は使用することはありません。

## 使用例
```python3
def msgprint(message):
  print(message)

listener = MisskeyStreamListener("hybridTimeline", msgprint)

misskey.streaming(listener)
```