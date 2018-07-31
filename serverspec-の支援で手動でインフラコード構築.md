既存の Dockerfile に spec を書き、さらにBDDしていく

## 手順

```shell
cd docker-image

# amazon という名前でイメージをビルドする (コンテナではない)
docker build . -t amazon

# spec 実行
rake spec
```

この時点では全て成功するはず
