# Dockerの環境構築

MacOSにDockerを構築するには

1. [Docker Desktop for Mac](https://hub.docker.com/editions/community/docker-ce-desktop-mac) をインストールする
2. `docker --version`と打ってVersionが出ればインストール成功

```shell
~/G/scraping-blog ❯❯❯ docker --version                                   ✘ 127 
Docker version 18.09.2, build 6247962
```

3. フロントにnginxコンテナ(Vue.js)，バックにPythonコンテナとmysqlコンテナを配置する

## フロントエンド

`/frontend/vue/Dockerfile` を作成する．

Dockerイメージのビルド: `docker build -t vuejs-cookbook/dockerize-vuejs-app .`

DockerコンテナでVue.jsアプリケーションを実行

`docker run -it -p 8080:8080 --rm --name dockerize-vuejs-app-1 vuejs-cookbook/dockerize-vuejs-app`

`localhost:8080` でアクセスできればOK!

## Memo
### Dockerコマンド
- docker pull:Docker Hubからイメージのダウンロード
- docker build:Dockerfileからイメージの作成
- docker images:Dockerイメージの一覧取得
- docker rmi:Dockerイメージの削除
- docker ps:Dockerコンテナの起動確認
- docker run:DockerイメージからDockerコンテナの作成（と起動）
- docker start:Dockerコンテナの起動
- docker exec:Dockerコンテナ上の環境に対しコマンド実行
- docker cp:Dockerコンテナへファイルコピー
- docker stop:Dockerコンテナの停止
- docker rm:Dockerコンテナの削除
- docker commit:DockerコンテナのDockerイメージ化
- docker push:DockerイメージをDocker Hubにアップロード