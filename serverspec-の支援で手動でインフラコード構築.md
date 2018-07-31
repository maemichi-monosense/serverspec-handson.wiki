既存の Dockerfile に spec を書き、さらにBDDしていく

## 手順
準備
```shell
cd docker-container

bundle # install
```

```shell
cd docker-image

# amazon という名前でイメージをビルドする (コンテナではない)
docker build . -t amazon

# amazon と命名した image の存在を確認
docker images amazon

# spec 実行
rake spec
```

この時点では全て成功するはず

## 発展編
このイメージをベースに、更に LAMP 構成を構築してください。TDDとして spec から書いてください

手順:
1. spec を書く
   - package の存在は `package` でテストできます
https://serverspec.org/resource_types.html#package
1. Dockerfile を書く
   - `RUN コマンド` という命令でコンテナ内でコマンドを実行できます
   - `yum -y install` というコマンドでパッケージを自動インストールできます

ヒント:
LAMPは次の要素で構成されています:
- Linux: Amazon Linux
- Apache: httpd package
- MySQL: mysql package
- PHP: php package

パッケージは `yum search $name` で検索できます
