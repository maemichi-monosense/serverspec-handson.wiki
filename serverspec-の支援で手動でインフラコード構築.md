serverspec で自動生成した Dockerfile に spec を書き、さらにBDDしていく

## 手順

```shell
cd docker-image

# amazon という名前でイメージをビルドする (コンテナではない)
docker build . -t amazon
```
