Spec (仕様) 通りに構築することを体験
構成ツールの知識を問わないために手動構築

副作用でコンテナに詳しくなるはず

## 手順

```
# コンテナ新規作成・起動
docker run --name amazon amazonlinux:2018.03 # default の bash で起動する

# デタッチしてコンテナから出る
# Ctrl+P Ctrl+Q
# exit しないように注意

# テスト実行
rake spec
```