# ローカル環境の構築

このドキュメントでは、ローカル環境の構築とテストの実行を説明します。まだ読んでいない場合は、プロジェクトをよりよく理解するために[基本概念](/ja/dev/key-concepts.md)を確認してください。

## プラグインのコードの場所

編集するコードは、[プラグインのソース](https://github.com/tainacan/tainacan)の`src/`ディレクトリにあります。`build.sh`はアセットをコンパイルし、WordPressに必要なファイルをプラグインディレクトリにコピーします。コピーされるのは`src/`の大部分で、メインファイルは`tainacan.php`です。このスクリプトは、`views/`配下のVue、Sass、JavaScriptのソースなど、ビルド時にのみ使用するファイルを除外します。本番用ビルドでは、ソースマップや一部の旧来のPHPクラスなど、さらに多くのファイルが除外されます。

ビルドスクリプト、テスト、このガイドの原文は`src/`の外にあります。`src/vendor/`、`src/assets/js/`、`src/assets/css/`はビルドによって書き込まれます。編集するのはPHP、Vue、JavaScript、Sassのソースです。次のビルドでは、これら3つのディレクトリと、プラグインディレクトリ内のコピーが書き直されます。

## Dockerを使う場合

自分のWordPress環境をまだ用意していない場合は、この方法を使います。Compose v2対応のDocker、`make`、Gitが必要です。

プラグインとスタックを、同じ親ディレクトリの下にクローンします。スタックは`../tainacan`にあるプラグインを参照します。

```bash
git clone https://github.com/tainacan/tainacan.git
git clone https://github.com/tainacan/tainacan-docker.git
cd tainacan-docker
make setup
```

`make setup`は、アセットのビルド、MariaDB・WordPress・nginxの起動、WordPressのインストール、Tainacanの有効化を行います。<http://localhost:8080>を開き、`.env`に記載されたユーザー名とパスワードでログインしてください。初期値は`tainacan` / `tainacan`です。

プラグインのチェックアウト先が`tainacan-docker`と同じ親ディレクトリの下にない場合は、`.env`の`TAINACAN_PLUGIN_PATH`を、`build.sh`があるプラグインリポジトリのルートディレクトリに設定します。スタック自身が`/src`を末尾に付け、そのディレクトリを読み取り専用でWordPressにマウントします。プラグインを`wp-content/plugins`内にクローンしないでください。WordPress本体は、ディスク上のディレクトリではなくDockerボリュームに保存されます。

PHPの変更は再読み込みすると反映されます。JavaScript、Vue、Sassの変更は、そのままでは反映されません。別のターミナルを開き、`tainacan-docker`から実行してください。

```bash
make up       # start the stack when it is stopped
make watch    # rebuild assets when those files change
```

`make assets`は1回ビルドして終了します。`build-config.cfg`は手動で変更しないでください。`make setup`と`make assets`が、コンテナで使用するパスをこのファイルに書き込みます。

### テスト

`tainacan-docker`から実行します。

```bash
make test
```

初回の実行では、ビルダーコンテナ内にWordPressのテストライブラリをインストールしてからPHPUnitを実行します。データベースには、ホストマシンのMySQLサーバーではなく、スタックのMariaDBを使用します。

### 最初の変更

`tainacan-docker`内ではなく、プラグインのクローン内で`develop`からブランチを作成します。

```bash
cd ../tainacan
git checkout develop
git pull
git checkout -b fix/short-description
```

前述の生成ディレクトリを除き、`src/`配下のファイルを編集します。pushする前に、`tainacan-docker`から`make test`を実行してください。コミットメッセージとコードのコメントは英語で記述します。[貢献ガイドライン](/ja/dev/CONTRIBUTING.md)を参照してください。

スタック自体が動作しない場合は、Dockerリポジトリの[トラブルシューティング（英語）](https://github.com/tainacan/tainacan-docker#troubleshooting ":ignore")を参照してください。管理画面が空白になる場合、パーマリンクが404を返す場合、インポート・エクスポート・一括編集が`waiting`のまま進まない場合について説明しています。

## Dockerを使わない場合

すでにマシン上でWordPressを動かしており、ビルドしたプラグインをその環境にコピーしたい場合は、この方法を使います。

PHP、MySQL、Composer、Node.jsとnpm、WP-CLI、Subversionが必要です。Subversionは、WordPressのテストインストーラーがテストライブラリのダウンロードに使用します。Sassは`build.sh`の実行時にnpmから取得されます。Rubyの`sass` gemはインストールしないでください。

```bash
sudo apt install php-cli php-gd php-mysql php-xml php-mbstring php-curl php-zip composer nodejs npm subversion
```

WP-CLIは[公式ドキュメント](https://wp-cli.org/#installing)に従ってインストールしてください。

プラグインは独立した場所にクローンしてください。`wp-content/plugins`内にはクローンしません。ビルド処理が、コンパイル済みのファイル群をプラグインディレクトリにコピーします。

```bash
git clone https://github.com/tainacan/tainacan.git
cd tainacan
```

`build-config-sample.cfg`を`build-config.cfg`にコピーし、次を設定します。

- `wp_base_dir`: WordPressのディレクトリ。例: `~/develop/wordpress`
- `wp_url`: そのURL。例: `http://localhost/wp`
- `wp_plugin_dir`: その環境の`wp-content/plugins`内のディレクトリ。例: `~/develop/wordpress/wp-content/plugins/tainacan`

続いてビルドします。

```bash
./build.sh
```

`./build-watch.sh`は、ソースファイルが変更されると再ビルドします。

### テスト

PHPUnit専用のMySQLデータベースを作成してください。テストを実行すると、そのデータベースは空になります。WordPressのテストライブラリをインストールします。

```bash
tests/bin/install-wp-tests.sh wordpress_test root root /path/to/wordpress-test-folder localhost latest
```

引数は順に、データベース名、MySQLユーザー名、MySQLパスワード、テストライブラリを保存するディレクトリ、MySQLホスト、WordPressのバージョンです。7番目の引数を指定すると、データベースの作成をスキップできます。

そのディレクトリには、WordPressのインストール先である`wordpress-test`と、テストライブラリである`wordpress-tests-lib`の2つのフォルダーが作成されます。

`tests/bootstrap-config-sample.php`を`tests/bootstrap-config.php`にコピーし、`tests_dir`を`/path/to/wordpress-test-folder/wordpress-tests-lib`に設定します。インストーラーは、データベースの認証情報も`wordpress-tests-lib/wp-tests-config.php`に書き込みます。変更が必要な場合は、そのファイルで修正してください。

LinuxでXAMPPを使用する場合、`localhost`を指定するとPHPはUnixソケットを使用します。`wp-tests-config.php`を開き、ホストを`127.0.0.1`に設定して、PHPがTCP経由で接続するようにしてください。

```php
define( 'DB_HOST', '127.0.0.1' );
```

プラグインのルートからテストスイートを実行します。

```bash
src/vendor/bin/phpunit
```

`phpunit`には`--filter`を指定でき、特定のクラスまたはメソッドだけを実行できます。ライブラリのインストールは1回だけ必要です。貢献するたびに、その前にテストを実行してください。バグ修正では、そのバグによって失敗するテストから始めます。新機能には、その機能を検証するテストが必要です。
