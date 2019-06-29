Issue 用プライベートリポジトリ Perl-Entrance-Committee の Wiki にこの文書は移しました。

## 公式ページ
- GitHub Pagesというサービスを利用してGitHub上にホストしている
- 静的ページ

## 下準備
- gitのインストール
- Perlモジュール`Riji`のインストール
    - `http://songmu.github.io/p5-Riji/blog/`
    - `cpanm -n Riji`
    - `-n`つけないと、nntpのテストでこけた(macosx Mojave)
    - plenv環境でrijiをインストールした場合には、インストール後に`plenv rehash`すること
    - rijiコマンドにパスが通らない問題は以下のコマンドでパスを探す
        - `which riji`
        - `plenv whence riji`
- GitHubのPerl入学式公式リポジトリにアクセスできる
- GitHubに作業PCの公開鍵を登録している

# 公式ページ更新の流れ

## 公式ページのリポジトリをフォークして自分のリポジトリにコピーする

1. GitHubから公式ページにアクセスする
    - `https://github.com/perl-entrance-org/perl-entrance-org.github.com`

1. 画面右上の`Fork`をクリックする
    - `Fork`の文字をクリックする。数字の方ではない

1. アカウントの確認画面が出るので、自分のアカウントを選択する
    - Forking... の画面ののちに自分のリポジトリにフォークされる

## 自分のリポジトリからローカルにコピーする

1. 左上のリポジトリ名の表示が下記のようになっていることを確認する
    > アカウント名/perl-entrance-org.github.com forked
    > from perl-entrance-org/perl-entrance-org.github.com 

1. 右側にある緑色の「Click or download」ボタンを押す

1. Clone with SSH になっていることを確認してから、URL右側のコピーボタンを押す
    - `Clone with SSH`になっていない場合には、ポップアップ右上の`Use SSH`のリンクをクリックする

1. 手元のPCの任意の場所にリポジトリをコピーする
    - `git clone git@github.com:perl-entrance-org/perl-entrance-org.github.com.git`

## 編集する

1. `perl-entrance-org.github.com/`というフォルダが作成されているので、その中に入る

1. `git checkout -b ブランチ名`で今回更新するブランチを作ってブランチを移る
    - 例: in_tokyo_5th_201903

1. `riji-server`でローカルにサイトが立ち上がる
    - `http://0:3650/`

1. コピーしたリポジトリの中の`article`フォルダ内の`index.md`を編集する
    - 拡張子こそ`md`だが、マークダウンではなく、ほぼhtmlで書かれている
    - `git log`なども参考にする
    - 主な編集場所
        - `Latest Update`
        - 各地のPerl入学式の開催概要ページ
            - 定員は、「詳細はこちら」部のconnpassのリンクを書き換えるとjavascriptで持ってくる仕組みになっている

1. `$ riji publish`して`/article`の変更を表に反映させる

1. 編集してファイルを保存したら、ローカルで立ち上げたサイトを更新して確認する

1. コミットする前に`git diff`で確認する
    - あまりに変更点が多い場合には、コミットを分けることも考える

1. 問題がなければコミットする
    - `git add .`
    - `git commit -m 'コミットメッセージ'`


## GitHubにプッシュする
- gitのデフォルトリモートリポジトリが自分のリポジトリ先であることを確認
    - `git remote -v`
> origin    git@github.com:自分のGitHubアカウント名/perl-entrance-org.github.com.git (fetch)
> origin  git@github.com:自分のGitHubアカウント名/perl-entrance-org.github.com.git (push)

- GitHubの自分のリポジトリにプッシュする
    - `git push origin ブランチ名`


## プルリクエストを出す
- GitHubの自分のページに行き

- プルリクエストのボタンを押し

- マージを依頼する（権限がある人はセルフマージしてよいが、不安なら自分のブランチからプルリクの形をとる）
