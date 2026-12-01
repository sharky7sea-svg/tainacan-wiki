# Tainacanの内部API

このページでは、WordPress内でTainacanのエンティティを作成・読み取りするためのPHP APIを説明します。[REST API（英語）](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/tainacan/tainacan/refs/heads/develop/docs/openapi.json ":ignore")は別のインターフェースです。以下で使用する名前（コレクション、アイテム、メタデータ、フィルター、タクソノミー、ターム）は、[利用者向けの基本概念](/ja/general-concepts)で紹介し、[開発者向けの基本概念](/ja/dev/key-concepts.md)でコードとの対応を示しています。

メソッドの一覧は[コードリファレンス（英語）](/dev/phpdoc/Home.md)にあります。このページでは共通の手順を説明します。各エンティティのページでは、この手順と異なる呼び出しのみを説明します。より長い一連の処理は[使用例](#使用例)にあります。

## エンティティとリポジトリ

どのエンティティにも、エンティティクラスとリポジトリクラスがあります。

エンティティは1つのレコードを表します。`set_name()`などのセッターは、メモリ内のエンティティを変更します。`validate()`はその値を検証します。検証に失敗した場合、`get_errors()`がメッセージを返します。

リポジトリはデータベースの読み書きを行います。シングルトンであり、次の関数でインスタンスを取得します。

- `tainacan_collections()`
- `tainacan_metadata()`
- `tainacan_metadata_sections()`
- `tainacan_items()`
- `tainacan_item_metadata()`
- `tainacan_filters()`
- `tainacan_taxonomies()`
- `tainacan_terms()`
- `tainacan_logs()`

```mermaid
flowchart LR
  caller[Plugin code]
  entity[Entity]
  repo[Repository]
  posts[Posts]
  terms[Terms]
  caller --> entity
  entity --> repo
  repo --> posts
  repo --> terms
```

ほとんどのエンティティはWordPressの投稿です。

| エンティティ | 投稿タイプ |
| --- | --- |
| コレクション | `tainacan-collection` |
| メタデータ | `tainacan-metadatum` |
| メタデータセクション | `tainacan-metasection` |
| フィルター | `tainacan-filter` |
| タクソノミー | `tainacan-taxonomy` |

アイテムは、コレクションの識別子`tnc_col_{id}_item`を投稿タイプとする投稿です。タームは、タクソノミー`tnc_tax_{id}`内のWordPressのタームです。アイテムのメタデータ値は、メタデータタイプに応じて、投稿メタの行、タームとの関連付け、またはアイテムのコアプロパティになります。リポジトリのマップには、どのプロパティが投稿のフィールドで、どれがメタなのかが記録されています。このマップは、各エンティティのページからリンクされているリポジトリクラスの`_get_map()`です。

## 保存

エンティティを作成し、レコードに必要なプロパティを設定し、検証してから挿入します。`insert()`は、保存されたエンティティの新しいインスタンスを返します。そのインスタンスからIDを読み取ってください。

`set_status('publish')`は、公開レコードとして保存するための設定です。`publish`、`private`、`pending`、`future`では、`insert()`の前に`validate()`が成功している必要があります。そうでなければ、`insert()`は`Entities must be validated before you can save them`という例外を送出します。どのセッターを呼び出しても、それまでの検証結果はクリアされるため、変更後は再び`validate()`を呼び出してください。

```php
$collection = new \Tainacan\Entities\Collection();
$collection->set_name( 'Paintings' );
$collection->set_status( 'publish' );

// validate() checks the values in memory. insert() writes them.
if ( $collection->validate() ) {
	$collection = tainacan_collections()->insert( $collection );
	$collection_id = $collection->get_id();
} else {
	$errors = $collection->get_errors();
}
```

保存済みのエンティティを変更するには、そのインスタンスに新しい値を設定し、再び`validate()`と`insert()`を呼び出します。エンティティにすでにIDがある場合、`insert()`は投稿を更新します。リポジトリの`update()`メソッドは、独自の準備処理を行ってから`insert()`を呼び出します。

```php
$collection->set_description( 'Public paintings.' );

if ( $collection->validate() ) {
	$collection = tainacan_collections()->insert( $collection );
}
```

`trash( $entity )`は投稿をゴミ箱に移動します。`delete( $entity )`は投稿を削除します。タームは完全に削除されます。[ターム](/ja/dev/repository-terms.md)を参照してください。

> [!WARNING]
> `insert()`、`trash()`、`delete()`は、現在のリクエストで権限を確認せずに保存処理を行います。先に`can_edit()`または`can_delete()`を呼び出してください。[権限](#権限)を参照してください。

## 読み取り

`fetch( $id )`はエンティティを返します。投稿が存在しない場合、投稿タイプが異なる場合、現在のユーザーが読み取りできない場合は、空の配列を返します。

```php
$collection = tainacan_collections()->fetch( 23 );
```

`new \Tainacan\Entities\Collection( 23 )`も同じ投稿を読み込みます。IDが存在しない場合や投稿タイプが一致しない場合は、例外を送出します。

`fetch( $args )`は[`WP_Query`の引数](https://developer.wordpress.org/reference/classes/wp_query/ ":ignore")を受け取り、既定では`WP_Query`を返します。同じ呼び出しで`'OBJECT'`を指定すると、エンティティの配列を返します。`fetch_one( $args )`は最初のエンティティを返し、なければ`false`を返します。

クエリには、WordPressの引数またはマップされたプロパティ名を使用できます。以下のどちらの呼び出しも、`required`の値が`yes`であるメタデータを検索します。

<!-- tabs:start -->

#### **マップされたプロパティ**

```php
$metadata = tainacan_metadata()->fetch(
	array(
		'required' => 'yes',
	),
	'OBJECT'
);
```

#### **meta_query**

```php
$metadata = tainacan_metadata()->fetch(
	array(
		'meta_query' => array(
			array(
				'key'   => 'required',
				'value' => 'yes',
			),
		),
	),
	'OBJECT'
);
```

<!-- tabs:end -->

コレクションのクエリにおける`name`も、投稿のタイトルを指定する同様の省略表現です。[アイテム](/ja/dev/repository-items.md)では、コレクションを第2引数に指定します。[ターム](/ja/dev/repository-terms.md)では、`WP_Query`ではなく`get_terms()`の引数を使用します。

## 権限

各エンティティは`can_read()`、`can_edit()`、`can_delete()`を実装しています。これらは、現在のユーザー、または引数で渡されたユーザーを確認します。

```php
$collection = tainacan_collections()->fetch( 23 );

if ( $collection instanceof \Tainacan\Entities\Collection && $collection->can_edit() ) {
	$collection->set_description( 'Updated description.' );

	if ( $collection->validate() ) {
		$collection = tainacan_collections()->insert( $collection );
	}
}
```

権限名とロールの対応は、[ロールと権限（英語）](/dev/roles-capabilities.md)で説明しています。

## 検証

`validate()`は、リポジトリのマップに保存されたルールに照らして各プロパティを検証します。検証に失敗した内容は、`get_errors()`で取得できます。

アイテムを公開する際は、必須メタデータと、コレクションが要求する場合にはドキュメントも検証します。実装は[`Entity::validate()`（英語）](/dev/phpdoc/classes/Tainacan/Entities/Entity.md#validate)と[`Item::validate()`（英語）](/dev/phpdoc/classes/Tainacan/Entities/Item.md#validate)にあります。

## 使用例

これらのコード例の`return`行は、関数の中に記述します。IDが存在しない場合や読み取りできない場合、`fetch()`は空の配列を返します。アイテムのドキュメントは[アイテム](/ja/dev/repository-items.md#ドキュメント)で設定します。メタデータセクションは[メタデータ](/ja/dev/repository-metadata.md#メタデータセクション)で扱います。

### アイテムと値の作成

コレクション、テキスト型のメタデータ、アイテム、1つの値を作成します。`insert()`は保存されたエンティティを返すため、後続の処理で使うオブジェクトは、直前に書き込まれたものになります。

```php
// Create the collection.
$collection = new \Tainacan\Entities\Collection();
$collection->set_name( 'Paintings' );
$collection->set_status( 'publish' );

if ( ! $collection->validate() ) {
	return $collection->get_errors();
}

$collection = tainacan_collections()->insert( $collection );

// Create the field definition in that collection.
$metadatum = new \Tainacan\Entities\Metadatum();
$metadatum->set_name( 'Technique' );
$metadatum->set_status( 'publish' );
$metadatum->set_collection( $collection );
$metadatum->set_metadata_type( 'Tainacan\Metadata_Types\Text' );

if ( ! $metadatum->validate() ) {
	return $metadatum->get_errors();
}

$metadatum = tainacan_metadata()->insert( $metadatum );

// Create the item.
$item = new \Tainacan\Entities\Item();
$item->set_title( 'View of Delft' );
$item->set_status( 'publish' );
$item->set_collection( $collection );

if ( ! $item->validate() ) {
	return $item->get_errors();
}

$item = tainacan_items()->insert( $item );

// The value stays in memory until insert().
$item_metadata = new \Tainacan\Entities\Item_Metadata_Entity( $item, $metadatum );
$item_metadata->set_value( 'Oil' );

if ( ! $item_metadata->validate() ) {
	return $item_metadata->get_errors();
}

tainacan_item_metadata()->insert( $item_metadata );
```

### タクソノミーの値の設定

タクソノミー型のメタデータには、タームIDを保存します。語彙は、そのメタデータタイプのオプションにあるタクソノミーIDで指定されます。タームはその語彙の中に作成してから、`set_value()`に渡します。複数値を受け付けないメタデータには1つのIDを渡します。複数値を受け付けるメタデータには、IDの配列を渡します。

```php
$item = tainacan_items()->fetch( $item_id );
$metadatum = tainacan_metadata()->fetch( $metadatum_id );

if ( ! $item instanceof \Tainacan\Entities\Item || ! $metadatum instanceof \Tainacan\Entities\Metadatum ) {
	return;
}

// insert() does not check capabilities.
if ( ! $item->can_edit() ) {
	return;
}

// The metadatum points at the vocabulary. get_db_identifier() is the WordPress taxonomy slug.
$options = $metadatum->get_metadata_type_options();
$taxonomy = tainacan_taxonomies()->fetch( $options['taxonomy_id'] );

if ( ! $taxonomy instanceof \Tainacan\Entities\Taxonomy ) {
	return;
}

// Create the term. set_taxonomy() receives tnc_tax_{id}.
$term = new \Tainacan\Entities\Term();
$term->set_name( 'Oil' );
$term->set_taxonomy( $taxonomy->get_db_identifier() );

if ( ! $term->validate() ) {
	return $term->get_errors();
}

$term = tainacan_terms()->insert( $term );

// A child term stores the parent term ID.
$child = new \Tainacan\Entities\Term();
$child->set_name( 'Oil on canvas' );
$child->set_taxonomy( $taxonomy->get_db_identifier() );
$child->set_parent( $term->get_id() );

if ( ! $child->validate() ) {
	return $child->get_errors();
}

$child = tainacan_terms()->insert( $child );

// Assign the term. Use an array of IDs when the metadatum accepts multiple values.
$item_metadata = new \Tainacan\Entities\Item_Metadata_Entity( $item, $metadatum );
$item_metadata->set_value( $child->get_id() );

if ( ! $item_metadata->validate() ) {
	return $item_metadata->get_errors();
}

tainacan_item_metadata()->insert( $item_metadata );
```

### アイテムのクエリ

`tainacan_items()->fetch()`は、`WP_Query`の引数を受け取ります。第2引数はコレクションです。`'OBJECT'`を指定すると、アイテムのエンティティの配列を返します。

`tax_query`には、`get_db_identifier()`で取得したWordPressのタクソノミースラッグを使用します。タクソノミー型以外の値は、そのメタデータIDをキーとする投稿メタとして保存されるため、`meta_query`ではメタデータIDをキーとして使用します。タクソノミー型の値は投稿メタではないため、`tax_query`で絞り込みます。

```php
// $taxonomy comes from a taxonomy metadatum, as in the previous example.
// $text_metadatum_id is the ID of a text metadatum such as Technique.
$items = tainacan_items()->fetch(
	array(
		'orderby'    => 'title',
		'order'      => 'ASC',
		'tax_query'  => array(
			array(
				'taxonomy' => $taxonomy->get_db_identifier(),
				'field'    => 'term_id',
				'terms'    => array( $term_id ),
			),
		),
		'meta_query' => array(
			array(
				'key'   => $text_metadatum_id,
				'value' => 'Oil',
			),
		),
	),
	$collection,
	'OBJECT'
);
```

## エンティティ

### コレクション

コレクションは、あるグループのアイテム、メタデータ、フィルターを所有します。作成すると、アイテムの投稿タイプと、コアのタイトル・説明メタデータが登録されます。

[ガイド](/ja/dev/repository-collections.md) · [リポジトリ（英語）](/dev/phpdoc/classes/Tainacan/Repositories/Collections.md) · [エンティティ（英語）](/dev/phpdoc/classes/Tainacan/Entities/Collection.md)

### メタデータ

メタデータ（metadatum）は1つのフィールド定義です。メタデータタイプは、`Tainacan\Metadata_Types\Text`などのPHPクラス名です。

[ガイド](/ja/dev/repository-metadata.md) · [リポジトリ（英語）](/dev/phpdoc/classes/Tainacan/Repositories/Metadata.md) · [エンティティ（英語）](/dev/phpdoc/classes/Tainacan/Entities/Metadatum.md)

### メタデータセクション

セクションは、コレクション内のメタデータをグループ化します。既定のセクションは、保存された投稿ではありません。ガイドはメタデータのページ内の1つのセクションです。

[ガイド](/ja/dev/repository-metadata.md#メタデータセクション) · [リポジトリ（英語）](/dev/phpdoc/classes/Tainacan/Repositories/Metadata_Sections.md) · [エンティティ（英語）](/dev/phpdoc/classes/Tainacan/Entities/Metadata_Section.md)

### アイテム

アイテムは1つのコレクションに属します。タイトル、説明、ドキュメントは、アイテムのプロパティです。それ以外の値は、アイテムのメタデータを通じて扱います。

[ガイド](/ja/dev/repository-items.md) · [リポジトリ（英語）](/dev/phpdoc/classes/Tainacan/Repositories/Items.md) · [エンティティ（英語）](/dev/phpdoc/classes/Tainacan/Entities/Item.md)

### アイテムのメタデータ

アイテムのメタデータエンティティは、あるアイテムにおける、1つのメタデータの値です。

[ガイド](/ja/dev/repository-item-metadata.md) · [リポジトリ（英語）](/dev/phpdoc/classes/Tainacan/Repositories/Item_Metadata.md) · [エンティティ（英語）](/dev/phpdoc/classes/Tainacan/Entities/Item_Metadata_Entity.md)

### フィルター

フィルターは、ファセット検索で1つのメタデータを絞り込みに使えるようにします。フィルタータイプは、そのメタデータに対応している必要があります。

[ガイド](/ja/dev/repository-filters.md) · [リポジトリ（英語）](/dev/phpdoc/classes/Tainacan/Repositories/Filters.md) · [エンティティ（英語）](/dev/phpdoc/classes/Tainacan/Entities/Filter.md)

### タクソノミー

タクソノミーは共有される語彙です。コレクションは、タクソノミー型のメタデータを通じてタクソノミーを使用します。

[ガイド](/ja/dev/repository-taxonomies.md) · [リポジトリ（英語）](/dev/phpdoc/classes/Tainacan/Repositories/Taxonomies.md) · [エンティティ（英語）](/dev/phpdoc/classes/Tainacan/Entities/Taxonomy.md)

### ターム

タームは、タクソノミー内の1つの項目です。

[ガイド](/ja/dev/repository-terms.md) · [リポジトリ（英語）](/dev/phpdoc/classes/Tainacan/Repositories/Terms.md) · [エンティティ（英語）](/dev/phpdoc/classes/Tainacan/Entities/Term.md)

### ログ

リポジトリでログ記録が有効になっている場合、`insert()`は変更のログを書き込みます。`disable_logs()`と`enable_logs()`は、現在のリクエストでのログ記録を制御します。ログを直接作成することは一般的ではありません。

[リポジトリ（英語）](/dev/phpdoc/classes/Tainacan/Repositories/Logs.md) · [エンティティ（英語）](/dev/phpdoc/classes/Tainacan/Entities/Log.md)
