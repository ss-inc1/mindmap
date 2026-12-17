# マインドマップ

URLで開けるマインドマップです。マップの中身はこのリポジトリには入っていません。非公開リポジトリ `ss-inc1/mindmap-data` に保存され、URLに含まれる権限で読み書きします。

## 2種類のURL

- **閲覧用URL** `https://ss-inc1.github.io/mindmap/?view=1#k=<閲覧用トークン>`
  開いた人は見るだけです。編集UIは出ません。GitHubアカウントは不要です。
- **編集用URL** `https://ss-inc1.github.io/mindmap/?mode=edit#k=<編集用トークン>`
  開いた人はGitHubアカウントなしでそのまま編集・保存できます。添付（スクショ・動画）のアップロードもできます。

トークンなしで開くと、マップの中身は表示されず、セットアップ画面が出ます。

## ホスト用セットアップ（そうただけ・最初に1回）

1. GitHubで [Fine-grained tokenの作成ページ](https://github.com/settings/personal-access-tokens/new) を開く
2. Repository access は **Only select repositories** で **ss-inc1/mindmap-data** だけを選ぶ
3. Permissions → Repository permissions → **Contents** を、閲覧用は **Read-only**、編集用は **Read and write** にして、トークンを2つ作る
4. アプリのトップページ（トークンなしで開く）か「🔗 共有」ボタンから、2つのトークンを貼ると閲覧用URLと編集用URLが作られます。トークンはブラウザの中だけで使われ、どこにも送信・保存されません

渡したい人に合わせて、閲覧用URLか編集用URLのどちらかを渡してください。

## 権限の取り消し

GitHubのトークン一覧でそのトークンを削除すると、そのURLは即座に使えなくなります。閲覧だけ止めたい／編集だけ止めたい、という使い分けもできます。

## 注意

- 編集用URLを知っている人は誰でも編集できます。渡す相手を選んでください。
- トークンはURLの `#` より後ろに入っています。サーバーには送られませんが、URL自体を人に見せると権限も渡ります。
- マップのデータは非公開リポジトリにあるので、URLを持っていない人には中身が見えません。
