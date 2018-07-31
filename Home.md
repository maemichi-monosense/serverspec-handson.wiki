Welcome to the serverspec-handson wiki!

## What's this?
この Wiki は Serverspec のハンズオン用のガイドです。
以下に手順を追加していく予定です。

## 事前準備

1. Docker for Mac をインストールする
   - その他のプラットフォームは適宜公式サイトを参照 https://docs.docker.com/install/
1. 作業用のイメージをダウンロードしておく
`docker pull amazonlinux:1`
1. Ruby をインストールしておく
`brew install ruby`
1. このRepository自体の最新版をクローンする
https://github.com/maemichi-monosense/serverspec-handson

## 概要
serverspec の思想と構成要素について学びます。以下のキーワードを説明します:
- serverspec
- RSpec
- SpecInfra
- Infrastructure as Code

更にコンテナ時代のアプリエンジニアに求められる要素を説明します:
- container
- docker
- dockerfile
- docker-compose
- kubernetes

## 基本
- <a class="wiki-page-link" href="/maemichi-monosense/serverspec-handson/wiki/serverspec-%E3%81%AE%E6%94%AF%E6%8F%B4%E3%81%A7%E6%89%8B%E5%8B%95%E3%81%A7%E3%82%B3%E3%83%B3%E3%83%86%E3%83%8A%E6%A7%8B%E7%AF%89">serverspec の支援で手動でコンテナ構築</a>
コンテナが仕様どおりに構築できることを学びます。
- <a class="wiki-page-link" href="/maemichi-monosense/serverspec-handson/wiki/serverspec-%E3%81%AE%E6%94%AF%E6%8F%B4%E3%81%A7%E6%89%8B%E5%8B%95%E3%81%A7%E3%82%A4%E3%83%B3%E3%83%95%E3%83%A9%E3%82%B3%E3%83%BC%E3%83%89%E6%A7%8B%E7%AF%89">serverspec の支援で手動でインフラコード構築</a>
コンテナが仕様どおりにコードで構築できることを学びます。

## 発展
- <a class="wiki-page-link" href="/maemichi-monosense/serverspec-handson/wiki/serverspec-%E3%81%AB%E3%82%88%E3%82%8B%E6%A7%8B%E6%88%90%E3%82%B3%E3%83%BC%E3%83%89%E3%81%AE%E3%83%AA%E3%83%95%E3%82%A1%E3%82%AF%E3%82%BF%E3%83%AA%E3%83%B3%E3%82%B0">serverspec による構成コードのリファクタリング</a>
インフラコードの開発に役立つ使い方を学びます。