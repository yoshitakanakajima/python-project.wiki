## 1. EC2インスタンスの作成

* インスタンスタイプ：t2.micro
* セキュリティグループ：launch-wizard-3

![image][スクリーンショット 2023-04-04 16.23.40.png]

## 2. コンテナーの作成

* dockerのインストール

```
$ sudo yum install -y docker          # dockerのインストール
$ sudo service docker start           # dockerの起動
$ sudo systemctl enable docker   # Dockerサービスの自動起動を有効化
$ systemctl is-enabled docker      # Dockerサービスの自動起動が有効であることを確認。[enabled]と表示されていればOK。
$ sudo usermod -a -G docker ec2-user  # ec2-userをdockerグループに入れる。これでec2-userがdockerコマンドを実行できる
$ exit                                            # いったんEC2からログアウトし、再度EC2にec2-userでSSH接続
$ sudo docker info                    # dockerの起動確認（sudoなしで実行可能）
```

* docker-composeのインストール

```
$ DOCKER_CONFIG=${DOCKER_CONFIG:-$HOME/.docker}
$ sudo mkdir -p $DOCKER_CONFIG/cli-plugins        # Docker Composeのバイナリファイル格納ディレクトリ作成
$ sudo curl -SL https://github.com/docker/compose/releases/download/v2.29.2/docker-compose-$(uname -s)-$(uname -m) -o $DOCKER_CONFIG/cli-plugins/docker-compose        # GitHubにあるDocker Composeのバイナリファイルを上記ディレクトリにダウンロード
$ sudo chmod +x $DOCKER_CONFIG/cli-plugins/docker-compose        # docker-compose（バイナリファイル）に実行権限を付与
$ sudo ln -s /usr/local/lib/docker/cli-plugins/docker-compose /usr/bin/docker-compose        # シンボリックリンクを設定
$ docker-compose --version        # docker-composeコマンドが使用できることを確認
```

## 3. アプリケーションのデプロイ

* EC2内のパッケージを最新化

```
$ sudo yum update -y
```

* アプリケーション配置ディレクトリの作成

```
$ cd /var
$ sudo mkdir www
$ sudo chown ec2-user:ec2-user www
$ ls -la
total 52
drwxr-xr-x. 20 root     root       277 Apr  4 07:19 .
dr-xr-xr-x. 18 root     root       237 Mar 22 20:03 ..
drwxr-xr-x.  2 ec2-user ec2-user     6 Apr  4 07:19 www
```

* gitインストールとアプリケーションの取得

```
$ sudo yum install git
$ cd /var/www
$ git clone https://side-river.backlog.com/git/DIVIEW_MEADMIN/diview-meadmin.git
```

* 環境設定

```
$ cp .env.local .env
$ vim .env
```

[本番環境 .env](https://side-river.backlog.com/alias/wiki/1981376)


* アプリケーションの起動

```
$ docker compose up -d --build
```

* DB構築

```
$ docker compose run --rm web python3 manage.py migrate
```

## 4. ドメインとSSL設定

参考：[EC2上のwebサーバをSSL化対応](https://qiita.com/miyuki_samitani/items/1734dc13c6b7af601bd9)

* ACMでSSL証明書を作成
* ターゲットグループの作成
* ターゲットグループにターゲットを紐付ける
* ロードバランサーの作成
* Route53で設定を変更する
* セキュリティグループの変更


## 5. 初期データ登録


### fixtureで登録

```
$ docker compose run --rm web python3 manage.py loaddata devices/fixtures/auth_user.json
$ docker compose run --rm web python3 manage.py loaddata devices/fixtures/auth_group.json
$ docker compose run --rm web python3 manage.py loaddata devices/fixtures/jmdn_mstr.json
$ docker compose run --rm web python3 manage.py loaddata devices/fixtures/department_mstr.json
$ docker compose run --rm web python3 manage.py loaddata devices/fixtures/device_status_mstr.json
$ docker compose run --rm web python3 manage.py loaddata devices/fixtures/pharmaceutical_affairs_law_mstr.json
$ docker compose run --rm web python3 manage.py loaddata devices/fixtures/maintenance_cycle_mstr.json
$ docker compose run --rm web python3 manage.py loaddata devices/fixtures/purchase_type_mstr.json
$ docker compose run --rm web python3 manage.py loaddata devices/fixtures/residual_value_by_year.json
$ docker compose run --rm web python3 manage.py loaddata devices/fixtures/maintenance_result_mstr.json
```

### 管理サイトからデータ登録

```
URL : http://{ドメイン}/admin
ID : csc-admin
PWD : admin123
```

* 契約施設情報
    * 利用施設の情報を1件のみ登録
* ユーザーにグループを設定
    * ![image][FireShot Capture 017 - ユーザー を変更 - Di-View For Me - dtower-me.diview.jp.png]

## 6. バックアップの構築

[バックアップ](https://side-river.backlog.com/alias/wiki/2624972) wikiを参照


# システム管理者

URL : http://54.250.188.100/admin
ID : csc-admin
PWD : admin123
Email : meadmin@creative-sc.jp

# 機器管理

URL : http://54.250.188.100/devices
ID : admin
PWD : admin12345

# 貸出管理

URL : http://54.250.188.100/lending
ID : meuser1
PWD : user11111


## 備考

URL : http://3.112.128.15/
こちらは、納品後、開発用として使用します。