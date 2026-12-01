# コレクション

コレクションは、`tainacan-collection`タイプの投稿です。あるグループのアイテム、メタデータ、フィルター、メタデータセクションを所有します。共通の手順（検証、挿入、取得）は[内部API](/ja/dev/internal-api.md)で説明しています。リポジトリは`tainacan_collections()`です。

## 作成

公開コレクションに必要なプロパティは、`set_name()`と`set_status()`で設定します。`insert()`は、そのコレクションのアイテムの投稿タイプ`tnc_col_{id}_item`と、コアのタイトル・説明メタデータを登録します。

```php
$collection = new \Tainacan\Entities\Collection();
$collection->set_name( 'Paintings' );
$collection->set_status( 'publish' );

if ( $collection->validate() ) {
	$collection = tainacan_collections()->insert( $collection );
}
```

`set_parent()`は、別のコレクションを指定します。子コレクションは、そのコレクションのメタデータとフィルターを継承し、独自のものを追加できます。親のIDを渡してください。

## 読み取り

`fetch( $id )`は1つのコレクションを返します。`fetch( $args, 'OBJECT' )`は一覧を返します。引数は[内部API](/ja/dev/internal-api.md#読み取り)に従います。

```php
$collections = tainacan_collections()->fetch(
	array(
		'name' => 'Paintings',
	),
	'OBJECT'
);
```

`fetch_by_db_identifier()`は、`tnc_col_23_item`などのアイテムの投稿タイプからコレクションを読み込みます。`get_id_by_db_identifier()`は、IDのみを返します。どちらもリポジトリクラスに説明があります。

## クラスリファレンス

ゲッター、セッター、保存先のマップは、各クラスのページにあります。

[リポジトリ（英語）](/dev/phpdoc/classes/Tainacan/Repositories/Collections.md) · [エンティティ（英語）](/dev/phpdoc/classes/Tainacan/Entities/Collection.md) · [内部API](/ja/dev/internal-api.md)
