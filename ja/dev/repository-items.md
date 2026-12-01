# アイテム

アイテムはWordPressの投稿です。その投稿タイプは、コレクションを保存した際に作成されるコレクションの識別子`tnc_col_{id}_item`です。共通の手順は[内部API](/ja/dev/internal-api.md)で説明しています。リポジトリは`tainacan_items()`です。

タイトルと説明は、アイテムのプロパティです。それ以外のフィールドの値は[アイテムのメタデータ](/ja/dev/repository-item-metadata.md)です。

## 作成

`set_collection()`は必須です。`set_title()`はアイテムのタイトルを設定します。公開時にはアイテムの検証が実行され、必須メタデータと、コレクションが要求する場合にはドキュメントも検証されます。

```php
$item = new \Tainacan\Entities\Item();
$item->set_title( 'View of Delft' );
$item->set_status( 'publish' );
$item->set_collection( $collection );

if ( $item->validate() ) {
	$item = tainacan_items()->insert( $item );
}
```

同じタイトルと説明が、コアメタデータとしても存在します。`set_title()`と`set_description()`を通じて保存すると、投稿に書き込まれます。[アイテムのメタデータ](/ja/dev/repository-item-metadata.md)を通じて保存した場合も、投稿が更新されます。

## 読み取り

`fetch()`の第2引数はコレクションで、ID、コレクションのエンティティ、またはそれらの一覧を指定します。省略すると、すべてのコレクションを検索します。

```php
$items = tainacan_items()->fetch(
	array(
		'title' => 'View of Delft',
	),
	$collection,
	'OBJECT'
);
```

`fetch( $id )`は、引き続きアイテムIDのみを受け取ります。`fetch_ids()`は、同じ引数に対応するIDを返します。`fetch_related_items()`は、関係型のメタデータを通じてこのアイテムを参照しているアイテムを一覧にします。

## ドキュメント

ドキュメントは、アイテムの主要なファイル、リンク、またはテキストです。`set_document_type()`には、`attachment`、`url`、`text`を指定できます。`set_document()`には、添付ファイルID、URL、またはテキストを指定します。

```php
$item->set_document_type( 'url' );
$item->set_document( 'https://example.org/view-of-delft.jpg' );
```

## クラスリファレンス

[リポジトリ（英語）](/dev/phpdoc/classes/Tainacan/Repositories/Items.md) · [エンティティ（英語）](/dev/phpdoc/classes/Tainacan/Entities/Item.md) · [内部API](/ja/dev/internal-api.md)
