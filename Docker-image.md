へいさばのDocker imageは他鯖でも自由に使えるけれども、本家以上に保証がないから自力でなんとかできる自信がある人だけにしておいたほうがええで

## 場所

https://hub.docker.com/r/mohemohe/mastodon

```sh
docker pull mohemohe/mastodon
```

## タグ命名規則

### latest

`staging`タグで**ある程度**の動作確認が取れたものが`latest`として格上げされます  
https://mstdn.plusminus.io で動作しているものと同じです

### stable

そんなものはない

### staging

本家`edge`イメージをベースにして、このリポジトリの改造を反映させたものです  
https://stg.mstdn.plusminus.io で動作しているものと同じです