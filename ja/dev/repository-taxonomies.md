# タクソノミー

タクソノミーは、`tainacan-taxonomy`タイプの投稿です。1つまたは複数のコレクションで共有する語彙です。その中の項目を[ターム](/ja/dev/repository-terms.md)と呼びます。共通の手順は[内部API](/ja/dev/internal-api.md)で説明しています。リポジトリは`tainacan_taxonomies()`です。

## 作成

`set_name()`で語彙の名前を設定します。`insert()`は、WordPressのタクソノミー`tnc_tax_{id}`を登録します。

```php
$taxonomy = new \Tainacan\Entities\Taxonomy();
$taxonomy->set_name( 'Genre' );
$taxonomy->set_status( 'publish' );

if ( $taxonomy->validate() ) {
	$taxonomy = tainacan_taxonomies()->insert( $taxonomy );
}
```

コレクションは、`taxonomy_id`オプションにこのタクソノミーのIDを設定した、`Tainacan\Metadata_Types\Taxonomy`タイプのメタデータを通じて語彙を使用します。そのメタデータを保存すると、タクソノミーにコレクションが記録されます。[メタデータ](/ja/dev/repository-metadata.md#作成)を参照してください。

`hierarchical`と`allow_insert`の初期値は`yes`です。親タームを禁止するには`set_hierarchical()`に、アイテム編集中のタームの作成を禁止するには`set_allow_insert()`に、それぞれ`no`を渡します。

## 読み取り

`fetch_by_collection( $collection )`は、そのコレクションのタクソノミー型のメタデータが使用しているタクソノミーを返します。継承したメタデータも対象です。

```php
$taxonomies = tainacan_taxonomies()->fetch_by_collection( $collection );
```

`fetch_by_db_identifier()`は、`tnc_tax_12`などのWordPressのスラッグからタクソノミーを読み込みます。エンティティの`get_db_identifier()`は、そのスラッグを返します。

## クラスリファレンス

[リポジトリ（英語）](/dev/phpdoc/classes/Tainacan/Repositories/Taxonomies.md) · [エンティティ（英語）](/dev/phpdoc/classes/Tainacan/Entities/Taxonomy.md) · [内部API](/ja/dev/internal-api.md)
