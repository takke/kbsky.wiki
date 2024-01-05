Welcome to the bsky4j wiki!

# 本家にPRを送るためのメモ

https://github.com/takke/misskey4j/wiki も参考に。

## 上流と同期する(upstream_mainブランチ)

```
$ git fetch upstream main
$ git switch upstream_main
$ git merge upstream/main
$ git push
```

## 上流にrebaseする(mainブランチ)

```
$ git switch main
$ git rebase upstream/main
```



## PRを送る

- 基本的に main ブランチで作業していく
- PR 用ブランチを作って、PR を送る
```
# main ブランチから PR 用ブランチを作る
$ git checkout -b pr_add_nullable_to_facets

# 必要なコミットだけ選ぶ(残す)
$ git rebase -i upsteam/main
...
```

- push する
```
$ git push -u origin pr_add_nullable_to_facets
```

- PRする


## マージされたブランチを消す

- 事前にPRの `Delete Branch` を実行しておく

```
# マージ済みブランチ一覧を表示
$ git branch --merged

# 削除
$ git branch -d pr_xxx

# git branch -a で出てくるリモート追跡ブランチを消す
$ git fetch --prune
```