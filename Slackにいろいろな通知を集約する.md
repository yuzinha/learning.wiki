## Backlog
- 自分宛ての通知をSlackで受け取る

1. Backlogの個人設定でメールの通知で受け取りたいものにチェックを入れる
※私の設定
[![https://gyazo.com/f084e305317cae9aabe10507500dd759](https://i.gyazo.com/f084e305317cae9aabe10507500dd759.png)](https://gyazo.com/f084e305317cae9aabe10507500dd759)

2. GmailでBacklogからのメールにフィルタを設定する
3. 上記のフィルタをSlack転送用のアドレスに転送する
※Slackの環境設定→メッセージ　＆メディア→Slackへのメールの転送　で転送用のメールアドレスを取得
4. SlackbotからDMでメール通知が届く

## Google Calender
- 始業時間に当時の予定をまとめて通知
- 予定の15分前にリマインド

App連携でGoogle Calendarを設定

## Instagram
- 特定のハッシュタグの新規投稿があれば通知する

### Zapierを使う
※月100件を超えると使えなくなる（有料アカウントにアップグレード必要）

1. triggerをInstagramのNew Tagged Mediaにして通知したいタグを設定
※1つのZapで1つのタグのみ。複数のタグを設定したい場合は、タグごとにZapを設定する

2. ActionでSlackのSend Direct Messageを設定する
3. SlackbotからDMで通知が届く 