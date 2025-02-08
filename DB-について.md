Next.js との相性の良い [Vercel Postgres](https://vercel.com/docs/storage/vercel-postgres) を採用する
プロジェクト内から DB の操作を行いたいので、ORM としては公式で推奨されている prisma を利用する

そこで、ローカルで PostgreSQL を導入して開発を進めていく

## Postgre SQL の構築

docker の公式イメージを取ってくる

`docker run --name postgre-vb-analyzer -e POSTGRES_USER=admin -e POSTGRES_PASSWORD=password -e POSTGRES_DB=vb-analyzer-db -p 5432:5432 -d postgres`

上記のコマンドを実行することで、公式の docker イメージを取得し、そこから docker コンテナを作成、起動を行う

## WSL 上に psql の導入

上記で構築した DB にアクセスするためのクライアントを導入する
WSL 上で PSQL を導入する

Rancher Desktop を利用して WSL を立ち上げる
VPN 環境の場合は wsl vpn-kit を利用しないと apt パッケージから PSQL をインストールするのに失敗する

下記のコマンドでインストールする

`sudo apt install postgresql-client`

## PSQL から DB にアクセス

DB を構築時に指定したユーザー名、ポート名、DB 名を指定して DB に接続する

`psql -h localhost -p 5432 -U admin -d vb-analyzer-db`

接続に成功すると、そこから対話的に DB の操作を行うことができる
PostgreSQL 特有の操作コマンドは別のページに記載予定

