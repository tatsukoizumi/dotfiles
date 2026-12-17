---
name: wrangler-auth
description: wrangler のログイン先（Cloudflare ユーザー）をディレクトリごとに切り替える auth profile を設定・確認する。別アカウントの Worker や D1 を操作して 7403 などの権限エラーが出たときにも使う。
---

# /wrangler-auth

wrangler の auth profile（`wrangler auth create` / `activate`、experimental）で、ディレクトリごとにログイン先の Cloudflare ユーザーを切り替える。API トークンを置かずに済む。

## 仕組み

- プロファイルごとに OAuth の認証情報を持つ。名前の無いものが `default` で、`wrangler login` はこれを書き換える
- 使うプロファイルは `--profile` > 環境変数 `CLOUDFLARE_AUTH_PROFILE` > ディレクトリの紐づけ > `default` の順で決まる
- 紐づけはパスの前方一致で、いちばん深い紐づけが勝つ。親に紐づければ配下のリポジトリすべてに効く
- 判定に使うディレクトリは `--config` のファイルがある場所、無ければカレントディレクトリ
- 設定はマシン全体の wrangler 設定ディレクトリに保存される（macOS では `~/Library/Preferences/.wrangler/`。`XDG_CONFIG_HOME` を設定していればその下）。リポジトリには何も残らない
- `CLOUDFLARE_ACCOUNT_ID` やプロジェクト設定の `account_id` が選ぶのは、ログイン中のユーザーが見えるアカウントのどれを使うかだけで、ユーザーは切り替わらない

## 設定する

ブラウザでの認可が要るので、`create` と `login` はユーザーに `!` 付きで実行してもらう。agent が勝手に `login` / `logout` しない。`default` が書き換わると、紐づけの無い場所すべての作業に影響する。

1. ブラウザの Cloudflare を、紐づけたいユーザーでログインした状態にしてもらう。認可画面はブラウザでログイン中のユーザーで進む
2. `! pnpm dlx wrangler auth create <name>` を実行してもらう
3. `pnpm dlx wrangler auth activate <name> <dir>` で紐づける
4. 紐づけた場所と、紐づけていない場所で `wrangler whoami` を実行し、`Active profile`・メールアドレス・見えるアカウントを確かめる
5. 一覧は `wrangler auth list`、紐づけを外すのは `wrangler auth deactivate <dir>`（紐づけた場所をそのまま指定する）

`default` を別のユーザーに替えるときは、今の `default` で作業している場所に先に名前付きプロファイルを作って紐づけ、そのあとで `! pnpm dlx wrangler login` を実行してもらう。順番を逆にすると、その間の作業が別ユーザーで動く。

## 落とし穴

- **古い wrangler は紐づけを無視して `default` を使う。** 4.101 には無く、4.110 にはある。`pnpm wrangler` や package.json のスクリプトはリポジトリの node_modules の wrangler を使うので、グローバルに新しい wrangler を入れても解決しない。`pnpm exec wrangler auth --help` に `create` が出るかで確かめ、出なければ wrangler を更新する
- 古い wrangler が残るリポジトリで、設定に `account_id` が無いと、`default` のユーザーのアカウントへ誤ってデプロイしうる。更新するまでの安全策として、設定に `account_id` を書くか、direnv の `.envrc` で `CLOUDFLARE_ACCOUNT_ID` を渡す（秘密情報ではない）。権限エラーで止まるようになる
- worktree など、紐づけた場所の外で wrangler を実行すると効かない。`--profile <name>` を付けるか、その場所にも紐づける
- `wrangler whoami` の `Credentials are stored in` で、どのプロファイルのファイルが使われたか分かる
