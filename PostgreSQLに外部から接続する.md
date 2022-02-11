環境
Windows Server 2022
PostgreSQL 14.2

ホストPC　Windows10（IP:192.168.137.1）
ゲストPC Windows Server 2022（IP:192.168.137.2）


# 外部接続を行う
## 1. postgresql.confの変更
postgreSQLをインストールするサーバにて%POSGREAQL%\PostgreSQL\14\data直下にあるpostgresql.confを開き、60行目付近にある「listen_addresses」の値を変更する。
この設定はサーバ側の接続を受け付けるIPアドレスの設定である。

'''  #------------------------------------------------------------------------------'''
'''# CONNECTIONS AND AUTHENTICATION
'''#------------------------------------------------------------------------------

# - Connection Settings -
listen_addresses = 'localhost'	# what IP address(es) to listen on;
から
listen_addresses = '192.168.137.2'	# what IP address(es) to listen on;
に変更する。

## 2. pg_hba.confの変更
postgreSQLをインストールするサーバにて%POSGREAQL%\PostgreSQL\14\data直下にあるpg_hba.confを開き、
86行目付近にある「# IPv4 local connections:」に認証を受け付けるIPの範囲を追記する。
# IPv4 local connections:
# add @HACK
host    all             all             192.168.137.2/0         scram-sha-256

## 3. postgreSQLの再起動
postgreSQLをインストールするサーバにて、タスクマネージャを開き、「サービス」タブより「postgresql-x64-14」を検索し、右クリックにて再起動をする。
## 4. 外部から接続する
ホスト側であるWindows10のコマンドプロンプトを開き、接続するためのコマンドを実行する。
PostgreSQL\14\bin>psql -U postgres -d postgres -h 192.168.137.2
実行し、以下のカーソルが表示されたらOK。
postgres=#


