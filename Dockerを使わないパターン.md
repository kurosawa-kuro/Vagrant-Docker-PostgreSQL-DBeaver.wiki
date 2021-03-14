# makeに必要なライブラリをインストール

```
su -

yum install -y gcc readline readline-devel zlib-devel
```

# postgresdbを操作するpostgresユーザーを作成

```
useradd -m -d /home/postgres postgres
passwd postgres
```

# postgresdbを操作するpostgresユーザーを作成

```
su - postgres
pwd
ls -la
```

# 作業ディレクトリを作成

```
rm -rf tmp/
mkdir tmp
cd tmp
pwd
ls -la
```

```
wget https://ftp.postgresql.org/pub/source/v11.2/postgresql-11.2.tar.gz
ls -la
tar xzvf postgresql-11.2.tar.gz
ls -la

cd postgresql-11.2
pwd
ls -la
ls -la ./configure
```

```
./configure
make
```

```
exit
cd /home/postgres/tmp/postgresql-11.2
make install
```

```
su - postgres
vi ~/.bash_profile
```

```
export PATH=/usr/local/pgsql/bin:$PATH
export LD_LIBRARY_PATH=/usr/local/pgsql/lib:$LD_LIBRARY_PATH
```

```
source ~/.bash_profile
```

```
initdb -D /home/postgres/data --no-locale
```

```
pg_ctl start -D /home/postgres/data -w
```

```
psql
```

```
SELECT now();
```