# Dockerの環境構築

MacOSにDockerを構築するには

1. [Docker Desktop for Mac](https://hub.docker.com/editions/community/docker-ce-desktop-mac) をインストールする
2. `docker --version`と打ってVersionが出ればインストール成功

```shell
~/G/scraping-blog ❯❯❯ docker --version                                   ✘ 127 
Docker version 18.09.2, build 6247962
```

3. フロントにnginxコンテナ(Vue.js)，バックにPythonコンテナとmysqlコンテナを配置する

## 実行
```shell
~/G/scraping-blog ❯❯❯ tree -L 2
.
├── backend
│   ├── Dockerfile
│   └── python
├── docker-compose.yml
├── frontend
│   ├── Dockerfile
│   ├── nginx
│   └── vue
└── mysql

6 directories, 4 files
```

```shell
# buildする(初回かなり時間かかる)
$ docker-compose build
# Docker起動(初回死ぬほど時間かかる)
docker-compose up
```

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