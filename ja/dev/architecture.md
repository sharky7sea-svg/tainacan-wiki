# 技術アーキテクチャ

このドキュメントでは、WordPressプラグインとしての構造を詳しく説明し、Tainacanの技術アーキテクチャをまとめます。

プラグインの内部構造（エンティティ、リポジトリ、コントローラー、業務ロジック）から、公開REST APIとその機能、リレーショナルデータベースでのデータのモデル化と操作までを扱います。データのインポート・エクスポートと非同期処理の仕組みも説明します。

## 1. Tainacanプラグインのバックエンド

Tainacanは、WordPress本来の構造を活用し、デジタルコレクション用の独自エンティティで拡張したWordPressプラグインとして開発されています。バックエンドは、次の層に分かれています。

* **エンティティ**: 業務上のオブジェクト（コレクション、アイテム、メタデータなど）を表します。
* **リポジトリ**: データベースへのアクセスを抽象化します。
* **コントローラー**: REST API経由で受信したリクエストを処理します。

コードには、データの取得や操作に関する機能を担うほかの部分もありますが、この3つが特に重要です。

### 1.1 コードの場所

Tainacanのソースコードのうち、`src/`にはWordPressが読み込む部分が入っています。その外側はすべて、開発用の作業領域（`tests`、`wp-repo-assets`など）です。

| パス | 内容 |
| --- | --- |
| `src/tainacan.php` | プラグインのヘッダー、定数、最初の`require` |
| `src/classes/tainacan-creator.php` | オートローダーと、起動時に開始されるハンドラー |
| `src/classes/entities/` | エンティティクラス |
| `src/classes/repositories/` | 永続化 |
| `src/classes/api/` | RESTコントローラー |
| `src/classes/background-process/` | インポーター、エクスポーター、その他のバックグラウンドジョブ |
| `src/classes/mappers/` | Dublin Coreなどのメタデータ規格 |
| `src/classes/exposers/` | API応答の代替形式 |
| `src/classes/oaipmh/` | OAI-PMHプロトコルへの対応 |
| `src/classes/theme-helper/` | テーマ用のテンプレートタグ |
| `src/views/admin/` | 管理アプリケーション |
| `src/views/gutenberg-blocks/` | ブロックエディターのブロック |
| `src/migrations.php` | 既存のインストール環境のアップグレード |

各レコードの保存先は[基本概念](/ja/dev/key-concepts.md)で説明しています。作成と読み取りの方法は[内部API](/ja/dev/internal-api.md)を参照してください。ソースから生成したクラスのリファレンスは[コードリファレンス（英語）](/dev/phpdoc/Home.md)にあります。

### 1.2 プラグインの起動の流れ

`src/tainacan.php`は定数を定義し、`src/classes/tainacan-creator.php`、続いて`src/migrations.php`を読み込みます。creatorファイルはバックグラウンド処理のハンドラーを読み込み、`Importer_Handler`、`Exporter_Handler`、`Generic_Process_Handler`の`get_instance()`を呼び出します。その後、`tainacan_autoload()`を登録します。`Tainacan\Some_Class`というクラスは、このファイルに列挙されたディレクトリのいずれかにある、`class-tainacan-some-class.php`というファイルから読み込まれます。

## 2. REST API

TainacanのREST APIは、システムのエンティティを管理するための包括的なエンドポイントを提供します。WordPressのREST標準を基盤とし、リソースごとの独自コントローラーで拡張しています。

### 2.1 APIのリソース

* コレクション、アイテム、メタデータ、フィルター、タクソノミーのCRUD（作成・読み取り・更新・削除）
* 複数アイテムの一括操作と編集
* インポート・エクスポートのセッション
* ファセット検索とファセットの取得

### 2.2 詳細なドキュメント

すべてのエンドポイント、パラメーター、使用例を含むREST APIの完全な仕様は、次のページで確認できます。

📄 [REST APIドキュメント（英語）](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/tainacan/tainacan/refs/heads/develop/docs/openapi.json#tag/items)

### 2.3 個別のRESTコントローラー

TainacanのREST APIは、各リソースを担当する専用のPHPコントローラーで構成されています。これらは`REST_Controller`という基底クラスを継承し、独自のエンドポイントを定義します。例を挙げます。

* `REST_Collections_Controller`: コレクションを管理します（`/collections`）。
* `REST_Items_Controller`: アイテムを管理します（`/items`）。
* `REST_Exposers_Controller`: エクスポーザーの形式を管理します（`/exposers`）。
* `REST_Background_Processes_Controller`: 非同期処理を監視します（`/bg-processes`）。
* `REST_BulkEdit_Controller`: アイテムの一括編集を処理します（`/collection/{id}/bulk-edit`）。

### 2.4 認証

TainacanのREST APIの認証は、WordPressの標準に従います。管理画面などの認証済み環境では、セッションCookieを使用します。外部アプリケーションには、WordPressの[REST API認証方法](https://developer.wordpress.org/rest-api/using-the-rest-api/authentication/#basic-authentication-with-application-passwords)の使用を推奨します。

### 2.5 APIの使用例

IDが1のコレクションのアイテムを一覧表示します。

```bash
curl -X GET "https://yourdomain.com/wp-json/tainacan/v2/collection/1/items"
```

## 3. フロントエンド・バックエンド・データベースの連携

Tainacanの管理画面は、大部分がシングルページアプリケーションとして実装されており、データの取得と操作はすべてREST API経由で行います。同様の取得の流れは、ファセット検索やアイテム投稿フォームなどのGutenbergブロック内でも使われています。

### 3.1 リクエストの流れ

1. フロントエンド（Vue.jsのSPA）が`Axios`経由でHTTPリクエストを送信します。
2. RESTコントローラーがデータを受信し、検証します。
3. データをドメインエンティティに変換します。
4. リポジトリが永続化を担当します。
5. 整形されたJSON応答をフロントエンドに返します。

## 4. データアーキテクチャ

Tainacanのデータアーキテクチャは、WordPressの基盤を利用し、そのリレーショナルモデルを拡張しています。カスタム投稿タイプ、カスタムタクソノミー、独自の投稿メタ、非同期操作用の追加テーブルを組み合わせています。

### 4.1 保存構造

| 構成要素 | WordPressのテーブル | 技術的な補足 |
| --- | --- | --- |
| コレクション、アイテム、メタデータ | `wp_posts` | `post_type`で識別 |
| メタデータとタームの値 | `wp_postmeta`、`wp_termmeta` | 追加データをキーと値の組で保存 |
| タクソノミーとターム | `wp_terms`、`wp_term_taxonomy`、`wp_term_relationships` | 分類に使用 |
| バックグラウンド処理 | `wp_tnc_bg_process` | インポート、エクスポート、一括編集など |

各エンティティの`post_type`の値は、[基本概念](/ja/dev/key-concepts.md#保存方法)にあります。アイテムは、全体で1つの投稿タイプを共有するのではなく、`tnc_col_{id}_item`タイプの投稿です。

### 4.2 ドメインの関係

コレクション、アイテム、メタデータ、タクソノミー、フィルターの関係は、[基本概念](/ja/dev/key-concepts.md#関係)で説明しています。

### 4.3 データの操作とWordPressデータベースへのアクセス

Tainacanプラグインのデータ操作には、WordPress標準の関数と、必要に応じたデータベースへの直接アクセスを組み合わせて使用します。

#### WordPress標準の関数

一般的な操作の多くでは、次のようなWordPress標準の関数を使用します。

- `wp_insert_post()`
- `get_post_meta()`
- `update_post_meta()`
- `wp_insert_term()`
- その他。

これらの関数によってWordPressのエコシステムとの互換性を確保し、キャッシュやフックなどの組み込み機能を活用できます。

#### `$wpdb`によるデータベースへの直接アクセス

より複雑な場面や、バックグラウンド処理などの独自データベーステーブルを扱う場合、Tainacanは`$wpdb`オブジェクトを使ってSQLで直接アクセスします。

- テーブルの例: `wp_tnc_bg_process`、`wp_tnc_log`
- メソッドの例: `$wpdb->insert()`、`$wpdb->get_results()`、`$wpdb->query()`

## 5. インポートとエクスポートの仕組み

Tainacanには、データのインポートとエクスポートのための柔軟な構造があります。操作はセッションを通じて行われ、非同期に実行されます。

### 5.1 リポジトリからデータを取り出す仕組み

次の4つの仕組みは、混同しやすいものです。

| 仕組み | 役割 |
| --- | --- |
| マッパー | コレクションのメタデータ名を、Dublin Coreなどの規格に合わせて変換します。ファイルの作成や応答形式の変更は行いません。 |
| エクスポーザー | リクエストのREST応答を、XMLやCSVなどの形式に変更します。リクエストでは、そのエクスポーザーが対応するマッパーを指定できます。 |
| エクスポーター | バックグラウンドでダウンロード用のファイルを作成します。ファイルには、コレクション独自のメタデータ、または規格にマッピングしたメタデータを使用できます。 |
| OAI-PMH | 固定のマッパーを使うエクスポーザーです。`Tainacan\Exposers\OAI_PMH`は、Dublin Coreのみを受け付けます。 |

[エクスポートと公開（英語）](/dev/exporting-and-exposing.md)、[マッピング規格（英語）](/dev/mapping-standards.md)、[エクスポーザー（英語）](/dev/exposers.md)を参照してください。

### 5.2 インポート

* 利用できるインポーター: CSV、Flickr、YouTubeなど。
* `/importers/session`経由でセッションを作成します。
* ファイルのアップロード、メタデータのマッピング、バックグラウンドでの実行を行います。
* 基底クラス: `class-tainacan-importer.php`
* 管理クラス: `class-tainacan-importer-handler.php`

### 5.3 エクスポート

* エクスポーター: CSV、語彙CSV。
* カスタマイズ可能なセッション。
* 基底クラス: `class-tainacan-exporter.php`
* 非同期に実行し、エンドポイント経由でログや結果にアクセスします。
* 管理クラス: `class-tainacan-exporter-handler.php`

### 5.4 その他のバックグラウンド処理

一括編集は、インポーターでもエクスポーターでもありません。`Generic_Process_Handler`が、`Tainacan\GenericProcess\Bulk_Edit_Process`として登録し、同じバックグラウンド処理のキューで実行します。プラグインは、`tainacan-register-generic_process`アクションで、さらに処理を登録できます。

## 6. フロントエンドのアーキテクチャ

Tainacanのフロントエンドは、デジタルリポジトリを管理するインターフェースを提供するVue.js 3アプリケーションです。Vue.js 3によるシングルページアプリケーション（SPA）として実装されており、ルーティングにはVue Router、状態管理にはVuexを使用します。バックエンドとは、TainacanのREST APIを通じて通信します。

SPAとして、Tainacanは最初に1つのHTMLページだけを読み込み、その後はユーザーの操作に合わせて、ページ全体を再読み込みせずにコンテンツを動的に更新します。これにより、より滑らかで高速な操作が可能になります。フロントエンドの主要機能の1つがファセット検索で、結果をリアルタイムに更新する操作部品を使って複数のフィルターを組み合わせ、コレクションを直感的に探索できます。これは、**対話的なフィルターパネル**を備えたインターフェースで実装されています。チェックボックス、テキストフィールド、日付選択など、絞り込み対象のデータ型に合わせた操作部品を提供します。

このドキュメントでは、Tainacanのシングルページアプリケーション（SPA）のルーティングとデータの流れを示すフローチャートを紹介します。初期化、ルーティング、コンポーネント間のデータの流れがどのように行われるかを示しています。

![初期化とルーティングのフローチャート](https://raw.githubusercontent.com/tainacan/tainacan/dc6a670dc75d0b23a65a2ee5e98b8048073d1599/docs/_assets/images/initialization_routing_front.png)

### 6.1 ファイルの場所

フロントエンドのファイルは、主に次の場所にあります。

- `/src/views/admin/` – 主要な管理インターフェース
- `/src/views/gutenberg-blocks/` – WordPressのGutenbergエディター用のブロック

### 6.2 主要なコンポーネント

#### 6.2.1 メインページ

アプリケーションの主要なコンポーネントは`src/views/admin/admin.vue`です。Vueアプリケーションを初期化し、次を含む基本のレイアウトを定義します。

- サイドナビゲーションメニュー
- ヘッダー
- メインコンテンツ領域
- ルート管理

#### 6.2.2 ルーティングの仕組み

ルーティングの仕組みは`src/views/admin/js/router.js`で定義されています。Vue Routerを使って、アプリケーションの各画面間の移動を管理します。

主要なルートのグループは次のとおりです。

**リポジトリレベルのページ**:
   - `/home` – ホームページ
   - `/collections` – コレクション一覧
   - `/items` – リポジトリのアイテム一覧
   - `/metadata` – リポジトリのメタデータ
   - `/filters` – リポジトリのフィルター
   - `/taxonomies` – タクソノミー
   - `/activities` – リポジトリのアクティビティ
   - `/capabilities` – リポジトリの権限
   - `/importers` – インポートツール
   - `/exporters` – エクスポートツール

### 6.3 構成

アプリケーションのページは、次のように整理・配置されています。

- `/src/views/admin/pages/home-page.vue` – ホームページ
- `/src/views/admin/pages/lists/` – 一覧ページ（コレクション、アイテムなど）
- `/src/views/admin/pages/singles/` – 詳細ページ（コレクション、アイテムなど）

再利用可能なコンポーネントは`/src/views/admin/components/`にあり、機能別に整理されています。

- `/navigation/` – ナビゲーションのコンポーネント（メニュー、パンくずリストなど）
- `/edition/` – 編集フォーム
- `/search/` – 検索と絞り込みのコンポーネント
- `/other/` – その他のコンポーネント

### 6.4 状態管理

Tainacanは、状態を一元管理するためにVuexを使用します。主な状態のモジュールには、次のものがあります。

- **コレクション**: 現在のコレクションに関する状態
- **アイテム**: 現在のアイテムに関する状態
- **検索**: 検索と絞り込みに関する状態
- **フィルター**: 利用可能なフィルターに関する状態
- **メタデータ**: 利用可能なメタデータに関する状態
